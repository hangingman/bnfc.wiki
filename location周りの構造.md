[Calc++ Scanner](https://www.gnu.org/software/bison/manual/html_node/Calc_002b_002b-Scanner.html) に記載の通りにすれば良いとは思う


- `.l` ファイルの中で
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