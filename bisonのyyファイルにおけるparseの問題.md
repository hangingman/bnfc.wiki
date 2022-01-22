# bisonのyyファイルにおけるparseの問題

## 問題

bisonをvariantで使用したとき

```
list : elem "," list {
  $3.push_back($1);
}
```

と書くと$3がnullになってて動かない。現状の実装だと ```DB 0x00,0x01,0x02``` のようないわゆる可変長的構文でこれが発生する。

[https://github.com/t-weber/misc/parser/5-llvm/parser.y](https://github.com/t-weber/misc/blob/e699665f91c6c9beaf7c6601f48aa6f2f1c06590/parser/5-llvm/parser.y)

参考になりそう