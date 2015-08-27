The "asm" renderer performs many significant transformations to the code to allow richer syntax and more powerful language features.

## Added features

- Stack in `ram[]`
- Local variables
- **Function arguments**
- **Return values**
- Support for deep recursion
- **Expression as array index** (not possible in vanilla SDS-C)
- `reset()` function
- `end()` function
- **FOR**, **WHILE**, **DO-WHILE**, **SWITCH**
- BREAK, CONTINUE

Of course, there are a few bad things about using "asm":

- The code is slightly slower (overhead in calls and variable scope)
- The generated code is complicated and hard to modify manually
- You must be careful with `ram[]`, to avoid clash with stack.

ASM is active by default. You can use "simple" renderer instead using a pragma renderer directive, but it's not very useful.

## Config options for "asm"

```
#pragma safe_stack true
#pragma stack_start 300
#pragma stack_end 511
```

The stack lives in the `ram[]` array.

## Details

It's expected that you know C syntax. Sds2 tries to closely follow the syntax, so there are not many surprises.

### Global and local variables

When you declare a variable outside all functions, it becomes global.

```c
var moo = 12;
moo_plus()
{
    moo++;
    echo(moo);
}
```

If you declare the variable INSIDE a function, it will be a local variable, available only within the function. Internally, a tmp variable is allocated and released when the function is left.

```c
moo_local()
{
    var moo = 12;
    moo++;
    echo(moo);  // always returns 13
}
```

### Control structures

There are no surprises in this, SDS2 supports all basic C structures:

```c
// IF
if (condition) {
    //...
}

// IF_ELSE
if (condition) {
    //...
} else {
    //...
}

// IF_ELSEIF_ELSE
if (cond1) {
    //...
} else if(cond2) {
    //...
} else {
    //...
}

// WHILE
while(cond) {
    //... break; and continue; work!
}

// DO_WHILE
do {
    //...
} while(cond);

// FOR (works also with already declared variable,
// and even multiple variables (comma separated)
for(var i=0; i<100; i++) {
    //...
}

// SWITCH
switch(what) {
    case foo1:
        //...
        break;
    case foo2:
    default:
        //...
}

```

### Function args and return values

Really easy

```c
main()
{
    echo("1 + 1 = ", add(1, 1));
}

add(a, b) {
    return a + b;
}
```
As a side effect of how ASM handles functions, you needn't worry about the declaration order. It's OK to call function that's declared later.