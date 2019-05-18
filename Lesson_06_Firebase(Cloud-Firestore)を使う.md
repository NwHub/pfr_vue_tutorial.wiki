Lesson06ではデータの永続化、平たく言うとDBに保存に挑戦します。  
２年くらい前ならここで、MySQLやらSQLiteをインストールするところですが、時代は変わりました。

GoogleのFirebaseというmBaaS（mobile backend as a Service）を使えます。  
説明は省きますが、なんかデータベースやらホスティングサービスやらが利用できます、タダで。

兎にも角にも登録しましょう！
[Firebase](https://firebase.google.com/?hl=ja)

## Firebaseの設定
プロジェクト名

（packages.jsonがあるディレクトリ）
```
$ npm install firebase --save
```


plugins/firebase.js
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
