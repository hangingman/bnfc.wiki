Welcome to the bnfc(fork) wiki!

### bnfc修正のためのメモ
- [bnfcのtestingディレクトリのテストを実行する](https://github.com/hangingman/bnfc/wiki/bnfc%E3%81%AEtesting%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E3%83%86%E3%82%B9%E3%83%88%E3%82%92%E5%AE%9F%E8%A1%8C%E3%81%99%E3%82%8B)
- [bnfcの構造の解析](https://github.com/hangingman/bnfc/wiki/bnfc%E3%81%AE%E6%A7%8B%E9%80%A0%E3%81%AE%E8%A7%A3%E6%9E%90)
- [CFtoBisonC.hsに見られるソース生成の切り替えの仕組み](https://github.com/hangingman/bnfc/wiki/CFtoBisonC.hs%E3%81%AB%E8%A6%8B%E3%82%89%E3%82%8C%E3%82%8B%E3%82%BD%E3%83%BC%E3%82%B9%E7%94%9F%E6%88%90%E3%81%AE%E5%88%87%E3%82%8A%E6%9B%BF%E3%81%88%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF)
- [Bisonのunionをvariantに移行する](https://github.com/hangingman/bnfc/wiki/Bison%E3%81%AEunion%E3%82%92variant%E3%81%AB%E7%A7%BB%E8%A1%8C%E3%81%99%E3%82%8B)
- [Bisonのparse部分をどうするのか](https://github.com/hangingman/bnfc/wiki/Bison%E3%81%AEparse%E9%83%A8%E5%88%86%E3%82%92%E3%81%A9%E3%81%86%E3%81%99%E3%82%8B%E3%81%AE%E3%81%8B)
- [lexer parserのデバッグ](https://github.com/hangingman/bnfc/wiki/lexer-parser%E3%81%AE%E3%83%87%E3%83%90%E3%83%83%E3%82%B0)
- [location周りの構造](https://github.com/hangingman/bnfc/wiki/location%E5%91%A8%E3%82%8A%E3%81%AE%E6%A7%8B%E9%80%A0)
- [bisonのyyファイルにおけるparseの問題](https://github.com/hangingman/bnfc/wiki/bison%E3%81%AEyy%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8Bparse%E3%81%AE%E5%95%8F%E9%A1%8C)
- [2023-06-18メモ](https://github.com/hangingman/bnfc/wiki/2023-06-18%E3%83%A1%E3%83%A2)

nixpkgを実行すると早い
https://github.com/marketplace/actions/cache-install-nix-packages

### 各種参考リンク

#### AST & smart-pointer 
- [Copy constructor for a class with unique_ptr](https://stackoverflow.com/a/16030243/2565527)
- [About %destructor is c++ mode](https://lists.gnu.org/archive/html/help-bison/2016-08/msg00014.html)

#### Bison+Flex c++ mode
- [C++11 std::unique_ptr as semantic value in Bison C++ mode](http://webcache.googleusercontent.com/search?q=cache:TVU3zRJ2NfEJ:www.comrite.com/wp/c11-stdunique_ptr-as-semantic-value-in-bison-c-mode/+&cd=4&hl=ja&ct=clnk&gl=jp&client=firefox-b-e)
- [Bison: スケルトンの選択 [Bison 3.4対応]](https://www.nslabs.jp/bison-skeletons.rhtml)
- [Bison 3.2 released](https://lwn.net/Articles/770138/)
- [C++11 std::unique_ptr as semantic value in Bison C++ mode](http://webcache.googleusercontent.com/search?q=cache:TVU3zRJ2NfEJ:www.comrite.com/wp/c11-stdunique_ptr-as-semantic-value-in-bison-c-mode/+&cd=4&hl=ja&ct=clnk&gl=jp&client=firefox-b-e)
- [Flex and Bison in C++](http://www.jonathanbeard.io/tutorials/FlexBisonC++)
- https://github.com/bingmann/flex-bison-cpp-example

#### AST & smart-pointer misc
- [Covariant Return Types and Smart Pointers](https://github.com/CppCodeReviewers/Covariant-Return-Types-and-Smart-Pointers)
- [Unique copy of vector<unique_ptr>](https://stackoverflow.com/questions/34797849/unique-copy-of-vectorunique-ptr)
- [スマートポインタ(shared_ptr)に対する共変(covariant)戻り型のメモ](https://teramonagi.hatenablog.com/entry/20130629/1372485862)
