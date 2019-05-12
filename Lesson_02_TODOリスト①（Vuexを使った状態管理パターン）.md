Lesson_02〜04でTODOリストを作ろうと思います。

その前にVuexによる状態管理パターンの説明をします。  
Vuex は Vue.js アプリケーションのための 状態管理パターン + ライブラリです。

細かい説明は[公式](https://vuex.vuejs.org/ja/)を見てもらうとして、  
ざっくり言ってしまうと、状態管理パターンとはメモリ上で行うデータの保存の手法です。  
  
公式にも書いてありますが、Vuexの使用は必須ではありません。しかし、アプリの規模が大きくなった場合には導入せざるおえないでしょう。なにより、**ネット上のサンプルコードのほとんどがVuexを使用しています**サンプルコードを読めるようになるためにVuexを取り入れたいと思います。  

案ずるより産むが易しというので実際にやってみます。

# storeの作成
まず、`store/index.js`を作成します。**Vuexを使用する上で、store/index.jsは必須となります**
* **store/index.js**  
```Vue
export const state = () => ({
  counter: 0
})

export const getters = {
  counterPlusOne (state) {
    state.counter + 1
  }
}

export const mutations = {
  increment (state) {
    state.counter++
  }
}
```
この`store/index.js`でアプリケーション全てのデータを扱います。  
`state`は値の定義、`getters`は取得、`mutations`は値に対する操作を実現する予約語になります。今はぼんやり見ていれば大丈夫です。  

しかし、実際のアプリケーションを作ることを考えると`store/index.js`だけで全てのデータを扱うというのは可読性やメンテナンス性を考えると少々無理があります。  
そこでモジュールに分割する機能が**Nuxt.js**には用意されています。

`store/todo.js`を作成しましょう。
* **store/todo.js**
```Vue
export const state = () => ({
  list: [
         {content: 'hogehoge', created: '2019-03-31 15:30'}, 
         {content: 'fugafuga', created: '2019-03-31 16:00'}
  ]
})
```

`store/index.js`と`store/todo.js`は内部的に以下のように解釈されます。（いまは流していいです、いつか戻ってくるでしょう）
```Vue
new Vuex.Store({
  state: () => ({
    counter: 0
  }),
  getters: {
    counterPlusOne (state) {
      state.counter + 1
    }
  },
  mutations: {
    increment (state) {
      state.counter++
    }
  },
  modules: {
    list: {
      namespaced: true,
      state: () => ({
        list: [
         {content: 'hogehoge', created: '2019-03-31 15:30'}, 
         {content: 'fugafuga', created: '2019-03-31 16:00'}
        ]
      })
    }
  }
})
```

`store/index.js`と`store/todo.js`の使い分けとしては、会員情報などの全ページに跨る情報は`store/index.js`に記述し、
特定の画面間で使用するものは`store/todo.js`のようにモジュール分割することになるでしょう。

## 画面からstoreの情報アクセスする
`pages/index.vue`、`pages/page1.vue`、`pages/page2/index.vue`を修正します。  
追々説明しますが、`computed`は値取得系、`methods`は値操作系と思っていてください。
　　
* **pages/index.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">Index</p>
    <br />
    <h1>
    <button @click="execIncrement">Count Up</button>
    <br />
    Nomal {{ nomal }} &nbsp; PlusOne {{ plusOne }}
    </h1>
  </div>
</template>

<script>
export default {
  computed: {
    nomal () {
      return this.$store.state.counter
    },
    plusOne () {
      return this.$store.getters.counterPlusOne
    }
  },
  methods: {
    execIncrement () {
      this.$store.commit('increment')
    }
  }
}
</script>
```
* **pages/page1.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">Page1</p>
    <br />
    <h1>
    <button @click="execIncrement">Count Up</button>
    <br />
    Nomal {{ nomal }} &nbsp; PlusOne {{ plusOne }}
    </h1>
  </div>
</template>

<script>
export default {
  computed: {
    nomal () {
      return this.$store.state.counter
    },
    plusOne () {
      return this.$store.getters.counterPlusOne
    }
  },
  methods: {
    execIncrement () {
      this.$store.commit('increment')
    }
  }
}
</script>
```
* **pages/page2/index.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">Page2</p>
    <br />
    <h1>
    <button @click="execIncrement_a">Count Up</button>
    <br />
    Nomal {{ nomal_a }} &nbsp; PlusOne {{ plusOne_a }}
    </h1>
  </div>
</template>

<script>
export default {
  computed: {
    // 関数名は同じ名前にしなくても良い
    nomal_a () {
      return this.$store.state.counter
    },
    plusOne_a () {
      return this.$store.getters.counterPlusOne
    }
  },
  methods: {
    execIncrement_a () {
      this.$store.commit('increment')
    }
  }
}
</script>
```

`npm run dev`でサーバーを起動してアクセスしてみましょう。
「Count Up」を押したり、ページ遷移してみてください、画面を跨いでデータが保存されていることが確認できるはずです。 


|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_02/prf_vue_lesson_010.png)|
|:-:|

おっと、画面がダサいままでしたね！  
* **pages/index.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">Index</p>
    <div class="text-xs-center">
      <v-btn large color="yellow accent-1" @click="execIncrement">Count Up</v-btn>
    </div>
    <v-container grid-list-xl>
      <v-layout row justify-center v-bind="binding">
        <v-flex xs3>
          <v-card dark color="primary">
            <v-card-text>Nomal {{ nomal }}</v-card-text>
          </v-card>
        </v-flex>
        <v-flex xs3>
          <v-card color="primary">
            <v-card-text>PlusOne {{ plusOne }}</v-card-text>
          </v-card>
        </v-flex>
      </v-layout>
    </v-container>
  </div>
</template>

<script>
export default {
  computed: {
    nomal () {
      return this.$store.state.counter
    },
    plusOne () {
      return this.$store.getters.counterPlusOne
    }
  },
  methods: {
    execIncrement () {
      this.$store.commit('increment')
    }
  }
}
</script>
```

* **pages/page1.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">Page1</p>
    <div class="text-xs-center">
      <v-btn large color="yellow accent-1" @click="execIncrement">Count Up</v-btn>
    </div>
    <v-container grid-list-xl>
      <v-layout row justify-center v-bind="binding">
        <v-flex xs3>
          <v-card dark color="primary">
            <v-card-text>Nomal {{ nomal }}</v-card-text>
          </v-card>
        </v-flex>
        <v-flex xs3>
          <v-card color="primary">
            <v-card-text>PlusOne {{ plusOne }}</v-card-text>
          </v-card>
        </v-flex>
      </v-layout>
    </v-container>
  </div>
</template>

<script>
export default {
  computed: {
    nomal () {
      return this.$store.state.counter
    },
    plusOne () {
      return this.$store.getters.counterPlusOne
    }
  },
  methods: {
    execIncrement () {
      this.$store.commit('increment')
    }
  }
}
</script>
```

* **pages/page2/index.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">Page2</p>
    <div class="text-xs-center">
      <v-btn large color="yellow accent-1" @click="execIncrement_a">Count Up</v-btn>
    </div>
    <v-container grid-list-xl>
      <v-layout row justify-center v-bind="binding">
        <v-flex xs3>
          <v-card dark color="primary">
            <v-card-text>Nomal {{ nomal_a }}</v-card-text>
          </v-card>
        </v-flex>
        <v-flex xs3>
          <v-card color="primary">
            <v-card-text>PlusOne {{ plusOne_a }}</v-card-text>
          </v-card>
        </v-flex>
      </v-layout>
    </v-container>
  </div>
</template>

<script>
export default {
  computed: {
    // 関数名は同じ名前にしなくても良い
    nomal_a () {
      return this.$store.state.counter
    },
    plusOne_a () {
      return this.$store.getters.counterPlusOne
    }
  },
  methods: {
    execIncrement_a () {
      this.$store.commit('increment')
    }
  }
}
</script>
```

アクセスしてみましょう！

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_02/prf_vue_lesson_020.png)|
|:-:|

