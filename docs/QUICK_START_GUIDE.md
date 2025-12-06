# QUICK_START_GUIDE.md - クイックスタートガイド

> **目的**: 最速でAI駆動開発を始めるための最短ルート

---

## ⚡ 30秒で始める

### Claude Codeに送る最初のプロンプト

```
このプロジェクトで開発を始めたい。

まず、以下のドキュメントを読んで要約して：
1. docs/AI_README.md
2. docs/TECH_STACK.md
3. docs/CURRENT_STATUS.md

その後、次にやるべきことを提案して。
```

これだけでOKです！

---

## 📋 5分でプロジェクトを理解する

### 1. このプロジェクトは何？
**Todoアプリ** を題材とした、AI駆動開発のテンプレートプロジェクトです。

### 2. 使う技術は？
- フロントエンド: **Next.js 14** + React + TypeScript + Tailwind CSS
- バックエンド: **Go (Gin)** または **Python (FastAPI)**
- DB: **PostgreSQL**
- 開発環境: **Docker** + **mise**

### 3. 今の状態は？
✅ **ドキュメント整備完了** (10%)
⏳ 実装はこれから

### 4. 次にやることは？
1. Docker環境構築
2. フロントエンドプロジェクト初期化
3. バックエンドプロジェクト初期化

---

## 📚 ドキュメント早見表

| 読むべきタイミング | ドキュメント | 内容 |
|----------------|------------|------|
| **今すぐ** | [AI_README.md](AI_README.md) | プロジェクト全体像 |
| **今すぐ** | [TECH_STACK.md](TECH_STACK.md) | 技術スタック |
| **実装前に毎回** | [CONVENTIONS.md](CONVENTIONS.md) | コーディング規約 |
| **実装前に毎回** | [CURRENT_STATUS.md](CURRENT_STATUS.md) | 現状とタスク |
| 環境構築時 | [DEVELOPMENT.md](DEVELOPMENT.md) | セットアップ手順 |
| API実装時 | [API_DESIGN.md](API_DESIGN.md) | API仕様 |
| 困った時 | [AI_PROMPTS.md](AI_PROMPTS.md) | プロンプト例 |
| Claude Code使用時 | [CLAUDE_CODE_GUIDE.md](CLAUDE_CODE_GUIDE.md) | 使い方ガイド |

---

## 🎯 よくあるシナリオ別ガイド

### シナリオ1: 環境構築したい

```
# Claude Codeに送るプロンプト
開発環境をセットアップしたい。
docs/DEVELOPMENT.md を参考に手順を教えて。

現在の状況：
- OS: macOS
- mise: 未インストール
- Docker: インストール済み
```

### シナリオ2: フロントエンドを初期化したい

```
# Claude Codeに送るプロンプト
Next.js 14 のフロントエンドプロジェクトを初期化したい。

要件：
- docs/TECH_STACK.md の技術スタックを使用
- docs/AI_README.md のディレクトリ構成に従う
- Tailwind CSS + shadcn/ui のセットアップも含む

手順を示してから実行して。
```

### シナリオ3: Todo作成APIを実装したい

```
# Claude Codeに送るプロンプト
Todo作成APIを実装したい。

手順：
1. docs/API_DESIGN.md の POST /todos 仕様を確認
2. バックエンド（Go）で実装
3. docs/CONVENTIONS.md の規約に従う
4. 実装後、docs/CURRENT_STATUS.md を更新

よろしく！
```

### シナリオ4: エラーが出た

```
# Claude Codeに送るプロンプト
以下のエラーが出た。原因と解決方法を教えて：

エラー内容：
[エラーメッセージをコピペ]

発生場所：
- ファイル: backend-go/internal/handler/todo_handler.go
- 行: 42

関連ファイル：
- internal/service/todo_service.go
```

---

## 💡 効率化のコツ

### ✅ やるべきこと

1. **ドキュメントを常に参照させる**
   ```
   docs/TECH_STACK.md に従って...
   docs/CONVENTIONS.md の規約を守って...
   ```

2. **具体的に指示する**
   ```
   ❌ Todoアプリ作って
   ✅ docs/API_DESIGN.md の仕様に従って、Todo作成APIをGoで実装して
   ```

3. **段階的に進める**
   ```
   まず実装計画を提案して。
   承認したら実装に進んで。
   ```

### ❌ 避けるべきこと

1. **曖昧な指示**
   ```
   ❌ エラー出た
   ✅ [ファイル名]:[行] で[エラー内容]が出た
   ```

2. **ドキュメント無視**
   ```
   ❌ 適当に実装して
   ✅ CONVENTIONS.md に従って実装して
   ```

3. **一度に大量のタスク**
   ```
   ❌ アプリ全部作って
   ✅ まずTodo作成APIから実装して
   ```

---

## 🔄 開発の基本フロー

```
1. CURRENT_STATUS.md で現状確認
   ↓
2. 次のタスクを決める
   ↓
3. AI_PROMPTS.md を参考にプロンプト作成
   ↓
4. Claude Codeに依頼
   ↓
5. 実装・レビュー
   ↓
6. CURRENT_STATUS.md を更新
   ↓
7. 1に戻る
```

---

## 🆘 困った時のチェックリスト

### Claude Codeが期待通りに動かない

- [ ] TECH_STACK.md を参照させたか？
- [ ] CONVENTIONS.md を参照させたか？
- [ ] CURRENT_STATUS.md を読ませたか？
- [ ] 具体的な要件を書いたか？
- [ ] 段階的に指示したか？

### 実装が上手くいかない

- [ ] API_DESIGN.md の仕様は確認したか？
- [ ] CONVENTIONS.md の規約を守っているか？
- [ ] エラーメッセージを正確に伝えたか？
- [ ] 関連ファイルを共有したか？

---

## 📱 このガイドの使い方

### パターン1: 完全初心者
1. README.md を読む（5分）
2. このガイドを読む（3分）
3. 「30秒で始める」のプロンプトをClaude Codeに送る

### パターン2: 急いでいる
「30秒で始める」のプロンプトをClaude Codeに送るだけ！

### パターン3: じっくり学びたい
1. AI_README.md を読む
2. TECH_STACK.md を読む
3. CONVENTIONS.md を読む
4. CLAUDE_CODE_GUIDE.md を読む
5. 開発開始

---

## 🎓 次のステップ

### レベル1: 環境構築
→ [DEVELOPMENT.md](DEVELOPMENT.md) を見ながらセットアップ

### レベル2: 基本機能実装
→ Todo CRUD機能を実装

### レベル3: 応用機能実装
→ カテゴリー、検索、フィルター等を実装

### レベル4: 本番化
→ テスト、デプロイ設定、監視等を追加

---

## 🎉 さあ、始めよう！

Claude Codeを開いて、以下をコピペしてください：

```
このプロジェクトで開発を始めたい。

まず、以下のドキュメントを読んで要約して：
1. docs/AI_README.md
2. docs/TECH_STACK.md
3. docs/CURRENT_STATUS.md

その後、次にやるべきことを提案して。
```

**Happy Coding with AI! 🚀**

---

## 更新履歴

| 日付 | 変更内容 | 変更者 |
|------|---------|--------|
| 2025-12-06 | 初版作成 | AI Template Setup |