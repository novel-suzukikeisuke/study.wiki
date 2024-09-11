## layouts
- どのページにも適用される外観を構成するパーツ(header, footer, sidebarなど)、を配置することでpagesに反映することができる
- 設定無しで自動的に読み込ませるためには`layouts/default.vue`とする
- 読み込ませたくない場合は`definePageMeta({ layout: false })`とする
### レイアウトファイルでページファイルを読み込む方法
```
<template>
  <div>
    <slot /> // pages配下のファイルを表示する
  </div>
</template>
```
###  ページファイルから指定する方法
```
<script setup>
definePageMeta({ layout: 'foo' })
</script>
```
#### app.vue がある場合は NuxtLayout を追加
```
<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
```

## middleware

##plugins
##services
##types
##utils