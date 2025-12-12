# Mock API - Service レイヤー設計ガイド

## 概要

このドキュメントでは、Mock API における Service レイヤーの責務、設計パターン、使用方法について説明します。

## アーキテクチャ概要

```
API エンドポイント (Nitro)
    ↓
バリデーション層 (validate.ts + Zod schemas)
    ↓
Service 層 (ビジネスロジック)
    ↓
データ層 (インメモリデータ)
```

## Service レイヤーの責務

Service レイヤーは以下の責務を持ちます：

### 1. ビジネスロジックの実装

- リソースの CRUD 操作
- ドメイン固有のロジック（例：バックアップの復元）
- データの整合性チェック

### 2. エラーハンドリング

- 例外のキャッチと `ServiceResult` への変換
- 適切な HTTP ステータスコードの設定
- エラーメッセージの生成

### 3. データアクセスの抽象化

- データストア（インメモリ配列）への直接アクセスのカプセル化
- データの取得・作成・更新・削除

## `ServiceResult` 型

すべての Service メソッドは `ServiceResult<T>` 型を返します。これは成功またはエラーを表す判別可能なユニオン型です。

```typescript
// mock/services/common.ts で定義
export interface SuccessResult<T> {
  success: true;
  data: T;
  status?: number; // HTTP ステータスコード（省略時は API 層でデフォルト設定）
}

export interface ErrorResult {
  success: false;
  error: ErrorResponse; // { type: string, detail: string, status: number }
  status?: number;
}

export type ServiceResult<T> = SuccessResult<T> | ErrorResult;
```

## Service の実装パターン

### 基本構造

```typescript
// services/backupService.ts を参考

// 1. データストアの初期化
let backups: Array<BackupResponse> | null = null;

export const initBackups = (): Array<BackupResponse> => {
  // 初期データを返す
};

const getBackups = (): Array<BackupResponse> => {
  if (!backups) {
    backups = initBackups();
  }
  return backups;
};

// 2. 内部ヘルパー関数（プライベート）
const getBackupById = (id: string): BackupResponse | undefined => {
  return getBackups().find((backup) => backup.id === id);
};

// 3. Service メソッド（エクスポート）
const list = (): ServiceResult<Array<BackupResponse>> => {
  return { success: true, data: getBackups() };
};

const get = (id: string): ServiceResult<BackupResponse> => {
  const backup = getBackupById(id);
  if (!backup) {
    return {
      success: false,
      error: create404Error("Backup not found"),
      status: 404,
    };
  }
  return { success: true, data: backup };
};

// 4. エクスポート
export const backupService = {
  list,
  get,
  create,
  update,
  remove,
  restore,
};
```

### エラーハンドリングパターン

#### パターン 1: 単純な存在チェック

```typescript
const get = (id: string): ServiceResult<BackupResponse> => {
  const backup = getBackupById(id);
  if (!backup) {
    return {
      success: false,
      error: create404Error("Backup not found"),
      status: 404,
    };
  }
  return { success: true, data: backup };
};
```

#### パターン 2: 例外ベースのエラーハンドリング

```typescript
// カスタム例外クラスの定義
export class StorageNotFoundError extends Error {}
export class VirtualMachineNotFoundError extends Error {}

const create = (backup: BackupCreateRequest): ServiceResult<BackupResponse> => {
  try {
    const newBackup = addBackup(backup);
    if (!newBackup) {
      return {
        success: false,
        error: create500Error("Failed to create backup"),
        status: 500,
      };
    }
    return { success: true, data: newBackup, status: 201 };
  } catch (error) {
    if (error instanceof StorageNotFoundError) {
      return {
        success: false,
        error: create400Error("Target storage not found"),
        status: 400,
      };
    }
    if (error instanceof VirtualMachineNotFoundError) {
      return {
        success: false,
        error: create400Error("Target virtual machine not found"),
        status: 400,
      };
    }
    return {
      success: false,
      error: create500Error("Failed to create backup"),
      status: 500,
    };
  }
};
```

## API エンドポイントでの使用方法

### 基本的な流れ

1. **パスパラメータ/クエリパラメータのバリデーション**
2. **リクエストボディのバリデーション**（POST/PUT/PATCH の場合）
3. **Service メソッドの呼び出し**
4. **レスポンスステータスの設定**
5. **データまたはエラーの返却**

### 実装例

#### GET リスト取得

