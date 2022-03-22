# 手順

```
$ cd /path/to/bnfc

// 必要であれば
$ cabal update

// コンパイル済みバイナリをcabalの実行ファイルインストールディレクトリへ
$ cabal install all:exes --overwrite-policy=always

// testingディレクトリに移動
$ cd testing/

// JavaはJava11である必要がある
$ java -version
openjdk version "11.0.12" 2021-07-20
OpenJDK Runtime Environment (build 11.0.12+7-post-Debian-2)
OpenJDK 64-Bit Server VM (build 11.0.12+7-post-Debian-2, mixed mode, sharing)

// 環境変数読み込み
$ . scripts/env
$ make 2>&1 | tee make-log
```

## 失敗しているテスト

```shell
* Tests:     626
* Passed:    300
* Pending:   0
* Failures:  1
* Errors:    325
* Timed out: 0
* Filtered:  0

* Failures:
  * Parameterized tests:C++ (with line numbers):C++ (with line numbers):100_coercion_lists

* Errors:
  * Regression tests:#172 Prefixes not generated correctly in CPP
  * Regression tests:#159 String rendering in Java does not work
  * Regression tests:#127 Problems with C and entrypoints
  * Regression tests:#60 Compilation error in Java when a production uses more than one user-defined token
  * Parameterized tests:Java (with jflex and line numbers):Examples:fstStudio
  * Parameterized tests:Java (with jflex and line numbers):Examples:Calc
  * Parameterized tests:Java (with jflex and line numbers):Examples:java
  * Parameterized tests:Java (with jflex and line numbers):Examples:LBNF
  * Parameterized tests:Java (with jflex and line numbers):Examples:JavaletteLight
  * Parameterized tests:Java (with jflex and line numbers):Examples:C4
  * Parameterized tests:Java (with jflex and line numbers):Examples:C
  * Parameterized tests:Java (with jflex and line numbers):Examples:Prolog
  * Parameterized tests:Java (with jflex and line numbers):Examples:OCL
  * Parameterized tests:Java (with jflex and line numbers):Examples:gf
  * Parameterized tests:Java (with jflex and line numbers):Examples:test
  * Parameterized tests:Java (with jflex and line numbers):Examples:cpp
  * Parameterized tests:Java (with jflex and line numbers):Respects entrypoint directive
  * Parameterized tests:Java (with jflex and line numbers):Test program exits with code 1 on failure
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):149
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):comments
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):100_coercion_lists
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):289_LexerKeywords
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):249_unicode
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):204_InternalToken
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):210_NumberedCatWithoutCoerce
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):202_comments
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):70_WhiteSpaceSeparator
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):222_IntegerList
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):256_Regex
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):278_Keywords
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):235_SymbolsOverlapTokens
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):358_MixFixLists
  * Parameterized tests:Java (with jflex and line numbers):Java (with jflex and line numbers):266_define
  * Parameterized tests:Java (with jflex and line numbers):distclean removes all generated files
  * Parameterized tests:Java (with jflex):Examples:fstStudio
  * Parameterized tests:Java (with jflex):Examples:Calc
  * Parameterized tests:Java (with jflex):Examples:java
  * Parameterized tests:Java (with jflex):Examples:LBNF
  * Parameterized tests:Java (with jflex):Examples:JavaletteLight
  * Parameterized tests:Java (with jflex):Examples:C4
  * Parameterized tests:Java (with jflex):Examples:C
  * Parameterized tests:Java (with jflex):Examples:Prolog
  * Parameterized tests:Java (with jflex):Examples:OCL
  * Parameterized tests:Java (with jflex):Examples:gf
  * Parameterized tests:Java (with jflex):Examples:test
  * Parameterized tests:Java (with jflex):Examples:cpp
  * Parameterized tests:Java (with jflex):Respects entrypoint directive
  * Parameterized tests:Java (with jflex):Test program exits with code 1 on failure
  * Parameterized tests:Java (with jflex):Java (with jflex):149
  * Parameterized tests:Java (with jflex):Java (with jflex):comments
  * Parameterized tests:Java (with jflex):Java (with jflex):100_coercion_lists
  * Parameterized tests:Java (with jflex):Java (with jflex):289_LexerKeywords
  * Parameterized tests:Java (with jflex):Java (with jflex):249_unicode
  * Parameterized tests:Java (with jflex):Java (with jflex):204_InternalToken
  * Parameterized tests:Java (with jflex):Java (with jflex):210_NumberedCatWithoutCoerce
  * Parameterized tests:Java (with jflex):Java (with jflex):202_comments
  * Parameterized tests:Java (with jflex):Java (with jflex):70_WhiteSpaceSeparator
  * Parameterized tests:Java (with jflex):Java (with jflex):222_IntegerList
  * Parameterized tests:Java (with jflex):Java (with jflex):256_Regex
  * Parameterized tests:Java (with jflex):Java (with jflex):278_Keywords
  * Parameterized tests:Java (with jflex):Java (with jflex):235_SymbolsOverlapTokens
  * Parameterized tests:Java (with jflex):Java (with jflex):358_MixFixLists
  * Parameterized tests:Java (with jflex):Java (with jflex):266_define
  * Parameterized tests:Java (with jflex):distclean removes all generated files
  * Parameterized tests:Java (with namespace):Examples:fstStudio
  * Parameterized tests:Java (with namespace):Examples:Calc
  * Parameterized tests:Java (with namespace):Examples:java
  * Parameterized tests:Java (with namespace):Examples:LBNF
  * Parameterized tests:Java (with namespace):Examples:JavaletteLight
  * Parameterized tests:Java (with namespace):Examples:C4
  * Parameterized tests:Java (with namespace):Examples:C
  * Parameterized tests:Java (with namespace):Examples:Prolog
  * Parameterized tests:Java (with namespace):Examples:OCL
  * Parameterized tests:Java (with namespace):Examples:gf
  * Parameterized tests:Java (with namespace):Examples:test
  * Parameterized tests:Java (with namespace):Examples:cpp
  * Parameterized tests:Java (with namespace):Respects entrypoint directive
  * Parameterized tests:Java (with namespace):Test program exits with code 1 on failure
  * Parameterized tests:Java (with namespace):Java (with namespace):149
  * Parameterized tests:Java (with namespace):Java (with namespace):comments
  * Parameterized tests:Java (with namespace):Java (with namespace):100_coercion_lists
  * Parameterized tests:Java (with namespace):Java (with namespace):289_LexerKeywords
  * Parameterized tests:Java (with namespace):Java (with namespace):249_unicode
  * Parameterized tests:Java (with namespace):Java (with namespace):204_InternalToken
  * Parameterized tests:Java (with namespace):Java (with namespace):210_NumberedCatWithoutCoerce
  * Parameterized tests:Java (with namespace):Java (with namespace):202_comments
  * Parameterized tests:Java (with namespace):Java (with namespace):70_WhiteSpaceSeparator
  * Parameterized tests:Java (with namespace):Java (with namespace):222_IntegerList
  * Parameterized tests:Java (with namespace):Java (with namespace):256_Regex
  * Parameterized tests:Java (with namespace):Java (with namespace):278_Keywords
  * Parameterized tests:Java (with namespace):Java (with namespace):235_SymbolsOverlapTokens
  * Parameterized tests:Java (with namespace):Java (with namespace):358_MixFixLists
  * Parameterized tests:Java (with namespace):Java (with namespace):266_define
  * Parameterized tests:Java (with namespace):distclean removes all generated files
  * Parameterized tests:Java (with line numbers):Examples:fstStudio
  * Parameterized tests:Java (with line numbers):Examples:Calc
  * Parameterized tests:Java (with line numbers):Examples:java
  * Parameterized tests:Java (with line numbers):Examples:LBNF
  * Parameterized tests:Java (with line numbers):Examples:JavaletteLight
  * Parameterized tests:Java (with line numbers):Examples:C4
  * Parameterized tests:Java (with line numbers):Examples:C
  * Parameterized tests:Java (with line numbers):Examples:Prolog
  * Parameterized tests:Java (with line numbers):Examples:OCL
  * Parameterized tests:Java (with line numbers):Examples:gf
  * Parameterized tests:Java (with line numbers):Examples:test
  * Parameterized tests:Java (with line numbers):Examples:cpp
  * Parameterized tests:Java (with line numbers):Respects entrypoint directive
  * Parameterized tests:Java (with line numbers):Test program exits with code 1 on failure
  * Parameterized tests:Java (with line numbers):Java (with line numbers):149
  * Parameterized tests:Java (with line numbers):Java (with line numbers):comments
  * Parameterized tests:Java (with line numbers):Java (with line numbers):100_coercion_lists
  * Parameterized tests:Java (with line numbers):Java (with line numbers):289_LexerKeywords
  * Parameterized tests:Java (with line numbers):Java (with line numbers):249_unicode
  * Parameterized tests:Java (with line numbers):Java (with line numbers):204_InternalToken
  * Parameterized tests:Java (with line numbers):Java (with line numbers):210_NumberedCatWithoutCoerce
  * Parameterized tests:Java (with line numbers):Java (with line numbers):202_comments
  * Parameterized tests:Java (with line numbers):Java (with line numbers):70_WhiteSpaceSeparator
  * Parameterized tests:Java (with line numbers):Java (with line numbers):222_IntegerList
  * Parameterized tests:Java (with line numbers):Java (with line numbers):256_Regex
  * Parameterized tests:Java (with line numbers):Java (with line numbers):278_Keywords
  * Parameterized tests:Java (with line numbers):Java (with line numbers):235_SymbolsOverlapTokens
  * Parameterized tests:Java (with line numbers):Java (with line numbers):358_MixFixLists
  * Parameterized tests:Java (with line numbers):Java (with line numbers):266_define
  * Parameterized tests:Java (with line numbers):distclean removes all generated files
  * Parameterized tests:Java:Examples:fstStudio
  * Parameterized tests:Java:Examples:Calc
  * Parameterized tests:Java:Examples:java
  * Parameterized tests:Java:Examples:LBNF
  * Parameterized tests:Java:Examples:JavaletteLight
  * Parameterized tests:Java:Examples:C4
  * Parameterized tests:Java:Examples:C
  * Parameterized tests:Java:Examples:Prolog
  * Parameterized tests:Java:Examples:OCL
  * Parameterized tests:Java:Examples:gf
  * Parameterized tests:Java:Examples:test
  * Parameterized tests:Java:Examples:cpp
  * Parameterized tests:Java:Respects entrypoint directive
  * Parameterized tests:Java:Test program exits with code 1 on failure
  * Parameterized tests:Java:Java:149
  * Parameterized tests:Java:Java:comments
  * Parameterized tests:Java:Java:100_coercion_lists
  * Parameterized tests:Java:Java:289_LexerKeywords
  * Parameterized tests:Java:Java:249_unicode
  * Parameterized tests:Java:Java:204_InternalToken
  * Parameterized tests:Java:Java:210_NumberedCatWithoutCoerce
  * Parameterized tests:Java:Java:202_comments
  * Parameterized tests:Java:Java:70_WhiteSpaceSeparator
  * Parameterized tests:Java:Java:222_IntegerList
  * Parameterized tests:Java:Java:256_Regex
  * Parameterized tests:Java:Java:278_Keywords
  * Parameterized tests:Java:Java:235_SymbolsOverlapTokens
  * Parameterized tests:Java:Java:358_MixFixLists
  * Parameterized tests:Java:Java:266_define
  * Parameterized tests:Java:distclean removes all generated files
  * Parameterized tests:Haskell/GADT:Haskell/GADT:289_LexerKeywords
  * Parameterized tests:Java (with antlr):Examples:fstStudio
  * Parameterized tests:Java (with antlr):Examples:Calc
  * Parameterized tests:Java (with antlr):Examples:LBNF
  * Parameterized tests:Java (with antlr):Examples:JavaletteLight
  * Parameterized tests:Java (with antlr):Examples:C4
  * Parameterized tests:Java (with antlr):Examples:C
  * Parameterized tests:Java (with antlr):Examples:Prolog
  * Parameterized tests:Java (with antlr):Examples:OCL
  * Parameterized tests:Java (with antlr):Examples:gf
  * Parameterized tests:Java (with antlr):Examples:test
  * Parameterized tests:Java (with antlr):Examples:cpp
  * Parameterized tests:Java (with antlr):Respects entrypoint directive
  * Parameterized tests:Java (with antlr):Test program exits with code 1 on failure
  * Parameterized tests:Java (with antlr):Java (with antlr):149
  * Parameterized tests:Java (with antlr):Java (with antlr):comments
  * Parameterized tests:Java (with antlr):Java (with antlr):100_coercion_lists
  * Parameterized tests:Java (with antlr):Java (with antlr):289_LexerKeywords
  * Parameterized tests:Java (with antlr):Java (with antlr):249_unicode
  * Parameterized tests:Java (with antlr):Java (with antlr):204_InternalToken
  * Parameterized tests:Java (with antlr):Java (with antlr):210_NumberedCatWithoutCoerce
  * Parameterized tests:Java (with antlr):Java (with antlr):202_comments
  * Parameterized tests:Java (with antlr):Java (with antlr):70_WhiteSpaceSeparator
  * Parameterized tests:Java (with antlr):Java (with antlr):222_IntegerList
  * Parameterized tests:Java (with antlr):Java (with antlr):256_Regex
  * Parameterized tests:Java (with antlr):Java (with antlr):278_Keywords
  * Parameterized tests:Java (with antlr):Java (with antlr):235_SymbolsOverlapTokens
  * Parameterized tests:Java (with antlr):Java (with antlr):358_MixFixLists
  * Parameterized tests:Java (with antlr):Java (with antlr):266_define
  * Parameterized tests:Java (with antlr):distclean removes all generated files
  * Parameterized tests:C (with line numbers):Examples:fstStudio
  * Parameterized tests:C (with line numbers):Examples:Calc
  * Parameterized tests:C (with line numbers):Examples:java
  * Parameterized tests:C (with line numbers):Examples:LBNF
  * Parameterized tests:C (with line numbers):Examples:JavaletteLight
  * Parameterized tests:C (with line numbers):Examples:C4
  * Parameterized tests:C (with line numbers):Examples:C
  * Parameterized tests:C (with line numbers):Examples:Prolog
  * Parameterized tests:C (with line numbers):Examples:OCL
  * Parameterized tests:C (with line numbers):Examples:gf
  * Parameterized tests:C (with line numbers):Examples:test
  * Parameterized tests:C (with line numbers):Examples:cpp
  * Parameterized tests:C (with line numbers):Respects entrypoint directive
  * Parameterized tests:C (with line numbers):Test program exits with code 1 on failure
  * Parameterized tests:C (with line numbers):C (with line numbers):149
  * Parameterized tests:C (with line numbers):C (with line numbers):comments
  * Parameterized tests:C (with line numbers):C (with line numbers):100_coercion_lists
  * Parameterized tests:C (with line numbers):C (with line numbers):289_LexerKeywords
  * Parameterized tests:C (with line numbers):C (with line numbers):249_unicode
  * Parameterized tests:C (with line numbers):C (with line numbers):204_InternalToken
  * Parameterized tests:C (with line numbers):C (with line numbers):210_NumberedCatWithoutCoerce
  * Parameterized tests:C (with line numbers):C (with line numbers):202_comments
  * Parameterized tests:C (with line numbers):C (with line numbers):70_WhiteSpaceSeparator
  * Parameterized tests:C (with line numbers):C (with line numbers):222_IntegerList
  * Parameterized tests:C (with line numbers):C (with line numbers):256_Regex
  * Parameterized tests:C (with line numbers):C (with line numbers):278_Keywords
  * Parameterized tests:C (with line numbers):C (with line numbers):235_SymbolsOverlapTokens
  * Parameterized tests:C (with line numbers):C (with line numbers):358_MixFixLists
  * Parameterized tests:C (with line numbers):C (with line numbers):266_define
  * Parameterized tests:C (with line numbers):distclean removes all generated files
  * Parameterized tests:C:Examples:fstStudio
  * Parameterized tests:C:Examples:Calc
  * Parameterized tests:C:Examples:java
  * Parameterized tests:C:Examples:LBNF
  * Parameterized tests:C:Examples:JavaletteLight
  * Parameterized tests:C:Examples:C4
  * Parameterized tests:C:Examples:C
  * Parameterized tests:C:Examples:Prolog
  * Parameterized tests:C:Examples:OCL
  * Parameterized tests:C:Examples:gf
  * Parameterized tests:C:Examples:test
  * Parameterized tests:C:Examples:cpp
  * Parameterized tests:C:Respects entrypoint directive
  * Parameterized tests:C:Test program exits with code 1 on failure
  * Parameterized tests:C:C:149
  * Parameterized tests:C:C:comments
  * Parameterized tests:C:C:100_coercion_lists
  * Parameterized tests:C:C:289_LexerKeywords
  * Parameterized tests:C:C:249_unicode
  * Parameterized tests:C:C:204_InternalToken
  * Parameterized tests:C:C:210_NumberedCatWithoutCoerce
  * Parameterized tests:C:C:202_comments
  * Parameterized tests:C:C:70_WhiteSpaceSeparator
  * Parameterized tests:C:C:222_IntegerList
  * Parameterized tests:C:C:256_Regex
  * Parameterized tests:C:C:278_Keywords
  * Parameterized tests:C:C:235_SymbolsOverlapTokens
  * Parameterized tests:C:C:358_MixFixLists
  * Parameterized tests:C:C:266_define
  * Parameterized tests:C:distclean removes all generated files
  * Parameterized tests:OCaml:OCaml:289_LexerKeywords
  * Parameterized tests:OCaml:OCaml:202_comments
  * Parameterized tests:OCaml/Menhir:OCaml/Menhir:289_LexerKeywords
  * Parameterized tests:OCaml/Menhir:OCaml/Menhir:202_comments
  * Parameterized tests:C++ (no STL):Examples:fstStudio
  * Parameterized tests:C++ (no STL):Examples:Calc
  * Parameterized tests:C++ (no STL):Examples:java
  * Parameterized tests:C++ (no STL):Examples:LBNF
  * Parameterized tests:C++ (no STL):Examples:JavaletteLight
  * Parameterized tests:C++ (no STL):Examples:C4
  * Parameterized tests:C++ (no STL):Examples:C
  * Parameterized tests:C++ (no STL):Examples:Prolog
  * Parameterized tests:C++ (no STL):Examples:OCL
  * Parameterized tests:C++ (no STL):Examples:gf
  * Parameterized tests:C++ (no STL):Examples:test
  * Parameterized tests:C++ (no STL):Examples:cpp
  * Parameterized tests:C++ (no STL):Respects entrypoint directive
  * Parameterized tests:C++ (no STL):Test program exits with code 1 on failure
  * Parameterized tests:C++ (no STL):C++ (no STL):149
  * Parameterized tests:C++ (no STL):C++ (no STL):comments
  * Parameterized tests:C++ (no STL):C++ (no STL):100_coercion_lists
  * Parameterized tests:C++ (no STL):C++ (no STL):289_LexerKeywords
  * Parameterized tests:C++ (no STL):C++ (no STL):249_unicode
  * Parameterized tests:C++ (no STL):C++ (no STL):204_InternalToken
  * Parameterized tests:C++ (no STL):C++ (no STL):210_NumberedCatWithoutCoerce
  * Parameterized tests:C++ (no STL):C++ (no STL):202_comments
  * Parameterized tests:C++ (no STL):C++ (no STL):70_WhiteSpaceSeparator
  * Parameterized tests:C++ (no STL):C++ (no STL):222_IntegerList
  * Parameterized tests:C++ (no STL):C++ (no STL):256_Regex
  * Parameterized tests:C++ (no STL):C++ (no STL):278_Keywords
  * Parameterized tests:C++ (no STL):C++ (no STL):235_SymbolsOverlapTokens
  * Parameterized tests:C++ (no STL):C++ (no STL):358_MixFixLists
  * Parameterized tests:C++ (no STL):C++ (no STL):266_define
  * Parameterized tests:C++ (no STL):distclean removes all generated files
  * Parameterized tests:C++ (with namespace):Examples:fstStudio
  * Parameterized tests:C++ (with namespace):Examples:Calc
  * Parameterized tests:C++ (with namespace):Examples:java
  * Parameterized tests:C++ (with namespace):Examples:LBNF
  * Parameterized tests:C++ (with namespace):Examples:JavaletteLight
  * Parameterized tests:C++ (with namespace):Examples:C4
  * Parameterized tests:C++ (with namespace):Examples:C
  * Parameterized tests:C++ (with namespace):Examples:Prolog
  * Parameterized tests:C++ (with namespace):Examples:OCL
  * Parameterized tests:C++ (with namespace):Examples:gf
  * Parameterized tests:C++ (with namespace):Examples:test
  * Parameterized tests:C++ (with namespace):Examples:cpp
  * Parameterized tests:C++ (with namespace):Respects entrypoint directive
  * Parameterized tests:C++ (with namespace):Test program exits with code 1 on failure
  * Parameterized tests:C++ (with namespace):C++ (with namespace):149
  * Parameterized tests:C++ (with namespace):C++ (with namespace):comments
  * Parameterized tests:C++ (with namespace):C++ (with namespace):100_coercion_lists
  * Parameterized tests:C++ (with namespace):C++ (with namespace):289_LexerKeywords
  * Parameterized tests:C++ (with namespace):C++ (with namespace):249_unicode
  * Parameterized tests:C++ (with namespace):C++ (with namespace):204_InternalToken
  * Parameterized tests:C++ (with namespace):C++ (with namespace):210_NumberedCatWithoutCoerce
  * Parameterized tests:C++ (with namespace):C++ (with namespace):202_comments
  * Parameterized tests:C++ (with namespace):C++ (with namespace):70_WhiteSpaceSeparator
  * Parameterized tests:C++ (with namespace):C++ (with namespace):222_IntegerList
  * Parameterized tests:C++ (with namespace):C++ (with namespace):256_Regex
  * Parameterized tests:C++ (with namespace):C++ (with namespace):278_Keywords
  * Parameterized tests:C++ (with namespace):C++ (with namespace):235_SymbolsOverlapTokens
  * Parameterized tests:C++ (with namespace):C++ (with namespace):358_MixFixLists
  * Parameterized tests:C++ (with namespace):C++ (with namespace):266_define
  * Parameterized tests:C++ (with namespace):distclean removes all generated files
  * Parameterized tests:C++ (with line numbers):Examples:fstStudio
  * Parameterized tests:C++ (with line numbers):Examples:java
  * Parameterized tests:C++ (with line numbers):Examples:LBNF
  * Parameterized tests:C++ (with line numbers):Examples:JavaletteLight
  * Parameterized tests:C++ (with line numbers):Examples:C4
  * Parameterized tests:C++ (with line numbers):Examples:C
  * Parameterized tests:C++ (with line numbers):Examples:OCL
  * Parameterized tests:C++ (with line numbers):Examples:gf
  * Parameterized tests:C++ (with line numbers):Examples:test
  * Parameterized tests:C++ (with line numbers):Examples:cpp
  * Parameterized tests:C++ (with line numbers):C++ (with line numbers):204_InternalToken
  * Parameterized tests:C++ (with line numbers):C++ (with line numbers):202_comments
  * Parameterized tests:C++ (with line numbers):C++ (with line numbers):70_WhiteSpaceSeparator
  * Parameterized tests:C++ (with line numbers):C++ (with line numbers):222_IntegerList
  * Parameterized tests:C++ (with line numbers):C++ (with line numbers):235_SymbolsOverlapTokens
  * Parameterized tests:C++ (with line numbers):C++ (with line numbers):358_MixFixLists
  * Parameterized tests:C++ (with line numbers):C++ (with line numbers):266_define
```