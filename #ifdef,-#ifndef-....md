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

If you define the flag without value, the value will be `1`. You can explicitly set a value to 0, to disable the flag.

For example, in this code, the ELSE branch will be used:

```c
#define WASH_THE_DISHES 0

wash() {
#ifdef WASH_THE_DISHES
    wash();
    let_dry();
#else
    echo("I will not wash anything!");
#endif
}
```


