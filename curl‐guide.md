# curlコマンドの使い方ガイド

## 基本的な構文

```bash
curl [オプション] <URL>
```

## JSONリクエストを投げる方法（-H オプション）

`-H`（または `--header`）オプションを使用して、リクエストヘッダーを指定します。

### Content-Typeヘッダーの設定

```bash
curl -H "Content-Type: application/json" https://api.example.com/endpoint
```

### 複数のヘッダーを指定

```bash
curl -H "Content-Type: application/json" \
     -H "Authorization: Bearer YOUR_TOKEN" \
     https://api.example.com/endpoint
```

## ボディを指定する方法（-d オプション）

`-d`（または `--data`）オプションを使用してリクエストボディを指定します。

### JSONボディの指定

```bash
curl -H "Content-Type: application/json" \
     -d '{"name": "John", "age": 30}' \
     https://api.example.com/users
```

### 複数行のJSONボディ

```bash
curl -H "Content-Type: application/json" \
     -d '{
       "name": "John",
       "email": "john@example.com",
       "role": "admin"
     }' \
     https://api.example.com/users
```

### フォームデータの指定

```bash
curl -d "name=John&age=30" \
     https://api.example.com/users
```

**注:** `-d`を指定するとデフォルトで`POST`メソッドが使用されます。

## HTTPメソッドを指定する方法（-X オプション）

`-X`（または `--request`）オプションを使用してHTTPメソッドを明示的に指定します。

### GET リクエスト

```bash
curl -X GET https://api.example.com/users
```

### POST リクエスト

```bash
curl -X POST \
     -H "Content-Type: application/json" \
     -d '{"name": "John"}' \
     https://api.example.com/users
```

### PUT リクエスト（更新）

```bash
curl -X PUT \
     -H "Content-Type: application/json" \
     -d '{"name": "Jane"}' \
     https://api.example.com/users/1
```

### PATCH リクエスト（部分更新）

```bash
curl -X PATCH \
     -H "Content-Type: application/json" \
     -d '{"age": 31}' \
     https://api.example.com/users/1
```

### DELETE リクエスト

```bash
curl -X DELETE https://api.example.com/users/1
```

## ファイルをボディに指定する方法

### JSONファイルからボディを読み込む

`@`記号を使用してファイルを指定します。

```bash
curl -H "Content-Type: application/json" \
     -d @request.json \
     https://api.example.com/users
```

**request.json:**
```json
{
  "name": "John",
  "email": "john@example.com",
  "age": 30
}
```

### フォームファイル（マルチパート）

```bash
curl -F "file=@/path/to/file.jpg" \
     https://api.example.com/upload
```

### テキストファイルのアップロード

```bash
curl -H "Content-Type: text/plain" \
     -d @document.txt \
     https://api.example.com/documents
```

## APIドキュメントからcurlコマンドを組み立てる方法

### APIドキュメントの典型的な記述例

```
GET /api/v1/users/{userId}

パラメータ:
  - userId (path): ユーザーID

ヘッダー:
  - Authorization: Bearer トークン
  - Content-Type: application/json

レスポンス:
  {
    "id": 1,
    "name": "John",
    "email": "john@example.com"
  }
```

### 対応するcurlコマンド

```bash
curl -X GET \
     -H "Authorization: Bearer YOUR_TOKEN" \
     -H "Content-Type: application/json" \
     https://api.example.com/api/v1/users/1
```

### 別の例：POST リクエスト

```
POST /api/v1/users

ボディ:
  {
    "name": string,
    "email": string,
    "age": number
  }

ヘッダー:
  - Content-Type: application/json
  - Authorization: Bearer トークン

レスポンス:
  {
    "id": 1,
    "name": "John",
    "email": "john@example.com",
    "createdAt": "2024-01-01T00:00:00Z"
  }
```

### 対応するcurlコマンド

```bash
curl -X POST \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer YOUR_TOKEN" \
     -d '{
       "name": "John",
       "email": "john@example.com",
       "age": 30
     }' \
     https://api.example.com/api/v1/users
```

## 実践的な使用例

### 認証付きのAPI呼び出し

```bash
curl -X GET \
     -H "Authorization: Bearer eyJhbGc..." \
     https://api.example.com/api/v1/profile
```

### リクエスト/レスポンスの詳細を表示

```bash
curl -v -X POST \
     -H "Content-Type: application/json" \
     -d '{"name": "John"}' \
     https://api.example.com/users
```

### レスポンスをファイルに保存

```bash
curl -X GET \
     https://api.example.com/users > users.json
```

### リクエスト/レスポンスヘッダーのみを表示

```bash
curl -i -X GET \
     https://api.example.com/users
```

### 特定のステータスコードでの終了

```bash
curl -f -X GET \
     https://api.example.com/users
```

（4xx、5xxで終了コード1を返す）

## よく使うオプション一覧

| オプション | 説明 |
|-----------|------|
| `-X` | HTTPメソッドを指定 |
| `-H` | リクエストヘッダーを指定 |
| `-d` | リクエストボディを指定 |
| `-i` | レスポンスヘッダーを表示 |
| `-I` | レスポンスヘッダーのみを表示 |
| `-v` | 詳細情報を表示（デバッグ用） |
| `-o` | レスポンスをファイルに保存 |
| `-O` | 元のファイル名で保存 |
| `-L` | リダイレクトを追従 |
| `-b` | Cookieを設定 |
| `-u` | Basic認証を使用 |
| `-F` | マルチパートフォームを送信 |

## まとめ

curlコマンドの基本パターン：

```bash
curl -X <METHOD> \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer <TOKEN>" \
     -d '<JSON_BODY_OR_@FILE>' \
     https://api.example.com/endpoint
```
