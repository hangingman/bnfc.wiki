# 手順

```
$ cd /path/to/bnfc

// 必要であれば
$ cabal update

// コンパイル済みバイナリをcabalの実行ファイルインストールディレクトリへ
$ cabal install all:exes --overwrite-policy=always
```