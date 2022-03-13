[Calc++ Scanner](https://www.gnu.org/software/bison/manual/html_node/Calc_002b_002b-Scanner.html) に記載の通りにすれば良いとは思う

## Bison/Flex location周りの構造

- `.l` ファイルの中で、yylex実行時のlocationの処理を記述できる
```
%{
  // Code run each time a pattern is matched.
  # define YY_USER_ACTION  loc.columns (yyleng);
%}

%%

%{
  // A handy shortcut to the location held by the driver.
  yy::location& loc = drv.location;
  // Code run each time yylex is called.
  loc.step ();
%}

{blank}+   loc.step ();
\n+        loc.lines (yyleng); loc.step ();
```

- `drv` はDriverクラスのことで、YY_DECLの定義を書く際に引数に入っているから参照できるのだと思われる
```
// Give Flex the prototype of yylex we want ...
# define YY_DECL \
  yy::parser::symbol_type yylex (driver& drv)
// ... and declare it for the parser's sake.
YY_DECL;
```

今は以下のように `Scanner.hh` に `YY_DECL` を設定している

```
// Flex expects the signature of yylex to be defined in the macro YY_DECL, and
// the C++ parser expects it to be declared.
#ifndef YY_DECL
#define YY_DECL \
    int         \
    Nask::NaskScanner::lex(                        \
    Nask::NaskParser::semantic_type* const yylval, \
    Nask::NaskParser::location_type* yylloc        \
    )
#endif
```

## 修正箇所

なんかyyファイルの中で、以下のような処理を書きたいのだがCのIFとC++のIFで名称が違うように見える。
```
| _KW_XOR { 
                $$ = std::make_shared<OpcodesXOR>();
                $$->line_number = @$.first_line;
                $$->char_number = @$.first_column;
                driver.opcode_ = $$;
        }
```

- C向けIFのドキュメント
  - [3.6.1 Data Type of Locations](http://gnu.ist.utl.pt/software/bison/manual/html_mono/bison.html#Location-Type)

```
     // 構造体の中に行数と処理対象の文字列の範囲情報が平たく設定されている
     typedef struct YYLTYPE
     {
       int first_line;
       int first_column;
       int last_line;
       int last_column;
     } YYLTYPE;
```

- C++向けIFのドキュメントは以下
  - [10.1.5.2 C++ location](https://www.gnu.org/software/bison/manual/html_node/C_002b_002b-location.html)
  - [10.1.5.1 C++ position](https://www.gnu.org/software/bison/manual/html_node/C_002b_002b-position.html)

C++の方はどうやらlocationが行数、positionが文字数の範囲を保持するようだ

- コンストラクタ
```location (const position& begin, const position& end)```

```cpp
  class location
  {
  public:
    /// Type for file name.
    typedef position::filename_type filename_type;
    /// Type for line and column numbers.
    typedef position::counter_type counter_type;

  ...

  public:
    /// Beginning of the located region.
    position begin;
    /// End of the located region.
    position end;
  };



  /// A point in a source file.
  class position
  {
  public:
    /// Type for file name.
    typedef const std::string filename_type;
    /// Type for line and column numbers.
    typedef int counter_type;

  ...

    /// File name to which this position refers.
    filename_type* filename;
    /// Current line number.
    counter_type line;
    /// Current column number.
    counter_type column;

  private:
    /// Compute max (min, lhs+rhs).
    static counter_type add_ (counter_type lhs, counter_type rhs, counter_type min)
    {
      return lhs + rhs < min ? min : lhs + rhs;
    }
  };
```

書き換え後

```
| _KW_XOR { 
                $$ = std::make_shared<OpcodesXOR>();
                $$->line_number = @$.begin;
                $$->char_number = @$.end;
                driver.opcode_ = $$;
        }
```
