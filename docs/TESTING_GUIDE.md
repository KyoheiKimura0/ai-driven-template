# TESTING_GUIDE.md - テストガイド

> **目的**: AIがテストを自動生成しやすいよう、テスト方針・規約・テンプレートを提供します。

---

## 📋 テスト戦略

### テストピラミッド

```
      /\
     /  \    E2Eテスト（少数）
    /____\
   /      \  統合テスト（中程度）
  /________\
 /          \ ユニットテスト（多数）
/__________\
```

**比率の目安**:
- ユニットテスト: 70%
- 統合テスト: 20%
- E2Eテスト: 10%

---

## 🎯 テスト方針

### 何をテストするか

#### ✅ テストすべきもの
- ビジネスロジック
- バリデーション
- エラーハンドリング
- エッジケース
- セキュリティ（認証・認可）

#### ❌ テスト不要なもの
- 外部ライブラリの機能（既にテスト済み）
- 単純なgetter/setter（ロジックがない場合）
- 自動生成されたコード

### テストの命名規則

```
# パターン: test_[対象]_[条件]_[期待結果]

✅ Good
- test_create_todo_with_valid_data_success()
- test_create_todo_without_title_validation_error()
- test_get_todo_by_id_not_found_error()

❌ Bad
- test1()
- test_todo()
- test_error()
```

---

## 🎨 フロントエンド（React + Vitest）

### テストツール

| ツール | 用途 |
|--------|------|
| **Vitest** | テストランナー |
| **React Testing Library** | コンポーネントテスト |
| **@testing-library/user-event** | ユーザー操作シミュレーション |
| **MSW** | APIモック |

### セットアップ

```bash
cd frontend
pnpm add -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event msw
```

### テンプレート使用方法

#### コンポーネントテスト

```bash
# テンプレートをコピー
cp templates/tests/frontend/component.test.tsx.template \
   frontend/src/components/TodoItem.test.tsx

# [ComponentName]を実際の名前に置き換え
# 例: TodoItem
```

**テンプレート**: `templates/tests/frontend/component.test.tsx.template`

**テスト観点**:
- レンダリング
- Propsの反映
- イベントハンドリング
- 状態管理
- アクセシビリティ

#### カスタムHookテスト

```bash
# テンプレートをコピー
cp templates/tests/frontend/hook.test.tsx.template \
   frontend/src/hooks/useTodos.test.tsx
```

**テンプレート**: `templates/tests/frontend/hook.test.tsx.template`

**テスト観点**:
- データ取得
- ローディング状態
- エラーハンドリング
- キャッシュ
- 再取得

### 実践例: TodoItemコンポーネント

```typescript
// TodoItem.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { TodoItem } from './TodoItem';

describe('TodoItem', () => {
  it('Todoが正しく表示される', () => {
    // Arrange
    const todo = {
      id: '1',
      title: '買い物に行く',
      completed: false,
    };

    // Act
    render(<TodoItem todo={todo} onToggle={vi.fn()} />);

    // Assert
    expect(screen.getByText('買い物に行く')).toBeInTheDocument();
  });

  it('チェックボックスをクリックするとonToggleが呼ばれる', () => {
    // Arrange
    const handleToggle = vi.fn();
    const todo = {
      id: '1',
      title: '買い物に行く',
      completed: false,
    };

    // Act
    render(<TodoItem todo={todo} onToggle={handleToggle} />);
    const checkbox = screen.getByRole('checkbox');
    fireEvent.click(checkbox);

    // Assert
    expect(handleToggle).toHaveBeenCalledWith('1');
  });

  it('完了状態のTodoは打ち消し線が表示される', () => {
    // Arrange
    const todo = {
      id: '1',
      title: '買い物に行く',
      completed: true,
    };

    // Act
    render(<TodoItem todo={todo} onToggle={vi.fn()} />);

    // Assert
    const title = screen.getByText('買い物に行く');
    expect(title).toHaveClass('line-through');
  });
});
```

### テスト実行

```bash
# 全テスト実行
pnpm test

# ウォッチモード
pnpm test:watch

# カバレッジ
pnpm test:coverage

# 特定のファイル
pnpm test TodoItem.test.tsx
```

---

## 🐹 バックエンド (Go)

### テストツール

| ツール | 用途 |
|--------|------|
| **testing** | 標準テストパッケージ |
| **testify** | アサーション・モック |
| **httptest** | HTTPテスト |

### テンプレート使用方法

#### ハンドラーテスト

```bash
# テンプレートをコピー
cp templates/tests/backend-go/handler_test.go.template \
   backend-go/internal/handler/todo_handler_test.go
```

