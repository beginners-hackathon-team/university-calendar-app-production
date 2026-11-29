# デプロイ手順メモ

## 前提

| 環境 | 場所 | Dockerfile | デプロイ方法 |
|---|---|---|---|
| **本番：Cloud Run** | Google Cloud 東京（`asia-northeast1`）、サービス名 `ku-tasks-api` | [docker/cloudrun/Dockerfile](../docker/cloudrun/Dockerfile) | **手動**（`gcloud` コマンド。下の「Cloud Run へのデプロイ」） |
| 旧本番：Render | オレゴン | [docker/prod/Dockerfile](../docker/prod/Dockerfile) | **自動デプロイは停止済み**（必要なら Render のダッシュボードから手動） |

- DBはどちらも同じ **Supabase の PostgreSQL（東京リージョン）**。アプリとDBを同じ東京に置くため、Cloud Run に移した（1往復 約100ms → 約7ms。計測結果は Notion にまとめてある）
- Render は並行して残しているが、自動デプロイは停止済み。**`main` にマージしても、手動でデプロイするまで Cloud Run にも Render にも反映されない**
- 認証基盤は Supabase Auth（JWT検証はバックエンドがSupabaseのJWKSエンドポイントを直接参照する。自前のシークレット共有は不要）
- ブランチ運用は [GIT.md](./GIT.md) 参照

### 単一コンテナ
- フロントのビルド出力（静的ファイル）をバックエンドの `static/` に入れて、バックエンドのみコンテナ起動（[docker/cloudrun/Dockerfile](../docker/cloudrun/Dockerfile) 参照）
### 別々デプロイと比較
| 観点 | 単一コンテナ | 別々デプロイ|
|----|----|----|
| サービス数 | 1個 | 2個 |
| CORS設定 | 不要 | 必要 |
| 環境変数管理 | 1か所 | 2か所 |
| フロント単独再デプロイ | 不可（全体リビルド）| 可（高速なCDN反映）|
| ビルド時間 | やや長い | 短い |
| フロント配信速度 | サーバー経由 | CDN(高速) |

- CORSのデバッグなどがいらない
- URL管理が楽（フロントは/api/...のみ本番URLを意識しなくていい）
- 本番運用でフロントの変更が頻繁なら別々がいい
- UXを意識するなら別々（配信速度から）

### 小規模で短期間なら単一コンテナが楽

---
## Cloud Run へのデプロイ（本番）

### 使うファイル

| ファイル | 役割 |
|---|---|
| [cloudbuild.yaml](../cloudbuild.yaml) | Cloud Build でイメージを作り、Artifact Registry（`asia-northeast1-docker.pkg.dev/$PROJECT_ID/ku-tasks/app`）に置く |
| [docker/cloudrun/Dockerfile](../docker/cloudrun/Dockerfile) | 本番のイメージ。`docker/prod/Dockerfile` との違いは、ポートが `8080`（Cloud Run の既定）で、**起動時に `alembic upgrade head` を実行しない**こと |
| [cloudrun-env.yaml](../cloudrun-env.yaml) | 実行時の環境変数（`SUPABASE_URL` / `CORS_ORIGINS` / `APP_URL`）。変更するときだけ使う |

### 環境変数

ビルド時（`cloudbuild.yaml` の substitutions。JSに埋め込まれる）:

| Key | Value |
|---|---|
| `_VITE_SUPABASE_URL` | SupabaseのProject URL |
| `_VITE_SUPABASE_ANON_KEY` | Supabaseのanon key |
| `_VITE_EXTENSION_STORE_URL` | Chrome拡張機能のストアURL（任意） |

実行時（Cloud Run のサービス）:

| Key | Value |
|---|---|
| `DATABASE_URL` | Supabase の PostgreSQL の接続URL（`postgresql+psycopg://...`）。秘密情報なので Secret Manager（`ku-tasks-database-url`）に置き、Cloud Run から参照する。直接の環境変数にすると、`--env-vars-file` を使ったときに消える |
| `SUPABASE_URL` | SupabaseのProject URL |
| `CORS_ORIGINS` | 空欄（単一コンテナ・同一オリジンなので不要） |
| `APP_URL` | 本番の公開URL（`https://ku-tasks-api-<番号>.asia-northeast1.run.app`） |

