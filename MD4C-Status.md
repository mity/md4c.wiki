MD4C is very young, but rapidly developing project, reaching currently production-ready state.

## Compliance

We pass whole test suite (622 tests) of [CommonMark specification 0.27](http://spec.commonmark.org/0.27/).


## Robustness

Many hours of testing sessions with [Valgrind](http://valgrind.org/) and [American Fuzzy Lop](http://lcamtuf.coredump.cx/afl/) are giving us quite a strong confidence the code base is already in a good shape.

## API

The core of the MD4C's interface, as provided by [md4c.h](https://github.com/mity/md4c/blob/master/md4c/md4c.h), seems to have reached a useful shape.

Although bigger fundamental changes of it are unlikely, we cannot (yet?) guarantee any forward compatibility of it, on binary level as well as on source level.