**テンプレート**: `templates/tests/backend-go/handler_test.go.template`

**テスト観点**:
- リクエスト処理
- バリデーション
- レスポンス
- エラーハンドリング

#### サービステスト

```bash
# テンプレートをコピー
cp templates/tests/backend-go/service_test.go.template \
   backend-go/internal/service/todo_service_test.go
```

**テンプレート**: `templates/tests/backend-go/service_test.go.template`

**テスト観点**:
- ビジネスロジック
- バリデーション
- リポジトリとの連携
- エラーハンドリング

### 実践例: TodoService

```go
// todo_service_test.go
package service

import (
	"context"
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/mock"
)

// モックリポジトリ
type MockTodoRepository struct {
	mock.Mock
}

func (m *MockTodoRepository) Create(ctx context.Context, todo *model.Todo) error {
	args := m.Called(ctx, todo)
	return args.Error(0)
}

func TestTodoService_CreateTodo_成功(t *testing.T) {
	// Arrange
	mockRepo := new(MockTodoRepository)
	service := NewTodoService(mockRepo)

	ctx := context.Background()
	input := &CreateTodoInput{
		Title: "買い物に行く",
	}

	mockRepo.On("Create", ctx, mock.Anything).Return(nil)

	// Act
	result, err := service.CreateTodo(ctx, input)

	// Assert
	assert.NoError(t, err)
	assert.NotNil(t, result)
	assert.Equal(t, "買い物に行く", result.Title)

	mockRepo.AssertExpectations(t)
}

func TestTodoService_CreateTodo_タイトル未入力(t *testing.T) {
	// Arrange
	mockRepo := new(MockTodoRepository)
	service := NewTodoService(mockRepo)

	ctx := context.Background()
	input := &CreateTodoInput{
		Title: "", // 空文字
	}

	// Act
	result, err := service.CreateTodo(ctx, input)

	// Assert
	assert.Error(t, err)
	assert.Nil(t, result)
	assert.Contains(t, err.Error(), "title is required")

	// リポジトリは呼ばれないはず
	mockRepo.AssertNotCalled(t, "Create")
}
```

### テスト実行

```bash
# 全テスト実行
go test ./...

# カバレッジ
go test -cover ./...

# 詳細表示
go test -v ./...

# 特定のパッケージ
go test ./internal/service/...
```

---

## 🐍 バックエンド (Python + FastAPI)

### テストツール

| ツール | 用途 |
|--------|------|
| **pytest** | テストフレームワーク |
| **pytest-cov** | カバレッジ |
| **httpx** | HTTPテスト |
| **TestClient** | FastAPI専用テストクライアント |

### テンプレート使用方法

#### APIテスト

```bash
# テンプレートをコピー
cp templates/tests/backend-python/test_api.py.template \
   backend-python/tests/test_todos.py
```

**テンプレート**: `templates/tests/backend-python/test_api.py.template`

**テスト観点**:
- エンドポイント処理
- Pydanticバリデーション
- レスポンス
- エラーハンドリング

### 実践例: TodosAPI

```python
# test_todos.py
import pytest
from fastapi.testclient import TestClient
from unittest.mock import Mock, patch
from app.main import app

client = TestClient(app)


@pytest.fixture
def mock_todo_service():
    """TodoServiceのモック"""
    with patch('app.api.todos.TodoService') as mock:
        yield mock


class TestCreateTodo:
    """POST /api/todos のテスト"""

    def test_create_todo_成功(self, mock_todo_service):
        """正常系: Todo作成成功"""
        # Arrange
        request_data = {
            "title": "買い物に行く",
            "description": "牛乳とパンを買う",
        }

        expected_response = {
            "id": "123",
            "title": "買い物に行く",
            "description": "牛乳とパンを買う",
            "completed": False,
        }

        mock_todo_service.return_value.create.return_value = expected_response

        # Act
        response = client.post("/api/todos", json=request_data)

        # Assert
        assert response.status_code == 201
        data = response.json()["data"]
        assert data["title"] == "買い物に行く"

    def test_create_todo_タイトル未入力(self):
        """異常系: タイトルが空の場合、422エラー"""
        # Arrange
        invalid_request = {
            "title": "",  # 空文字
        }

        # Act
        response = client.post("/api/todos", json=invalid_request)

        # Assert
        assert response.status_code == 422

    @pytest.mark.parametrize(
        "title,expected_status",
        [
            ("有効なタイトル", 201),
            ("", 422),  # 空文字
            ("a" * 101, 422),  # 101文字（上限超過）
        ],
    )
    def test_create_todo_タイトルバリデーション(
        self, mock_todo_service, title, expected_status
    ):
        """パラメトリックテスト: タイトルのバリデーション"""
        # Arrange
        request_data = {"title": title}

        if expected_status == 201:
            mock_todo_service.return_value.create.return_value = {
                "id": "123",
                "title": title,
                "completed": False,
            }

        # Act
        response = client.post("/api/todos", json=request_data)

        # Assert
        assert response.status_code == expected_status
```

