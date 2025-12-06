# DEVELOPMENT.md - 開発環境セットアップ手順

> **目的**: プロジェクトをゼロから立ち上げる手順を記載します。新しい開発者（またはAI）がすぐに開発を始められるようにします。

---

## 📋 前提条件

### 必須ツール

以下のツールがインストールされている必要があります：

| ツール | バージョン | インストール方法 |
|--------|-----------|----------------|
| **mise** | latest | [公式サイト](https://mise.jdx.dev/) |
| **Docker** | latest | [Docker Desktop](https://www.docker.com/products/docker-desktop) |
| **Docker Compose** | 2.x+ | Docker Desktop に含まれる |
| **Git** | latest | 標準で入っているはず |

### mise でインストールされるツール

`.mise.toml` で以下が自動インストールされます：

- Node.js 20.x
- Go 1.21+
- Python 3.11+
- pnpm (Node.jsパッケージマネージャー)

---

## 🚀 クイックスタート

### 1. リポジトリをクローン

```bash
git clone <リポジトリURL>
cd ai-driven-template
```

### 2. mise でツールをインストール

```bash
# mise をインストール（まだの場合）
curl https://mise.run | sh

# .mise.toml に基づいてツールをインストール
mise install

# インストール確認
mise list
node --version  # v20.x.x
go version      # go1.21.x
python --version # Python 3.11.x
pnpm --version
```

### 3. Docker環境を起動

```bash
# データベース等のサービスを起動
docker-compose up -d

# 起動確認
docker-compose ps
```

### 4. 各プロジェクトのセットアップ

#### フロントエンド

```bash
cd frontend

# 依存関係インストール
pnpm install

# 環境変数設定
cp .env.example .env.local
# .env.local を編集（必要に応じて）

# 開発サーバー起動
pnpm dev
```

ブラウザで http://localhost:3000 を開く

#### バックエンド (Go)

```bash
cd backend-go

# 依存関係インストール
go mod download

# 環境変数設定
cp .env.example .env
# .env を編集

# データベースマイグレーション実行
go run cmd/migrate/main.go

# 開発サーバー起動
go run cmd/server/main.go
```

API: http://localhost:8080

#### バックエンド (Python)

```bash
cd backend-python

# 仮想環境作成
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 依存関係インストール
pip install -r requirements.txt

# 環境変数設定
cp .env.example .env
# .env を編集

# データベースマイグレーション実行
alembic upgrade head

# 開発サーバー起動
uvicorn app.main:app --reload --port 8000
```

API: http://localhost:8000

---

## 🐳 Docker環境詳細

### docker-compose.yml の構成

```yaml
services:
  postgres:
    image: postgres:15
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: todoapp
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:  # オプション
    image: redis:7
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

### Docker コマンド集

```bash
# 起動
docker-compose up -d

# ログ確認
docker-compose logs -f [service_name]

# 停止
docker-compose down

# データベースリセット（データ削除）
docker-compose down -v

# PostgreSQL に接続
docker-compose exec postgres psql -U postgres -d todoapp
```

---

## 🗄️ データベースセットアップ

### PostgreSQL 初期設定

```bash
# Docker経由でPostgreSQLに接続
docker-compose exec postgres psql -U postgres

# データベース作成（既に作成済みの場合はスキップ）
CREATE DATABASE todoapp;

# ユーザー作成（必要に応じて）
CREATE USER appuser WITH PASSWORD 'password';
GRANT ALL PRIVILEGES ON DATABASE todoapp TO appuser;
```

### マイグレーション

#### Go (GORM AutoMigrate)

```bash
cd backend-go
go run cmd/migrate/main.go
```

#### Python (Alembic)

```bash
cd backend-python
source venv/bin/activate

# マイグレーションファイル自動生成
alembic revision --autogenerate -m "description"

# マイグレーション適用
alembic upgrade head

# ロールバック
alembic downgrade -1
```

---

## 🔧 環境変数設定

### フロントエンド (.env.local)

```bash
# API URL
NEXT_PUBLIC_API_URL=http://localhost:8080/api

# その他の公開環境変数
NEXT_PUBLIC_APP_NAME=Todo App
```

### バックエンド - Go (.env)

```bash
# サーバー設定
PORT=8080
ENV=development

# データベース
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=todoapp

# JWT
JWT_SECRET=your-secret-key-change-this-in-production

# CORS
ALLOWED_ORIGINS=http://localhost:3000
```

### バックエンド - Python (.env)

```bash
# サーバー設定
PORT=8000
ENV=development

# データベース
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/todoapp

# JWT
SECRET_KEY=your-secret-key-change-this-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# CORS
ALLOWED_ORIGINS=http://localhost:3000
```

---

## 🧪 テスト実行

### フロントエンド

```bash
cd frontend

# ユニットテスト
pnpm test

# カバレッジ付き
pnpm test:coverage

# ウォッチモード
pnpm test:watch
```

### バックエンド (Go)

```bash
cd backend-go

# 全テスト実行
go test ./...

# カバレッジ付き
go test -cover ./...

# 詳細表示
go test -v ./...

# 特定のパッケージ
go test ./internal/service/...
```

### バックエンド (Python)

```bash
cd backend-python
source venv/bin/activate

# 全テスト実行
pytest

# カバレッジ付き
pytest --cov=app

# 詳細表示
pytest -v

# 特定のテスト
pytest tests/test_todos.py
```

---

## 🔍 開発ツール

### VSCode 推奨拡張機能

`.vscode/extensions.json`:

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "golang.go",
    "ms-python.python",
    "ms-python.vscode-pylance",
    "charliermarsh.ruff",
    "ms-azuretools.vscode-docker"
  ]
}
```

### VSCode 設定

`.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff"
  },
  "[go]": {
    "editor.defaultFormatter": "golang.go"
  },
  "tailwindCSS.experimental.classRegex": [
    ["clsx\\(([^)]*)\\)", "(?:'|\"|`)([^']*)(?:'|\"|`)"]
  ]
}
```

---

## 🐛 トラブルシューティング

### よくある問題と解決方法

#### 1. mise でツールがインストールできない

```bash
# mise を最新版に更新
mise self-update

