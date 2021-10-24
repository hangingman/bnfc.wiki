# Bisonのunionをvariantに移行する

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