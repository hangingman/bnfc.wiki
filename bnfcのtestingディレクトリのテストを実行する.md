# 手順

```shell
$ cd /path/to/bnfc

// 必要であれば
$ cabal update

// testingディレクトリに移動
$ cd testing/

// コンパイル済みバイナリをcabalの実行ファイルインストールディレクトリへ(~/.cabal/bin/)
$ cabal install BNFC:exes --overwrite-policy=always

// JavaはJava11である必要がある https://qiita.com/seijikohara/items/56cc4ac83ef9d686fab2
$ brew install openjdk@11
$ brew install jenv

$ java -version
openjdk version "11.0.12" 2021-07-20
OpenJDK Runtime Environment (build 11.0.12+7-post-Debian-2)
OpenJDK 64-Bit Server VM (build 11.0.12+7-post-Debian-2, mixed mode, sharing)

// Ocaml はmenhirが必要
$ brew install opam
$ opam init
$ opam install menhir

// Haskell
$ cabal install hlint Agda

// 環境変数読み込み
$ source scripts/env
$ make 2>&1 | tee make-log
```

### 改良
- system testに引数を渡せるようにした
  - https://github.com/hangingman/bnfc/pull/5/commits/3eefc3ad9d613f8551dca4b7b83066a3dc35e553
  - ```cabal run bnfc-system-tests -- PATTERN``` でテストをフィルターできるようになった

- テストの分割
  - `tests:C`
  - `tests:C++`
  - `tests:Java`
  - `tests:OCaml`
  - `tests:Haskell`
  - その他

### テストの全体表示

<details>
<summary>テストの全体表示</summary>

