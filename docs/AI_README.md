# AI_README.md - プロジェクト全体像

> **目的**: このドキュメントは、AIアシスタント(Claude Code等)がプロジェクトを理解し、効率的に開発をサポートするための「地図」です。

## プロジェクト概要

### 何を作るか
**Todoアプリケーション** - ユーザーがタスクを作成・編集・削除・完了できるWebアプリケーション

### 主な機能
- ユーザー認証（ログイン/ログアウト）
- Todoの作成・編集・削除
- Todoの完了/未完了の切り替え
- カテゴリー/タグによる分類
- 期限設定とリマインダー
- フィルタリング・検索機能

---

## プロジェクト構成

```
ai-driven-template/
├── frontend/              # Next.js (React) フロントエンド
│   ├── src/
│   │   ├── app/          # App Router (Next.js 14+)
│   │   ├── components/   # 再利用可能なUIコンポーネント
│   │   ├── lib/          # ビジネスロジック・ユーティリティ
│   │   ├── types/        # TypeScript型定義
│   │   └── hooks/        # カスタムReact Hooks
│   ├── public/           # 静的ファイル
│   └── package.json
│
├── backend-go/           # Go (Gin) バックエンドAPI
│   ├── cmd/             # エントリーポイント
│   ├── internal/
│   │   ├── handler/     # HTTPハンドラー（コントローラー）
│   │   ├── service/     # ビジネスロジック
│   │   ├── repository/  # データアクセス層
│   │   ├── model/       # データモデル
│   │   └── middleware/  # 認証・CORS等のミドルウェア
│   ├── pkg/             # 外部から使える共通パッケージ
│   └── go.mod
│
├── backend-python/       # Python (FastAPI) バックエンドAPI
│   ├── app/
│   │   ├── api/         # APIエンドポイント
│   │   ├── core/        # 設定・セキュリティ
│   │   ├── models/      # データモデル
│   │   ├── schemas/     # Pydanticスキーマ
│   │   ├── services/    # ビジネスロジック
│   │   └── db/          # データベース接続
│   ├── tests/           # テストコード
│   └── requirements.txt
│
├── docker/              # Docker設定
│   ├── frontend/
│   ├── backend-go/
│   ├── backend-python/
│   └── docker-compose.yml
│
├── docs/                # ドキュメント（このディレクトリ）
│   ├── AI_README.md     # このファイル
│   ├── TECH_STACK.md    # 技術スタック定義
│   ├── CONVENTIONS.md   # コーディング規約
│   ├── CURRENT_STATUS.md # 現状とタスク
│   ├── AI_PROMPTS.md    # よく使うプロンプト集
│   ├── DEVELOPMENT.md   # 開発環境セットアップ
│   └── API_DESIGN.md    # API設計書
│
├── .mise.toml           # mise設定（ツールバージョン管理）
└── README.md            # 人間向けのREADME
```

---

## データフロー

### ユーザー操作からデータ保存まで

```
[ユーザー]
    ↓
[フロントエンド (Next.js)]
    ↓ HTTP Request (REST API)
[バックエンド (Go/Python)]
    ↓
[サービス層 (ビジネスロジック)]
    ↓
[リポジトリ層 (データアクセス)]
    ↓
[データベース (PostgreSQL)]
```

### 認証フロー
```
[ログインフォーム]
    ↓ POST /api/auth/login
[バックエンド]
    ↓ ユーザー検証
[JWTトークン発行]
    ↓ トークンをフロントに返却
[フロントエンド]
    ↓ トークンをlocalStorageに保存
[以降のリクエスト]
    ↓ Authorization: Bearer <token>
[バックエンドで検証]
```

---

## ディレクトリ別の役割

### フロントエンド (`frontend/`)

| ディレクトリ | 役割 | 例 |
|-----------|------|---|
| `src/app/` | ページとルーティング | `app/todos/page.tsx` |
| `src/components/` | 再利用可能なUI | `components/TodoItem.tsx` |
| `src/lib/` | API呼び出し・ユーティリティ | `lib/api-client.ts` |
| `src/types/` | TypeScript型定義 | `types/todo.ts` |
| `src/hooks/` | カスタムHooks | `hooks/useTodos.ts` |

### バックエンド (Go) (`backend-go/`)

| ディレクトリ | 役割 | 例 |
|-----------|------|---|
| `cmd/` | main関数 | `cmd/server/main.go` |
| `internal/handler/` | HTTPハンドラー | `handler/todo_handler.go` |
| `internal/service/` | ビジネスロジック | `service/todo_service.go` |
| `internal/repository/` | DB操作 | `repository/todo_repository.go` |
| `internal/model/` | データモデル | `model/todo.go` |

### バックエンド (Python) (`backend-python/`)

| ディレクトリ | 役割 | 例 |
|-----------|------|---|
| `app/api/` | APIエンドポイント | `api/todos.py` |
| `app/services/` | ビジネスロジック | `services/todo_service.py` |
| `app/models/` | ORMモデル | `models/todo.py` |
| `app/schemas/` | リクエスト/レスポンス定義 | `schemas/todo.py` |

---

## 開発時の重要なファイル

### 必ず最初に読むべきファイル
1. **TECH_STACK.md** - 使用技術とバージョン
2. **CONVENTIONS.md** - コーディング規約
3. **CURRENT_STATUS.md** - 現在の開発状況

### 機能追加時に参照すべきファイル
1. **API_DESIGN.md** - API仕様
2. **このファイル (AI_README.md)** - データフローとディレクトリ構成

### 困った時に読むファイル
1. **DEVELOPMENT.md** - 開発環境のセットアップ
2. **AI_PROMPTS.md** - よく使うプロンプトの例

---

## AIアシスタントへの指示

### コードを書く前に必ず確認すること
1. **TECH_STACK.md** で使用ライブラリを確認
2. **CONVENTIONS.md** でコーディング規約を確認
3. **CURRENT_STATUS.md** で現在の状況を確認

### コードを書く際のルール
- 既存のコードスタイルに従う
- 型定義を必ず行う（TypeScript/Go/Python）
- エラーハンドリングを適切に実装
- セキュリティ（XSS, SQLインジェクション等）を考慮

### 変更後に必ず更新すること
- **CURRENT_STATUS.md** の実装済み機能リストとタスク

---

## 更新履歴

| 日付 | 変更内容 | 変更者 |
|------|---------|--------|
| 2025-12-06 | 初版作成 | AI Template Setup |