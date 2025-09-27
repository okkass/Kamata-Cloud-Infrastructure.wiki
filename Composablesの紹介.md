## `useResourceList.ts`
**役割**: リソースの一覧配列を取得。

**使い方**: ページの`<script setup>`トップレベルで呼び出し、変換された`data`を`v-for`で描写。

```vue
<!-- pages/<object>/index.vue -->
<template>
  <div v-if="pending">読み込み中...</div>
  <ul v-else>
     <!--- 2. 受け取った`instanceTypes`を`v-for`で展開。 --->
    <li v-for="item in instanceTypes" :key="item.id">{{ item.name }}</li>
  </ul>
</template>

<script setup lang="ts">
const { 
  data: instanceTypes, // 1. データを`instanceTypes`として受け取っている
  pending, // 読み込み中を知らせてくれるかた。これが`True`なら読み込み中
  error, // なんかエラーがあったらかえって来る
  refresh // データの再取得をするために必要
} = useResourceList<ModelInstanceTypeDTO>("instance-types");　// 取得先の型を定義。""の中に取得先のobject名(APIのエンドポイント) 例:インスタンスタイプ -> `instance-types`
</script>
```

---

## `useResourceCreate.ts`
**役割**: `$fetch`を使い、リソースの新規作成をする。

**使い方**: `MoInstanceTypeCreate.vue`などの新規作成モーダル内で呼び出す。フォームの送信イベントをトリガーに`executeCreate`を実行し、親には`@success`イベントを通知する。

```vue
<!-- components/MoInstanceTypeCreate.vue(仮) -->
<script setup lang="ts">
// 一個目がフォームの型、二個目がレスポンスで帰ってくるデータの型を指定。''の中に取得先のobject名(APIのエンドポイント) 例:インスタンスタイプ -> `instance-types`
const { executeCreate, // 実行用のやつ
        isCreating // 複数回ボタンが押されないように返されたやつ。:disabled="isCreating"をボタンに追加して無効化する。
} = useResourceCreate<InstanceTypeCreateRequestDTO, ModelInstanceTypeDTO>('instance-types'); 
const emit = defineEmits(['close', 'success']);

// フォームの型を指定。これにデータを入れていく
const form = ref<InstanceTypeCreateRequestDTO>({
   // ...data
});


const handleSubmit = async () => {
  const result = await executeCreate(form.value); // ここでフォームのデータをPayloadに入れている
  if (result.success) {
    // 成功したら、親に@successイベントで通知し、自身で成功を通知
    useToast().addToast({
      type: "success",
      message: "インスタンスタイプが作成されました",
    });
    emit("success");
  } else {
    // 失敗したら、このモーダル自身がエラーを通知
    addToast({
      type: "error",
      message: "インスタンスタイプの作成に失敗しました。",
      details: result.error?.message,
    });
  }
};
</script>
```

---

## `useResourceUpdate.ts`
**役割**: `$fetch`を使い、リソースの更新をする。

**使い方**: `MoInstanceTypeEdit.vue`のようなモーダル内部で呼び出す。フォームの送信イベントをトリガーに`executeEdit`を実行し、親には`@success`イベントを通知する。

```vue
<!-- components/MoInstanceTypeEdit.vue -->
<script setup lang="ts">
const props = defineProps({ instanceTypeData: {
    type: Object as PropType<ModelInstanceTypeDTO | null>, // Propsで親からデータを取得。ここでも型を定義
    default: null,
  },
});
const { executeUpdate, isUpdating } = useResourceUpdate<InstanceTypeUpdateRequestDTO, ModelInstanceTypeDTO>("instance-types");　// Createと同じく
const emit = defineEmits(['close', 'success']);

const formData = ref<InstanceTypeUpdateRequestDTO | null>(null);

// props.instanceTypeDataが変更されたら、フォームのデータを更新する
watch(
  () => props.instanceTypeData,
  (newData) => {
    if (newData) {
      // スプレッド構文でオブジェクトをコピーし、リアクティブな関連を切る
      formData.value = { ...newData };
    } else {
      formData.value = null;
    }
  },
  { immediate: true }
); // immediate: trueでコンポーネント初期化時にも実行

const handleSubmit = async () => {
  if (!props.instanceTypeData || !formData.value) return; //データがそろっていなければ返す

  const result = await executeUpdate(props.instanceTypeData.id, formData.value); // idとフォームデータを`Payload`にセット

// 先ほどと同じ
  if (result.success) {
    toast.addToast({
      type: "success",
      message: `'${result.data?.name}' の更新に成功しました。`,
    });
    emit("success");
  } else {
    toast.addToast({
      type: "error",
      message: "更新に失敗しました。",
      details: result.error?.message,
    });
  }};
</script>
```

---

## `useResourceDelete.ts`
**役割**: リソースの削除を行う

**使い方**: 通常は`usePageActions.ts`から呼び出される

```typescript
// composables/usePageActions.ts
const { executeDelete, isDeleting } = useResourceDelete('items');

const handleDelete = async () => {
  if (!targetForDeletion.value) return;
  const result = await executeDelete(targetForDeletion.value.id);
  if (result.success) {
    // ... 成功時のToast通知と一覧更新
  } else {
    // ... 失敗時のToast通知
  }
};
```

---

## `useModal.ts` / `useToast.ts`
**役割**: それぞれモーダルとToastの表示状態を管理する、グローバルな状態管理を行います。アプリケーションのどこからでも呼び出して、モーダルを開いたり、通知を表示したりできます。

---

## `usePageActions.ts`
**役割**: ダッシュボードページで発生する定型的なUIフロー（行アクション、モーダルの成功/キャンセル処理など）を管理する

**使い方**: ダッシュボードページの`<script setup>`で一度だけ呼び出し、必要な関数と状態を分割代入で受け取ります。refresh関数を渡すのがポイントです。

```vue
<!-- pages/instance-type/index.vue -->
<script setup lang="ts">
const { data: items, refresh } = useResourceList<ModelInstanceTypeDTO>('');

const {
// あんまり知らなくていいお友達たち。名前の通りそれぞれ役割があります。
  activeModal, openModal, closeModal,
  targetForDeletion, targetForEditing, isDeleting,
  handleRowAction, handleDelete, handleSuccess, cancelAction,
} = usePageActions<ModelInstanceTypeDTO>({
  resourceName: "instance-types",
  resourceLabel: "インスタンスタイプ",
  refresh,
});

// onHeaderActionなど、このページ固有のアクションはここに記述
const onHeaderAction = (action: string) => {
  if (action === 'create') {
    openModal('create-instance-types');
  }
};
</script>
```