### 手順

```bash
# 1. マイグレーションを適用する（Cloud Run のイメージは起動時に適用しないため）
#    DATABASE_URL を本番のDBに向けて、ローカルから実行する
cd backend && DATABASE_URL='postgresql+psycopg://...' uv run alembic upgrade head && cd ..

# 2. イメージを作る
gcloud builds submit --config cloudbuild.yaml \
  --substitutions=_VITE_SUPABASE_URL=...,_VITE_SUPABASE_ANON_KEY=...,_VITE_EXTENSION_STORE_URL=... \
  .

# 3. Cloud Run に反映する（<BUILD_ID> は手順2の出力に出る）
#    環境変数・シークレットの参照・CPU・メモリなどは、前回の設定が引き継がれる
gcloud run deploy ku-tasks-api \
  --image asia-northeast1-docker.pkg.dev/ku-tasks-app/ku-tasks/app:<BUILD_ID> \
  --region asia-northeast1
```

### 設定だけを変えるとき（再ビルド不要）

```bash
# 環境変数（cloudrun-env.yaml の内容で、直接設定した環境変数をすべて置き換える）
gcloud run services update ku-tasks-api --region asia-northeast1 \
  --env-vars-file cloudrun-env.yaml

# DBの接続URL（zsh）: シークレットの新しいバージョンを追加し、参照先を切り替える
# バージョンは番号で固定しているので、追加しただけでは反映されない
read -rs "DATABASE_URL?PostgreSQL DATABASE_URL: "; echo
printf '%s' "$DATABASE_URL" | gcloud secrets versions add ku-tasks-database-url --data-file=-
unset DATABASE_URL
gcloud run services update ku-tasks-api --region asia-northeast1 \
  --update-secrets DATABASE_URL=ku-tasks-database-url:<新しいバージョン>
```

`VITE_*` はビルド時にJSへ埋め込まれるので、変えるときは手順2からやり直す。

### うまくいかないとき

ログの確認: `gcloud run services logs read ku-tasks-api --region asia-northeast1 --limit 50`

| 症状 | 過去の原因と対応 |
|---|---|
| コンテナが起動しない（`PORT=8080` で待ち受けできない） | `DATABASE_URL` に Supabase の HTTPS URL を入れていた。シークレットを登録し直し、参照先のバージョンを切り替える |
| 画面が真っ白 | ビルド時に `VITE_*` が空だった。値を確認してビルドし直す |
| Googleログイン後に Render へ戻される | Supabase の Authentication → URL Configuration → Redirect URLs に `<公開URL>/auth/callback` を追加する |

> 注意: Render も同じDBにつながっていて、起動時に `alembic upgrade head` を実行する。自動デプロイを止めているので、Render のイメージは古いまま。**新しいマイグレーションをDBに適用すると、Render は次の起動時に失敗するおそれがある**（古いイメージに、そのマイグレーションのファイルがないため）。Chrome拡張機能の接続先を Cloud Run に切り替え終わるまで、新しいマイグレーションは適用しない。

### デプロイ確認
- 公開URLの `/` でフロントが表示される
- `/api/health` で `{"status":"ok"}`
- Cloud Run のログに `perf ...` が出る

---
## 初回Renderセットアップ（旧本番・1度だけ）

> 以下は Render（旧本番）の手順。手順2の Render PostgreSQL は初期の構成で、今のDBは Supabase の PostgreSQL。

### 1. Supabaseプロジェクトの準備
- 本番用のSupabaseプロジェクトを作成（開発用と分けるのが望ましい）
- Authentication → Providers でメール認証・Google OAuthなど必要なプロバイダを有効化
- Project Settings → API から `Project URL` と `anon key` を控えておく

### 2. PostgreSQL作成（アプリのデータ用。Supabase自体のDBではない）
- Render → New → PostgreSQL
- Plan: Free, Version: 16
- Region: Singapore or Oregon（Web Serviceと揃える）
- 作成後、Internal Database URL をメモ

### 3. DATABASE_URL の driver 指定に書き換え
Renderが発行する URL は driver 指定が無いので、pydantic向けに置換が必要:
```
postgresql://xxx:yyy@host/db
↓
postgresql+psycopg://xxx:yyy@host/db
```