```shell
cabal run bnfc-system-tests -- -l
Up to date
* Testing BNFC on well-formed LBNF input:succeed-lbnf/352-layout-top-only-semicolon
* Testing BNFC on well-formed LBNF input:succeed-lbnf/duplicate-label-same-cat
* Testing BNFC on ill-formed LBNF input:fail-lbnf/213-no-terminals
* Testing BNFC on ill-formed LBNF input:fail-lbnf/214-define-only-label
* Testing BNFC on ill-formed LBNF input:fail-lbnf/214-define-uppercase
* Testing BNFC on ill-formed LBNF input:fail-lbnf/214-superfluous-character
* Testing BNFC on ill-formed LBNF input:fail-lbnf/214-undefined-defined-label
* Testing BNFC on ill-formed LBNF input:fail-lbnf/254-empty-input
* Testing BNFC on ill-formed LBNF input:fail-lbnf/304-empty-data
* Testing BNFC on ill-formed LBNF input:fail-lbnf/305-bad-list-cons-rule
* Testing BNFC on ill-formed LBNF input:fail-lbnf/323-duplicate-token-definitions
* Testing BNFC on ill-formed LBNF input:fail-lbnf/323-token-definition-conflicts-with-non-terminal
* Testing BNFC on ill-formed LBNF input:fail-lbnf/323-token-with-numeric-suffix
* Testing BNFC on ill-formed LBNF input:fail-lbnf/339-empty-comment-delimiters
* Testing BNFC on ill-formed LBNF input:fail-lbnf/352-layout-missing-symbols
* Testing BNFC on ill-formed LBNF input:fail-lbnf/388-empty-regex
* Testing BNFC on ill-formed LBNF input:fail-lbnf/duplicate-label
* Testing BNFC on ill-formed LBNF input:fail-lbnf/nullable-token
* Parameterized tests:C++ (with line numbers):distclean removes all generated files
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):266_define
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):358_MixFixLists
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):235_SymbolsOverlapTokens
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):278_Keywords
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):256_Regex
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):222_IntegerList
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):70_WhiteSpaceSeparator
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):202_comments
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):210_NumberedCatWithoutCoerce
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):204_InternalToken
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):249_unicode
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):289_LexerKeywords
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):100_coercion_lists
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):comments
* Parameterized tests:C++ (with line numbers):C++ (with line numbers):149
* Parameterized tests:C++ (with line numbers):Test program exits with code 1 on failure
* Parameterized tests:C++ (with line numbers):Respects entrypoint directive
* Parameterized tests:C++ (with line numbers):Examples:cpp
* Parameterized tests:C++ (with line numbers):Examples:test
* Parameterized tests:C++ (with line numbers):Examples:gf
* Parameterized tests:C++ (with line numbers):Examples:OCL
* Parameterized tests:C++ (with line numbers):Examples:Prolog
* Parameterized tests:C++ (with line numbers):Examples:C
* Parameterized tests:C++ (with line numbers):Examples:C4
* Parameterized tests:C++ (with line numbers):Examples:JavaletteLight
* Parameterized tests:C++ (with line numbers):Examples:LBNF
* Parameterized tests:C++ (with line numbers):Examples:java
* Parameterized tests:C++ (with line numbers):Examples:Calc
* Parameterized tests:C++ (with line numbers):Examples:fstStudio
* Parameterized tests:C++ (with namespace):distclean removes all generated files
* Parameterized tests:C++ (with namespace):C++ (with namespace):266_define
* Parameterized tests:C++ (with namespace):C++ (with namespace):358_MixFixLists
* Parameterized tests:C++ (with namespace):C++ (with namespace):235_SymbolsOverlapTokens
* Parameterized tests:C++ (with namespace):C++ (with namespace):278_Keywords
* Parameterized tests:C++ (with namespace):C++ (with namespace):256_Regex
* Parameterized tests:C++ (with namespace):C++ (with namespace):222_IntegerList
* Parameterized tests:C++ (with namespace):C++ (with namespace):70_WhiteSpaceSeparator
* Parameterized tests:C++ (with namespace):C++ (with namespace):202_comments
* Parameterized tests:C++ (with namespace):C++ (with namespace):210_NumberedCatWithoutCoerce
* Parameterized tests:C++ (with namespace):C++ (with namespace):204_InternalToken
* Parameterized tests:C++ (with namespace):C++ (with namespace):249_unicode
* Parameterized tests:C++ (with namespace):C++ (with namespace):289_LexerKeywords
* Parameterized tests:C++ (with namespace):C++ (with namespace):100_coercion_lists
* Parameterized tests:C++ (with namespace):C++ (with namespace):comments
* Parameterized tests:C++ (with namespace):C++ (with namespace):149
* Parameterized tests:C++ (with namespace):Test program exits with code 1 on failure
* Parameterized tests:C++ (with namespace):Respects entrypoint directive
* Parameterized tests:C++ (with namespace):Examples:cpp
* Parameterized tests:C++ (with namespace):Examples:test
* Parameterized tests:C++ (with namespace):Examples:gf
* Parameterized tests:C++ (with namespace):Examples:OCL
* Parameterized tests:C++ (with namespace):Examples:Prolog
* Parameterized tests:C++ (with namespace):Examples:C
* Parameterized tests:C++ (with namespace):Examples:C4
* Parameterized tests:C++ (with namespace):Examples:JavaletteLight
* Parameterized tests:C++ (with namespace):Examples:LBNF
* Parameterized tests:C++ (with namespace):Examples:java
* Parameterized tests:C++ (with namespace):Examples:Calc
* Parameterized tests:C++ (with namespace):Examples:fstStudio
* Parameterized tests:C++ (no STL):distclean removes all generated files
* Parameterized tests:C++ (no STL):C++ (no STL):266_define
* Parameterized tests:C++ (no STL):C++ (no STL):358_MixFixLists
* Parameterized tests:C++ (no STL):C++ (no STL):235_SymbolsOverlapTokens
* Parameterized tests:C++ (no STL):C++ (no STL):278_Keywords
* Parameterized tests:C++ (no STL):C++ (no STL):256_Regex
* Parameterized tests:C++ (no STL):C++ (no STL):222_IntegerList
* Parameterized tests:C++ (no STL):C++ (no STL):70_WhiteSpaceSeparator
* Parameterized tests:C++ (no STL):C++ (no STL):202_comments
* Parameterized tests:C++ (no STL):C++ (no STL):210_NumberedCatWithoutCoerce
* Parameterized tests:C++ (no STL):C++ (no STL):204_InternalToken
* Parameterized tests:C++ (no STL):C++ (no STL):249_unicode
* Parameterized tests:C++ (no STL):C++ (no STL):289_LexerKeywords
* Parameterized tests:C++ (no STL):C++ (no STL):100_coercion_lists
* Parameterized tests:C++ (no STL):C++ (no STL):comments
* Parameterized tests:C++ (no STL):C++ (no STL):149
* Parameterized tests:C++ (no STL):Test program exits with code 1 on failure
* Parameterized tests:C++ (no STL):Respects entrypoint directive
* Parameterized tests:C++ (no STL):Examples:cpp
* Parameterized tests:C++ (no STL):Examples:test
* Parameterized tests:C++ (no STL):Examples:gf
* Parameterized tests:C++ (no STL):Examples:OCL
* Parameterized tests:C++ (no STL):Examples:Prolog
* Parameterized tests:C++ (no STL):Examples:C
* Parameterized tests:C++ (no STL):Examples:C4
* Parameterized tests:C++ (no STL):Examples:JavaletteLight
* Parameterized tests:C++ (no STL):Examples:LBNF
* Parameterized tests:C++ (no STL):Examples:java
* Parameterized tests:C++ (no STL):Examples:Calc
* Parameterized tests:C++ (no STL):Examples:fstStudio
* Parameterized tests:C++ (ANSI):distclean removes all generated files
* Parameterized tests:C++ (ANSI):C++ (ANSI):266_define
* Parameterized tests:C++ (ANSI):C++ (ANSI):358_MixFixLists
* Parameterized tests:C++ (ANSI):C++ (ANSI):235_SymbolsOverlapTokens
* Parameterized tests:C++ (ANSI):C++ (ANSI):278_Keywords
* Parameterized tests:C++ (ANSI):C++ (ANSI):256_Regex
* Parameterized tests:C++ (ANSI):C++ (ANSI):222_IntegerList
* Parameterized tests:C++ (ANSI):C++ (ANSI):70_WhiteSpaceSeparator
* Parameterized tests:C++ (ANSI):C++ (ANSI):202_comments
* Parameterized tests:C++ (ANSI):C++ (ANSI):210_NumberedCatWithoutCoerce
* Parameterized tests:C++ (ANSI):C++ (ANSI):204_InternalToken
* Parameterized tests:C++ (ANSI):C++ (ANSI):249_unicode
* Parameterized tests:C++ (ANSI):C++ (ANSI):289_LexerKeywords
* Parameterized tests:C++ (ANSI):C++ (ANSI):100_coercion_lists
* Parameterized tests:C++ (ANSI):C++ (ANSI):comments
* Parameterized tests:C++ (ANSI):C++ (ANSI):149
* Parameterized tests:C++ (ANSI):Test program exits with code 1 on failure
* Parameterized tests:C++ (ANSI):Respects entrypoint directive
* Parameterized tests:C++ (ANSI):Examples:cpp
* Parameterized tests:C++ (ANSI):Examples:test
* Parameterized tests:C++ (ANSI):Examples:gf
* Parameterized tests:C++ (ANSI):Examples:OCL
* Parameterized tests:C++ (ANSI):Examples:Prolog
* Parameterized tests:C++ (ANSI):Examples:C
* Parameterized tests:C++ (ANSI):Examples:C4
* Parameterized tests:C++ (ANSI):Examples:JavaletteLight
* Parameterized tests:C++ (ANSI):Examples:LBNF
* Parameterized tests:C++ (ANSI):Examples:java
* Parameterized tests:C++ (ANSI):Examples:Calc
* Parameterized tests:C++ (ANSI):Examples:fstStudio
* Parameterized tests:OCaml/Menhir:distclean removes all generated files
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:266_define
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:358_MixFixLists
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:235_SymbolsOverlapTokens
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:278_Keywords
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:256_Regex
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:222_IntegerList
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:70_WhiteSpaceSeparator
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:202_comments
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:210_NumberedCatWithoutCoerce
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:204_InternalToken
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:249_unicode
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:289_LexerKeywords
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:100_coercion_lists
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:comments
* Parameterized tests:OCaml/Menhir:OCaml/Menhir:149
* Parameterized tests:OCaml/Menhir:Test program exits with code 1 on failure
* Parameterized tests:OCaml/Menhir:Respects entrypoint directive
* Parameterized tests:OCaml/Menhir:Examples:cpp
* Parameterized tests:OCaml/Menhir:Examples:test
* Parameterized tests:OCaml/Menhir:Examples:gf
* Parameterized tests:OCaml/Menhir:Examples:OCL
* Parameterized tests:OCaml/Menhir:Examples:Prolog
* Parameterized tests:OCaml/Menhir:Examples:C
* Parameterized tests:OCaml/Menhir:Examples:C4
* Parameterized tests:OCaml/Menhir:Examples:JavaletteLight
* Parameterized tests:OCaml/Menhir:Examples:LBNF
* Parameterized tests:OCaml/Menhir:Examples:java
* Parameterized tests:OCaml/Menhir:Examples:Calc
* Parameterized tests:OCaml/Menhir:Examples:fstStudio
* Parameterized tests:OCaml:distclean removes all generated files
* Parameterized tests:OCaml:OCaml:266_define
* Parameterized tests:OCaml:OCaml:358_MixFixLists
* Parameterized tests:OCaml:OCaml:235_SymbolsOverlapTokens
* Parameterized tests:OCaml:OCaml:278_Keywords
* Parameterized tests:OCaml:OCaml:256_Regex
* Parameterized tests:OCaml:OCaml:222_IntegerList
* Parameterized tests:OCaml:OCaml:70_WhiteSpaceSeparator
* Parameterized tests:OCaml:OCaml:202_comments
* Parameterized tests:OCaml:OCaml:210_NumberedCatWithoutCoerce
* Parameterized tests:OCaml:OCaml:204_InternalToken
* Parameterized tests:OCaml:OCaml:249_unicode
* Parameterized tests:OCaml:OCaml:289_LexerKeywords
* Parameterized tests:OCaml:OCaml:100_coercion_lists
* Parameterized tests:OCaml:OCaml:comments
* Parameterized tests:OCaml:OCaml:149
* Parameterized tests:OCaml:Test program exits with code 1 on failure
* Parameterized tests:OCaml:Respects entrypoint directive
* Parameterized tests:OCaml:Examples:cpp
* Parameterized tests:OCaml:Examples:test
* Parameterized tests:OCaml:Examples:gf
* Parameterized tests:OCaml:Examples:OCL
* Parameterized tests:OCaml:Examples:Prolog
* Parameterized tests:OCaml:Examples:C
* Parameterized tests:OCaml:Examples:C4
* Parameterized tests:OCaml:Examples:JavaletteLight
* Parameterized tests:OCaml:Examples:LBNF
* Parameterized tests:OCaml:Examples:java
* Parameterized tests:OCaml:Examples:Calc
* Parameterized tests:OCaml:Examples:fstStudio
* Parameterized tests:Haskell & Agda (with --functor):distclean removes all generated files
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):266_define
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):358_MixFixLists
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):235_SymbolsOverlapTokens
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):278_Keywords
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):256_Regex
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):222_IntegerList
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):70_WhiteSpaceSeparator
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):202_comments
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):210_NumberedCatWithoutCoerce
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):204_InternalToken
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):249_unicode
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):289_LexerKeywords
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):100_coercion_lists
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):comments
* Parameterized tests:Haskell & Agda (with --functor):Haskell & Agda (with --functor):149
* Parameterized tests:Haskell & Agda (with --functor):Test program exits with code 1 on failure
* Parameterized tests:Haskell & Agda (with --functor):Respects entrypoint directive
* Parameterized tests:Haskell & Agda (with --functor):Examples:Alfa
* Parameterized tests:Haskell & Agda (with --functor):Examples:cubicaltt
* Parameterized tests:Haskell & Agda (with --functor):Examples:cpp
* Parameterized tests:Haskell & Agda (with --functor):Examples:test
* Parameterized tests:Haskell & Agda (with --functor):Examples:gf
* Parameterized tests:Haskell & Agda (with --functor):Examples:OCL
* Parameterized tests:Haskell & Agda (with --functor):Examples:Prolog
* Parameterized tests:Haskell & Agda (with --functor):Examples:C
* Parameterized tests:Haskell & Agda (with --functor):Examples:C4
* Parameterized tests:Haskell & Agda (with --functor):Examples:JavaletteLight
* Parameterized tests:Haskell & Agda (with --functor):Examples:LBNF
* Parameterized tests:Haskell & Agda (with --functor):Examples:java
* Parameterized tests:Haskell & Agda (with --functor):Examples:Calc
* Parameterized tests:Haskell & Agda (with --functor):Examples:fstStudio
* Parameterized tests:C:distclean removes all generated files
* Parameterized tests:C:C:266_define
* Parameterized tests:C:C:358_MixFixLists
* Parameterized tests:C:C:235_SymbolsOverlapTokens
* Parameterized tests:C:C:278_Keywords
* Parameterized tests:C:C:256_Regex
* Parameterized tests:C:C:222_IntegerList
* Parameterized tests:C:C:70_WhiteSpaceSeparator
* Parameterized tests:C:C:202_comments
* Parameterized tests:C:C:210_NumberedCatWithoutCoerce
* Parameterized tests:C:C:204_InternalToken
* Parameterized tests:C:C:249_unicode
* Parameterized tests:C:C:289_LexerKeywords
* Parameterized tests:C:C:100_coercion_lists
* Parameterized tests:C:C:comments
* Parameterized tests:C:C:149
* Parameterized tests:C:Test program exits with code 1 on failure
* Parameterized tests:C:Respects entrypoint directive
* Parameterized tests:C:Examples:cpp
* Parameterized tests:C:Examples:test
* Parameterized tests:C:Examples:gf
* Parameterized tests:C:Examples:OCL
* Parameterized tests:C:Examples:Prolog
* Parameterized tests:C:Examples:C
* Parameterized tests:C:Examples:C4
* Parameterized tests:C:Examples:JavaletteLight
* Parameterized tests:C:Examples:LBNF
* Parameterized tests:C:Examples:java
* Parameterized tests:C:Examples:Calc
* Parameterized tests:C:Examples:fstStudio
* Parameterized tests:C (with line numbers):distclean removes all generated files
* Parameterized tests:C (with line numbers):C (with line numbers):266_define
* Parameterized tests:C (with line numbers):C (with line numbers):358_MixFixLists
* Parameterized tests:C (with line numbers):C (with line numbers):235_SymbolsOverlapTokens
* Parameterized tests:C (with line numbers):C (with line numbers):278_Keywords
* Parameterized tests:C (with line numbers):C (with line numbers):256_Regex
* Parameterized tests:C (with line numbers):C (with line numbers):222_IntegerList
* Parameterized tests:C (with line numbers):C (with line numbers):70_WhiteSpaceSeparator
* Parameterized tests:C (with line numbers):C (with line numbers):202_comments
* Parameterized tests:C (with line numbers):C (with line numbers):210_NumberedCatWithoutCoerce
* Parameterized tests:C (with line numbers):C (with line numbers):204_InternalToken
* Parameterized tests:C (with line numbers):C (with line numbers):249_unicode
* Parameterized tests:C (with line numbers):C (with line numbers):289_LexerKeywords
* Parameterized tests:C (with line numbers):C (with line numbers):100_coercion_lists
* Parameterized tests:C (with line numbers):C (with line numbers):comments
* Parameterized tests:C (with line numbers):C (with line numbers):149
* Parameterized tests:C (with line numbers):Test program exits with code 1 on failure
* Parameterized tests:C (with line numbers):Respects entrypoint directive
* Parameterized tests:C (with line numbers):Examples:cpp
* Parameterized tests:C (with line numbers):Examples:test
* Parameterized tests:C (with line numbers):Examples:gf
* Parameterized tests:C (with line numbers):Examples:OCL
* Parameterized tests:C (with line numbers):Examples:Prolog
* Parameterized tests:C (with line numbers):Examples:C
* Parameterized tests:C (with line numbers):Examples:C4
* Parameterized tests:C (with line numbers):Examples:JavaletteLight
* Parameterized tests:C (with line numbers):Examples:LBNF
* Parameterized tests:C (with line numbers):Examples:java
* Parameterized tests:C (with line numbers):Examples:Calc
* Parameterized tests:C (with line numbers):Examples:fstStudio
* Parameterized tests:Haskell & Agda:distclean removes all generated files
* Parameterized tests:Haskell & Agda:Haskell & Agda:266_define
* Parameterized tests:Haskell & Agda:Haskell & Agda:358_MixFixLists
* Parameterized tests:Haskell & Agda:Haskell & Agda:235_SymbolsOverlapTokens
* Parameterized tests:Haskell & Agda:Haskell & Agda:278_Keywords
* Parameterized tests:Haskell & Agda:Haskell & Agda:256_Regex
* Parameterized tests:Haskell & Agda:Haskell & Agda:222_IntegerList
* Parameterized tests:Haskell & Agda:Haskell & Agda:70_WhiteSpaceSeparator
* Parameterized tests:Haskell & Agda:Haskell & Agda:202_comments
* Parameterized tests:Haskell & Agda:Haskell & Agda:210_NumberedCatWithoutCoerce
* Parameterized tests:Haskell & Agda:Haskell & Agda:204_InternalToken
* Parameterized tests:Haskell & Agda:Haskell & Agda:249_unicode
* Parameterized tests:Haskell & Agda:Haskell & Agda:289_LexerKeywords
* Parameterized tests:Haskell & Agda:Haskell & Agda:100_coercion_lists
* Parameterized tests:Haskell & Agda:Haskell & Agda:comments
* Parameterized tests:Haskell & Agda:Haskell & Agda:149
* Parameterized tests:Haskell & Agda:Test program exits with code 1 on failure
* Parameterized tests:Haskell & Agda:Respects entrypoint directive
* Parameterized tests:Haskell & Agda:Examples:Alfa
* Parameterized tests:Haskell & Agda:Examples:cubicaltt
* Parameterized tests:Haskell & Agda:Examples:cpp
* Parameterized tests:Haskell & Agda:Examples:test
* Parameterized tests:Haskell & Agda:Examples:gf
* Parameterized tests:Haskell & Agda:Examples:OCL
* Parameterized tests:Haskell & Agda:Examples:Prolog
* Parameterized tests:Haskell & Agda:Examples:C
* Parameterized tests:Haskell & Agda:Examples:C4
* Parameterized tests:Haskell & Agda:Examples:JavaletteLight
* Parameterized tests:Haskell & Agda:Examples:LBNF
* Parameterized tests:Haskell & Agda:Examples:java
* Parameterized tests:Haskell & Agda:Examples:Calc
* Parameterized tests:Haskell & Agda:Examples:fstStudio
* Parameterized tests:Java (with antlr):distclean removes all generated files
* Parameterized tests:Java (with antlr):Java (with antlr):266_define
* Parameterized tests:Java (with antlr):Java (with antlr):358_MixFixLists
* Parameterized tests:Java (with antlr):Java (with antlr):235_SymbolsOverlapTokens
* Parameterized tests:Java (with antlr):Java (with antlr):278_Keywords
* Parameterized tests:Java (with antlr):Java (with antlr):256_Regex
* Parameterized tests:Java (with antlr):Java (with antlr):222_IntegerList
* Parameterized tests:Java (with antlr):Java (with antlr):70_WhiteSpaceSeparator
* Parameterized tests:Java (with antlr):Java (with antlr):202_comments
* Parameterized tests:Java (with antlr):Java (with antlr):210_NumberedCatWithoutCoerce
* Parameterized tests:Java (with antlr):Java (with antlr):204_InternalToken
* Parameterized tests:Java (with antlr):Java (with antlr):249_unicode
* Parameterized tests:Java (with antlr):Java (with antlr):289_LexerKeywords
* Parameterized tests:Java (with antlr):Java (with antlr):100_coercion_lists
* Parameterized tests:Java (with antlr):Java (with antlr):comments
* Parameterized tests:Java (with antlr):Java (with antlr):149
* Parameterized tests:Java (with antlr):Test program exits with code 1 on failure
* Parameterized tests:Java (with antlr):Respects entrypoint directive
* Parameterized tests:Java (with antlr):Examples:cpp
* Parameterized tests:Java (with antlr):Examples:test
* Parameterized tests:Java (with antlr):Examples:gf
* Parameterized tests:Java (with antlr):Examples:OCL
* Parameterized tests:Java (with antlr):Examples:Prolog
* Parameterized tests:Java (with antlr):Examples:C
* Parameterized tests:Java (with antlr):Examples:C4
* Parameterized tests:Java (with antlr):Examples:JavaletteLight
* Parameterized tests:Java (with antlr):Examples:LBNF
* Parameterized tests:Java (with antlr):Examples:Calc
* Parameterized tests:Java (with antlr):Examples:fstStudio
* Parameterized tests:Haskell (with generic):distclean removes all generated files
* Parameterized tests:Haskell (with generic):Haskell (with generic):266_define
* Parameterized tests:Haskell (with generic):Haskell (with generic):358_MixFixLists
* Parameterized tests:Haskell (with generic):Haskell (with generic):235_SymbolsOverlapTokens
* Parameterized tests:Haskell (with generic):Haskell (with generic):278_Keywords
* Parameterized tests:Haskell (with generic):Haskell (with generic):256_Regex
* Parameterized tests:Haskell (with generic):Haskell (with generic):222_IntegerList
* Parameterized tests:Haskell (with generic):Haskell (with generic):70_WhiteSpaceSeparator
* Parameterized tests:Haskell (with generic):Haskell (with generic):202_comments
* Parameterized tests:Haskell (with generic):Haskell (with generic):210_NumberedCatWithoutCoerce
* Parameterized tests:Haskell (with generic):Haskell (with generic):204_InternalToken
* Parameterized tests:Haskell (with generic):Haskell (with generic):249_unicode
* Parameterized tests:Haskell (with generic):Haskell (with generic):289_LexerKeywords
* Parameterized tests:Haskell (with generic):Haskell (with generic):100_coercion_lists
* Parameterized tests:Haskell (with generic):Haskell (with generic):comments
* Parameterized tests:Haskell (with generic):Haskell (with generic):149
* Parameterized tests:Haskell (with generic):Test program exits with code 1 on failure
* Parameterized tests:Haskell (with generic):Respects entrypoint directive
* Parameterized tests:Haskell (with generic):Examples:Alfa
* Parameterized tests:Haskell (with generic):Examples:cubicaltt
* Parameterized tests:Haskell (with generic):Examples:cpp
* Parameterized tests:Haskell (with generic):Examples:test
* Parameterized tests:Haskell (with generic):Examples:gf
* Parameterized tests:Haskell (with generic):Examples:OCL
* Parameterized tests:Haskell (with generic):Examples:Prolog
* Parameterized tests:Haskell (with generic):Examples:C
* Parameterized tests:Haskell (with generic):Examples:C4
* Parameterized tests:Haskell (with generic):Examples:JavaletteLight
* Parameterized tests:Haskell (with generic):Examples:LBNF
* Parameterized tests:Haskell (with generic):Examples:java
* Parameterized tests:Haskell (with generic):Examples:Calc
* Parameterized tests:Haskell (with generic):Examples:fstStudio
* Parameterized tests:Haskell (with namespace):distclean removes all generated files
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):266_define
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):358_MixFixLists
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):235_SymbolsOverlapTokens
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):278_Keywords
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):256_Regex
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):222_IntegerList
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):70_WhiteSpaceSeparator
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):202_comments
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):210_NumberedCatWithoutCoerce
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):204_InternalToken
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):249_unicode
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):289_LexerKeywords
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):100_coercion_lists
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):comments
* Parameterized tests:Haskell (with namespace):Haskell (with namespace):149
* Parameterized tests:Haskell (with namespace):Test program exits with code 1 on failure
* Parameterized tests:Haskell (with namespace):Respects entrypoint directive
* Parameterized tests:Haskell (with namespace):Examples:Alfa
* Parameterized tests:Haskell (with namespace):Examples:cubicaltt
* Parameterized tests:Haskell (with namespace):Examples:cpp
* Parameterized tests:Haskell (with namespace):Examples:test
* Parameterized tests:Haskell (with namespace):Examples:gf
* Parameterized tests:Haskell (with namespace):Examples:OCL
* Parameterized tests:Haskell (with namespace):Examples:Prolog
* Parameterized tests:Haskell (with namespace):Examples:C
* Parameterized tests:Haskell (with namespace):Examples:C4
* Parameterized tests:Haskell (with namespace):Examples:JavaletteLight
* Parameterized tests:Haskell (with namespace):Examples:LBNF
* Parameterized tests:Haskell (with namespace):Examples:java
* Parameterized tests:Haskell (with namespace):Examples:Calc
* Parameterized tests:Haskell (with namespace):Examples:fstStudio
* Parameterized tests:Haskell/GADT:distclean removes all generated files
* Parameterized tests:Haskell/GADT:Haskell/GADT:266_define
* Parameterized tests:Haskell/GADT:Haskell/GADT:358_MixFixLists
* Parameterized tests:Haskell/GADT:Haskell/GADT:235_SymbolsOverlapTokens
* Parameterized tests:Haskell/GADT:Haskell/GADT:278_Keywords
* Parameterized tests:Haskell/GADT:Haskell/GADT:256_Regex
* Parameterized tests:Haskell/GADT:Haskell/GADT:222_IntegerList
* Parameterized tests:Haskell/GADT:Haskell/GADT:70_WhiteSpaceSeparator
* Parameterized tests:Haskell/GADT:Haskell/GADT:202_comments
* Parameterized tests:Haskell/GADT:Haskell/GADT:210_NumberedCatWithoutCoerce
* Parameterized tests:Haskell/GADT:Haskell/GADT:204_InternalToken
* Parameterized tests:Haskell/GADT:Haskell/GADT:249_unicode
* Parameterized tests:Haskell/GADT:Haskell/GADT:289_LexerKeywords
* Parameterized tests:Haskell/GADT:Haskell/GADT:100_coercion_lists
* Parameterized tests:Haskell/GADT:Haskell/GADT:comments
* Parameterized tests:Haskell/GADT:Haskell/GADT:149
* Parameterized tests:Haskell/GADT:Test program exits with code 1 on failure
* Parameterized tests:Haskell/GADT:Respects entrypoint directive
* Parameterized tests:Haskell/GADT:Examples:Alfa
* Parameterized tests:Haskell/GADT:Examples:cubicaltt
* Parameterized tests:Haskell/GADT:Examples:cpp
* Parameterized tests:Haskell/GADT:Examples:test
* Parameterized tests:Haskell/GADT:Examples:gf
* Parameterized tests:Haskell/GADT:Examples:OCL
* Parameterized tests:Haskell/GADT:Examples:Prolog
* Parameterized tests:Haskell/GADT:Examples:C
* Parameterized tests:Haskell/GADT:Examples:C4
* Parameterized tests:Haskell/GADT:Examples:JavaletteLight
* Parameterized tests:Haskell/GADT:Examples:LBNF
* Parameterized tests:Haskell/GADT:Examples:java
* Parameterized tests:Haskell/GADT:Examples:Calc
* Parameterized tests:Haskell/GADT:Examples:fstStudio
* Parameterized tests:Java:distclean removes all generated files
* Parameterized tests:Java:Java:266_define
* Parameterized tests:Java:Java:358_MixFixLists
* Parameterized tests:Java:Java:235_SymbolsOverlapTokens
* Parameterized tests:Java:Java:278_Keywords
* Parameterized tests:Java:Java:256_Regex
* Parameterized tests:Java:Java:222_IntegerList
* Parameterized tests:Java:Java:70_WhiteSpaceSeparator
* Parameterized tests:Java:Java:202_comments
* Parameterized tests:Java:Java:210_NumberedCatWithoutCoerce
* Parameterized tests:Java:Java:204_InternalToken
* Parameterized tests:Java:Java:249_unicode
* Parameterized tests:Java:Java:289_LexerKeywords
* Parameterized tests:Java:Java:100_coercion_lists
* Parameterized tests:Java:Java:comments
* Parameterized tests:Java:Java:149
* Parameterized tests:Java:Test program exits with code 1 on failure
* Parameterized tests:Java:Respects entrypoint directive
* Parameterized tests:Java:Examples:cpp
* Parameterized tests:Java:Examples:test
* Parameterized tests:Java:Examples:gf
* Parameterized tests:Java:Examples:OCL
* Parameterized tests:Java:Examples:Prolog
* Parameterized tests:Java:Examples:C
* Parameterized tests:Java:Examples:C4
* Parameterized tests:Java:Examples:JavaletteLight
* Parameterized tests:Java:Examples:LBNF
* Parameterized tests:Java:Examples:java
* Parameterized tests:Java:Examples:Calc
* Parameterized tests:Java:Examples:fstStudio
* Parameterized tests:Java (with line numbers):distclean removes all generated files
* Parameterized tests:Java (with line numbers):Java (with line numbers):266_define
* Parameterized tests:Java (with line numbers):Java (with line numbers):358_MixFixLists
* Parameterized tests:Java (with line numbers):Java (with line numbers):235_SymbolsOverlapTokens
* Parameterized tests:Java (with line numbers):Java (with line numbers):278_Keywords
* Parameterized tests:Java (with line numbers):Java (with line numbers):256_Regex
* Parameterized tests:Java (with line numbers):Java (with line numbers):222_IntegerList
* Parameterized tests:Java (with line numbers):Java (with line numbers):70_WhiteSpaceSeparator
* Parameterized tests:Java (with line numbers):Java (with line numbers):202_comments
* Parameterized tests:Java (with line numbers):Java (with line numbers):210_NumberedCatWithoutCoerce
* Parameterized tests:Java (with line numbers):Java (with line numbers):204_InternalToken
* Parameterized tests:Java (with line numbers):Java (with line numbers):249_unicode
* Parameterized tests:Java (with line numbers):Java (with line numbers):289_LexerKeywords
* Parameterized tests:Java (with line numbers):Java (with line numbers):100_coercion_lists
* Parameterized tests:Java (with line numbers):Java (with line numbers):comments
* Parameterized tests:Java (with line numbers):Java (with line numbers):149
* Parameterized tests:Java (with line numbers):Test program exits with code 1 on failure
* Parameterized tests:Java (with line numbers):Respects entrypoint directive
* Parameterized tests:Java (with line numbers):Examples:cpp
* Parameterized tests:Java (with line numbers):Examples:test
* Parameterized tests:Java (with line numbers):Examples:gf
* Parameterized tests:Java (with line numbers):Examples:OCL
* Parameterized tests:Java (with line numbers):Examples:Prolog
* Parameterized tests:Java (with line numbers):Examples:C
* Parameterized tests:Java (with line numbers):Examples:C4
* Parameterized tests:Java (with line numbers):Examples:JavaletteLight
* Parameterized tests:Java (with line numbers):Examples:LBNF
* Parameterized tests:Java (with line numbers):Examples:java
* Parameterized tests:Java (with line numbers):Examples:Calc
* Parameterized tests:Java (with line numbers):Examples:fstStudio
* Parameterized tests:Java (with namespace):distclean removes all generated files
* Parameterized tests:Java (with namespace):Java (with namespace):266_define
* Parameterized tests:Java (with namespace):Java (with namespace):358_MixFixLists
* Parameterized tests:Java (with namespace):Java (with namespace):235_SymbolsOverlapTokens
* Parameterized tests:Java (with namespace):Java (with namespace):278_Keywords
* Parameterized tests:Java (with namespace):Java (with namespace):256_Regex
* Parameterized tests:Java (with namespace):Java (with namespace):222_IntegerList
* Parameterized tests:Java (with namespace):Java (with namespace):70_WhiteSpaceSeparator
* Parameterized tests:Java (with namespace):Java (with namespace):202_comments
* Parameterized tests:Java (with namespace):Java (with namespace):210_NumberedCatWithoutCoerce
* Parameterized tests:Java (with namespace):Java (with namespace):204_InternalToken
* Parameterized tests:Java (with namespace):Java (with namespace):249_unicode
* Parameterized tests:Java (with namespace):Java (with namespace):289_LexerKeywords
* Parameterized tests:Java (with namespace):Java (with namespace):100_coercion_lists
* Parameterized tests:Java (with namespace):Java (with namespace):comments
* Parameterized tests:Java (with namespace):Java (with namespace):149
* Parameterized tests:Java (with namespace):Test program exits with code 1 on failure
* Parameterized tests:Java (with namespace):Respects entrypoint directive
* Parameterized tests:Java (with namespace):Examples:cpp
* Parameterized tests:Java (with namespace):Examples:test
* Parameterized tests:Java (with namespace):Examples:gf
* Parameterized tests:Java (with namespace):Examples:OCL
* Parameterized tests:Java (with namespace):Examples:Prolog
* Parameterized tests:Java (with namespace):Examples:C
* Parameterized tests:Java (with namespace):Examples:C4
* Parameterized tests:Java (with namespace):Examples:JavaletteLight
* Parameterized tests:Java (with namespace):Examples:LBNF
* Parameterized tests:Java (with namespace):Examples:java
* Parameterized tests:Java (with namespace):Examples:Calc
* Parameterized tests:Java (with namespace):Examples:fstStudio
* Parameterized tests:Java (with jflex):distclean removes all generated files
* Parameterized tests:Java (with jflex):Java (with jflex):266_define
* Parameterized tests:Java (with jflex):Java (with jflex):358_MixFixLists
* Parameterized tests:Java (with jflex):Java (with jflex):235_SymbolsOverlapTokens
* Parameterized tests:Java (with jflex):Java (with jflex):278_Keywords
* Parameterized tests:Java (with jflex):Java (with jflex):256_Regex
* Parameterized tests:Java (with jflex):Java (with jflex):222_IntegerList
* Parameterized tests:Java (with jflex):Java (with jflex):70_WhiteSpaceSeparator
* Parameterized tests:Java (with jflex):Java (with jflex):202_comments
* Parameterized tests:Java (with jflex):Java (with jflex):210_NumberedCatWithoutCoerce
* Parameterized tests:Java (with jflex):Java (with jflex):204_InternalToken
* Parameterized tests:Java (with jflex):Java (with jflex):249_unicode
* Parameterized tests:Java (with jflex):Java (with jflex):289_LexerKeywords
* Parameterized tests:Java (with jflex):Java (with jflex):100_coercion_lists
* Parameterized tests:Java (with jflex):Java (with jflex):comments
* Parameterized tests:Java (with jflex):Java (with jflex):149
* Parameterized tests:Java (with jflex):Test program exits with code 1 on failure
* Parameterized tests:Java (with jflex):Respects entrypoint directive
* Parameterized tests:Java (with jflex):Examples:cpp
* Parameterized tests:Java (with jflex):Examples:test
* Parameterized tests:Java (with jflex):Examples:gf
* Parameterized tests:Java (with jflex):Examples:OCL
* Parameterized tests:Java (with jflex):Examples:Prolog
* Parameterized tests:Java (with jflex):Examples:C
* Parameterized tests:Java (with jflex):Examples:C4
* Parameterized tests:Java (with jflex):Examples:JavaletteLight
* Parameterized tests:Java (with jflex):Examples:LBNF
* Parameterized tests:Java (with jflex):Examples:java
* Parameterized tests:Java (with jflex):Examples:Calc
* Parameterized tests:Java (with jflex):Examples:fstStudio
* Parameterized tests:Java (with jflex and line numbers):distclean removes all generated files
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):266_define
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):358_MixFixLists
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):235_SymbolsOverlapTokens
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):278_Keywords
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):256_Regex
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):222_IntegerList
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):70_WhiteSpaceSeparator
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):202_comments
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):210_NumberedCatWithoutCoerce
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):204_InternalToken
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):249_unicode
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):289_LexerKeywords
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):100_coercion_lists
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):comments
* Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):149
* Parameterized tests:Java (with jflex and line numbers):Test program exits with code 1 on failure
* Parameterized tests:Java (with jflex and line numbers):Respects entrypoint directive
* Parameterized tests:Java (with jflex and line numbers):Examples:cpp
* Parameterized tests:Java (with jflex and line numbers):Examples:test
* Parameterized tests:Java (with jflex and line numbers):Examples:gf
* Parameterized tests:Java (with jflex and line numbers):Examples:OCL
* Parameterized tests:Java (with jflex and line numbers):Examples:Prolog
* Parameterized tests:Java (with jflex and line numbers):Examples:C
* Parameterized tests:Java (with jflex and line numbers):Examples:C4
* Parameterized tests:Java (with jflex and line numbers):Examples:JavaletteLight
* Parameterized tests:Java (with jflex and line numbers):Examples:LBNF
* Parameterized tests:Java (with jflex and line numbers):Examples:java
* Parameterized tests:Java (with jflex and line numbers):Examples:Calc
* Parameterized tests:Java (with jflex and line numbers):Examples:fstStudio
* Regression tests:#222 Haskell: printing of Integer lists with separator
* Regression tests:#30 With -d option XML module is not generated inside the directory
* Regression tests:#31 Problem with multiple `rules` declaration with a common prefix
* Regression tests:#60 Compilation error in Java when a production uses more than one user-defined token
* Regression tests:#108 C like comments and alex
* Regression tests:#110 Parse error while building BNFC generated parser
* Regression tests:#111 Custom tokens in OCaml
* Regression tests:#114 List category as entry point
* Regression tests:#113 BNFC to Java creates non-compilable code when using user-defined tokens in grammar
* Regression tests:#127 Problems with C and entrypoints
* Regression tests:#128 Cannot use B as a constructor in haskell
* Regression tests:#151 Shouldn't print all categories in error message
* Regression tests:#159 String rendering in Java does not work
* Regression tests:#170 Module Xml cannot be compiled with GADT backend (--xml)
* Regression tests:#170 Module Xml cannot be compiled with GADT backend (--xmlt)
* Regression tests:#172 Prefixes not generated correctly in CPP
* Layout parsing test:Haskell (with functor):399_TopLayoutStop
* Layout parsing test:Haskell:356_LayoutSnocList
* Layout parsing test:Haskell/GADT:194_layout
* Layout parsing test:Haskell & Agda:194_layout
* Layout parsing test:Haskell:352_TopLayoutOnly
* Layout parsing test:Haskell (with functor):Alfa
* Layout parsing test:Haskell (with functor):cubicaltt
* OutputParser:parseOutput:parses a simple output (?:0)
* OutputParser:parseOutput:parses an example output (?:0)
* OutputParser:parseOutput:strips spaces arounds lines (?:0)
* OutputParser:abstractSyntaxHeader:returns true on valid header (?:0)
* OutputParser:linearizedTreeHeader:returns true on valid header (?:0)
* Pygments backend:Pygments Backend
```
</details>