# DATABASE_SCHEMA.md - データベーススキーマ仕様

> **目的**: データベースのテーブル構造を明確に定義し、AIがマイグレーションやモデルを正確に生成できるようにします。

**データベース**: PostgreSQL 15.x

---

## 📋 テーブル一覧

| テーブル名 | 説明 | 関連テーブル |
|----------|------|------------|
| `users` | ユーザー情報 | `todos` (1:N) |
| `todos` | Todo項目 | `users` (N:1) |

---

## 👤 users テーブル

### 概要
ユーザーの認証情報と基本情報を管理するテーブル。

### テーブル定義

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- インデックス
CREATE UNIQUE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at);
```

### カラム仕様

| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-------|------|-----------|------|
| `id` | UUID | NO | gen_random_uuid() | ユーザーID（主キー） |
| `email` | VARCHAR(255) | NO | - | メールアドレス（ログインID、ユニーク） |
| `password_hash` | VARCHAR(255) | NO | - | bcryptでハッシュ化されたパスワード |
| `name` | VARCHAR(100) | NO | - | ユーザー表示名 |
| `created_at` | TIMESTAMP WITH TIME ZONE | NO | CURRENT_TIMESTAMP | 作成日時 |
| `updated_at` | TIMESTAMP WITH TIME ZONE | NO | CURRENT_TIMESTAMP | 更新日時 |

### 制約

- **主キー**: `id`
- **ユニーク**: `email`
- **NOT NULL**: 全カラム

### インデックス

- `idx_users_email`: メールアドレスでの検索高速化（UNIQUE）
- `idx_users_created_at`: 作成日時でのソート高速化

### バリデーションルール

| カラム | ルール |
|--------|--------|
| `email` | メールアドレス形式、最大255文字 |
| `password_hash` | bcryptハッシュ（60文字固定だが余裕を持って255） |
| `name` | 1-100文字、空文字不可 |

### サンプルデータ

```sql
INSERT INTO users (id, email, password_hash, name) VALUES
('550e8400-e29b-41d4-a716-446655440000', 'user@example.com', '$2a$10$...', '山田太郎'),
('660e8400-e29b-41d4-a716-446655440001', 'admin@example.com', '$2a$10$...', '管理者');
```

---

## ✅ todos テーブル

### 概要
ユーザーのTodo項目を管理するテーブル。

### テーブル定義

```sql
CREATE TABLE todos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(100) NOT NULL,
    description TEXT,
    completed BOOLEAN NOT NULL DEFAULT FALSE,
    category VARCHAR(50),
    due_date TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- インデックス
