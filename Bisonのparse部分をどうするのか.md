# Bisonのparse部分をどうするのか

## 元の構造(C言語ベース)とC++の構造比較

- 元の構造(C言語ベース)

```cpp
// https://github.com/HobbyOSs/opennask/blob/master/src/bnfc/parser.hh
// parser.H
Program* pProgram(FILE *inp);

// https://github.com/HobbyOSs/opennask/blob/b60f72b7c32adffab234fdf544d82684b278e91b/src/bnfc/parser.cc#L4393
// parser.C
/* Entrypoint: parse Program* from file. */
Program* pProgram(FILE *inp)
{
  YYSTYPE result;
  yyscan_t scanner = nask__initialize_lexer(inp);
  if (!scanner) {
    fprintf(stderr, "Failed to initialize lexer.\n");
    return 0;
  }
  int error = yyparse(scanner, &result);
  nask_lex_destroy(scanner);
  if (error)
  { /* Failure */
    return 0;
  }
  else
  { /* Success */
    return result.program_;
  }
}
```

- C++ベース

```cpp

void
Nask::NaskDriver::parse( const char * const filename )
{
    /**
     * Remember, if you want to have checks in release mode
     * then this needs to be an if statement
     */
    assert( filename != nullptr );
    std::ifstream in_file( filename );
    if( ! in_file.good() )
    {
        exit( EXIT_FAILURE );
    }
    parse_helper( in_file );
    return;
}

void
Nask::NaskDriver::parse( std::istream &stream )
{
    if( ! stream.good()  && stream.eof() ) {
        return;
    }
    parse_helper( stream );
    return;
}

void
Nask::NaskDriver::parse_helper( std::istream &stream )
{

    scanner.reset();
    try {
        scanner = std::make_unique<Nask::NaskScanner>( &stream );
    } catch( std::bad_alloc &ba ) {
        std::cerr << "Failed to allocate scanner: ("
                  << ba.what()
                  << "), exiting!!\n";
        exit( EXIT_FAILURE );
    }

    parser.reset();
    try {
        parser = std::make_unique<Nask::NaskParser>((*scanner), (*this));
    } catch( std::bad_alloc &ba ) {
        std::cerr << "Failed to allocate parser: ("
                  << ba.what()
                  << "), exiting!!\n";
        exit( EXIT_FAILURE );
    }
    const int accept( 0 );
    if( parser->parse() != accept ) {
        std::cerr << "Parse failed!!\n";
    }
    return;
}

```
