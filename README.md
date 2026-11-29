# KU-tasks

金沢大学の学生向けタスク・時間割管理サービス。大学ポータルとWebClass LMSに分散している履修情報・課題情報をChrome拡張機能で取得し、Webアプリのカレンダー・時間割・課題管理に一元表示する。

---
## ユーザーストーリー
- 既存のカレンダーアプリだと大学の学年暦がわからないので、個人の予定と大学の予定の把握がめんどくさい
- 履修情報はポータル、課題情報はWebClassと分かれていて確認が面倒
- 時間割・課題管理・カレンダーを1つのアプリに統合することで、大学生のスケジュール管理を一括に

---
## 主な機能

- **カレンダー**：個人の予定と大学の学年暦イベントをまとめて表示
- **時間割（履修）**：Chrome拡張から取り込んだ履修情報を時間割形式で表示
- **課題管理（Tasks）**：課題をカンバン/Todoブロック形式で管理（ドラッグ&ドロップ対応）
- **Chrome拡張機能連携**：大学ポータル・WebClass LMSから履修情報・課題情報を取得し自動送信
- **管理者機能**：大学イベント（学年暦）の登録・編集（管理者ユーザーのみ）

---
## 技術スタック

| レイヤー | 技術 |
|---|---|
| フロントエンド | TypeScript / React 19 + Vite + React Router + FullCalendar + Tailwind CSS + dnd-kit + Floating UI |
| バックエンド | Python / FastAPI + SQLAlchemy |
| 認証 | [Supabase Auth](https://supabase.com/auth)（JWT。バックエンドはJWKSでトークンを検証） |
| データベース | PostgreSQL / SQLAlchemy / Alembic |
| Chrome拡張機能 | Manifest V3 / TypeScript + Vite |
| デプロイ | Google Cloud Run（東京リージョン） |

---


## ディレクトリ構造

```
.
├── backend/                    # バックエンド（FastAPI）
│   ├── alembic/                # マイグレーション関連
│   │   ├── versions/           # マイグレーションファイル
│   │   ├── env.py              # Alembic 起動スクリプト
│   │   └── script.py.mako      # マイグレーションテンプレート
│   ├── app/
│   │   ├── api/                 # 各エンドポイント（courses, calendar, tasks, extension など）
│   │   ├── core/                # 設定（環境変数）
│   │   ├── db/                  # データベース接続・シードスクリプト
│   │   ├── models/               # SQLAlchemy の Model 定義
│   │   ├── schemas/               # リクエスト・レスポンスの型定義（Pydantic）
│   │   ├── services/               # ビジネスロジック（授業日生成・課題フィルタなど）
│   │   ├── utils/                   # ユーティリティ（UUID生成など）
│   │   └── main.py                 # アプリのエントリーポイント（ルーター登録）
│   ├── alembic.ini             # Alembic 設定ファイル
│   ├── uv.lock
│   └── pyproject.toml
│
├── frontend/                   # フロントエンド（React + TypeScript + Vite）
│   ├── public/                 # 静的ファイル（画像など）
│   ├── src/
│   │   ├── api/                 # API クライアント（authFetch ラッパー含む）
│   │   ├── hooks/                # カスタムフック（useMe など）
│   │   ├── lib/                   # Supabaseクライアント・共通ロジック
│   │   ├── providers/              # Context Provider（MeProvider など）
│   │   ├── components/              # 再利用コンポーネント（tasks/ に課題管理系UI）
│   │   ├── pages/                    # 各ページのコンポーネント
│   │   ├── App.tsx                    # ルーティング・認証ガード
│   │   ├── Layout.tsx                  # 共通レイアウト（ヘッダー・ナビ）
│   │   ├── periodToTime.ts              # 時限と時刻の対応表
│   │   └── main.tsx                      # エントリーポイント
│   ├── index.html              # HTML のエントリーポイント
│   └── package.json            # Node 依存パッケージの定義
│
├── extension/                   # Chrome拡張機能（大学ポータル/WebClass LMS連携、Manifest V3）
├── docs/                        # 開発ドキュメント（API/DB/デプロイ/設計 など）
├── scripts/                     # 開発用スクリプト
│   └── dev/
│       ├── start-backend.sh    # バックエンド起動
│       └── start-frontend.sh   # フロントエンド起動
├── docker/                     # Docker 設定
├── compose.yml                 # Docker Compose 設定
└── .devcontainer/              # Dev Container 設定
```


---

## 起動方法

### 開発環境の前提
Dev Container（VS Code）で起動するか、Docker Compose 経由で起動。初回セットアップの詳細は [docs/SETUP.md](docs/SETUP.md) を参照。

### バックエンド
```bash
bash scripts/dev/start-backend.sh
# → http://localhost:8000  (Swagger UI: http://localhost:8000/docs)
```

### フロントエンド
```bash
bash scripts/dev/start-frontend.sh
# → http://localhost:5173
```

---

## 初期セットアップ（要点）

詳細な手順（環境変数の設定含む）は [docs/SETUP.md](docs/SETUP.md) を参照。

### 1. データベースマイグレーション
```bash
cd backend
uv run alembic upgrade head
```

### 2. 大学イベントの初期投入（年度別）
```bash
cd backend
uv run python -m app.db.seed_university_event data/universityevent_2026.json
```
> JSON は `{ "year": 2026, "events": [...] }` 形式。`backend/data/` 配下に年度別ファイルを置く。
> 本番のDB（Supabase）に対しても同じスクリプトで投入できる（`DATABASE_URL` を本番のDBに向けて実行。手順は [DEPLOY.md](docs/DEPLOY.md)）。

### 3. 初期管理者ユーザーの作成
ユーザー登録は Supabase Auth 経由（フロントの `/register`、またはSupabaseダッシュボード）で行う。登録後、Supabaseの SQL Editor で `app_metadata` に `is_admin: true` を設定して昇格させる：

```sql
update auth.users
set raw_app_meta_data = raw_app_meta_data || '{"is_admin": true}'::jsonb
where email = 'admin@example.com';
```

詳細は [docs/DEPLOY.md](docs/DEPLOY.md) を参照。

---

## ドキュメント

| ドキュメント | 内容 |
|---|---|
| [docs/SETUP.md](docs/SETUP.md) | 初回セットアップ手順 |
| [docs/API.md](docs/API.md) | APIエンドポイント一覧 |
| [docs/DATABASE.md](docs/DATABASE.md) | データベース設計 |
| [docs/FRONTEND.md](docs/FRONTEND.md) | フロントエンド実装ガイド |
| [docs/TYPESCRIPT.md](docs/TYPESCRIPT.md) | TypeScript運用ルール |
| [docs/DESIGN.md](docs/DESIGN.md) | 設計ドキュメント（要件・画面・DB・設計判断） |
| [docs/DEPLOY.md](docs/DEPLOY.md) | デプロイ手順（Cloud Run） |
| [docs/CICD.md](docs/CICD.md) | CI / CD / レビューの全体像 |
| [docs/GIT.md](docs/GIT.md) | Git運用ルール |
| [docs/privacy-policy.md](docs/privacy-policy.md) | プライバシーポリシー |

開発時の指針・原則は [AGENTS.md](AGENTS.md) を参照。

---

## テストユーザー
test@tes.tes
test1231
