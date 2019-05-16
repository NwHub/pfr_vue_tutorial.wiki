
[Firebase](https://firebase.google.com/?hl=ja)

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
