「LESSON5」だ...そう...確か 次は「LESSON5」  
  
Lesson05はつまらないです。くだらないと言ってもいい。  
  
今まで作成してきたstoreを呼び出す方法としてmap～というヘルパーが用意されています。このヘルパーが分かりにくい！
直感的ではないし、こんなものをわざわざ使う意味は分からないのだが、ネット上のサンプルコードには大抵使われているのです！  
  
そんな訳で渋々ながらやっていきましょう。（実施するのはmapStateとmapGettersだけ、他は調べるか感でなんとかしてください）

修正しましょう
* **components/ui/CounterView.vue**
```vue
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
// 【追加】
import {mapState, mapGetters} from 'vuex'
// 【追加】

export default {
  computed: {

    ...mapState({
      nomal: 'counter'
    }),
    ...mapGetters({
      plusOne: 'counterPlusOne'
    })

    // 同じ意味
    // nomal () {
    //   return this.$store.state.counter
    // },
    // plusOne () {
    //   return this.$store.getters.counterPlusOne
    // }
  }
}
</script>
```
アクセスして問題ないことを確認しましょう。
  
`nomal`や`plusOne`の名前をstore関数名に合わせるとさらに省略できる。
* **components/ui/CounterView.vue**
```vue
<template>
  <div>
    <v-container grid-list-xl>
      <v-layout row justify-center>
        <v-flex xs3>
          <v-card dark color="primary">
            <!-- 名前を合わせる -->
            <v-card-text>Nomal {{ counter }}</v-card-text>
            <!-- 名前を合わせる -->
          </v-card>
        </v-flex>
        <v-flex xs3>
          <v-card color="primary">
            <!-- 名前を合わせる -->
            <v-card-text>PlusOne {{ counterPlusOne }}</v-card-text>
            <!-- 名前を合わせる -->
          </v-card>
        </v-flex>
      </v-layout>
    </v-container>
  </div>
</template>

<script>
import {mapState, mapGetters} from 'vuex'

export default {
  computed: {
    // 名前が同じなら、さらに省略できる
    ...mapState(['counter']),
    ...mapGetters(['counterPlusOne'])

    // ...mapState({
    //   nomal: 'counter'
    // }),
    // ...mapGetters({
    //   plusOne: 'counterPlusOne'
    // })

    // nomal () {
    //   return this.$store.state.counter
    // },
    // plusOne () {
    //   return this.$store.getters.counterPlusOne
    // }
  }
}
</script>
```

この形にすると複数stateが複数ある場合、まとめて記述できます。
```vue
...mapState(['counter', 'aaa', 'bbb'])
```

動きましたね、はい くだらないー

  
  
ここまでソースを以下に上げておきます。  
[Lesson_05/prf_vue_lesson](https://github.com/NwHub/pfr_vue_tutorial/tree/master/Lesson_05/prf_vue_lesson)


