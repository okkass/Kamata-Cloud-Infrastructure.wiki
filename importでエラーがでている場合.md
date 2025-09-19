joseなど入っているのにも関わらず、エラーがでてしまう場合は以下のコマンドを実行。

```shell
npm cache clean --force              
rm -rf node_modules 
rm package-lock.json 
npm install
```

[こちらのサイト参照](https://zenn.dev/marumarumeruru/articles/0b859625f8d9d3)