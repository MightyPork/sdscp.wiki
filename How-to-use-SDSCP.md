To run SDSCP, you need **Python 3** installed.

Then simply add `sdscp` into your PATH (or make a symlink in /usr/bin), and it will work just like any other program.

I don't know how to run python scripts on Windows, so if you're on Windows, you'll have to google some help.

## The built-in help

Use `sdscp -h` for the most up-to-date help page.

At the time of writing this, you would get:

```none
$ sdscp -h
usage: sdscp [-h] [-o OUTPUT] [-d] [-v] [-G] [-O] [-M] [-R] [-P] [-T] [-S] source

SDS-C macro preprocessor

positional arguments:
  source                The source file to process

optional arguments:
  -h, --help            show this help message and exit
  -o OUTPUT, --output OUTPUT
                        The output file. To just print the output, use -d
  -d, --display         Show the final source (Works together with -o)
  -v, --verbose         Show all optional debug info.
  -G, --show-generated  Show the code generated from statements.
  -O, --show-original   Show original source (only main file)
  -M, --show-macros     List all macros
  -R, --show-resolved   Show code after processing includes and # branching.
  -P, --show-processed  Show code after replacing macros
  -T, --show-tokens     Show tokens (source divided to pieces).
  -S, --show-statements
                        Show statements (high-level code abstraction).
```

The capital letter arguments are meant for debugging and looking at what's going on inside.

You usually won't need them.

## Examples

```bash

# process a file, show the output
sdscp -d input.c

# store the output to a file
sdscp input.c -o output.c

# show a list of all macros, and the code after applying them.
# This is similar to gcc -E.
sdscp input.c -MP

```

Setups for unit testing:

```bash
# for the macro tests
sdscp input.c -OMP

# for tokenizer tests
sdscp input.c -PT

# to test the statement parser
sdscp input.c -TS

# to test the basic renderer
sdscp input.c -SG
```