## コマンドを
```
$ npx create-nuxt-app ＜you-project-name＞
```

## 質問に回答
```
? Project name                  => エンター
? Project description           => エンター
? Use a custom server framework => none
? Choose features to install    => Progressive Web App (PWA) Support
? Use a custom UI framework     => ●vuetify
? Use a custom test framework   => none
? Choose rendering mode         => Universal
? Author name                   => エンター
? Choose a package manager      => npm
```

## 構築が完了すると起動の仕方が表示されるので、実行してみる
```
$ cd ＜you-project-name＞
$ npm run dev
```

## `http://localhost:3000/`に接続して以下の画面が表示されればOK、`conlrol+c`でサーバを停止する


## テンプレートと作られた不要なファイルを削除する
```
$ rm components/Logo.vue components/VuetifyLogo.vue layouts/defau
lt.vue pages/index.vue pages/inspire.vue
```

[Free Nuxt.js Tutorial](https://medium.com/vue-mastery/free-nuxt-js-tutorial-creating-an-app-1a531bc6045)
![](https://cdn-images-1.medium.com/max/800/0*OoR8J9bswCpE6WWU.jpg)

layouts/default.vue
```vue
<template>
  <div id="app">
    <nuxt />
  </div>
</template>
```

pages/index.vue
```vue
<template>
  <div>
    Index
  </div>
</template>
```

pages/page1.vue
```vue
<template>
  <div>
    Page1
  </div>
</template>
```

pages/page2/index.vue
```vue
<template>
  <div>
    Page2
  </div>
</template>
```