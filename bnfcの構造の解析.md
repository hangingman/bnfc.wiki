# エントリーポイントとC++バックエンドの挙動

- エントリーポイント
  - BNFC.cabalを見る限りMain.hsがある

```haskell
executable bnfc
  default-language:  Haskell2010
  main-is:           Main.hs
  hs-source-dirs:    main
```

- `./source/main/Main.hs` がある
  - 内部でオプションを解析して、`maketarget`を実行
  - 今回の改修箇所は `makeCppStl`
```haskell
-- [関数名] :: <引数1    ,引数2           ,引数3> [関数の戻り値]
maketarget :: Target -> SharedOptions -> CF -> Backend
maketarget = \case
    TargetC            -> makeC
    TargetCpp          -> makeCppStl
    TargetCppNoStl     -> makeCppNoStl
    TargetHaskell      -> makeHaskell
    TargetHaskellGadt  -> makeHaskellGadt
    TargetLatex        -> makeLatex
    TargetJava         -> makeJava
    TargetOCaml        -> makeOCaml
    TargetPygments     -> makePygments
    TargetCheck        -> error "impossible"
```

- `./src/BNFC/Backend/CPP/STL.hs` の内部に `makeCppStl` の関数がある
- `SharedOptions` は `Options` と同じ型であり `./src/BNFC/Options.hs` に定義されている

STL.hsは内部で```mkCppFile, mkCppFileWithHint```みたいな関数を呼び出してソースコードを生成する
```haskell
    mkCppFile         x = mkfile x comment
    mkCppFileWithHint x = mkfile x commentWithEmacsModeHint
```

```mkCppFile, mkCppFileWithHint```は`mkFile`のラッパー

```haskell
-- | A specialized version of `tell` that adds a file and its content to the
-- list of generated files.
mkfile :: FileContent c => FilePath -> MakeComment -> c -> MkFiles ()
mkfile path f content = tell [GeneratedFile path f (fileContentToString content)]
```
