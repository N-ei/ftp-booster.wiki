### firestoreアクセス時にこのようなエラーメッセージが表示される場合がある<br>
![firebaseIndexError](https://github.com/N-ei/ftp-booster/wiki/images/firebaseIndexError.png)

このエラーはインデックスが足りていないために表示されるので、<br>
インデックスを作成する必要がある。<br>
エラーメッセージ記載の ’https://console.firebase～’ のURLにアクセスすることで、firebaseのインデックス作成画面に遷移する。<br>
![createIndex1](https://github.com/N-ei/ftp-booster/wiki/images/createIndex1.png)

インデックスを作成ボタンを押下して、ステータスが有効になるまで待つ。（数分かかるかも）<br>
![createIndex3](https://github.com/N-ei/ftp-booster/wiki/images/createIndex3.png)

コンソールから次のコマンドを実行すると、<br>
gitのsrc（firestore.indexes.json）にfirestoreに記載されているルールが更新される。<br>
```
firebase firestore:indexes > firestore.indexes.json
```

webデプロイ（firebase deploy）の際は、<br>
このfirestore.indexes.jsonが反映される。

