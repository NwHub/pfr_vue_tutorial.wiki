ついにLesson09に到達しました。  
Lesson09では今まで作成したアプリを外部に公開します！

旧時代なら24時間起動するサーバーを用意し、ApacheやNginxといったミドルウェアを導入し、Webサーバーを構築しなければなりませんでした。  
しかし今ならホスティングサービスという、自分でサーバーを用意しなくても、決められた手順でアップロードすればWebサービス公開することができます。

### そしてその機能はどうやらFirebaseにもあるようです！

ただし、条件があり`静的ファイル`しか対応していません。
端的に言うとJavaやPhpなどのサーバーサイドプログラムはダメということです。

Nuxt.jsの特徴として、どうみてもサーバーサイドの処理をしているのに、全て静的ファイルとして生成することができます。
何を言ってるかわからねぇと思うが実行してみてくれ。

## 静的ファイルの生成
以下のコマンドを実行すると`dist`ディレクトリがプロジェクト直下に作成されます。  
詳細：[https://ja.nuxtjs.org/guide/commands/](https://ja.nuxtjs.org/guide/commands/)
```
$ npm run generate
```

## Firebase Toolのインストール
以下の環境構築手順でインストールする  
[FirebaseToolのインストール](https://github.com/NwHub/pfr-document/wiki/FirebaseTool%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)

## Firebaseにログイン
```
$ firebase login
```
質問に`Y`とするとブラウザが開くので、ログインする
```
? Allow Firebase to collect anonymous CLI usage and error reporting informati
on? (Y/n)

✔  Success! Logged in as pengin01@gmail.com
```

## Firebaseの初期設定
```
$ firebase init
```
**? Which Firebase CLI features do you want to set up for this folder? Press Space to select features, then Enter to confirm your choices.** と質問されるので、spaceで`Database`と`Hosting`を選択します。（spaceが効かない場合は、多分日本語入力になっている）
```
     ######## #### ########  ######## ########     ###     ######  ########
     ##        ##  ##     ## ##       ##     ##  ##   ##  ##       ##
     ######    ##  ########  ######   ########  #########  ######  ######
     ##        ##  ##    ##  ##       ##     ## ##     ##       ## ##
     ##       #### ##     ## ######## ########  ##     ##  ######  ########

? Which Firebase CLI features do you want to set up for this folder? Press Space to select features, then Enter to confirm your choices.
 ◉ Database: Deploy Firebase Realtime Database Rules
 ◯ Firestore: Deploy rules and create indexes for Firestore
 ◯ Functions: Configure and deploy Cloud Functions
❯◉ Hosting: Configure and deploy Firebase Hosting sites
 ◯ Storage: Deploy Cloud Storage security rules
```

もしこんな質問がされたら、`don't setup a default project`か自分で作ったFirebaseのプロクジェトを選択してください。
```
First, let's associate this project directory with a Firebase project.
You can create multiple project aliases by running firebase use --add,
but for now we'll just set up a default project.

? Select a default Firebase project for this directory:
  [don't setup a default project]
❯ prf-vue-test (prf-vue-test)
  vue-test-f050c (vue-test)
  [create a new project]
```

この２つの質問はエンターでいいです。
```
=== Database Setup

Firebase Realtime Database Rules allow you to define how your data should be
structured and when your data can be read from and written to.

? What file should be used for Database Rules? (database.rules.json)

? File database.rules.json already exists. Do you want to overwrite it with the Database Rules for prf-vue-test from the Firebase Console? (y/N)
```

### ? What do you want to use as your public directory? (public)　これが大事な質問、`dist`と入力する
```
? What do you want to use as your public directory? (public) dist
```

あとはエンター
```
? Configure as a single-page app (rewrite all urls to /index.html)? 
? File dist/index.html already exists. Overwrite? 
```

## deploy
さぁ、いよいよですね。  
デプロイしましょう！
```
$ firebase deploy
```

デプロイが成功すれば、接続先URLが表示されるので、アクセスしてください。

|![](https://github.com/NwHub/pfr_vue_tutorial/blob/master/img/lesson_09/prf_vue_lesson_010.png)|
|:-:|


なんとWebサービスを作ってしまいました！  
これにてtutorialは一旦完了です。お疲れ様でした。


ここまでソースとデプロイしたURLを以下に上げておきます。  
* [Lesson_09/prf_vue_lesson](https://github.com/NwHub/pfr_vue_tutorial/tree/master/Lesson_09/prf_vue_lesson)
* URL：[https://prf-vue-test.firebaseapp.com](https://prf-vue-test.firebaseapp.com)

