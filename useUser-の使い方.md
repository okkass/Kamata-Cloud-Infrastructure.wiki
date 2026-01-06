# useUser の使い方

## 概要
- `useUser` は Nuxt の `useState` を利用して、ログイン中ユーザーの権限情報をアプリ全体で共有するコンポーザブルです。
- 取得済みのユーザー情報がある場合は再フェッチを抑制し、同一タブ内での再利用を前提にしています。
- 取得に失敗した場合は `user` を `null` に戻し、判定用の算出プロパティ (`isAdmin` など) はすべて `false` を返します。

## 基本の使い方
```ts
// 例: ページ/レイアウトの <script setup> 内
const {
  user,
  fetchUser,
  isAdmin,
  isImageAdmin,
  isInstanceTypeAdmin,
  isNetworkAdmin,
  isNodeAdmin,
  isSecurityGroupAdmin,
  isVirtualMachineAdmin,
} = useUser();

// 初回マウント時にユーザー情報を取得
onMounted(fetchUser);
```

### 判定結果の利用例
```vue
<template>
  <div>
    <p v-if="user">{{ user.id }} でログイン中</p>
    <p v-else>未ログイン</p>

    <button v-if="isAdmin" class="btn-primary">管理者メニュー</button>
    <button v-if="isImageAdmin" class="btn-secondary">イメージ管理</button>
  </div>
</template>
```

## 動作のポイント
- フェッチは一度だけ: `user` がすでに埋まっている場合、`fetchUser` は早期リターンします。再取得したい場合は `user.value = null` にしてから `fetchUser()` を呼び出してください。
- API コール: `useFetch("users/me", { $fetch: useNuxtApp().$apiFetch })` 経由で取得します。プロジェクト標準の API 呼び出し経路を利用しているため、追加の設定は不要です。
- 権限フラグ: `isAdmin` などの算出プロパティは `true/false` を返し、`user` が `null` の間はすべて `false` になります。

## よくある利用場所
- ルートレイアウトで `fetchUser` を実行し、全ページで同じユーザー情報を共有する
- 各ページやコンポーネントで必要な権限フラグのみ参照し、表示制御や操作制御に使う