### テスト実行

```bash
# 全テスト実行
pytest

# カバレッジ
pytest --cov=app

# 詳細表示
pytest -v

# 特定のファイル
pytest tests/test_todos.py
```

---

## 🧪 テスト作成のワークフロー

### AIにテストを依頼する際のプロンプト例

```
[ファイル名] のテストを書いて。

テスト対象:
- 関数/コンポーネント: [名前]

テストケース:
- 正常系: [説明]
- 異常系: [説明]
- エッジケース: [説明]

テンプレート:
- templates/tests/[frontend|backend-go|backend-python]/[テンプレート名]

docs/TESTING_GUIDE.md の規約に従って。
```

### 具体例

```
frontend/src/components/TodoItem.tsx のテストを書いて。

テスト対象:
- コンポーネント: TodoItem

テストケース:
- 正常系: Todoが正しく表示される
- 正常系: チェックボックスクリックでonToggleが呼ばれる
- 正常系: 完了済みTodoに打ち消し線が表示される
- 異常系: 必須Propsがない場合エラー

テンプレート:
- templates/tests/frontend/component.test.tsx.template

docs/TESTING_GUIDE.md の規約に従って。
```

---

## 📊 カバレッジ目標

| レイヤー | 目標カバレッジ |
|---------|--------------|
| コンポーネント | 80%以上 |
| カスタムHook | 90%以上 |
| サービス層 | 90%以上 |
| ハンドラー層 | 80%以上 |
| ユーティリティ | 95%以上 |

**注意**: カバレッジは目安です。100%を目指すより、重要な部分を確実にテストすることを優先してください。

---

## 🔧 モック戦略

### モックすべきもの

- **外部API**: `fetch`, `axios`
- **データベース**: リポジトリ層
- **時間**: `Date.now()`, `new Date()`
- **ランダム値**: `Math.random()`, `uuid`

### モックすべきでないもの

- **ビジネスロジック**: 実際のロジックをテスト
- **バリデーション**: 実際のバリデーションをテスト
- **軽量なユーティリティ**: モックより実行する方が簡単

---

## 🎯 Todo アプリ固有のテストケース

### ユーザー登録

- ✅ 有効な情報で登録成功
- ❌ 既に登録済みのメールアドレス
- ❌ パスワードが8文字未満
- ❌ メールアドレス形式が不正

### ログイン

- ✅ 正しい認証情報でログイン成功
- ❌ 間違ったパスワード
- ❌ 存在しないメールアドレス

### Todo作成

- ✅ 有効なデータで作成成功
- ❌ タイトル未入力
- ❌ タイトルが100文字超過
- ❌ 説明が500文字超過

### Todo完了トグル

- ✅ 未完了→完了に切り替え成功
- ✅ 完了→未完了に切り替え成功
- ❌ 存在しないTodo
- ❌ 他ユーザーのTodo（権限エラー）

---

## 📝 テストドキュメント規約

### テストファイルのコメント

```typescript
/**
 * [ComponentName]のテスト
 *
 * テスト観点:
 * - レンダリング: コンポーネントが正しく表示されるか
 * - イベント: ユーザー操作が正しく動作するか
 * - Props: Propsが正しく反映されるか
 */
```

### テストケースのコメント

```typescript
it('チェックボックスをクリックするとonToggleが呼ばれる', () => {
  // Arrange（準備）: テスト対象の準備
  // Act（実行）: テスト対象を実行
  // Assert（検証）: 期待結果を検証
});
```

---

## 🚀 CI/CDでのテスト実行

### GitHub Actions 設定例

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  test-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 20
      - run: cd frontend && pnpm install
      - run: cd frontend && pnpm test:coverage

  test-backend-go:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-go@v4
        with:
          go-version: '1.21'
      - run: cd backend-go && go test -cover ./...

  test-backend-python:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: cd backend-python && pip install -r requirements.txt
      - run: cd backend-python && pytest --cov=app
```

---

## 更新履歴

| 日付 | 変更内容 | 変更者 |
|------|---------|--------|
| 2025-12-06 | 初版作成 | AI Template Setup |