```typescript
// api/backups/index.get.ts
import { backupService } from "../../services/backupService";

export default defineEventHandler(async (event) => {
  // サービス呼び出し
  const result = backupService.list();

  // ステータス設定
  setResponseStatus(event, result.status ?? (result.success ? 200 : 500));

  // 結果返却
  if (!result.success) {
    return result.error;
  }
  return result.data;
});
```

#### GET 単一リソース取得

```typescript
// api/backups/[id]/index.get.ts
import { backupService } from "../../../services/backupService";
import { validateUuid } from "@utils/validate";

export default defineEventHandler(async (event) => {
  // 1. パスパラメータのバリデーション
  const id = event.context.params?.id;
  const uuidValidation = validateUuid(id as string);
  if (!uuidValidation.success) {
    setResponseStatus(event, uuidValidation.error.status);
    return uuidValidation.error;
  }

  // 2. サービス呼び出し
  const result = backupService.get(uuidValidation.data);

  // 3. ステータス設定と結果返却
  if (!result.success) {
    setResponseStatus(event, result.status ?? 500);
    return result.error;
  }
  setResponseStatus(event, result.status ?? 200);
  return result.data;
});
```

#### POST リソース作成

```typescript
// api/backups/index.post.ts
import { backupService } from "../../services/backupService";
import { backupCreateSchema } from "@/schemas/backupSchemas";
import { validateBody } from "@utils/validate";
import type { BackupCreateRequest } from "@app/shared/types";

export default defineEventHandler(async (event) => {
  // 1. リクエストボディの読み取り
  const body = await readBody<BackupCreateRequest>(event);

  // 2. バリデーション
  const validateRes = validateBody<BackupCreateRequest>(
    body,
    backupCreateSchema
  );
  if (!validateRes.success) {
    setResponseStatus(event, validateRes.error.status);
    return validateRes.error;
  }

  // 3. サービス呼び出し
  const result = backupService.create(validateRes.data);

  // 4. ステータス設定と結果返却
  if (!result.success) {
    setResponseStatus(event, result.status ?? 500);
    return result.error;
  }
  setResponseStatus(event, result.status ?? 201);
  return result.data;
});
```

#### PUT リソース全体更新

```typescript
// api/backups/[id]/index.put.ts
import { backupService } from "../../../services/backupService";
import { validateUuid, validateBody } from "@utils/validate";
import { backupPutSchema } from "@/schemas/backupSchemas";
import type { BackupPutRequest } from "@app/shared/types";

export default defineEventHandler(async (event) => {
  // 1. パスパラメータのバリデーション
  const id = event.context.params?.id;
  const idRes = validateUuid(id);
  if (!idRes.success) {
    setResponseStatus(event, idRes.error.status);
    return idRes.error;
  }
  const backupId = idRes.data;

  // 2. リクエストボディのバリデーション
  const requestBody = await readBody(event);
  const bodyRes = validateBody<BackupPutRequest>(requestBody, backupPutSchema);
  if (!bodyRes.success) {
    setResponseStatus(event, bodyRes.error.status);
    return bodyRes.error;
  }
  const updateData = bodyRes.data;

  // 3. サービス呼び出し
  const res = backupService.update(backupId, updateData);

  // 4. ステータス設定と結果返却
  if (!res.success) {
    setResponseStatus(event, res.status ?? 500);
    return res.error;
  }
  setResponseStatus(event, res.status ?? 200);
  return res.data;
});
```

**PUT の特徴：**

- リソース全体の置き換えを想定
- 指定されたすべてのフィールドが必須
- スキーマ（`backupPutSchema`）で必須フィールドを定義

#### PATCH リソース部分更新

```typescript
// api/backups/[id]/index.patch.ts
import { backupService } from "../../../services/backupService";
import { validateUuid, validateBody } from "@utils/validate";
import { backupPatchSchema } from "@/schemas/backupSchemas";
import type { BackupPutRequest } from "@app/shared/types";

export default defineEventHandler(async (event) => {
  // 1. パスパラメータのバリデーション
  const id = event.context.params?.id;
  const idRes = validateUuid(id);
  if (!idRes.success) {
    setResponseStatus(event, idRes.error.status);
    return idRes.error;
  }
  const backupId = idRes.data;

  // 2. リクエストボディのバリデーション（部分的な更新を許可）
  const requestBody = await readBody(event);
  const bodyRes = validateBody<BackupPutRequest>(
    requestBody,
    backupPatchSchema
  );
  if (!bodyRes.success) {
    setResponseStatus(event, bodyRes.error.status);
    return bodyRes.error;
  }
  const updateData = bodyRes.data;

  // 3. サービス呼び出し
  const res = backupService.update(backupId, updateData);

  // 4. ステータス設定と結果返却
  if (!res.success) {
    setResponseStatus(event, res.status ?? 500);
    return res.error;
  }
  setResponseStatus(event, res.status ?? 200);
  return res.data;
});
```

