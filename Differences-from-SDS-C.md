## General differences

- Functions MUST have parentheses, eg. `foo() {...}`, not `foo {...}`
- Strings use DOUBLE quotes (`"a string"`, `'syntax error'`). Single quotes are for character literals only.
- A wide range of directives are supported, including #define, #ifdef, #ifndef, #pragma.

## SDS2 differences

Differences when you use the advanced render (on top of the above differences):

- Functions can have arguments and return values
- You can use expression as array index
- Recursion can be deeper than 6 (depends on your configured stack size)
- You can use other control structures than IF (eg. loops, switch)
- Labels and variables starting with *double undersocre* are reserved. Using them in your code can cause problems.