・・・・・お察しのとおりデザインのセンスは０です。

## TODO画面の作成
とりあえず、`store/todo.js`のデータを表示する画面を追加します。  
`pages/todo.vue`を作成しましょう、そして`components\NavBar.vue`にリンクを追加するのです。

* **pages/todo.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">
      Todo
    </p>

    <p class="text-xs-center">
      <v-btn large color="yellow accent-1" @click="execIncrement">Count Up</v-btn>
    </p>

    <v-container grid-list-xl>
      <v-layout row justify-center>
        <v-flex xs3>
          <v-card dark color="primary">
            <v-card-text>Nomal {{ nomal }}</v-card-text>
          </v-card>
        </v-flex>
        <v-flex xs3>
          <v-card color="primary">
            <v-card-text>PlusOne {{ plusOne }}</v-card-text>
          </v-card>
        </v-flex>
      </v-layout>
    </v-container>

    <!-- ここが肝 -->
    <ul>
      <li v-for="(todoData, index) in todoDatas">
        <span>{{ index }}</span>&nbsp;<span>{{ todoData.content }}</span>&nbsp;<span>{{ todoData.created }}</span>
      </li>
    </ul>
    <!--  -->

  </div>
</template>

<script>
export default {
  computed: {
    nomal () {
      return this.$store.state.counter
    },
    plusOne () {
      return this.$store.getters.counterPlusOne
    },
    todoDatas () {
      return this.$store.state.todo.list
    }
  },
  methods: {
    execIncrement () {
      this.$store.commit('increment')
    }
  }
}
</script>
```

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
      <!-- 追加 ここから -->
      <v-btn flat nuxt-link to="/todo">Todo</v-btn>
      <!-- 追加 ここまで -->
    </v-toolbar-items>
  </v-toolbar>
</template>
``` 

