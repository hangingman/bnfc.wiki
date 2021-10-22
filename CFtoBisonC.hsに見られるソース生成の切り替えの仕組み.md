### CFtoBisonC.hs

以下にswitchの仕組みを記載する

```source/src/BNFC/Backend/CPP/STL.hs:``` の中で

- ```ParserMode``` がある

```haskell
makeCppStl :: SharedOptions -> CF -> MkFiles ()
makeCppStl opts cf = do
    let (hfile, cfile) = cf2CPPAbs (linenumbers opts) (inPackage opts) name cf
    mkCppFile "Absyn.H" hfile
    mkCppFile "Absyn.C" cfile
    mkCppFile "Buffer.H" bufferH
    mkCppFile "Buffer.C" $ bufferC "Buffer.H"
    let (flex, env) = cf2flex parserMode cf -- ← ***ここで使ってる***
    mkCppFileWithHint (name ++ ".l") flex
    mkCppFileWithHint (name ++ ".y") $ cf2Bison (linenumbers opts) parserMode cf env -- ← ***ここで使ってる***
    ...(コード略）...
  where
    ...(コード略）...
    -- Compile option used by Makefile
    compileOpt = if Ansi == ansi opts then "--ansi" else "-std=c++14"
    parserMode :: ParserMode  -- ← ***ここで定義***
    parserMode = CppParser (inPackage opts) prefix
    mkCppFile         x = mkfile x comment
    mkCppFileWithHint x = mkfile x commentWithEmacsModeHint
    -- Switch C++ generator module
    cf2CPPAbs = if Ansi == ansi opts then
                  cf2CPPAbsAnsi
                else
                  cf2CPPAbsBeyondAnsi
```

- ```source/src/BNFC/Backend/C/CFtoFlexC.hs``` にて以下のように`CParser`, `CppParser`での分岐を実装している
```haskell
data ParserMode
  = CParser Bool String    -- ^ @C@ (@False@) or @C++ no STL@ (@True@) mode, with @name@ to use as prefix.
  | CppParser InPackage String    -- ^ @C++@ mode, with optional package name

parserName :: ParserMode -> String
parserName = \case
  CParser   _ n -> n
  CppParser p n -> fromMaybe n p

parserPackage :: ParserMode -> InPackage
parserPackage = \case
  CParser   _ _ -> Nothing
  CppParser p _ -> p

cParser :: ParserMode -> Bool
cParser = \case
  CParser   b _ -> not b
  CppParser _ _ -> False

stlParser :: ParserMode -> Bool
stlParser = \case
  CParser   _ _ -> False
  CppParser _ _ -> True
```