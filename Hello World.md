# 2 – Hello World

This is the traditional "Hello World!" program implemented in Evi:

<!-- <a href="https://github.com/SjVer/Evi-Lang/blob/main/test/hello_world.evi"><img src="img/hello_world.png" alt="hello_world" width=55%></a> -->
<a href="https://github.com/SjVer/Evi-Lang/wiki/samples/hello_world.evi"><img src="img/hello_world.png" alt="hello_world" width=55%></a>

Let's break this down line by line.<br>
The file starts with a preprocessor directive: `#apply "std/io"`. This lets the compiler know that we'll be using the input/output header from the standard library, which includes functions like `printf`. (More on including files can be found in [§6.1](The-Preprocessor#61--Including-Files)). <br>
Then comes the declaration/definition of the `main` function. This function must be defined in each project and is the entry point of the program. (More on that [here](???)). <br>
Immediatly after that line comes the `body` of the function. It is surrounded by curly braces and contains the code that belongs to function `main`. <br>
The body of the function consists of two `statements`: the call of the `printf` function, and a `return statement`. The first simply calls the function from the "std/io" header that prints a string, and the latter returns the integer value 0. <br>
That's everything that makes up a "Hello World!" program in Evi. You can test it (and validate your Evi installation) by compiling and running it using the following commands:

```sh
user@host:/some/directory $ evi hello_world.evi # your file
user@host:/some/directory $ ./hello_world
Hello World!
user@host:/some/directory $ _
```

on Linux, or

```PowerShell
C:\Some\Directory> evi hello_world.evi # your file
C:\Some\Directory> ./hello_world.exe
Hello World!
C:\Some\Directory> _
```

on Windows (not yet officially supported). <br>

The Hello World example and others can be found in the `test/` directory of the [Evi github repository](https://github.com/SjVer/Evi-Lang).

<br><hr>
Next: [3 – Basic Concepts](Basic-Concepts)
