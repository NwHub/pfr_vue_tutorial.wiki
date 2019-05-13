## 環境構築
まず、[環境構築](https://github.com/NwHub/pfr-document/wiki)の`共通`を実施してください。

## プロジェクトのskeleton（骨組み）を作成
以下のコマンドを実行します。
```
$ npx create-nuxt-app ＜you-project-name＞
```

いろいろ聞いてくるので答えましょう。  
基本的ににはデフォルトでいいです、**ただし、`Use a custom UI framework`だけは`vuetify`にしてください。**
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

構築が完了すると起動の仕方が表示されるので、実行してみましょう。
```
$ cd ＜you-project-name＞
$ npm run dev
```

`http://localhost:3000/`に接続して以下の画面が表示されればOKです。  
`conlrol+c`でサーバを停止しましょう。  


|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_01/prf_vue_lesson_010.png)|
|:-:|


## Nuxt.jsの画面構成について
それはここで説明するには膨大すぎます。（というか当方も良く分かってない）  
英語のページですが、かなり端的に説明されている画像がありました。（[Free Nuxt.js Tutorial — Vue Mastery Course](https://medium.com/vue-mastery/free-nuxt-js-tutorial-creating-an-app-1a531bc6045)）  
とりあえずこの画像を理解して貰えばよいです。  

|![](https://cdn-images-1.medium.com/max/800/0*OoR8J9bswCpE6WWU.jpg)|
|:-:|


## 画面を作ってみよう
では早速作りましょう！  
まず、テンプレートとして存在している不要なファイルを削除して綺麗にしましょう。
```
$ rm components/Logo.vue components/VuetifyLogo.vue layouts/defau
lt.vue pages/index.vue pages/inspire.vue
```

`layouts/default.vue`、`pages/index.vue`、`pages/page1.vue`、`pages/page2/index.vue`を新規に追加します。    
* **layouts/default.vue**
```vue
<template>
  <div id="app">
    <nuxt />
  </div>
</template>
```
* **pages/index.vue**
```vue
<template>
  <div>
    Index
  </div>
</template>
```
* **pages/page1.vue**
```vue
<template>
  <div>
    Page1
  </div>
</template>
```
* **pages/page2/index.vue**
```vue
<template>
  <div>
    Page2
  </div>
</template>
```

`npm run dev`でサーバーを起動してアクセスしてみましょう。 
`pages/page1.vue`、`pages/page2/index.vue`のどちらでもルーティングされることを確認してください。  
Nuxt.js([Vue Router](https://router.vuejs.org/ja/)の機能)ではファイル名やディレクトリ名でルーティングしてくれます。便利ですね！
* http://localhost:3000/
* http://localhost:3000/page1
* http://localhost:3000/page2  

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_01/prf_vue_lesson_020.png)|
|:-:|


## ナビゲーションバーを作ろう
毎回URLで遷移するのも大変なので、ナビゲーションバーを作りましょう。  
まず、`components`に`NavBar.vue`を追加します。

* **components\NavBar.vue**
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
* **layouts/default.vue**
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

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_01/prf_vue_lesson_030.png)|
|:-:|



サーバーを再起動しなくても、変更が反映されたことに気づいたでしょうか？  
基本的に立上げっぱなしで開発ができます、便利ですね！  

## vuetifyの適応
さて、動いたのは結構ですが、画面がこれでは気分が乗りません。  
スケルトンを作成した際、`vuetify`を選択したのを覚えていますか？  

`vuetify`はcssを使わないで画面をいい感じにできる`UI Framework`です。（他の選択肢としてはBootstrapやBulmaがあります）
公式ページをみると中々よさそうなものが結構あります。 

[https://vuetifyjs.com/ja/](https://vuetifyjs.com/ja/)  
  

[これ](https://vuetifyjs.com/ja/components/toolbars)なんかいいですね、`components\NavBar.vue`に適応してみましょう。
（公式のサンプルとは何か違いますが、今は気にしなくていいです）

* **components\NavBar.vue**
```vue
<template>
  <v-toolbar color="cyan lighten-4">
    <v-toolbar-title>
        <nuxt-link to="/">Vue.js + Nuxt.js Tutorial</nuxt-link>
    </v-toolbar-title>
    <v-spacer></v-spacer>
    <v-toolbar-items class="hidden-sm-and-down">
      <v-btn flat nuxt-link to="/">Index</v-btn>
      <v-btn flat nuxt-link to="/page1">Page1</v-btn>
      <v-btn flat nuxt-link to="/page2">Page2</v-btn>
    </v-toolbar-items>
  </v-toolbar>
</template>
```

画面を確認してみましょう。中々いいですね。  

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_01/prf_vue_lesson_040.png)|
|:-:|


次はページの文字のスタイルを変えてみます。  

* **pages/index.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">Index</p>
  </div>
</template>
```
* **pages/page1.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">Page1</p>
  </div>
</template>
```
* **pages/page2/index.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">Page2</p>
  </div>
</template>

```

アクセスしてみましょう、見違えましたね！  

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_01/prf_vue_lesson_050.png)|
|:-:|

  

ここまでソースを以下に上げておきます。  
[Lesson_01/prf_vue_lesson](https://github.com/NwHub/pfr_vue_tutorial/tree/master/Lesson_01/prf_vue_lesson)


