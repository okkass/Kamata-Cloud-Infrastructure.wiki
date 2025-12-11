## ルーティング機能

* api/下のディレクトリにおいたファイルやディレクトリが、そのままurlになる
* ファイル名`index.method.ts`はそのディレクトリ名にアクセスしたときに使われる
* リクエストメソッドをファイル名につけて、どのメソッドに応対するのか明確にできる`index.post.ts`
* [id]ディレクトリやファイル名にすることで、コード内で変数として取得できる

### 例

ここでは、`localhost:3030`でサーバーにアクセスできるものとする

#### /api/index.get.ts

```typescript
export default defineEventHandler(() => {
  return { message: "POKA!" };
});

```

結果
`curl localhost:3030/api`
```bash
{
  "message": "POKA!"
}
```

#### /api/poka/[id].get.ts
```typescript
export default defineEventHandler((event) => {
  const id = event.context.params?.id;
  return { message: `POKA! Your ID is ${id}` };
});
```
結果
`curl localhost:3030/api/poka/pokaid`
```bash
{
  "message": "POKA! Your ID is pokaid"
}
```
