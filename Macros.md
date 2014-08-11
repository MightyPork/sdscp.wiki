The SDS-C support for macros is limited to simple find&replace kind of macros, and their evaluation is not even recursive. You can't use a macro in another macro.

SDSCP evaluates all macros for you, so the output code for SDS-C is macro-free.

## Macro names

Macro names can use numbers, letters and underscore, and must not start with a number (the same as for function or variable names).

## Multi-line macros

Macros can span multiple lines:

```c
#define LONG_MACRO()  do_something();      \   // <-- backslash wraps a line
                      more_stuff();        \
                      almost_done();       \
                      print("It's done!")      // <-- no semicolon
// Usage
LONG_MACRO();
```

## Constant macros

You can use `#define <name> <value>` to create constants.

Using constant macros is a great way to make your code more readable, especially useful for aliasing the `sys[]` array items.

```c
#define GARAGE_DOOR sys[231] // a relay
#define Dog "Kitten"
// Usage
GARAGE_DOOR = 1;
// -> sys[231] = 1;
print("Hot" Dog);
// -> print("HotKitten");
```

Notice, how in the second example, the two strings were automatically connected.

A "constant" macro can also contain any piece of code, even multiple lines long, but it will look a bit weird when used in the code.

```c
#define SAY_HI echo("Hello"); \
               echo("Whats up?")
// Usage
// you can't use parentheses now
SAY_HI;
```

## Function-like macros

When you add parenthesis to the macro name, it becomes a function-like macro.

A function-like macro can contain some calculation, or a piece of code:

```c
#define Twice(what) (2 * (what) )
// Usage
moo = Twice(27 + 41)^2;
// -> moo = (2 * (27 + 41)) ^ 2;
```

Notice how the parentheses in the macro are important - without them, you would get some nonsense.

## Variadic macros

Variadic macros are useful to wrap variadic functions, such as `echo()` or `http_get()`.

SDSCP lets you do this by putting **three dots** after an argument name:

```c
#define my_echo(t...) echo("Message: ", t)
// Usage
my_echo(12, "foo", "bar", 44 + 998);
// -> echo("Message: ", 12, "foo", "bar", 44 + 998)
```

The variadic argument can be at the beginning, at the end, or anywhere in between, but you can use **only one** variadic argument (otherwise it would be ambiguous).

One useful example for SDS:

```c
// simplified http_get
#define my_http_get(path...) http_get(192, 168, 10, 20, "localhost", path)
// Usage
my_http_get("index.php?a=", sys[140], "&b=", sys[445], "&c=", myVar);
```
And you get:

```c
http_get(192, 165, 120, 11, "localhost", "index.php?a=", sys[140], "&b=", sys[445], "&c=", myVar);
```

*Pretty cool, right?*

**Dealing with trailing commas**

One more useful tip - sometimes, when the variadic argument can be left out, you have a problem with the trailing comma:

```c
#define say(t...) echo(">> ", t)

say("hello");
// -> echo(">> ", "hello");

say();
// -> echo(">> ", );
```

You got a *syntax error*, due to the trailing comma.

SDSCP borrows one handy trick from GCC - add `##` before the argument, and it will consume the comma before it, if the argument is empty:

```c
#define say(t...) echo(">> ", ## t)

say();
// -> echo(">> ");
```

This works only on the preceding comma, putting `##` after the argument will not work.


## Array-like macros

They are similar to function-like macros, except they must take EXACTLY one parameter, and use square brackets:

```c
#define SQUARES[index]  ((index)*(index)) // Fake array of squares

var foo = SQUARES[100];
// -> var foo = ((100)*(100));
```

Array-like macros can work as access to some other array, or a virtual table of values.

Example:

```c
#define RELAY[n] sys[231+((n)-1)]

test() {
	RELAY[6] = 1;
	// -> sys[231+((6)-1)] = 1;
	echo(RELAY[5]);
	// -> echo(sys[231+((5)-1)]);
}
```

However, this **will not work (yet)**, since SDS-C can't handle expression as array index.
That will be taken care of in some future version of SDSCP.


## Macro overloading

SDSCP supports macro overloading. Shortly, it means that you can have multiple macros with the same name, as long as their usage looks different.

This may get a bit confusing with variadic macros, so be careful.

```
#define ADD(a, b)  ((a) + (b))
#define ADD(a, b, c)  ((a) + (b) + (c))
#define ADD(a, b, c, d)  ((a) + (b) + (c) + (c))
```

You can even have together Array-like, Function-like and Constant macro at the same time, if you for some bizzare reason need it.

Running SDSCP with the `-m` flag reveals that you indeed have defined three different macros:

```none
  MACRO: add(a, b) .................. ((a) + (b))
  MACRO: add(a, b, c) ............... ((a) + (b) + (c))
  MACRO: add(a, b, c, d) ............ ((a) + (b) + (c) + (d))
```

You can use them all in the same file, SDSCP will try it's best to pick the right one.

If you're not sure it works right, try running SDSCP with `-rpm`, to see list of macros, code before and after the replacements are done.


## Using macros in other macros

Works just fine with SDSCP, unlike in the original SDS-C.

```c
#define ID = 12345
#define show_id() echo(ID)

show_id();
// -> echo(12345);
```