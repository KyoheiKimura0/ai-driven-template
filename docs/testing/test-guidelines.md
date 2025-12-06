# テスト方針

## フレームワーク
- **テストフレームワーク**: Vitest (v1.x)
- **テストライブラリ**: @testing-library/react (フロントエンド)
- **モックサーバー**: msw (Mock Service Worker)

## ファイル命名規則
- テストファイル: `*.test.ts` または `*.test.tsx`
- 実装ファイルの同階層に配置すること

```
src/
  components/
    Button.tsx
    Button.test.tsx  ← 同じディレクトリに配置
  utils/
    formatDate.ts
    formatDate.test.ts  ← 同じディレクトリに配置
```

## テストの構造 (AAAパターン)

すべてのテストは以下のコメントで区切って記述すること:

```typescript
describe('テスト対象', () => {
  it('テストケース', () => {
    // Arrange (準備)
    // - テストデータの準備
    // - モックの設定
    // - 初期状態の構築

    // Act (実行)
    // - テスト対象の関数/コンポーネントを実行

    // Assert (検証)
    // - 期待される結果を検証
  });
});
```

### 良い例
```typescript
it('ユーザー名を表示する', () => {
  // Arrange
  const user = { name: 'テスト太郎', email: 'test@example.com' };

  // Act
  render(<UserCard user={user} />);

  // Assert
  expect(screen.getByText('テスト太郎')).toBeInTheDocument();
});
```

## モックのルール

### 外部API呼び出し
- **必ずモックすること**（mswを使用）
- 実際のAPIエンドポイントへのリクエストは行わない

```typescript
// Arrange
server.use(
  http.get('/api/users', () => {
    return HttpResponse.json({ users: [...] });
  })
);

// Act
const result = await fetchUsers();

// Assert
expect(result).toEqual([...]);
```

### データベース
- **DB接続は行わない**
- インメモリリポジトリを使用すること
- テストごとに状態をリセットすること

```typescript
// インメモリリポジトリの例
const mockUserRepository = {
  findById: vi.fn(),
  save: vi.fn(),
  delete: vi.fn(),
};

beforeEach(() => {
  vi.clearAllMocks();
});
```

### モック対象の判断基準
以下は必ずモックすること:
- 外部APIへのHTTPリクエスト
- データベースアクセス
- ファイルシステム操作
- 日付・時刻（不確定な値）
- 乱数生成

## テストカバレッジ

### 目標カバレッジ
- **全体**: 80%以上
- **重要なビジネスロジック**: 100%

### カバレッジ対象外
以下はカバレッジ対象外としてもよい:
- 型定義ファイル（`*.d.ts`）
- 設定ファイル
- テストファイル自体

## 実行コマンド

```bash
# 単体テスト実行
npm run test

# ウォッチモード（開発中）
npm run test:watch

# カバレッジ確認
npm run coverage

# 特定のファイルのみテスト
npm run test -- Button.test.tsx
```

## テストの種類

### 1. 単体テスト (Unit Test)
- 個々の関数・コンポーネントをテスト
- 依存関係はモック化
- 高速に実行できること

### 2. 統合テスト (Integration Test)
- 複数のモジュールの連携をテスト
- 一部の依存関係は実際のものを使用
- APIとの通信はモック

### 3. E2Eテスト (End-to-End Test)
- ユーザーの実際の操作フローをテスト
- 別ファイル（`e2e-guidelines.md`）を参照

## ベストプラクティス

### DO（推奨）
- ✅ テストケース名は日本語で具体的に書く
- ✅ 1つのテストケースで1つの観点のみをテストする
- ✅ テストデータは意味のある値を使う（`user1` ではなく `テスト太郎`）
- ✅ エラーケースもテストする
- ✅ エッジケース（空配列、null、undefined等）をテストする

### DON'T（非推奨）
- ❌ 実装の詳細をテストしない（内部の状態変数など）
- ❌ テストケース間で状態を共有しない
- ❌ 複数の観点を1つのテストに詰め込まない
- ❌ `setTimeout` や `sleep` に依存しない（`waitFor` を使う）

## トラブルシューティング

### テストが不安定（Flaky）な場合
1. 非同期処理の待機を確認（`waitFor` を使用）
2. モックが正しくリセットされているか確認（`beforeEach` でクリア）
3. テスト実行順序に依存していないか確認

### テストが遅い場合
1. 不要な `waitFor` のタイムアウトを削減
2. 重複したセットアップ処理を `beforeEach` に移動
3. モックの範囲を見直す

## 参考リソース
- [Vitest 公式ドキュメント](https://vitest.dev/)
- [Testing Library 公式ドキュメント](https://testing-library.com/)
- [MSW 公式ドキュメント](https://mswjs.io/)
