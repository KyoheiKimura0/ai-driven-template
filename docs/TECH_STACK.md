# TECH_STACK.md - 技術スタック定義

> **目的**: AIが勝手に異なるライブラリを提案するのを防ぎ、技術選定を統一します。

---

## 🎯 技術選定の原則

1. **最新の安定版を使用**（LTS版が存在する場合はそれを優先）
2. **型安全性を重視**（TypeScript, Go, Pydantic）
3. **パフォーマンスとDXのバランス**
4. **過度な抽象化を避ける**（シンプルな実装を優先）

---

## フロントエンド

### コア技術

| 技術 | バージョン | 用途 | 備考 |
|------|-----------|------|------|
| **Node.js** | 20.x LTS | ランタイム | mise管理 |
| **React** | 18.x | UIライブラリ | |
| **Next.js** | 14.x | フレームワーク | **App Router使用** |
| **TypeScript** | 5.x | 言語 | strict mode有効 |

### UI・スタイリング

| 技術 | バージョン | 用途 | 備考 |
|------|-----------|------|------|
| **Tailwind CSS** | 3.x | CSSフレームワーク | 主要なスタイリング手法 |
| **shadcn/ui** | latest | UIコンポーネント | Radix UI + Tailwind |
| **Lucide React** | latest | アイコン | `react-icons`は使わない |

### 状態管理・データフェッチ

| 技術 | バージョン | 用途 | 備考 |
|------|-----------|------|------|
| **TanStack Query** (React Query) | 5.x | サーバー状態管理 | 非同期データ取得 |
| **Zustand** | 4.x | クライアント状態管理 | グローバルステート用 |
| **React Hook Form** | 7.x | フォーム管理 | バリデーションはzod |
| **Zod** | 3.x | スキーマ検証 | |

### その他ライブラリ

| 技術 | バージョン | 用途 | 備考 |
|------|-----------|------|------|
| **date-fns** | latest | 日付操作 | `moment.js`, `dayjs`は使わない |
| **clsx** | latest | className結合 | Tailwindとの併用 |

---

## バックエンド (Go)

### コア技術

| 技術 | バージョン | 用途 | 備考 |
|------|-----------|------|------|
| **Go** | 1.21+ | 言語 | mise管理 |
| **Gin** | 1.9.x | Webフレームワーク | |
| **GORM** | 1.25.x | ORM | PostgreSQL用 |

### ライブラリ

| 技術 | バージョン | 用途 | 備考 |
|------|-----------|------|------|
| **golang-jwt/jwt** | 5.x | JWT認証 | |
| **go-playground/validator** | 10.x | バリデーション | |
| **godotenv** | latest | 環境変数管理 | 開発環境用 |
| **testify** | latest | テスト | アサーションライブラリ |
| **zap** | latest | ロギング | 構造化ログ |

---

## バックエンド (Python)

### コア技術

| 技術 | バージョン | 用途 | 備考 |
|------|-----------|------|------|
| **Python** | 3.11+ | 言語 | mise管理 |
| **FastAPI** | 0.100+ | Webフレームワーク | |
| **SQLAlchemy** | 2.0+ | ORM | 非同期対応 |
| **Pydantic** | 2.x | データ検証 | FastAPIに統合 |

### ライブラリ

| 技術 | バージョン | 用途 | 備考 |
|------|-----------|------|------|
| **uvicorn** | latest | ASGIサーバー | 開発・本番共用 |
| **python-jose** | latest | JWT認証 | |
| **passlib** | latest | パスワードハッシュ化 | bcrypt使用 |
| **alembic** | latest | DBマイグレーション | |
| **pytest** | latest | テストフレームワーク | |
| **httpx** | latest | HTTPクライアント | テスト用 |

---

## データベース

| 技術 | バージョン | 用途 | 備考 |
|------|-----------|------|------|
| **PostgreSQL** | 15.x | メインDB | |
| **Redis** | 7.x | キャッシュ/セッション | (オプション) |

---

## インフラ・開発環境

### Docker

| 技術 | バージョン | 用途 | 備考 |
|------|-----------|------|------|
| **Docker** | latest | コンテナ化 | |
| **Docker Compose** | 2.x | ローカル開発環境 | |

### ツールバージョン管理

| 技術 | バージョン | 用途 | 備考 |
|------|-----------|------|------|
| **mise** | latest | ツールバージョン管理 | `.mise.toml`で管理 |

---

## 🚫 禁止事項

### フロントエンド

- ❌ **jQuery** - 使用禁止（Reactで十分）
- ❌ **Class Component** - 使用禁止（関数コンポーネントのみ）
- ❌ **Redux** - 使用禁止（TanStack Query + Zustandで代替）
- ❌ **Styled Components** - 使用禁止（Tailwind CSSを使用）
- ❌ **CSS Modules** - 使用禁止（Tailwind CSSを使用）
- ❌ **Axios** - 使用禁止（`fetch` APIを使用）
- ❌ **moment.js** - 使用禁止（date-fnsを使用）

### バックエンド (Go)

- ❌ **Echo, Fiber等の他のフレームワーク** - Ginに統一
- ❌ **database/sql直接使用** - GORMを使用
- ❌ **fmt.Println()でのログ出力** - zapを使用

### バックエンド (Python)

- ❌ **Django, Flask等の他のフレームワーク** - FastAPIに統一
- ❌ **requests** - httpxを使用（非同期対応）
- ❌ **print()でのログ出力** - loggingモジュールを使用

### 共通

- ❌ **any型の使用** - TypeScript/Go/Pythonで型を明示
- ❌ **ハードコードされた設定値** - 環境変数を使用
- ❌ **グローバル変数の乱用** - 依存性注入を使用

---

## 📦 パッケージマネージャー

| 環境 | パッケージマネージャー | 備考 |
|------|---------------------|------|
| Node.js | **pnpm** | `npm`, `yarn`は使わない |
| Go | go modules | デフォルト |
| Python | **uv** または **pip** | 仮想環境は必須 |

---

## 🔧 推奨VSCode拡張機能

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "golang.go",
    "ms-python.python",
    "ms-python.vscode-pylance",
    "charliermarsh.ruff"
  ]
}
```

---

## 🎓 学習リソース（AI用参考）

- **Next.js App Router**: https://nextjs.org/docs/app
- **Gin**: https://gin-gonic.com/docs/
- **FastAPI**: https://fastapi.tiangolo.com/
- **Tailwind CSS**: https://tailwindcss.com/docs

---

## 更新履歴

| 日付 | 変更内容 | 変更者 |
|------|---------|--------|
| 2025-12-06 | 初版作成 | AI Template Setup |