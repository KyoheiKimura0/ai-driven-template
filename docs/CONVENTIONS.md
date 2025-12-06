# CONVENTIONS.md - コーディング規約

> **目的**: コードの一貫性を保ち、AIが規約に沿ったコードを生成するためのルールを定義します。

---

## 📋 全体共通ルール

### 命名規則

| 対象 | 形式 | 例 | 備考 |
|------|------|-------|------|
| ファイル名 | kebab-case | `user-profile.tsx` | |
| ディレクトリ名 | kebab-case | `user-settings/` | |
| 変数名 | camelCase | `userName` | |
| 定数 | UPPER_SNAKE_CASE | `API_BASE_URL` | |
| 関数名 | camelCase | `getUserById()` | |
| クラス名 | PascalCase | `UserService` | |
| インターフェース/型 | PascalCase | `TodoItem` | |
| コンポーネント名 | PascalCase | `TodoList` | |

### コメント

```typescript
// ✅ Good - 理由を説明
// ユーザーがログアウトした後もキャッシュを保持する必要がある
const persistCache = true;

// ❌ Bad - 何をしているかだけ説明（コード見れば分かる）
// persistCacheをtrueに設定
const persistCache = true;
```

**ルール**:
- 複雑なロジックには**必ず日本語コメント**を追加
- 「なぜ」この実装にしたかを書く（「何を」ではない）
- TODOコメントは`// TODO: [具体的な内容] (YYYY-MM-DD)`形式

### エラーハンドリング

```typescript
// ✅ Good - 適切なエラーハンドリング
try {
  const data = await fetchUserData(userId);
  return data;
} catch (error) {
  logger.error('Failed to fetch user data', { userId, error });
  throw new AppError('ユーザーデータの取得に失敗しました', { cause: error });
}

// ❌ Bad - エラーを握りつぶす
try {
  const data = await fetchUserData(userId);
  return data;
} catch (error) {
  console.log(error); // ログだけ出して握りつぶし
  return null;
}
```

**ルール**:
- エラーは必ず適切に処理する（握りつぶさない）
- ログには十分なコンテキスト情報を含める
- ユーザーに表示するエラーメッセージは日本語

---

## 🎨 フロントエンド (TypeScript/React)

### ファイル構成

```typescript
// ✅ Good - インポート順序
// 1. 外部ライブラリ
import { useState, useEffect } from 'react';
import { useQuery } from '@tanstack/react-query';

// 2. 内部モジュール（絶対パス）
import { Button } from '@/components/ui/button';
import { useTodos } from '@/hooks/useTodos';

// 3. 型定義
import type { Todo } from '@/types/todo';

// 4. 相対パス
import { TodoItem } from './TodoItem';
```

### 型定義

```typescript
// ✅ Good - Type を使用
type User = {
  id: string;
  name: string;
  email: string;
};

// ❌ Bad - Interface は使わない（このプロジェクトでは Type に統一）
interface User {
  id: string;
  name: string;
}
```

**ルール**:
- `any` 型は**絶対に禁止**
- `Type` を使用（`Interface` は使わない）
- Props型は `ComponentNameProps` と命名
- 共通の型は `src/types/` に配置

### コンポーネント

```typescript
// ✅ Good - 関数コンポーネント
type TodoItemProps = {
  todo: Todo;
  onToggle: (id: string) => void;
};

export function TodoItem({ todo, onToggle }: TodoItemProps) {
  return (
    <div className="flex items-center gap-2">
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={() => onToggle(todo.id)}
      />
      <span className={todo.completed ? 'line-through' : ''}>
        {todo.title}
      </span>
    </div>
  );
}
```

**ルール**:
- 関数コンポーネントのみ（クラスコンポーネント禁止）
- `export function ComponentName` 形式（`export default` は禁止）
- Props型を必ず定義
- 100行を超えたら分割を検討

### Hooks

```typescript
// ✅ Good - カスタムHook
export function useTodos() {
  return useQuery({
    queryKey: ['todos'],
    queryFn: async () => {
      const response = await fetch('/api/todos');
      if (!response.ok) {
        throw new Error('Failed to fetch todos');
      }
      return response.json();
    },
  });
}
```

