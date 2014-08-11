You can use the `#ifdef`, `#ifndef` etc. directives to conditionally leave out some parts of your code.

The syntax is as follows:

```c
#ifdef FLAG
// some code
#else
// other code
#endif
```

If you use `#ifndef`, the condition will be negated.

You can, of course, leave out the ELSE branch.

*An example*

```c

#define VERBOSE

// later

#ifdef VERBOSE
echo("Lots of debug info!");
#endif

```

