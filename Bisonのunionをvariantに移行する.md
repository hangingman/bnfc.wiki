# Bisonのunionをvariantに移行する

## union -> variant
- [10.1.4.2 C++ Variants](https://www.gnu.org/software/bison/manual/html_node/C_002b_002b-Variants.html) より

以下のようなunionを使った定義が
```cpp
%union
{
  int ival;
  std::string* sval;
}
%token <ival> NUMBER;
%token <sval> STRING;
```

以下のように書ける
```cpp
%token <int> NUMBER;
%token <std::string> STRING;
```

## lexer/parserで使われる引数定義

この辺よくわからないので調べた。[Flex and Bison in C++](http://www.jonathanbeard.io/tutorials/FlexBisonC++)より…

```bison
// .yy ファイルの定義
// ref: https://alpha-netzilla.blogspot.com/2010/07/flex-bison.html
// ---
// 引数の設定
// パーサから呼び出すスキャナと引数を使って連携を取れる
// 参照渡しをすることでリエントラント(再入可能)な構文解析器の生成が可能となる
// 引数を使わない場合は、外部変数や外部関数を使うことになる
%lex-param   { yyscan_t scanner }  // サンプルだと %lex-param { calc_driver& driver }
%parse-param { yyscan_t scanner }  // サンプルだと %parse-param { calc_driver& driver }

// bnfcのyyscan_t はどこから来てるかと言うと, 以下のようにflex側の構造体をそのまま持ってきている。これいる？
, "/* The type yyscan_t is defined by flex, but we need it in the parser already. */"
, "#ifndef YY_TYPEDEF_YY_SCANNER_T"
, "#define YY_TYPEDEF_YY_SCANNER_T"
, "typedef void* yyscan_t;"
, "#endif"
```

以下の部分にも `%parse-param` が設定されている
```bison
/* Argument to the parser to be filled with the parsed tree. */
%parse-param { YYSTYPE *result }
```

どうやら `%parse-param` は複数回指定でき、順番に`yyparse`に渡されるみたいだ([4.1 The Parser Function yyparse](https://www.gnu.org/software/bison/manual/html_node/Parser-Function.html))。

- 方針: driver classを定義する
  - .yyファイル
    - `%define parser_class_name {xx_Parser}` を定義
  - Driverの実装
    - xx_Driver.C  ... Driverクラスの実装
    - xx_Driver.H  ... Driverクラスを定義
    - xx_Parser.H  ... `%define api.parser.class {xx_Parser}` を.yyファイルで定義しとく
    - xx_Scanner.H ... flexのscannerを定義 `xx_Scanner : public yyFlexLexer`

parseは内部でParserとScannerのオブジェクトを作成するので引数で渡す必要はなくなる

## 複数entry-point

- [13.5 Multiple start-symbols](https://www.gnu.org/software/bison/manual/html_node/Multiple-start_002dsymbols.html)
  - ダミーのtokenを用意することで複数entry-pointが実装可能

```cpp
%token START_FOO START_BAR;
%start start;
start:
  START_FOO foo
| START_BAR bar;
```