**PATCH の特徴：**

- リソースの部分更新を想定
- 指定されたフィールドのみを更新
- スキーマ（`backupPatchSchema`）で全フィールドをオプショナルに定義

**PUT と PATCH の使い分け：**

- PUT：`{ name: "new name", description: "new description" }` → 両方を必須で更新
- PATCH：`{ name: "new name" }` → name だけを更新、description は変更なし

#### DELETE リソース削除

```typescript
// api/backups/[id]/index.delete.ts
import { backupService } from "../../../services/backupService";
import { validateUuid } from "@utils/validate";

export default defineEventHandler(async (event) => {
  // 1. パスパラメータのバリデーション
  const id = event.context.params?.id;
  const idRes = validateUuid(id);
  if (!idRes.success) {
    setResponseStatus(event, idRes.error.status);
    return idRes.error;
  }

  // 2. サービス呼び出し
  const res = backupService.remove(idRes.data);

  // 3. ステータス設定と結果返却
  if (!res.success) {
    setResponseStatus(event, res.status ?? 500);
    return res.error;
  }
  setResponseStatus(event, res.status ?? 200);
  return res.data;
});
```

## バリデーション層

### バリデーションユーティリティ (utils/validate.ts)

Service 層の前段階で、Zod を使用した入力検証を行います。

```typescript
// UUID バリデーション
const uuidValidation = validateUuid(id);
if (!uuidValidation.success) {
  setResponseStatus(event, uuidValidation.error.status);
  return uuidValidation.error;
}

// リクエストボディバリデーション
const validateRes = validateBody<BackupCreateRequest>(body, backupCreateSchema);
if (!validateRes.success) {
  setResponseStatus(event, validateRes.error.status);
  return validateRes.error;
}

// クエリパラメータバリデーション
const queryValidation = validateQuery<QueryParams>(queryParams, querySchema);
```

### Zod スキーマ定義 (schemas/)

```typescript
// schemas/backupSchemas.ts
import { z } from "zod";

export const backupCreateSchema = z.object({
  targetStorageId: z.uuid(),
  targetVirtualMachineId: z.uuid(),
  name: z.string().min(1).max(255),
  description: z.string().max(1024).optional(),
});

export const backupPutSchema = z.object({
  name: z.string().min(1).max(255),
  description: z.string().max(1024).optional(),
});

export const backupPatchSchema = z.object({
  name: z.string().min(1).max(255).optional(),
  description: z.string().max(1024).optional(),
});
```

## エラーレスポンスヘルパー

utils/errors.ts にて定義されたヘルパー関数を使用します：

```typescript
import { create400Error, create404Error, create500Error } from "@utils/errors";

// 400 Bad Request
return {
  success: false,
  error: create400Error("Invalid input"),
  status: 400,
};

// 404 Not Found
return {
  success: false,
  error: create404Error("Resource not found"),
  status: 404,
};

// 500 Internal Server Error
return {
  success: false,
  error: create500Error("Internal server error"),
  status: 500,
};
```

## ベストプラクティス

### 1. Service メソッドは常に ServiceResult を返す

- 例外を Service 層で処理し、ServiceResult に変換する
- API 層では例外を投げない

### 2. バリデーションは API 層で実施

- Service 層に渡される前に入力を検証
- Service 層は型安全な引数を受け取る前提

### 3. HTTP ステータスコードは Service が決定

- ServiceResult の status プロパティで指定
- API 層はその値を尊重する

### 4. データアクセスロジックはヘルパー関数で分離

- getBackupById、addBackup などの内部関数
- Service メソッドはこれらを組み合わせる

### 5. 一貫したエラーハンドリングパターン

- 存在チェック：if 文で直接処理
- 複雑なエラー：try-catch でカスタム例外をキャッチ

### 6. 型安全性の維持

- shared/types の型を使用
- Request/Response 型を明示

## まとめ

Service レイヤーは API エンドポイントとデータ層の間に位置し、以下の責務を担います：

- ✅ ビジネスロジックの実装
- ✅ エラーハンドリングと適切なステータスコードの決定
- ✅ データアクセスの抽象化
- ✅ 型安全な操作の提供

API エンドポイント層は：

- ✅ 入力のバリデーション
- ✅ Service の呼び出し
- ✅ レスポンスの返却

この分離により、テスタビリティが向上し、コードの保守性が高まります。
