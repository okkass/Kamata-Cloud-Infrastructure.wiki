# OpenAPI から Zod スキーマへの変換ガイド

このドキュメントでは、OpenAPI スキーマ定義から Zod バリデーションスキーマを作成する方法を説明します。

## 目次

1. [概要](#概要)
2. [基本的な型の対応](#基本的な型の対応)
3. [具体例：ImageCreateOnly](#具体例imagecreatonly)
4. [よく使うパターン](#よく使うパターン)
5. [バリデーションルール](#バリデーションルール)
6. [実践的なヒント](#実践的なヒント)

## 概要

### OpenAPI とは

OpenAPI (旧 Swagger) は REST API を記述するための標準仕様です。YAML または JSON 形式で API のエンドポイント、リクエスト/レスポンスのスキーマを定義します。

### Zod とは

Zod は TypeScript 用のスキーマ宣言およびバリデーションライブラリです。実行時にデータの型安全性を保証し、型推論により TypeScript の型定義を自動生成できます。

### なぜ変換が必要か

- **型安全性**: OpenAPI 定義から TypeScript の型を生成し、実行時バリデーションを追加
- **一貫性**: API 仕様とアプリケーションコードの型定義を一致させる
- **自動バリデーション**: API リクエスト/レスポンスの妥当性を自動的にチェック

## 基本的な型の対応

### プリミティブ型

| OpenAPI 型 | OpenAPI format | Zod スキーマ | 備考 |
|-----------|---------------|-------------|-----|
| `string` | - | `z.string()` | 基本的な文字列 |
| `string` | `uuid` | `z.string().uuid()` | UUID 形式 |
| `string` | `email` | `z.string().email()` | メールアドレス |
| `string` | `uri` | `z.string().url()` | URL 形式 |
| `string` | `date` | `z.string().date()` | ISO 8601 日付 |
| `string` | `date-time` | `z.string().datetime()` | ISO 8601 日時 |
| `string` | `binary` | `z.instanceof(File)` | ファイルアップロード |
| `number` | - | `z.number()` | 数値（整数・小数） |
| `integer` | - | `z.number().int()` | 整数のみ |
| `boolean` | - | `z.boolean()` | 真偽値 |

### 複合型

| OpenAPI 型 | Zod スキーマ | 例 |
|-----------|-------------|---|
| `array` | `z.array()` | `z.array(z.string())` |
| `object` | `z.object()` | `z.object({ name: z.string() })` |
| `enum` | `z.enum()` | `z.enum(['active', 'inactive'])` |
| `oneOf` | `z.union()` | `z.union([z.string(), z.number()])` |
| `anyOf` | `z.union()` | 同上 |
| `allOf` | `z.intersection()` | `z.intersection(schema1, schema2)` |

## 具体例：ImageCreateOnly

### OpenAPI スキーマ定義

```yaml
type: object
description: イメージ作成時のみ設定可能なプロパティ
properties:
  nodeId:
    type: string
    format: uuid
    description: イメージを作成するノードのID
  file:
    type: string
    format: binary
    description: アップロードするイメージファイル
required:
  - nodeId
  - file
```

### 対応する Zod スキーマ

```typescript
import { z } from 'zod';

/**
 * イメージ作成時のみ設定可能なプロパティ
 */
export const imageCreateOnlySchema = z.object({
  /**
   * イメージを作成するノードのID
   */
  nodeId: z.string().uuid({
    message: 'nodeIdは有効なUUID形式である必要があります'
  }),
  
  /**
   * アップロードするイメージファイル
   */
  file: z.instanceof(File, {
    message: 'fileは有効なFileオブジェクトである必要があります'
  })
});

// 型推論による TypeScript 型の生成
export type ImageCreateOnly = z.infer<typeof imageCreateOnlySchema>;
```

### ステップバイステップ解説

1. **オブジェクトの定義**
   ```typescript
   z.object({ ... })
   ```
   OpenAPI の `type: object` に対応

2. **プロパティの追加**
   ```typescript
   nodeId: z.string().uuid()
   ```
   - `type: string` → `z.string()`
   - `format: uuid` → `.uuid()`

3. **必須フィールドの扱い**
   ```yaml
   required:
     - nodeId
     - file
   ```
   Zod ではデフォルトで全フィールドが必須。オプショナルにする場合は `.optional()` を追加

4. **ファイルアップロードの処理**
   ```typescript
   file: z.instanceof(File)
   ```
   `format: binary` は通常 `File` オブジェクトとして扱う

## よく使うパターン

### オプショナルフィールド

```yaml
# OpenAPI
properties:
  description:
    type: string
```

```typescript
// Zod
description: z.string().optional()
```

### デフォルト値

```yaml
# OpenAPI
properties:
  status:
    type: string
    default: 'active'
```

```typescript
// Zod
status: z.string().default('active')
```

### 配列

```yaml
# OpenAPI
properties:
  tags:
    type: array
    items:
      type: string
```

```typescript
// Zod
tags: z.array(z.string())
```

### ネストされたオブジェクト

```yaml
# OpenAPI
properties:
  metadata:
    type: object
    properties:
      createdAt:
        type: string
        format: date-time
      updatedAt:
        type: string
        format: date-time
```

```typescript
// Zod
metadata: z.object({
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime()
})
```

### enum（列挙型）

```yaml
# OpenAPI
properties:
  status:
    type: string
    enum:
      - active
      - inactive
      - pending
```

```typescript
// Zod
status: z.enum(['active', 'inactive', 'pending'])
```

### 数値の範囲指定

```yaml
# OpenAPI
properties:
  port:
    type: integer
    minimum: 1
    maximum: 65535
```

```typescript
// Zod
port: z.number().int().min(1).max(65535)
```

### 文字列の長さ制限

```yaml
# OpenAPI
properties:
  name:
    type: string
    minLength: 1
    maxLength: 255
```

```typescript
// Zod
name: z.string().min(1).max(255)
```

### パターンマッチ（正規表現）

```yaml
# OpenAPI
properties:
  macAddress:
    type: string
    pattern: '^([0-9A-Fa-f]{2}[:-]){5}([0-9A-Fa-f]{2})$'
```

```typescript
// Zod
macAddress: z.string().regex(
  /^([0-9A-Fa-f]{2}[:-]){5}([0-9A-Fa-f]{2})$/,
  'MACアドレスの形式が正しくありません'
)
```

## バリデーションルール

### カスタムエラーメッセージ

Zod では各バリデーションにカスタムエラーメッセージを設定できます：

```typescript
z.string().uuid({
  message: 'カスタムエラーメッセージ'
})

z.number().min(0, {
  message: '0以上の値を入力してください'
})
```

### refine による複雑なバリデーション

OpenAPI では表現できない複雑なバリデーションも Zod で実装できます：

```typescript
const schema = z.object({
  startDate: z.string().datetime(),
  endDate: z.string().datetime()
}).refine(
  (data) => new Date(data.startDate) < new Date(data.endDate),
  {
    message: '終了日は開始日より後である必要があります',
    path: ['endDate']
  }
);
```

### transform による値の変換

```typescript
// 文字列を数値に変換
z.string().transform((val) => parseInt(val, 10))

// 日付文字列を Date オブジェクトに変換
z.string().datetime().transform((val) => new Date(val))
```

## 実践的なヒント

### 1. スキーマの再利用

共通のスキーマは別ファイルに定義して再利用：

```typescript
// common-schemas.ts
export const uuidSchema = z.string().uuid();
export const timestampSchema = z.string().datetime();

// image-schema.ts
import { uuidSchema } from './common-schemas';

export const imageSchema = z.object({
  id: uuidSchema,
  nodeId: uuidSchema
});
```

### 2. partial と pick の活用

```typescript
// 全フィールドをオプショナルに
const updateSchema = imageCreateOnlySchema.partial();

// 特定のフィールドのみ抽出
const nodeIdOnlySchema = imageCreateOnlySchema.pick({ nodeId: true });
```

### 3. merge によるスキーマの結合

```typescript
const baseSchema = z.object({
  id: z.string().uuid(),
  createdAt: z.string().datetime()
});

const imageSchema = baseSchema.merge(
  z.object({
    name: z.string(),
    size: z.number()
  })
);
```

### 4. 型推論の活用

Zod スキーマから自動的に TypeScript 型を生成：

```typescript
export const schema = z.object({ ... });
export type SchemaType = z.infer<typeof schema>;
```

### 5. エラーハンドリング

```typescript
const result = schema.safeParse(data);

if (!result.success) {
  console.error(result.error.errors);
  // エラー処理
} else {
  // result.data は型安全
  console.log(result.data);
}
```

### 6. FormData の扱い

ファイルアップロードを含む場合：

```typescript
const formDataSchema = z.object({
  nodeId: z.string().uuid(),
  file: z.instanceof(File)
});

// FormData から変換
const formData = new FormData();
formData.append('nodeId', nodeId);
formData.append('file', file);

const data = {
  nodeId: formData.get('nodeId') as string,
  file: formData.get('file') as File
};

const result = formDataSchema.safeParse(data);
```

## まとめ

OpenAPI スキーマから Zod スキーマへの変換は、以下の手順で行います：

1. **型の対応を確認**: OpenAPI の型と format を Zod の型に変換
2. **オブジェクト構造を定義**: `z.object()` でプロパティを定義
3. **バリデーションを追加**: min/max、regex などの制約を追加
4. **必須/オプショナルを設定**: デフォルトは必須、オプショナルは `.optional()`
5. **カスタムエラーメッセージを設定**: ユーザーフレンドリーなメッセージを追加
6. **型推論を活用**: `z.infer<typeof schema>` で TypeScript 型を生成

この方法により、API 仕様とアプリケーションコードの型定義を一致させ、型安全性と実行時バリデーションを両立できます。
