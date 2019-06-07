残念なお知らせです。Lesson_03はTODOの制作はほとんど進みません。  
しかし、中々わくわくする内容になると思います！  
  
Lesson_02で作成したアプリですが、カウンター部分のコードが冗長的だと思いませんか？  
Nuxtでは再利用可能な処理はコンポーネント化できる機能があります。  
  
カウンター部分を抜き出した`components/ui/CounterContainer.vue`を作成しましょう。

* **components/ui/CounterContainer.vue**
```Vue
<template>
  <div>
    <div class="text-xs-center">
      <v-btn large color="yellow accent-1" @click="execIncrement">Count Up</v-btn>
    </div>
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

続いて、`pages/index.vue`、`pages/page1.vue`、`pages/page2/index.vue`、`pages/todo.vue`から`components/ui/CounterContainer.vue`を呼び出すように修正しましょう。

* **pages/index.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">Index</p>
    <Counter />
  </div>
</template>

<script>
import Counter from "~/components/ui/CounterContainer.vue";

export default {
  components: {
    Counter
  }
}
</script>
```

* **pages/page1.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">Page1</p>
    <Counter />
  </div>
</template>

<script>
import Counter from "~/components/ui/CounterContainer.vue";

export default {
  components: {
    Counter
  }
}
</script>
```

* **pages/page2/index.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">Page2</p>
    <Counter />
  </div>
</template>

<script>
import Counter from "~/components/ui/CounterContainer.vue";

export default {
  components: {
    Counter
  }
}
</script>
```

* **pages/todo.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">
      Todo
    </p>

    <Counter />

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
import Counter from "~/components/ui/CounterContainer.vue";

export default {
  components: {
    Counter
  },
  computed: {
    todoDatas () {
      return this.$store.state.todo.list
    }
  }
}
</script>
```

それではアクセスしてみましょう。画面が変わっていないことを確認してください。

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_03/prf_vue_lesson_010.png)|
|:-:|

画面を変えずにコードがすっきりしましたね。  
ところで`pages/todo.vue`にカウンターは必要ですかね？  
別にいらないので消してしまいましょう。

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
    todoDatas () {
      return this.$store.state.todo.list
    }
  }
}
</script>
```

いいですね！

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_02/prf_vue_lesson_020.png)|
|:-:|

さて、急にこんなことを言われたとします。  
  
「Page2画面はCountUpボタンは不要で、カウンターを表示するだけにしろ」  
  
どう対応すればよいでしょうか？  
いくつか対応方法はありますが、こうゆうやり方はどうでしょうか。

`components/ui/CounterButton.vue`、`components/ui/CounterView.vue`を追加して、`components/ui/CounterContainer.vue`を修正します。

* **components/ui/CounterButton.vue**
```Vue
<template>
  <div>
    <div class="text-xs-center">
      <v-btn large color="yellow accent-1" @click="execIncrement">Count Up</v-btn>
    </div>
  </div>
</template>

<script>
export default {
  methods: {
    execIncrement () {
      this.$store.commit('increment')
    }
  }
}
</script>
```

* **components/ui/CounterView.vue**
```Vue
<template>
  <div>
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
  }
}
</script>
```

* **components/ui/CounterContainer.vue**
```Vue
<template>
  <div>
    <CounterButton />
    <CounterView />
  </div>
</template>

<script>
import CounterButton from "~/components/ui/CounterButton.vue";
import CounterView from "~/components/ui/CounterView.vue";

export default {
  components: {
    CounterButton,
    CounterView
  }
}
</script>
```

もうわかったと思いますが、`pages/page2/index.vue`で`components/ui/CounterView.vue`を読み込むように修正しましょう！
* **pages/page2/index.vue**
```vue
<template>
  <div>
    <p class="text-xs-center display-3 font-weight-medium">Page2</p>
    <CounterView />
  </div>
</template>

<script>
import CounterView from "~/components/ui/CounterView.vue";

export default {
  components: {
    CounterView
  }
}
</script>
```

クソ野郎の要求にスマートに対応してやりました！

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_03/prf_vue_lesson_030.png)|
|:-:|

このように適度にコンポーネントに分割することで、コードを綺麗に保つことが出来ます。  
しかし、どの単位でコンポーネントにするかの正解はありません、ケースバイケースってやつです。  
  
ここまでソースを以下に上げておきます。  
[Lesson_03/prf_vue_lesson](https://github.com/NwHub/pfr_vue_tutorial/tree/master/Lesson_03/prf_vue_lesson)
