# Introduction

Evi is a general-purpose, low-level, procedual, compiled programming language with lexical variable scope and static typing. It offers an efficient and quick programming experience with its absence of keywords but otherwise c-like syntax.

The official Evi implementation is written in C++ and uses the LLVM project as backend to compile your code reliably and efficiently to a standalone executable. If specified, the Evi compiler can also generate unlinked object files, LLVM IR or an abstract syntax tree (AST) of your program. The implementation uses any proper c compiler (such as GCC or Clang) configured when built in order to invoke the linker.

Evi also comes with its own standard library (currently under development), the documentation for which can be found [here](StandardLibrary.md).

Not unlike most reference manuals this one is not complete and might leave some questions unanswered. Please feel free to [contact me](mailto:sjoerd@marsenaar.com). Do however mind that the Evi language, including its documentation, are still in development. Some example files can be found in the `test` directory the [Evi github repository](https://github.com/SjVer/Evi-Lang).

<br><hr>
Next: [2 – Hello World](https://github.com/SjVer/Evi-Lang/wiki/Hello-World)
