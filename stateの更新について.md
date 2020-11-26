stateの特徴として、render後にデータが反映される。
そのため、stateの値を利用する場合は注意が必要。

```js
const [data, setData] = useState('init');

const onPress = (inputData :string) => {
    console.log(data); // -> init
    setData(inputData);
    console.log(data); -> init // inputDataの内容が出力されることを期待するが、更新前のデータが出力される
}
```

### stateを更新して、その内容を使いたい場合`useEffect`を使う
```js
const [data, setData] = useState('init');

const onPress = (inputData :string) => {
    console.log(data); // -> init
    setData(inputData);
}

/** dataに変更があった場合の動作 */
useEffect(() = > {
    console.log(data); // -> inputDataの内容
},[data]);
```