### 4. Web Service作成
- Render → New → Web Service
- リポジトリ選択 → Branch: `main`
- Runtime: **Docker**
- Dockerfile Path: `docker/prod/Dockerfile`
- Build Context: `.`
- Region: **DBと同じ**（Internal URL使用のため必須）
- Plan: Free

### 5. ビルド時環境変数（Docker Build Args）を設定
フロントのビルドに埋め込む値。Render の Web Service → Settings → **Environment** → **Build Args** に設定する（`docker/prod/Dockerfile` の `ARG` 宣言に対応）。

| Key | Value |
|---|---|
| `VITE_SUPABASE_URL` | SupabaseのProject URL |
| `VITE_SUPABASE_ANON_KEY` | Supabaseのanon key |
| `VITE_EXTENSION_STORE_URL` | Chrome拡張機能のストアURL（任意） |

### 6. 実行時環境変数を設定
Web Service → Settings → **Environment Variables**。

| Key | Value |
|---|---|
| `DATABASE_URL` | 手順3で書き換えた Internal URL |
| `SUPABASE_URL` | SupabaseのProject URL |
| `CORS_ORIGINS` | 空欄（単一コンテナ・同一オリジンなので不要） |
| `APP_URL` | 本番の公開URL（例: `https://<service-name>.onrender.com`） |

### 7. Auto-Deploy 確認
> 今は自動デプロイを停止している。以下は停止前の設定。

Settings → Build & Deploy → Auto-Deploy: **`After CI Checks Pass`**, Branch: `main`
→ 以降 `main` への push で、GitHub ActionsのCIが全て通った場合のみ自動再デプロイ
（CIが落ちたコミットは本番に出ない。詳細は [CICD.md](./CICD.md) 参照）

### 8. デプロイ確認
- `https://<service-name>.onrender.com/` でフロントが表示
- `/api/health` で `{"status":"ok"}`
- 初回ビルドは 5〜10分

### 9. 初回データ投入（1度だけ）

DBが空なので、初期データを投入する。Render Web Service の **Shell** タブから実行：

```bash
# 大学イベントを投入
uv run python -m app.db.seed_university_event data/universityevent_2026.json
```

### 10. 初期管理者ユーザーの設定

1. 本番URLの `/register`（またはSupabaseダッシュボードのAuthentication → Users → Add user）でユーザーを作成する
2. SupabaseのSQL Editorで `app_metadata` に `is_admin: true` を追加して昇格させる

```sql
update auth.users
set raw_app_meta_data = raw_app_meta_data || '{"is_admin": true}'::jsonb
where email = 'admin@example.com';
```

> バックエンドは JWT の `app_metadata.is_admin` を見て管理者判定するため（`backend/app/main.py` の `get_current_user`）、`profiles.is_admin` カラムではなくSupabase側の値を変更する必要がある。

---

## 通常のデプロイ手順

### 1. developの最新を取り込む

```bash
git switch develop
git pull origin develop
```

### 2. ローカルで動作確認（必要な場合）

```bash
docker build -f docker/prod/Dockerfile -t calendar-app:prod \
  --build-arg VITE_SUPABASE_URL=... \
  --build-arg VITE_SUPABASE_ANON_KEY=... \
  .

docker run --rm -p 8001:8000 \
  --network $(basename $PWD | tr '[:upper:]' '[:lower:]')_default \
  -e DATABASE_URL=postgresql+psycopg://app:app@db:5432/app \
  -e SUPABASE_URL=... \
  -e APP_URL=http://localhost:8001 \
  calendar-app:prod
```
localhost:8001 にアクセスし動作確認

### 3. 変更をコミット・プッシュ

```bash
git add path/to/file
git commit -m "comment"
git push origin develop
```
→ 動作確認

### 4. PRを作成してマージ

リモートの `develop` → `main` へのPRをマージする。

### 5. デプロイを確認

- **Render（旧本番）**：自動デプロイは停止済みなので、マージしても反映されない
- **Cloud Run（本番）**：自動では反映されない。`main` を取り込んだ状態で、上の「Cloud Run へのデプロイ」の手順を実行する