CREATE INDEX idx_todos_user_id ON todos(user_id);
CREATE INDEX idx_todos_user_id_completed ON todos(user_id, completed);
CREATE INDEX idx_todos_user_id_category ON todos(user_id, category);
CREATE INDEX idx_todos_due_date ON todos(due_date) WHERE due_date IS NOT NULL;
CREATE INDEX idx_todos_created_at ON todos(created_at);
```

### カラム仕様

| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-------|------|-----------|------|
| `id` | UUID | NO | gen_random_uuid() | TodoID（主キー） |
| `user_id` | UUID | NO | - | ユーザーID（外部キー） |
| `title` | VARCHAR(100) | NO | - | Todoのタイトル |
| `description` | TEXT | YES | NULL | Todoの詳細説明 |
| `completed` | BOOLEAN | NO | FALSE | 完了状態（false: 未完了、true: 完了） |
| `category` | VARCHAR(50) | YES | NULL | カテゴリー（仕事、個人、etc） |
| `due_date` | TIMESTAMP WITH TIME ZONE | YES | NULL | 期限日時 |
| `created_at` | TIMESTAMP WITH TIME ZONE | NO | CURRENT_TIMESTAMP | 作成日時 |
| `updated_at` | TIMESTAMP WITH TIME ZONE | NO | CURRENT_TIMESTAMP | 更新日時 |

### 制約

- **主キー**: `id`
- **外部キー**: `user_id` → `users(id)` (ON DELETE CASCADE)
- **NOT NULL**: `id`, `user_id`, `title`, `completed`, `created_at`, `updated_at`

### インデックス

- `idx_todos_user_id`: ユーザーごとのTodo取得高速化
- `idx_todos_user_id_completed`: ユーザー×完了状態での絞り込み高速化
- `idx_todos_user_id_category`: ユーザー×カテゴリーでの絞り込み高速化
- `idx_todos_due_date`: 期限でのソート高速化（部分インデックス）
- `idx_todos_created_at`: 作成日時でのソート高速化

### バリデーションルール

| カラム | ルール |
|--------|--------|
| `title` | 1-100文字、空文字不可 |
| `description` | 最大500文字（アプリケーション層で制限） |
| `category` | 最大50文字 |
| `due_date` | 過去の日付も許可（作成時のみ未来チェックをアプリ層で実施） |

### サンプルデータ

```sql
INSERT INTO todos (id, user_id, title, description, completed, category, due_date) VALUES
('770e8400-e29b-41d4-a716-446655440000', '550e8400-e29b-41d4-a716-446655440000', '買い物に行く', '牛乳とパンを買う', FALSE, '個人', '2025-12-07 18:00:00+09'),
('880e8400-e29b-41d4-a716-446655440001', '550e8400-e29b-41d4-a716-446655440000', 'プロジェクト資料作成', NULL, TRUE, '仕事', NULL);
```

---

## 🔗 ER図

```
┌──────────────────┐
│     users        │
├──────────────────┤
│ id (PK)          │
│ email (UNIQUE)   │
│ password_hash    │
│ name             │
│ created_at       │
│ updated_at       │
└──────────────────┘
         │
         │ 1
         │
         │
         │ N
         ▼
┌──────────────────┐
│     todos        │
├──────────────────┤
│ id (PK)          │
│ user_id (FK)     │
│ title            │
│ description      │
│ completed        │
│ category         │
│ due_date         │
│ created_at       │
│ updated_at       │
└──────────────────┘
```

**関係性**:
- 1人のユーザーは複数のTodoを持つ（1:N）
- Todoは必ず1人のユーザーに属する
- ユーザー削除時、関連するTodoも削除される（CASCADE）

---

## 🔧 マイグレーション戦略

### マイグレーションファイル命名規則

```
[タイムスタンプ]_[説明].sql

例:
20251206_001_create_users_table.sql
20251206_002_create_todos_table.sql
20251206_003_add_category_to_todos.sql
```

### Go (GORM) マイグレーション例

```go
// internal/model/user.go
type User struct {
    ID           uuid.UUID `gorm:"type:uuid;primaryKey;default:gen_random_uuid()"`
    Email        string    `gorm:"type:varchar(255);uniqueIndex;not null"`
    PasswordHash string    `gorm:"type:varchar(255);not null"`
    Name         string    `gorm:"type:varchar(100);not null"`
    CreatedAt    time.Time `gorm:"autoCreateTime"`
    UpdatedAt    time.Time `gorm:"autoUpdateTime"`
    Todos        []Todo    `gorm:"foreignKey:UserID;constraint:OnDelete:CASCADE"`
}

// internal/model/todo.go
type Todo struct {
    ID          uuid.UUID  `gorm:"type:uuid;primaryKey;default:gen_random_uuid()"`
    UserID      uuid.UUID  `gorm:"type:uuid;not null;index"`
    Title       string     `gorm:"type:varchar(100);not null"`
    Description *string    `gorm:"type:text"`
    Completed   bool       `gorm:"default:false;not null"`
    Category    *string    `gorm:"type:varchar(50)"`
    DueDate     *time.Time `gorm:"type:timestamp with time zone"`
    CreatedAt   time.Time  `gorm:"autoCreateTime"`
    UpdatedAt   time.Time  `gorm:"autoUpdateTime"`
}
```

### Python (SQLAlchemy) マイグレーション例

```python
# app/models/user.py
from sqlalchemy import Column, String, DateTime, func
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import relationship
import uuid

