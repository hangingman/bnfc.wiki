マニュアルに色々書いてある


>When the directive **%locations** is used, the C++ parser supports location tracking, see Tracking Locations.
>
>By default, two auxiliary classes define a position, a single point in a file, and a location, a range composed of a pair of positions >(possibly spanning several files). If the %define variable api.location.type is defined, then these classes will not be generated, and the >user defined type will be used. 

[10.1.5 C++ Location Values](https://www.gnu.org/software/bison/manual/html_node/C_002b_002b-Location-Values.html)


>in the C generated code, the YYLTYPE type name. When YYLTYPE is not defined, 
>Bison uses a default structure type with four members: 

```cpp
typedef struct YYLTYPE
{
  int first_line;
  int first_column;
  int last_line;
  int last_column;
} YYLTYPE;
```

C++ではどうなるのだろうか

[3.5.1 Data Type of Locations](https://www.gnu.org/software/bison/manual/html_node/Location-Type.html)

### 書き換え

Cモードでは
```
@$.first_line
```

と書けていたものは

```
@$.begin.line
```

のようになるようだ
- [example::location Class Reference](https://panthema.net/2007/flex-bison-cpp-example/flex-bison-cpp-example-0.1.2/doxygen-html/classexample_1_1location.html)
- [example::position Class Reference](https://panthema.net/2007/flex-bison-cpp-example/flex-bison-cpp-example-0.1.2/doxygen-html/classexample_1_1position.html)