TODO画面を確認しましょう。

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_02/prf_vue_lesson_030.png)|
|:-:|


そして恒例のお楽しみタイムです！
* **pages/todo.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">
      Todo
    </p>

    <p class="text-xs-center">
      <v-btn large color="yellow accent-1" @click="execIncrement">Count Up</v-btn>
    </p>

    <v-container grid-list-xl>
      <v-layout row justify-center>
        <v-flex xs3>
          <v-card dark color="primary">
            <v-card-text>Nomal {{ nomal }}</v-card-text>
          </v-card>
        </v-flex>
        <v-flex xs3>
          <v-card color="primary">
            <v-card-text>PlusOne {{ plusOne }}</v-card-text>
          </v-card>
        </v-flex>
      </v-layout>
    </v-container>

    <v-layout row>
      <v-flex xs12 sm6 offset-sm3>
        <v-card>

          <v-subheader>
            Your Life
          </v-subheader>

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
              </v-list-tile>

            </div>

          </v-list>
        </v-card>
      </v-flex>
    </v-layout>
  </div>
</template>

<script>
export default {
  computed: {
    nomal () {
      return this.$store.state.counter
    },
    plusOne () {
      return this.$store.getters.counterPlusOne
    },
    todoDatas () {
      return this.$store.state.todo.list
    }
  },
  methods: {
    execIncrement () {
      this.$store.commit('increment')
    }
  }
}
</script>
```

ブラボー！

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_02/prf_vue_lesson_040.png)|
|:-:|



ここまでソースを以下に上げておきます。  
[Lesson_02/prf_vue_lesson](https://github.com/NwHub/pfr_vue_tutorial/tree/master/Lesson_02/prf_vue_lesson)