class User(Base):
    __tablename__ = "users"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    email = Column(String(255), unique=True, nullable=False, index=True)
    password_hash = Column(String(255), nullable=False)
    name = Column(String(100), nullable=False)
    created_at = Column(DateTime(timezone=True), server_default=func.now(), nullable=False)
    updated_at = Column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now(), nullable=False)

    todos = relationship("Todo", back_populates="user", cascade="all, delete-orphan")

# app/models/todo.py
class Todo(Base):
    __tablename__ = "todos"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    user_id = Column(UUID(as_uuid=True), ForeignKey("users.id", ondelete="CASCADE"), nullable=False, index=True)
    title = Column(String(100), nullable=False)
    description = Column(Text, nullable=True)
    completed = Column(Boolean, default=False, nullable=False)
    category = Column(String(50), nullable=True)
    due_date = Column(DateTime(timezone=True), nullable=True)
    created_at = Column(DateTime(timezone=True), server_default=func.now(), nullable=False)
    updated_at = Column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now(), nullable=False)

    user = relationship("User", back_populates="todos")
```

---

## 📊 パフォーマンス考慮事項

### クエリ最適化

#### よくあるクエリパターン

1. **ユーザーの未完了Todo一覧取得**
   ```sql
   SELECT * FROM todos
   WHERE user_id = $1 AND completed = false
   ORDER BY due_date ASC NULLS LAST, created_at DESC;
   ```
   → `idx_todos_user_id_completed` で高速化

2. **カテゴリー別Todo取得**
   ```sql
   SELECT * FROM todos
   WHERE user_id = $1 AND category = $2
   ORDER BY created_at DESC;
   ```
   → `idx_todos_user_id_category` で高速化

3. **期限が近いTodo取得**
   ```sql
   SELECT * FROM todos
   WHERE user_id = $1 AND due_date IS NOT NULL AND due_date < NOW() + INTERVAL '3 days'
   ORDER BY due_date ASC;
   ```
   → `idx_todos_due_date` で高速化

### N+1問題の回避

#### Go (GORM) - Preload使用
```go
var todos []Todo
db.Preload("User").Find(&todos)
```

#### Python (SQLAlchemy) - joinedload使用
```python
todos = db.query(Todo).options(joinedload(Todo.user)).all()
```

---

## 🔒 セキュリティ考慮事項

1. **パスワードのハッシュ化**
   - bcryptを使用（コスト係数: 10以上推奨）
   - 平文パスワードは絶対にDBに保存しない

2. **UUIDの使用**
   - 連番IDの代わりにUUIDを使用し、推測を困難に

3. **CASCADE削除**
   - ユーザー削除時、Todoも自動削除（孤立データ防止）

4. **タイムゾーン**
   - `TIMESTAMP WITH TIME ZONE` を使用し、タイムゾーン情報を保持

---

## 🧪 テストデータ生成

### 開発用シードデータ

```sql
-- 開発用ユーザー
INSERT INTO users (id, email, password_hash, name) VALUES
('550e8400-e29b-41d4-a716-446655440000', 'test@example.com', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', 'テストユーザー');

-- 開発用Todo（複数パターン）
INSERT INTO todos (user_id, title, description, completed, category, due_date) VALUES
('550e8400-e29b-41d4-a716-446655440000', '未完了Todo（期限あり）', 'これは期限付きの未完了Todo', FALSE, '仕事', NOW() + INTERVAL '3 days'),
('550e8400-e29b-41d4-a716-446655440000', '未完了Todo（期限なし）', NULL, FALSE, '個人', NULL),
('550e8400-e29b-41d4-a716-446655440000', '完了済みTodo', '既に完了しているTodo', TRUE, '仕事', NULL),
('550e8400-e29b-41d4-a716-446655440000', '期限切れTodo', '期限が過ぎているTodo', FALSE, '個人', NOW() - INTERVAL '1 day');
```

---

## 更新履歴

| 日付 | 変更内容 | 変更者 |
|------|---------|--------|
| 2025-12-06 | 初版作成 | AI Template Setup |