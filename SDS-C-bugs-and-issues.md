# SDS-C bugs and issues

Here's a list of some SDS-C bugs and problems.

SDSCP tries to fix as many of them, as possible.

## Problems with syntax

- No control structures except `If-Else` and procedures.
- No function arguments or return values
- Can't use expression as array index, only variable or number.
- `++` and `--` mis-interpreted in expressions as `+ +` or `- -`
- Strings use single quotes, same as chars
- No support for ternary operator (`<cond> ? <then> : <else>`)

## Problems with macros

- Can't use macros in other macros
- Tabs in `#define` are syntax error
- No function-like macros
- No branching (`#ifdef` etc)
- No `#include`


## Other limitations

- No variable scope, all is global
- Stack is limited to 6
- Can have only 48 routines.
- Can have only 128 variables.