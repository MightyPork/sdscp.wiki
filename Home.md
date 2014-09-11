# SDSCP, the SDS-C preprocessor

SDSCP adds better syntax to [SDS-C](http://wiki.merenienergie.cz/index.php/Sdsc_sysf).

The SDS-C language is very limited, and the compiler full of bugs.

SDSCP aims to fix both issues by converting your pretty C-like code into SDS-C (ugly and quirky).

## What you get

- `#include` directive for combining multiple files
- Constant, function-like and array-like macros with `#define`
- Code branching with `#ifdef`, `#ifndef`, `#else` and `#endif`
- Improved syntax:
  - Function declarations must have parentheses (`foo() {...}`)
  - Strings are in double quotes (`"Hello"`), chars in single (`'c'`)
- Output code it is properly formatted and cleaned up.
- The `sys.c` file provides some useful macros to work with the `sys[]` array

## With the "SDS2" renderer, also:

- More control structures:
  - Improved `if-else` (buggy in SDS-C compiler)
  - Loops `for`, `while`, `do-while`, also `break`, `continue`
  - `switch` statement
- Expression as array index (does not work in SDS-C!)
- Local variables, return values, function arguments
- Avoiding the function count limit in SDS-C