# キャッシュをクリア
mise cache clear

# 再インストール
mise install
```

#### 2. Docker が起動しない

```bash
# Docker Desktop が起動しているか確認
# Macの場合: アプリケーション > Docker を起動

# ポート競合を確認
lsof -i :5432  # PostgreSQL
lsof -i :6379  # Redis

# 競合している場合はプロセスを停止
kill -9 [PID]
```

#### 3. PostgreSQL に接続できない

```bash
# Dockerコンテナの状態確認
docker-compose ps

# PostgreSQLのログ確認
docker-compose logs postgres

# 接続テスト
docker-compose exec postgres psql -U postgres -d todoapp -c "SELECT 1;"
```

#### 4. フロントエンドが起動しない

```bash
# node_modules を削除して再インストール
rm -rf node_modules
pnpm install

# Next.jsのキャッシュをクリア
rm -rf .next

# ポート競合確認
lsof -i :3000
```

#### 5. Go の依存関係エラー

```bash
# go.mod を整理
go mod tidy

# ベンダリング（オプション）
go mod vendor

# キャッシュクリア
go clean -modcache
```

#### 6. Python の仮想環境問題

```bash
# 仮想環境を削除して再作成
rm -rf venv
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

## 📚 よく使うコマンド集

### mise

```bash
mise install           # ツール一括インストール
mise list              # インストール済みツール一覧
mise use node@20       # 特定バージョンを使用
mise upgrade           # 全ツールをアップグレード
```

### pnpm

```bash
pnpm install           # 依存関係インストール
pnpm add [package]     # パッケージ追加
pnpm remove [package]  # パッケージ削除
pnpm update            # 全パッケージ更新
```

### Go

```bash
go run .               # 実行
go build               # ビルド
go test ./...          # テスト
go mod tidy            # 依存関係整理
```

### Python

```bash
pip install -r requirements.txt  # 依存関係インストール
pip freeze > requirements.txt    # 依存関係を保存
python -m pytest                 # テスト実行
```

---

## 🎯 次のステップ

開発環境が整ったら：

1. **ドキュメントを読む**
   - `docs/AI_README.md` - プロジェクト全体像
   - `docs/CONVENTIONS.md` - コーディング規約
   - `docs/API_DESIGN.md` - API仕様

2. **サンプルコードを確認**
   - 既存のコンポーネント/API を見て構造を理解

3. **タスクを確認**
   - `docs/CURRENT_STATUS.md` で次にやるべきことを確認

4. **開発開始**
   - `docs/AI_PROMPTS.md` を参考に AI に指示

---

## 更新履歴

| 日付 | 変更内容 | 変更者 |
|------|---------|--------|
| 2025-12-06 | 初版作成 | AI Template Setup |
