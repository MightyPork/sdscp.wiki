# SDSCP, the SDS-C preprocessor

SDSCP adds better syntax and more powerful features to [SDS-C](http://wiki.merenienergie.cz/index.php/Sdsc_sysf).

The SDS-C language is very limited, and the compiler has a lot of bugs that limit you even further. SDSCP tries to fix this by converting your code to SDS-C-compatible syntax.


## What you get

This feature list will grow, as more features are implemented.

- `#include` directive for combining multiple files
- Constant, function-like and array-like macros with `#define`
- Code branching with `#ifdef`, `#ifndef`, `#else` and `#endif`
- Improved syntax:
  - Function declarations must have parentheses (`foo() {...}`)
  - Strings are in double quotes (`"Hello"`), chars in single (`'c'`)
- Output code it is properly formatted and cleaned up.
- The `sys.c` file provides some useful macros to work with the `sys[]` array


## Planned features

- More control structures:
  - Improved `if else` (buggy in SDS-C compiler)
  - Loops `for`, `while`, `do while`
  - Switch statement
- Expression as array index (does not work in SDS-C!)
- Local variables, return values, function arguments
- Avoiding of the function count limit in SDS-C

