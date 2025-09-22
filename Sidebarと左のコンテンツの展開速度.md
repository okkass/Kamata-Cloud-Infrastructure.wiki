`srcs/app/componentssrcs/app/components/Sidever.vue/Sidever.vue`の`50行から55行目`にあるこの部分。一番上の`duration`をいじるとサイドバーの展開時間が変わる。(ms)
下のほうにある`duration`をいじると閉じる速度が変わる。（ms）

```javascript
    enter-active-class="transition-transform duration-650 ease-out"
    enter-from-class="-translate-x-full"
    enter-to-class="translate-x-0"
    leave-active-class="transition-transform duration-200 ease-in"
    leave-from-class="translate-x-0"
    leave-to-class="-translate-x-full"
```

`srcs/app/components/Sidever.vue`の`102行から107行目`はサイドバー内のコンテンツの動きの速度。

```javascript
          enter-active-class="transition-all duration-50 ease-out"
          enter-from-class="transform -translate-y-2 opacity-0 max-h-0"
          enter-to-class="transform translate-y-0 opacity-100 max-h-screen"
          leave-active-class="transition-all duration-50 ease-in"
          leave-from-class="transform translate-y-0 opacity-100 max-h-screen"
          leave-to-class="transform -translate-y-2 opacity-0 max-h-0"
```

`srcs/app/layouts/default.vue`の`6行目`にある`duration`を変えると左のコンテンツのずれる速度が変わる（多分）（ms）

```javascript
      class="flex-1 p-8 transition-all duration-300"
```

それ以外のpathとかわかりません；；誰か教えてぽよ