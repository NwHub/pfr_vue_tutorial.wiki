Lesson_02〜03でTODOリストを作ろうと思います。

その前にVuexによる状態管理パターンの説明をします。
Vuex は Vue.js アプリケーションのための 状態管理パターン + ライブラリです。

状態管理パターンとは、細かい説明は公式を見てもらうとして、
ざっくり言ってしまうと、メモリ上で行うデータの保存の手法です。

案ずるより産むが易しというので実際にやってみます。

# storeの作成
まず、`store/index.js`を作成します。**Vuexを使用する上で、store/index.jsは必須となります**
**store/index.js**  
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
**store/todo.js**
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
**pages/index.vue**
```vue
<template>
  <div>
    Index
  </div>
</template>
```
**pages/page1.vue**
```vue
<template>
  <div>
    Page1
  </div>
</template>
```
**pages/page2/index.vue**
```vue
<template>
  <div>
    Page2
  </div>
</template>
```