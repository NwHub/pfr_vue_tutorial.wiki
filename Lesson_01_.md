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

## 画面を作ってみよう
`layouts/default.vue`、`pages/index.vue`、`pages/page1.vue`、`pages/page2/index.vue`を作ります。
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

`npm run dev`でサーバーを起動してアクセスしてみましょう。 
`pages/page1.vue`、`pages/page2/index.vue`のどちらでもルーティングされることを確認してください。 
* http://localhost:3000/
* http://localhost:3000/page1
* http://localhost:3000/page2

## ナビゲーションバーを作ろう
毎回URLで遷移するのも大変なので、ナビゲーションバーを作りましょう。  
まず、`components`に`NavBar.vue`を追加します。

components\NavBar.vue
```vue
<template>
  <div>
    <nuxt-link to="/">Vue.js + Nuxt.js Tutorial</nuxt-link>
    <nuxt-link to="/">Index</nuxt-link>&nbsp;|
    <nuxt-link to="/page1">Page1</nuxt-link>&nbsp;|
    <nuxt-link to="/page2">Page2</nuxt-link>
  </div>
</template>
```

次に`layouts/default.vue`を修正し、`NavBar.vue`と紐付けを行います。
layouts/default.vue
```vue
<template>
  <div id="app">
    <nav-bar/>
    <nuxt />
  </div>
</template>
<script>
  import NavBar from "~/components/NavBar.vue";
  export default {
    components: {
      NavBar
    }
  }
</script>
```

さあ、画面を確認しましょう！
ナビゲーションバーで遷移ができればOKです！

サーバーを再起動しなくても、変更が反映されたことに気づいたでしょうか？
基本的に立上げっぱなしで開発ができます、便利ですね。