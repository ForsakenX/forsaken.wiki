## Makefile / Compiler Switches

See the Makefile for more information.

Also see [[Preprocessor]].

## Compilers

Forsaken has been at one point or another compiled with:

* mvsc 2007/8/12
* winegcc
* gcc
* mingw
* clang

The makefile supports 32bit and 64bit compiling.

## forsaken-libs

Also check out the [forsaken-libs](https://github.com/ForsakenX/forsaken-libs) repo which will help you compile all required libraries and setup your environment.

## Safe Code

Add compile/runtime safety around array/pointer access even within forsaken memory space (unlike Valgrind).

It's also fast enough to play real games with it fully instrumenting your code...

Checkout http://safecode.cs.illinois.edu for more information.