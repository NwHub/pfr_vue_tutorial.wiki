Lesson_04ではいよいよTODOに必要な機能を追加していきます。

## 登録機能を追加しましょう
では、`store/todo.js`、`pages/todo.vue`を修正しましょう。

* **store/todo.js**
```Vue
export const state = () => ({
  list: [
         {content: 'hogehoge', created: '2019-03-31 15:30'},
         {content: 'fugafuga', created: '2019-03-31 16:00'}
  ]
})

// 【追加】
export const mutations = {
  add (state, text) {
      var d = new Date();
      var fmt = d.getFullYear()
                  + '-' + ('00' + (d.getMonth() + 1)).slice(-2)
                  + '-' + ('00' + d.getDate()).slice(-2)
                  + ' ' + ('00' + d.getHours()).slice(-2)
                  + ':' + ('00' + d.getMinutes()).slice(-2);
      state.list.push({
          content: text,
          created: fmt,
          done: false,
      })
  }
}
// 【追加】
```

`data()`で定義した値に、`v-model`で双方向バインデング？をしています。
* **pages/todo.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">
      Todo
    </p>

    <v-layout row>
      <v-flex xs12 sm6 offset-sm3>
        <v-card>

          <v-subheader>
            Your Life
          </v-subheader>

<!-- 【追加】 -->
          <div>
            <input label="todo?" outline name="inputContent" v-model="inputContent" />
            <button @click="addTodo()">Add</button>
          </div>
<!-- 【追加】 -->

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
  // 【追加】
  data () {
    return {
      inputContent: '',
    }
  },
  // 【追加】

  computed: {
    todoDatas () {
      return this.$store.state.todo.list
    }
  }

  // 【追加】
  ,
  methods: {
    addTodo () {
      this.$store.commit('todo/add', this.inputContent);
      this.inputContent = '';
    },
  }
  // 【追加】
}
</script>
```

`Add`で入力されたデータが追加されることを確認してください。

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_04/prf_vue_lesson_010.png)|
|:-:|


## 削除機能を追加しましょう
削除です。

* **store/todo.js**
```Vue
export const state = () => ({
  list: [
         {content: 'hogehoge', created: '2019-03-31 15:30'},
         {content: 'fugafuga', created: '2019-03-31 16:00'}
  ]
})

export const mutations = {
  add (state, text) {
      var d = new Date();
      var fmt = d.getFullYear()
                  + '-' + ('00' + (d.getMonth() + 1)).slice(-2)
                  + '-' + ('00' + d.getDate()).slice(-2)
                  + ' ' + ('00' + d.getHours()).slice(-2)
                  + ':' + ('00' + d.getMinutes()).slice(-2);
      state.list.push({
          content: text,
          created: fmt,
          done: false,
      })
  }
  // 【追加】
  ,
  remove (state, todo) {
    // 合致した配列を詰めつつ削除
    // https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf
    // https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Array/splice
    state.list.splice(state.list.indexOf(todo), 1)
  }
  // 【追加】

}
```

* **pages/todo.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">
      Todo
    </p>

    <v-layout row>
      <v-flex xs12 sm6 offset-sm3>
        <v-card>

          <v-subheader>
            Your Life
          </v-subheader>

          <div>
            <input label="todo?" outline name="inputContent" v-model="inputContent" />
            <button @click="addTodo()">Add</button>
          </div>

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

                  <!-- 【追加】 -->
                  <button @click="doneTodo(todoData)">Done</button>
                  <!-- 【追加】 -->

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
  data () {
    return {
      inputContent: '',
    }
  },

  computed: {
    todoDatas () {
      return this.$store.state.todo.list
    }
  },

  methods: {
    addTodo () {
      this.$store.commit('todo/add', this.inputContent);
      this.inputContent = '';
    },

    // 【追加】
    doneTodo (todo) {
      this.$store.commit('todo/remove', todo);
    }
    // 【追加】
    
  }
}
</script>
```

`Done`で消えることを確認しましょう。


|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_04/prf_vue_lesson_020.png)|
|:-:|


## 検索機能を追加しましょう
検索です。
### どうも当方も納得感がないです、調査中

