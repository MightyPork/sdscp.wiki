SDS-C can't do it, so it's been added to SDSCP.

All you have to do is use the `#include` directive:

```c
#include "sys.c"
#include "lib/utils.c"
```

SDSCP will replace the directive with the content of the included file.

It is possible to chain-include (`#include` in included file), but be careful not to create a cycle.

## Include Guards

This technique helps to avoid multiple including, include loops and other nasty things.

It's done like this:

```c
#ifndef LOG_C_INCLUDED  // pick some unique name for each file
#define LOG_C_INCLUDED

// My awesome log utils
#define log_info(msg...)  echo("[info] ", ## msg)
#define log_error(msg...) echo("[error] ", ## msg)

log_stuff()
{
    log_info("Stuff", "Other stuff");
}

#endif
```

Such file will be evaluated only the first time it is included, because in the duplicate includes, the `LOG_C_INCLUDED` flag is already defined.
