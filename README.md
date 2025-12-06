-# AI駆動開発テンプレート

Todoアプリを題材とした、AI（Claude Code等）と協力して開発するためのプロジェクトテンプレートです。

## 🚀 技術スタック

- **フロントエンド**: Next.js 14 (App Router) + React + TypeScript + Tailwind CSS
- **バックエンド**: Go (Gin) / Python (FastAPI)
- **データベース**: PostgreSQL
- **開発環境**: Docker + Docker Compose
- **ツール管理**: mise

## 📚 ドキュメント構成

このプロジェクトは **AI駆動開発** を前提としており、以下のドキュメントが整備されています：

### 🤖 AI向けドキュメント（重要）

| ドキュメント | 説明 | 重要度 |
|------------|------|--------|
| [AI_README.md](docs/AI_README.md) | プロジェクト全体像・地図 | ⭐⭐⭐ |
| [TECH_STACK.md](docs/TECH_STACK.md) | 使用技術とバージョン定義 | ⭐⭐⭐ |
| [CONVENTIONS.md](docs/CONVENTIONS.md) | コーディング規約 | ⭐⭐⭐ |
| [CURRENT_STATUS.md](docs/CURRENT_STATUS.md) | 現在の開発状況とタスク | ⭐⭐⭐ |
| [API_DESIGN.md](docs/API_DESIGN.md) | API仕様書 | ⭐⭐ |
| [DEVELOPMENT.md](docs/DEVELOPMENT.md) | 開発環境セットアップ手順 | ⭐⭐ |
| [AI_PROMPTS.md](docs/AI_PROMPTS.md) | よく使うプロンプト集 | ⭐ |

### 🎯 AIに最初に読ませるべきドキュメント

AIアシスタントに開発を依頼する際は、以下のプロンプトから始めることをおすすめします：

```
このプロジェクトの全体像を教えて。
以下のドキュメントを読んで要約して：
- docs/AI_README.md
- docs/TECH_STACK.md
- docs/CURRENT_STATUS.md
```

## 🏗️ クイックスタート

### 1. 必須ツールのインストール

```bash
# mise のインストール
curl https://mise.run | sh

# Docker Desktop のインストール
# https://www.docker.com/products/docker-desktop
```

### 2. プロジェクトセットアップ

```bash
# リポジトリをクローン
git clone <your-repo-url>
cd ai-driven-template

# mise でツールをインストール
mise install

# Docker環境を起動
docker-compose up -d
```

### 3. 各サービスの起動

詳細は [DEVELOPMENT.md](docs/DEVELOPMENT.md) を参照してください。

## 🤝 AIとの開発フロー

### 基本的な流れ

1. **現状確認**: `docs/CURRENT_STATUS.md` を確認
2. **タスク選定**: 次にやるべきことを決める
3. **AI依頼**: `docs/AI_PROMPTS.md` を参考にプロンプトを作成
4. **実装**: AIと協力してコードを書く
5. **ドキュメント更新**: `docs/CURRENT_STATUS.md` を更新

### AIに依頼する際のコツ

✅ **良い例**:
```
docs/API_DESIGN.md の仕様に従って、
Todo作成APIをGo（Gin）で実装して。
docs/CONVENTIONS.md の規約も守ってね。
```

❌ **悪い例**:
```
TodoのAPIを作って
```

## 📁 プロジェクト構造

```
ai-driven-template/
├── docs/              # AI駆動開発用ドキュメント
├── frontend/          # Next.js フロントエンド（未実装）
├── backend-go/        # Go バックエンド（未実装）
├── backend-python/    # Python バックエンド（未実装）
├── docker/            # Docker設定（未実装）
├── .mise.toml         # ツールバージョン管理
└── README.md          # このファイル
```

## 🎯 現在の状態

**進捗率**: 10% (ドキュメント整備完了)

次のステップ:
1. Docker環境の構築
2. フロントエンドプロジェクトの初期化
3. バックエンドプロジェクトの初期化
4. 認証機能の実装
5. Todo CRUD機能の実装

詳細は [CURRENT_STATUS.md](docs/CURRENT_STATUS.md) を参照してください。

## 🛠️ よく使うコマンド

```bash
# mise でツール確認
mise list

# Docker環境起動
docker-compose up -d

# フロントエンド起動（実装後）
cd frontend && pnpm dev

# バックエンド起動（実装後）
cd backend-go && go run cmd/server/main.go
# または
cd backend-python && uvicorn app.main:app --reload
```

## 📖 さらに詳しく

- プロジェクト全体の理解: [docs/AI_README.md](docs/AI_README.md)
- 技術スタック詳細: [docs/TECH_STACK.md](docs/TECH_STACK.md)
- コーディング規約: [docs/CONVENTIONS.md](docs/CONVENTIONS.md)
- 開発環境構築: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)

## 🙋 よくある質問

### Q: なぜこんなにドキュメントが多いの？
A: AIアシスタントに正確な指示を与え、一貫性のあるコードを生成してもらうためです。ドキュメントが充実していると、AIの出力品質が大幅に向上します。

### Q: GoとPython、どちらを使えばいい？
A: どちらでも構いません。好みや要件に応じて選択してください。両方のテンプレートを用意しています。

### Q: プロダクション環境で使える？
A: このテンプレートは開発のスタート地点です。本番環境にデプロイする際は、セキュリティ、パフォーマンス、監視等の追加設定が必要です。

## 📝 ライセンス

MIT

## 🤝 コントリビューション

Issue、Pull Requestを歓迎します！

---

**作成日**: 2025-12-06
**テンプレートバージョン**: 1.0.0