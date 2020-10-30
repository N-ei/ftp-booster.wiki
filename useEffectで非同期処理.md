useEffectでawaitしたいとき


```js
React.useEffect(() => {
    const func = async () => {
        setFtpDataList(await GetFtpDataList());
    }
    func();
}, []);
```

参考 [React.useEffectで非同期処理をする場合の注意点2つ](https://qiita.com/daishi/items/4423878a1cd7a0ab69eb)