**ルール**:
- カスタムHookは `use` で始める
- `src/hooks/` に配置
- ビジネスロジックはHookに集約

### スタイリング

```typescript
// ✅ Good - Tailwind CSS
<div className="flex items-center justify-between p-4 rounded-lg bg-gray-100">
  <h2 className="text-xl font-bold">Todo List</h2>
</div>

// ✅ Good - 条件付きクラス
import { clsx } from 'clsx';

<div className={clsx(
  'p-4',
  isActive && 'bg-blue-500',
  isDisabled && 'opacity-50 cursor-not-allowed'
)}>
```

**ルール**:
- Tailwind CSSを使用
- インラインスタイル(`style={{}}`)は禁止
- 条件付きクラスは `clsx` を使用

---

## 🐹 バックエンド (Go)

### ファイル構成

```go
// ✅ Good - パッケージ構成
package handler

import (
    // 1. 標準ライブラリ
    "context"
    "net/http"

    // 2. 外部ライブラリ
    "github.com/gin-gonic/gin"

    // 3. 内部パッケージ
    "myproject/internal/model"
    "myproject/internal/service"
)
```

### 命名規則

```go
// ✅ Good
type TodoHandler struct {
    todoService service.TodoService
}

func (h *TodoHandler) GetTodoByID(c *gin.Context) {
    // ...
}

// ❌ Bad - スネークケースは使わない
func (h *TodoHandler) get_todo_by_id(c *gin.Context) {
    // ...
}
```

**ルール**:
- パッケージ名は小文字単一単語（`todohandler` ではなく `handler`）
- エクスポートする識別子はPascalCase
- プライベート識別子はcamelCase

### エラーハンドリング

```go
// ✅ Good
func (s *TodoService) GetTodoByID(ctx context.Context, id string) (*model.Todo, error) {
    todo, err := s.repo.FindByID(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("failed to get todo: %w", err)
    }
    return todo, nil
}

// ❌ Bad - エラーを無視
func (s *TodoService) GetTodoByID(ctx context.Context, id string) *model.Todo {
    todo, _ := s.repo.FindByID(ctx, id) // エラー無視
    return todo
}
```

**ルール**:
- エラーは必ず処理する
- エラーラップには `%w` を使用
- エラーメッセージは小文字で始める（Go慣習）

### 構造体タグ

```go
// ✅ Good
type Todo struct {
    ID        string    `json:"id" gorm:"primaryKey"`
    Title     string    `json:"title" gorm:"not null" validate:"required,min=1,max=100"`
    Completed bool      `json:"completed" gorm:"default:false"`
    CreatedAt time.Time `json:"created_at" gorm:"autoCreateTime"`
}
```

**ルール**:
- JSONフィールドはsnake_case
- バリデーションタグを適切に設定

---

## 🐍 バックエンド (Python)

### インポート順序

```python
# ✅ Good
# 1. 標準ライブラリ
from datetime import datetime
from typing import Optional

# 2. 外部ライブラリ
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session

# 3. 内部モジュール
from app.models.todo import Todo
from app.schemas.todo import TodoCreate, TodoResponse
from app.services.todo_service import TodoService
```

### 型ヒント

```python
# ✅ Good - 型ヒント必須
def get_todo_by_id(
    todo_id: str,
    db: Session
) -> Optional[Todo]:
    return db.query(Todo).filter(Todo.id == todo_id).first()

# ❌ Bad - 型ヒントなし
def get_todo_by_id(todo_id, db):
    return db.query(Todo).filter(Todo.id == todo_id).first()
```

**ルール**:
- 関数の引数と戻り値には必ず型ヒントを付ける
- `from typing import` で型をインポート

### 命名規則

```python
# ✅ Good
class TodoService:
    def __init__(self, db: Session):
        self.db = db

    def get_todo_by_id(self, todo_id: str) -> Optional[Todo]:
        """IDでTodoを取得する"""
        return self.db.query(Todo).filter(Todo.id == todo_id).first()

# ❌ Bad - キャメルケースは使わない
class TodoService:
    def getTodoById(self, todoId: str):  # NG
        pass
```

**ルール**:
- 関数名・変数名はsnake_case
- クラス名はPascalCase
- 定数はUPPER_SNAKE_CASE
- プライベートメソッドは `_` で始める

