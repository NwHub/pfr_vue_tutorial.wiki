Lesson06ではデータの永続化、平たく言うとDBに保存に挑戦します。  
２年くらい前ならここで、MySQLやらSQLiteをインストールするところですが、時代は変わりました。

GoogleのFirebaseというmBaaS（mobile backend as a Service）があります。  
説明は省きますが、なんかデータベースやらホスティングサービスやらが利用できます、タダで。

兎にも角にも登録しましょう！  
[Firebase](https://firebase.google.com/?hl=ja)

## Firebaseの設定
プロジェクトを追加します、名前は適当でよいです。

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_06/prf_vue_lesson_010.png)|
|:-:|

作成したら`</>`を押下します。

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_06/prf_vue_lesson_020.png)|
|:-:|

ここでも適当な名前で登録、ホスティングサービスのチェックは入れなくてもよいです。

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_06/prf_vue_lesson_030.png)|
|:-:|

アプリの接続情報が表示されるので、`var firebaseconfig=〜`をテキストにコピーしておきます。（設定からいつでも確認できます）

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_06/prf_vue_lesson_040.png)|
|:-:|

Databaseからデータ作成を選択し、データベースの作成

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_06/prf_vue_lesson_050.png)|
|:-:|

テストモードを選択します。

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_06/prf_vue_lesson_060.png)|
|:-:|

# Firebaseに接続するプログラムを作ろう
firebaseのパッケージをインストールします（packages.jsonがあるディレクトリで実行)
```
$ npm install firebase --save
```
`package.json`を確認し、firebaseが追加されていることを確認します。（`--save`を付けるとpacage.jsonに追加します）

* *package.json*
```
・・・
  "dependencies": {
    "cross-env": "^5.2.0",
    "firebase": "^6.0.2",
    "nuxt": "^2.4.0",
    "vuetify": "^1.5.5",
    "vuetify-loader": "^1.2.1"
  },
・・・
```

`plugins/firebase.js`を追加し、fibaseへ接続する処理を記載します。  
その際Firebase設定時の接続情報を使用します。  
※`plugins/`に作成する理屈はそのうち説明します

* *plugins/firebase.js*
```
import firebase from 'firebase/app'
import 'firebase/firestore'
if (!firebase.apps.length) {
    // -------Firebaseのページからconfigの部分だけコピーする-------
    const config = {
        apiKey: '<replace this>',
        authDomain: '<replace this>',
        databaseURL: '<replace this>',
        projectId: '<replace this>',
        storageBucket: '<replace this>',
        messagingSenderId: '<replace this>'
    }
    // -----------------
    firebase.initializeApp(config)
    firebase.firestore().settings({timestampsInSnapshots: true})
}
const fireDb = firebase.firestore()
export {fireDb}
```

`nuxt.config.js`に`plugins/firebase.js`を登録します。
* *nuxt.config.js*
```
・・・
  /*
  ** Plugins to load before mounting the App
  */
  plugins: [
    '@/plugins/vuetify',
    '@/plugins/firebase'
  ],
・・・
```

さぁ、準備は出来ました。  
firebaseに読み書きする、`firebaseページ`を追加しましょう！

* *pages/firebase.vue*
```
<template>
  <section class="container">
    <div>
      <h2>
        Write to Firestore.
      </h2>
      <div>
        <input name="inputText" v-model="inputText" />
        <button @click="writeToFirestore">書き込み</button>
      </div>
    </div>
    <div>
      <h2>
        Read from Firestore.
      </h2>
      <div>
        <p>{{ readText }}</p>
        <button @click="readFromFirestore">読み込み</button>
      </div>
    </div>
  </section>
</template>
<script>
  import {fireDb} from '~/plugins/firebase.js'
  export default {
    data() {
      return {
        inputText: '',
        readText: ''
      }
    },
    methods: {
      async writeToFirestore() {
        const ref = fireDb.collection("test").doc("test")
        const document = {
          text: this.inputText
        }
        try {
          await ref.set(document)
        } catch (e) {
          console.error(e)
        }
      },
      async readFromFirestore() {
        const ref = fireDb.collection("test").doc("test")
        let snap
        try {
          snap = await ref.get()
        } catch (e) {
          console.error(e)
        }
        this.readText = snap.data().text
      }
    }
  }
</script>
```

* *components/NavBar.vue*
```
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
      <v-btn flat nuxt-link to="/todo">Todo</v-btn>
      <v-btn flat nuxt-link to="/firebase">Firebase</v-btn>
    </v-toolbar-items>
  </v-toolbar>
</template>
```

さぁ、起動しましょう！

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_06/prf_vue_lesson_070.png)|
|:-:|

うむ、とりあえずリロードしてみましょう！

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_06/prf_vue_lesson_080.png)|
|:-:|

なにもなかった。いいね？  
登録したり、表示したりしてみてください、Firebaseのコンソールでちゃんと登録されているか確認してみましょう。

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_06/prf_vue_lesson_090.png)|
|:-:|

あとは（ry
* *pages/firebase.vue*
```
<template>
  <section class="container">
    <div>
      <p class="title font-weight-medium">Write to Firestore.</p>
      <v-layout row wrap>
        <v-flex sm5>
          <v-text-field label="入力" outline name="inputText" v-model="inputText" />
        </v-flex>
        <v-flex>
          <v-btn large @click="writeToFirestore">書き込み</v-btn>
        </v-flex>
      </v-layout>
    </div>
    <div>
      <p class="title font-weight-medium">Read from Firestore.</p>
      <v-layout row wrap>
        <v-flex sm5>
          <p class="display-3 font-weight-medium">{{ readText }}</p>
        </v-flex>
        <v-flex>
          <v-btn large @click="readFromFirestore">読み込み</v-btn>
        </v-flex>
      </v-layout>
    </div>
  </section>
</template>
<script>
  import {fireDb} from '~/plugins/firebase.js'
  export default {
    data() {
      return {
        inputText: '',
        readText: ''
      }
    },
    methods: {
      async writeToFirestore() {
        const ref = fireDb.collection("test").doc("test")
        const document = {
          text: this.inputText
        }
        try {
          await ref.set(document)
        } catch (e) {
          console.error(e)
        }
      },
      async readFromFirestore() {
        const ref = fireDb.collection("test").doc("test")
        let snap
        try {
          snap = await ref.get()
        } catch (e) {
          console.error(e)
        }
        this.readText = snap.data().text
      }
    }
  }
</script>
```

慣れたもんですね。

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_06/prf_vue_lesson_100.png)|
|:-:|


今回はここの内容をパクりました。  
[Nuxt.js (v2), Firestore & SSR](https://medium.com/@pascalluther/nuxt-js-v2-firestore-ssr-938d8fb7d2b0)

  
ここまでソースを以下に上げておきます。  
[Lesson_06/prf_vue_lesson](https://github.com/NwHub/pfr_vue_tutorial/tree/master/Lesson_06/prf_vue_lesson)



