# lexer/parserのデバッグ

## Test用のcmake設定

<details>
<summary>セグフォのデバッグのため、backward-cppを再び使う</summary>

```cmake
message(STATUS "Entering directory .")
cmake_minimum_required(VERSION 3.1.0 FATAL_ERROR)
project(root CXX)

add_subdirectory(backward-cpp)

include_directories(${root_SOURCE_DIR} ${root_BINARY_DIR})
find_package(FLEX REQUIRED)
find_package(BISON REQUIRED)

flex_target(lexer nask.ll "${CMAKE_CURRENT_BINARY_DIR}/Lexer.cc")
bison_target(parser nask.yy "${CMAKE_CURRENT_BINARY_DIR}/Parser.cc")

set(Testnask_SRCS
  Absyn.cc
  Absyn.hh
  Buffer.cc
  Buffer.hh
  Test.cc
  ${CMAKE_CURRENT_BINARY_DIR}/Parser.cc
  Parser.hh
  ParserError.hh
  ${CMAKE_CURRENT_BINARY_DIR}/Lexer.cc
  Skeleton.cc
  Skeleton.hh
  Printer.cc
  Printer.hh
  Driver.cc
  Driver.hh
  Scanner.hh)

add_executable(Testnask ${Testnask_SRCS} ${BACKWARD_ENABLE})
set_property(TARGET Testnask PROPERTY CXX_STANDARD 14)
add_backward(Testnask)
target_link_libraries(Testnask bfd)
target_link_libraries(Testnask dl)
```
</details>

同じディレクトリにビルドシェル(rebuild.sh)を置く
```shell
#!/bin/bash

rm -rf ./build
cmake -H. -Bbuild -G "Ninja" -DCMAKE_BUILD_TYPE=Debug
cmake --build build
#cd build && cd ..
```

## cloneでセグフォ

- std::moveしてないだけだった

<details>
<summary>ログ</summary>

```bison
// #0    Source "/home/hiroyuki/git/bnfc-nask/build/nask.yy", line 431, in parse [0x562ebb114e22]
// Segmentation fault (Address not mapped to object [(nil)])

ListMnemonicArgs : MnemonicArgs {
  $$ = std::make_unique<ListMnemonicArgs>();
  $$->cons(
    $1->clone()  <-- line 431, in parse
  );
  driver.listmnemonicargs_ = std::move($$);
 }
  | MnemonicArgs _COMMA ListMnemonicArgs { $3->cons($1->clone()); driver.listmnemonicargs_ = std::move($$); }
;
```
</details>

## ASTのデバッグが必要

- どうやらbison/flexで作成したASTのクラス内にデータがうまく入っていない
  - もう少し小さなBNFを使い、デバッグする

以下のようなテキストを読み込むとして
```shell
$ cat test.txt 
23 + 4 * 70
```

以下、コメント

```bison
%start Exp

%%

Exp : Exp _PLUS Exp1 { $$ = std::make_unique<EAdd>($1, $3); } // トップ要素がExp(`%start Exp`)なので
  | Exp _MINUS Exp1 { $$ = std::make_unique<ESub>($1, $3); }  // 最終的な読み出し結果を driver.exp_ = std::move($$); で
  | Exp1 { $$ = std::move($1); }                              // 格納しないといけない（逆に、トップ要素以外ではstd::moveをするとまずい）
;
Exp1 : Exp1 _STAR Exp2 { $$ = std::make_unique<EMul>($1, $3); }
  | Exp1 _SLASH Exp2 { $$ = std::make_unique<EDiv>($1, $3); }
  | Exp2 { $$ = std::move($1); }
;
Exp2 : _INTEGER_ { $$ = std::make_unique<EInt>($1); }  <-- テキストのうち23, 4, 70等はここで読み込めている
  | _LPAREN Exp _RPAREN { $$ = std::move($2); }
;
```


全体的にshared_ptrに変えて、素直にコピーしたほうが良さそう

```bison
%start Exp

%%

Exp : Exp _PLUS Exp1 { $$ = std::make_shared<EAdd>($1, $3); } // トップ要素がExp(`%start Exp`)なので
  | Exp _MINUS Exp1 { $$ = std::make_shared<ESub>($1, $3); }  // 最終的な読み出し結果を driver.exp_ = std::move($$); で
  | Exp1 { $$ = std::move($1); }                              // 格納しないといけない（逆に、トップ要素以外ではstd::moveをするとまずい）
;
Exp1 : Exp1 _STAR Exp2 { $$ = std::make_shared<EMul>($1, $3); }
  | Exp1 _SLASH Exp2 { $$ = std::make_shared<EDiv>($1, $3); }
  | Exp2 { $$ = std::move($1); }
;
Exp2 : _INTEGER_ { $$ = std::make_shared<EInt>($1); }  <-- テキストのうち23, 4, 70等はここで読み込めている
  | _LPAREN Exp _RPAREN { $$ = std::move($2); }
;
```