### Pydanticスキーマ

```python
# ✅ Good
from pydantic import BaseModel, Field

class TodoCreate(BaseModel):
    title: str = Field(..., min_length=1, max_length=100, description="Todoのタイトル")
    description: Optional[str] = Field(None, max_length=500)

class TodoResponse(BaseModel):
    id: str
    title: str
    completed: bool
    created_at: datetime

    class Config:
        from_attributes = True
```

**ルール**:
- バリデーションは `Field` で定義
- レスポンスモデルは `from_attributes = True` を設定

---

## 🗄️ データベース

### マイグレーション

```python
# ✅ Good - Alembic マイグレーション
"""add todos table

Revision ID: 001
Create Date: 2025-12-06
"""

def upgrade():
    op.create_table(
        'todos',
        sa.Column('id', sa.String(36), primary_key=True),
        sa.Column('title', sa.String(100), nullable=False),
        sa.Column('completed', sa.Boolean(), default=False),
    )

def downgrade():
    op.drop_table('todos')
```

**ルール**:
- マイグレーションファイル名は連番付き
- `upgrade` と `downgrade` 両方を実装
- コメントに変更内容を日本語で記載

---

## 🧪 テスト

### ファイル配置

```
frontend/src/components/TodoItem.tsx
frontend/src/components/TodoItem.test.tsx  # 同じディレクトリ

backend-go/internal/handler/todo_handler.go
backend-go/internal/handler/todo_handler_test.go  # 同じディレクトリ

backend-python/app/api/todos.py
backend-python/tests/test_todos.py  # tests/ 配下
```

### テストの書き方

```typescript
// ✅ Good - フロントエンド
describe('TodoItem', () => {
  it('完了状態をトグルできる', () => {
    const handleToggle = vi.fn();
    render(<TodoItem todo={mockTodo} onToggle={handleToggle} />);

    fireEvent.click(screen.getByRole('checkbox'));

    expect(handleToggle).toHaveBeenCalledWith(mockTodo.id);
  });
});
```

```python
# ✅ Good - Python
def test_get_todo_by_id_success(db_session):
    """正常にTodoを取得できる"""
    # Arrange
    todo = Todo(id="1", title="Test Todo")
    db_session.add(todo)
    db_session.commit()

    # Act
    result = get_todo_by_id("1", db_session)

    # Assert
    assert result is not None
    assert result.title == "Test Todo"
```

**ルール**:
- テスト名は日本語でも可
- Arrange-Act-Assert パターンを使用
- モックは必要最小限に

---

## 📁 ディレクトリ構造ルール

### フロントエンド

```
src/
├── app/              # App Router (ページ)
├── components/
│   ├── ui/          # shadcn/ui コンポーネント
│   └── features/    # 機能固有のコンポーネント
├── hooks/           # カスタムHooks
├── lib/             # ユーティリティ関数
├── types/           # 型定義
└── styles/          # グローバルCSS
```

### バックエンド (Go)

```
internal/
├── handler/         # HTTPハンドラー（薄く保つ）
├── service/         # ビジネスロジック（厚く）
├── repository/      # データアクセス
├── model/           # ドメインモデル
└── middleware/      # ミドルウェア
```

### バックエンド (Python)

```
app/
├── api/             # APIエンドポイント
├── core/            # 設定・依存性注入
├── models/          # ORMモデル
├── schemas/         # Pydanticスキーマ
├── services/        # ビジネスロジック
└── db/              # DB接続・セットアップ
```

---

## 🔒 セキュリティ

### 絶対に守ること

```typescript
// ✅ Good - 環境変数を使用
const apiUrl = process.env.NEXT_PUBLIC_API_URL;

// ❌ Bad - ハードコード
const apiUrl = "https://api.example.com";
```

**ルール**:
- 認証情報・APIキーは環境変数
- ユーザー入力は必ずバリデーション
- SQLインジェクション対策（ORMを正しく使う）
- XSS対策（Reactのデフォルトエスケープに依存）
- CSRF対策（SameSite Cookie設定）

---

## 更新履歴

| 日付 | 変更内容 | 変更者 |
|------|---------|--------|
| 2025-12-06 | 初版作成 | AI Template Setup |