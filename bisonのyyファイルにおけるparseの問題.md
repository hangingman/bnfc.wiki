# bisonのyyファイルにおけるparseの問題

## 問題

bisonをvariantで使用したとき

```
list : elem "," list {
  $3.push_back($1);
}
```

と書くとbisonのパース後に$3がnullになってて動かない。現状の実装だと ```DB 0x00,0x01,0x02``` のようないわゆる可変長的構文でこれが発生する。

- 解析
  - bisonはyyファイルで$n(->$1, $2)という構文で構文解析した要素を書いたとき、内部実装的にはyystackというスタックに要素を格納する（$1=yystack[0], $2=yystack[1]といった具合）。どうやらデータは入ってそうだが、value.as <型>というbisonの独自実装のvariant型構文でデータを取り出した時に消えてることはわかった

[https://github.com/t-weber/misc/parser/5-llvm/parser.y](https://github.com/t-weber/misc/blob/e699665f91c6c9beaf7c6601f48aa6f2f1c06590/parser/5-llvm/parser.y)

参考になりそう

[Re: C++11 move semantics](https://lists.gnu.org/archive/html/bug-bison/2018-03/msg00011.html)

```
>>> But again, what/where is this "untyped grammar C++ parser" you
>>> mentioned? I might try it, but I don't see it anywhere.
>> 
>> Just don't use %union.
> 
> Actually, I'm not using %union, but "%define api.value.type variant"
> just like in the calc++ example.

There was a report on som issue with that. So it would be better no using it 
now.
```