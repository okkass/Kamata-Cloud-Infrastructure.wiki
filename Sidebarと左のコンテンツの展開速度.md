`srcs/app/components/Sidever.vue`の`50行から55行目`にあるこの部分。一番上の`duration`をいじるとサイドバーの展開時間が変わる。(ms)

```javascript
    enter-active-class="transition-transform duration-650 ease-out"
    enter-from-class="-translate-x-full"
    enter-to-class="translate-x-0"
    leave-active-class="transition-transform duration-200 ease-in"
    leave-from-class="translate-x-0"
    leave-to-class="-translate-x-full"
```

`srcs/app/layouts/default.vue`の`6行目`にある`duration`を変えると左のコンテンツのずれる速度が変わる（多分）（ms）

```javascript
      class="flex-1 p-8 transition-all duration-300"
```

それ以外のpathとかわかりません；；誰か教えてぽよ