* **store/todo.js**
```Vue
export const state = () => ({
  list: [
         {content: 'hogehoge', created: '2019-03-31 15:30'},
         {content: 'fugafuga', created: '2019-03-31 16:00'}
  ]
})

// 【追加】
export const getters = {
  // こう書かないとできない、調査中
  filterList: (state) => (text) => {
    if (!text) { return state.list }

    const todos = state.list.filter(function(x, index){
      if ((x.content).indexOf(text) >= 0) return true;
    })
    return todos

    // こういう書き方もできる
    // return state.list.filter(x => (x.content).indexOf(text) >= 0))
  }
}
// 【追加】

export const mutations = {
  add (state, text) {
      var d = new Date();
      var fmt = d.getFullYear()
                  + '-' + ('00' + (d.getMonth() + 1)).slice(-2)
                  + '-' + ('00' + d.getDate()).slice(-2)
                  + ' ' + ('00' + d.getHours()).slice(-2)
                  + ':' + ('00' + d.getMinutes()).slice(-2);
      state.list.push({
          content: text,
          created: fmt,
          done: false,
      })
  },
  remove (state, todo) {
    // 合致した配列を詰めつつ削除
    // https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf
    // https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Array/splice
    state.list.splice(state.list.indexOf(todo), 1)
  }
}
```

* **pages/todo.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">
      Todo
    </p>

    <!-- 【追加】 -->
    <input label="search" outline name="findContent" v-model="findContent" />
    <!-- 【追加】 -->

    <v-layout row>
      <v-flex xs12 sm6 offset-sm3>
        <v-card>

          <v-subheader>
            Your Life
          </v-subheader>

          <div>
            <input label="todo?" outline name="inputContent" v-model="inputContent" />
            <button @click="addTodo()">Add</button>
          </div>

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

                  <button @click="doneTodo(todoData)">Done</button>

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
  data () {
    return {
      inputContent: '',
      // 【追加】
      findContent: '',
      // 【追加】
    }
  },

  computed: {
    // 【変更】
    todoDatas () {
      // 納得感がない、調査中
      return this.$store.getters['todo/filterList'](this.findContent);
    }
    // 【変更】
  },

  methods: {
    addTodo () {
      this.$store.commit('todo/add', this.inputContent);
      this.inputContent = '';
    },
    doneTodo (todo) {
      this.$store.commit('todo/remove', todo);
    }
  }
}
</script>
```

アクセスしてみましょう！  
これで、TODOリストに必要な機能は揃いました！

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_04/prf_vue_lesson_030.png)|
|:-:|


さぁ、いつもです
* **store/todo.js**
```Vue
export const state = () => ({
  list: [
         {content: 'hogehoge', created: '2019-03-31 15:30'},
         {content: 'fugafuga', created: '2019-03-31 16:00'}
  ]
})

export const getters = {
  // こう書かないとできない、調査中
  filterList: (state) => (text) => {
    if (!text) { return state.list }

    const todos = state.list.filter(function(x, index){
      if ((x.content).indexOf(text) >= 0) return true;
    })
    return todos

    // こういう書き方もできる
    // return state.list.filter(x => (x.content).indexOf(text) >= 0))
  }
}

export const mutations = {
  add (state, text) {
      var d = new Date();
      var fmt = d.getFullYear()
                  + '-' + ('00' + (d.getMonth() + 1)).slice(-2)
                  + '-' + ('00' + d.getDate()).slice(-2)
                  + ' ' + ('00' + d.getHours()).slice(-2)
                  + ':' + ('00' + d.getMinutes()).slice(-2);
      state.list.push({
          content: text,
          created: fmt,
          done: false,
      })
  },
  remove (state, todo) {
    // 合致した配列を詰めつつ削除
    // https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf
    // https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Array/splice
    state.list.splice(state.list.indexOf(todo), 1)
  }
}
```

* **pages/todo.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">
      Todo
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
                <v-btn @click="addTodo()">Add</v-btn>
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
export default {
  data () {
    return {
      inputContent: '',
      findContent: '',
    }
  },
  computed: {
    todoDatas () {
      // 納得感がない、調査中
      return this.$store.getters['todo/filterList'](this.findContent);
    }
  },
  methods: {
    addTodo () {
      this.$store.commit('todo/add', this.inputContent);
      this.inputContent = '';
    },
    doneTodo (todo) {
      this.$store.commit('todo/remove', todo);
    }
  }
}
</script>
```
これでようやくTODOリストが完成です。  
お疲れ様でした!

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_04/prf_vue_lesson_040.png)|
|:-:|

  
  
ここまでソースを以下に上げておきます。  
[Lesson_04/prf_vue_lesson](https://github.com/NwHub/pfr_vue_tutorial/tree/master/Lesson_04/prf_vue_lesson)


