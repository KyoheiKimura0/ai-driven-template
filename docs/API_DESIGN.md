# API_DESIGN.md - API設計書

> **目的**: バックエンドAPIの仕様を明確に定義し、フロントエンド・バックエンド間の契約を明示します。

**ベースURL**:
- Go: `http://localhost:8080/api`
- Python: `http://localhost:8000/api`

---

## 📋 API設計原則

1. **RESTful** な設計に従う
2. **ステータスコード** を適切に使用
3. **エラーレスポンス** は統一フォーマット
4. **バリデーション** はサーバー側で必ず実施
5. **認証** が必要なエンドポイントは明記

---

## 🔐 認証

### 認証方式
- **JWT (JSON Web Token)** を使用
- トークンは `Authorization: Bearer <token>` ヘッダーで送信
- トークンの有効期限: 30分（リフレッシュトークンは未実装）

### 認証が必要なエンドポイント
🔒 マークがついているエンドポイントは認証必須

---

## 📊 共通レスポンス形式

### 成功レスポンス

```json
{
  "data": {
    // 実際のデータ
  }
}
```

### エラーレスポンス

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "エラーメッセージ（日本語）",
    "details": {
      // 詳細情報（オプション）
    }
  }
}
```

### ステータスコード

| コード | 意味 | 使用例 |
|--------|------|--------|
| 200 | OK | 成功 |
| 201 | Created | リソース作成成功 |
| 204 | No Content | 削除成功 |
| 400 | Bad Request | バリデーションエラー |
| 401 | Unauthorized | 認証エラー |
| 403 | Forbidden | 権限エラー |
| 404 | Not Found | リソースが見つからない |
| 409 | Conflict | 競合（既に存在する等） |
| 500 | Internal Server Error | サーバーエラー |

---

## 🔑 認証API

### POST /auth/register
ユーザー登録

#### リクエスト
```json
{
  "email": "user@example.com",
  "password": "password123",
  "name": "山田太郎"
}
```

#### バリデーション
- `email`: 必須、メールアドレス形式
- `password`: 必須、8文字以上
- `name`: 必須、1-50文字

#### 成功レスポンス (201)
```json
{
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "name": "山田太郎",
      "created_at": "2025-12-06T10:00:00Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

#### エラーレスポンス
- **409**: メールアドレスが既に登録されている
```json
{
  "error": {
    "code": "EMAIL_ALREADY_EXISTS",
    "message": "このメールアドレスは既に登録されています"
  }
}
```

---

### POST /auth/login
ログイン

#### リクエスト
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

#### 成功レスポンス (200)
```json
{
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "name": "山田太郎"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

#### エラーレスポンス
- **401**: メールアドレスまたはパスワードが間違っている
```json
{
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "メールアドレスまたはパスワードが正しくありません"
  }
}
```

---

### GET /auth/me 🔒
現在のユーザー情報取得

#### リクエストヘッダー
```
Authorization: Bearer <token>
```

#### 成功レスポンス (200)
```json
{
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "山田太郎",
    "created_at": "2025-12-06T10:00:00Z"
  }
}
```

---

## ✅ Todo API

### GET /todos 🔒
Todo一覧取得

#### クエリパラメータ
| パラメータ | 型 | 必須 | 説明 | デフォルト |
|-----------|----|----|------|-----------|
| `completed` | boolean | No | 完了状態でフィルタ | - |
| `category` | string | No | カテゴリーでフィルタ | - |
| `limit` | number | No | 取得件数 | 50 |
| `offset` | number | No | オフセット | 0 |

#### リクエスト例
```
GET /api/todos?completed=false&limit=20
```

#### 成功レスポンス (200)
```json
{
  "data": {
    "todos": [
      {
        "id": "uuid",
        "title": "買い物に行く",
        "description": "牛乳とパンを買う",
        "completed": false,
        "category": "personal",
        "due_date": "2025-12-07T00:00:00Z",
        "created_at": "2025-12-06T10:00:00Z",
        "updated_at": "2025-12-06T10:00:00Z"
      }
    ],
    "total": 100,
    "limit": 20,
    "offset": 0
  }
}
```

---

### GET /todos/:id 🔒
Todo詳細取得

#### パスパラメータ
- `id`: TodoのID (UUID)

#### 成功レスポンス (200)
```json
{
  "data": {
    "id": "uuid",
    "title": "買い物に行く",
    "description": "牛乳とパンを買う",
    "completed": false,
    "category": "personal",
    "due_date": "2025-12-07T00:00:00Z",
    "created_at": "2025-12-06T10:00:00Z",
    "updated_at": "2025-12-06T10:00:00Z"
  }
}
```

#### エラーレスポンス
- **404**: Todoが見つからない
```json
{
  "error": {
    "code": "TODO_NOT_FOUND",
    "message": "指定されたTodoが見つかりません"
  }
}
```

---

### POST /todos 🔒
Todo作成

#### リクエスト
```json
{
  "title": "買い物に行く",
  "description": "牛乳とパンを買う",
  "category": "personal",
  "due_date": "2025-12-07T00:00:00Z"
}
```

#### バリデーション
- `title`: 必須、1-100文字
- `description`: オプション、最大500文字
- `category`: オプション、最大50文字
- `due_date`: オプション、ISO8601形式

#### 成功レスポンス (201)
```json
{
  "data": {
    "id": "uuid",
    "title": "買い物に行く",
    "description": "牛乳とパンを買う",
    "completed": false,
    "category": "personal",
    "due_date": "2025-12-07T00:00:00Z",
    "created_at": "2025-12-06T10:00:00Z",
    "updated_at": "2025-12-06T10:00:00Z"
  }
}
```

#### エラーレスポンス
- **400**: バリデーションエラー
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "入力内容に誤りがあります",
    "details": {
      "title": "タイトルは必須です"
    }
  }
}
```

