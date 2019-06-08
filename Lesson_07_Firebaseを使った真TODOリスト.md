さぁ、いままでは所詮サンプルでした。  
Lesson07でようやく「Webアプリ」と言えるものになります。

### Lesson04にFirebaseを組み込みましょう！

## 作成する前に
今回実施する前に２点注意点があります。

* 状態管理パターンは使わない
Lesson02の「Vuexを使った状態管理パターン」ですが、今回のTODOリストに必要でしょうか？  
状態管理パターンは複数画面に跨るデータを管理するのには適していますが、TODOリストは単純な1画面です。（サンプルも見やすくなるし）

* Firebaseの接続部分の処理が、多くのネットのサンプルと違うものになる
当方はこの記事の内容を支持します。（まんま取り込むと複雑なので簡略化はします）  
[【Vue.js】Web API通信のデザインパターン (個人的ベストプラクティス)](https://qiita.com/07JP27/items/0923cbe3b6435c19d761)

## Let's Creation!
いつものナビバー`components\NavBar.vue`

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
      <v-btn flat nuxt-link to="/todo">Todo</v-btn>
      <v-btn flat nuxt-link to="/firebase">Firebase</v-btn>
      <!-- 【追加】ここから -->
      <v-btn flat nuxt-link to="/real-todo">Real Todo</v-btn>
      <!-- 【追加】ここまで -->
    </v-toolbar-items>
  </v-toolbar>
</template>

```
firebase接続処理の作成
* **repository/todo-repository.js**
```javascript
import {fireDb} from '~/plugins/firebase.js'

const ref = fireDb.collection("test")

export default {
  get () {
    return ref.doc("todo").get()
  },
  set (document) {
    ref.doc("todo").set(document)
  }
}
```

それでは、`pages/real-todo.vue`を追加しましょう。

* **pages/real-todo.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">
      Real Todo
    </p>

    <v-form>
      <v-container>
        <v-layout row wrap>
          <v-flex xs12 sm6 offset-sm3>
            <v-text-field label="search" outline name="findContent" v-model="findContent" />
          </v-flex>
        </v-layout>
      </v-container>
    </v-form>

    <v-layout row>
      <v-flex xs12 sm6 offset-sm3>
        <v-card>

          <v-subheader>
            Your Life
          </v-subheader>

          <v-container>
            <v-layout row wrap>
              <v-flex sm10>
                <v-text-field label="todo?" outline name="inputContent" v-model="inputContent" />
              </v-flex>
              <v-flex>
                <v-btn @click="addTodo">Add</v-btn>
              </v-flex>
            </v-layout>
          </v-container>

          <v-list two-line>
            <div v-for="(todoData, index) in todoDatas">

              <v-divider></v-divider>

              <v-list-tile>
                <v-list-tile-avatar>
                  {{ index }}
                </v-list-tile-avatar>

                <v-list-tile-content>
                  <v-list-tile-title><p class="title">{{ todoData.content }}</p></v-list-tile-title>
                  <v-list-tile-sub-title>{{ todoData.created }}</v-list-tile-sub-title>
                </v-list-tile-content>
                <v-btn @click="doneTodo(todoData)">Done</v-btn>
              </v-list-tile>

            </div>
          </v-list>
        </v-card>
      </v-flex>
    </v-layout>
  </div>
</template>

<script>
import TodoRepository from '../repository/todo-repository'

export default {
  data () {
    return {
      inputContent: '',
      findContent: '',
    }
  },
  async asyncData(context) {
    let snap
    try {
      snap = await TodoRepository.get()
    } catch (e) {
      console.error(e)
    }

    let data = []

    if(snap.data()) {
      data = snap.data().list
    }

    return {
      list: data
    }
  },
  computed: {
    todoDatas () {
      let find = this.findContent
      return this.list.filter(function(x, index) {
            if ((x.content).indexOf(find) >= 0) return true;
          })
    }
  },

  methods: {
    addTodo() {
      var d = new Date();
      var fmt = d.getFullYear()
                  + '-' + ('00' + (d.getMonth() + 1)).slice(-2)
                  + '-' + ('00' + d.getDate()).slice(-2)
                  + ' ' + ('00' + d.getHours()).slice(-2)
                  + ':' + ('00' + d.getMinutes()).slice(-2);

      this.list.push({
          content: this.inputContent,
          created: fmt,
          done: false,
      })

      this.inputContent = '';
      this.setTodo()
    },

    doneTodo (todo) {
      this.list.splice(this.list.indexOf(todo), 1)
      this.setTodo()
    },

    async setTodo() {
      let document = { "list" : this.list }

      try {
        await TodoRepository.set(document)
      } catch (e) {
        console.error(e)
      }
    },
  }
}
</script>

```

さぁ、どうででしょう？

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_07/prf_vue_lesson_010.png)|
|:-:|

あーうざい、リロード

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_07/prf_vue_lesson_020.png)|
|:-:|

登録、検索、削除、リロードしても消えないなどを確認してみましょう！  
Firebaseにデータが登録されていることも確認します。

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_07/prf_vue_lesson_030.png)|
|:-:|

めでたし、めでたし、といきたい所ですが、どうでしょう？
**「今までのLesson内容と全然違うやんけ」** とか **「そもそもasyncってなんだよ。。。急にだしやがって。。。」** など思うことが多いでしょう。  

それについては当方も何をどう説明したいいか、考えあぐねています。  
そこで、後日に`Lesson08`として公開することにします。

次回のLesson09で、Tutorialは一旦完了となります!


ここまでソースを以下に上げておきます。  
[Lesson_07/prf_vue_lesson](https://github.com/NwHub/pfr_vue_tutorial/tree/master/Lesson_07/prf_vue_lesson)


