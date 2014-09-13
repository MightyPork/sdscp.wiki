SDSCP uses the `#pragma` directive to specify some config options directly in the code.

## #pragma once

Works as an easy replacement for include guards.

Just put this at the beginning of your library file, and you don't have to worry about it being included twice.

## #pragma renderer &lt;renderer&gt;

Tells SDSCP what renderer to use.

Possible values:

- `basic` - just nicely format code and evaluate macros, no post-processing.
- `sds` - default SDS-C renderer, takes care of many SDS-C quirks and oddities
- `sds2` - a progressive, hardcore transformation will be applied to the code to allow all the cool stuff SDSCP can do, such as new control structures, passing function arguments, return values etc.

The sds2 renderer takes extra config options using #pragma - see it's dedicated Wiki page.

## Some other possible uses

```
#pragma renderer sds2

#pragma author "Jonathan"
#pragma name "My Cool Project"
#pragma version "4.2"

#pragma stack_start 400
#pragma stack_end 512
#pragma check_stack_bounds false
#pragma render_comments false  // disable comments inside code
#pragma header "logo_file.txt"  // custom header logo
#pragma header false  // disable header