---

### PUT /todos/:id 🔒
Todo更新

#### パスパラメータ
- `id`: TodoのID (UUID)

#### リクエスト
```json
{
  "title": "買い物に行く（更新）",
  "description": "牛乳、パン、卵を買う",
  "category": "personal",
  "due_date": "2025-12-08T00:00:00Z"
}
```

#### バリデーション
- POST /todos と同じ

#### 成功レスポンス (200)
```json
{
  "data": {
    "id": "uuid",
    "title": "買い物に行く（更新）",
    "description": "牛乳、パン、卵を買う",
    "completed": false,
    "category": "personal",
    "due_date": "2025-12-08T00:00:00Z",
    "created_at": "2025-12-06T10:00:00Z",
    "updated_at": "2025-12-06T11:00:00Z"
  }
}
```

#### エラーレスポンス
- **404**: Todoが見つからない

---

### PATCH /todos/:id/toggle 🔒
Todo完了/未完了を切り替え

#### パスパラメータ
- `id`: TodoのID (UUID)

#### リクエスト
リクエストボディ不要

#### 成功レスポンス (200)
```json
{
  "data": {
    "id": "uuid",
    "title": "買い物に行く",
    "completed": true,  // 切り替わった
    "category": "personal",
    "due_date": "2025-12-07T00:00:00Z",
    "created_at": "2025-12-06T10:00:00Z",
    "updated_at": "2025-12-06T12:00:00Z"
  }
}
```

---

### DELETE /todos/:id 🔒
Todo削除

#### パスパラメータ
- `id`: TodoのID (UUID)

#### 成功レスポンス (204)
レスポンスボディなし

#### エラーレスポンス
- **404**: Todoが見つからない

---

## 📊 データモデル

### User

| フィールド | 型 | 必須 | 説明 |
|-----------|----|----|------|
| `id` | UUID | Yes | ユーザーID |
| `email` | string | Yes | メールアドレス（ユニーク） |
| `password` | string | Yes | ハッシュ化されたパスワード |
| `name` | string | Yes | ユーザー名 |
| `created_at` | timestamp | Yes | 作成日時 |
| `updated_at` | timestamp | Yes | 更新日時 |

### Todo

| フィールド | 型 | 必須 | 説明 |
|-----------|----|----|------|
| `id` | UUID | Yes | TodoID |
| `user_id` | UUID | Yes | 所有ユーザーID (FK) |
| `title` | string | Yes | タイトル (1-100文字) |
| `description` | string | No | 説明 (最大500文字) |
| `completed` | boolean | Yes | 完了状態 (デフォルト: false) |
| `category` | string | No | カテゴリー (最大50文字) |
| `due_date` | timestamp | No | 期限 |
| `created_at` | timestamp | Yes | 作成日時 |
| `updated_at` | timestamp | Yes | 更新日時 |

---

## 🔒 認証・認可

### JWT ペイロード

```json
{
  "user_id": "uuid",
  "email": "user@example.com",
  "exp": 1234567890,  // 有効期限（Unix timestamp）
  "iat": 1234567890   // 発行日時（Unix timestamp）
}
```

### 認可ルール
- ユーザーは自分のTodoのみ閲覧・編集・削除可能
- 他のユーザーのTodoにはアクセス不可

---

## 🧪 エラーコード一覧

| コード | HTTPステータス | 説明 |
|--------|---------------|------|
| `VALIDATION_ERROR` | 400 | バリデーションエラー |
| `INVALID_CREDENTIALS` | 401 | 認証情報が間違っている |
| `UNAUTHORIZED` | 401 | 認証が必要 |
| `FORBIDDEN` | 403 | アクセス権限がない |
| `TODO_NOT_FOUND` | 404 | Todoが見つからない |
| `USER_NOT_FOUND` | 404 | ユーザーが見つからない |
| `EMAIL_ALREADY_EXISTS` | 409 | メールアドレスが既に登録されている |
| `INTERNAL_ERROR` | 500 | サーバー内部エラー |

---

## 📝 実装時の注意点

### バリデーション
- サーバー側で必ず実施（フロントエンドのバリデーションだけでは不十分）
- エラーメッセージは日本語でユーザーフレンドリーに

### セキュリティ
- パスワードは必ずハッシュ化（bcrypt推奨）
- JWTシークレットは環境変数で管理
- SQLインジェクション対策（ORMを正しく使う）
- XSS対策（入力のサニタイズ）

### パフォーマンス
- N+1問題に注意（必要に応じてEager Loading）
- ページネーションは必須（大量データ対応）
- インデックスを適切に設定

---

## 🔄 バージョニング（将来的に）

現在はバージョニングなし。将来的には以下を検討：

```
/api/v1/todos
/api/v2/todos
```

---

## 更新履歴

| 日付 | 変更内容 | 変更者 |
|------|---------|--------|
| 2025-12-06 | 初版作成 | AI Template Setup |