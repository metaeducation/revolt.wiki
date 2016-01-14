![Ren-C Logo][100]

# Ren/C
[![Build Status][101]](https://travis-ci.org/metaeducation/ren-c)

*(Note: This is the "living" version of the README.md in the root directory of Rebol3's
"Ren-C" branch source.  It is snapshotted periodically, but kept up to date here.)*

**Ren-C** is an interim fork of the [Apache 2.0 open-sourced][1] [Rebol][2] codebase.  The
goal of the project isn't to be a new language or a different console, rather to provide
a smooth API for embedding a Rebol interpreter in C programs.  This API would offer
nearly the full range of power that is internally offered to the core, making it
easy to write new clients or REPLs using it.

[1]: http://www.rebol.com/cgi-bin/blog.r?view=0519
[2]: https://en.wikipedia.org/wiki/Rebol

In the process of factoring the project, Ren-C also aspires to solve several of the
major outstanding design problems that were left undone in the R3-Alpha codebase.
Several of these problems have been solved already--and for progress and notes on
these issues, a [Trello board][3] is frequently updated to reflect a summary of
some of the changes.

[3]: https://trello.com/b/l385BE7a/rebol3-porting-guide-ren-c-branch

In doing this work, the hope is to provide an artifact that would rally common
usage between the [mainline builds][3], community builds, and those made by
[Atronix Engineering][4] and [Saphirion AG][5].

[4]: http://rebolsource.net
[5]: http://www.atronixengineering.com/downloads
[6]: http://development.saphirion.com/rebol/saphir/

Please visit the FAQ, and feel free to add your own questions to the bottom of the
list:

https://github.com/metaeducation/ren-c/wiki/FAQ

## Community

To promote the Rebol community's participation in public forums, development discussion
for Ren-C generally takes place in the [Rebol and Red StackOverflow Chat][7].

[7]: http://rebolsource.net/go/chat-faq

It is also possible to contact the developers through the [Ren-C GitHub Issues][8]
page.  This should be limited to questions regarding the Ren-C builds specifically, was
overall language design wishes and debates are kept in the `rebol-issues` repository
of Rebol's GitHub.

[8]: https://github.com/metaeducation/ren-c/issues


## Building

First get the sources -- from cloning the repository with `git`, or downloading a ZIP:

https://github.com/metaeducation/ren-c/archive/master.zip

Next you need to [get a pre-built R3-Alpha interpreter](http://rebolsource.net), rename
it to `r3-make` or `r3-make.exe`, and put it in the `%make/` subdirectory.

Then run:

	make -f makefile.boot

The platform to target will be assumed to be the same as the build type of the
`r3-make` you use.  If your needs are more complex *(such as doing a cross-compilation,
or if the `system/version` in your r3-make doesn't match the target you want)*, refer
to the bootstrap makefile `%src/make/makefile.boot`:

https://github.com/metaeducation/ren-c/blob/master/make/makefile.boot

*(Note: Ren-C's build process cannot be performed with Rebol2.  It requires R3-Alpha
or Ren-C itself.  However, it can build using an old pre-open-source R3-Alpha A111.)*


## Methodology

The Atronix/Saphirion build diverged from Rebol at a point in time prior to
its release as an Apache-licensed open-source project.  Their build had a
graphical user interface and several other additional features, but was only
available for Windows and Linux.

Ren-C split out a "Core" build from the Atronix/Saphirion branch, which runs
as a console process and does not require GUI support.  It was then audited to
build under strict ANSI C89, C99, and C11.  It also added the *option* to build
as strict ISO C++98, C++11, and C++14.  The goal was to take advantage of
stronger type-checking and metaprogramming, while still retaining the ability
to do a complete build on very old compilers when `__cplusplus` is not defined.

Consequently, Ren-C brought all the non-GUI features added by Atronix and
Saphirion to core builds for other systems (OS/X 32-bit and 64-bit, HaikuOS,
Raspberry Pi, etc.)  It also allowed users who are not interested in the GUI to
use lighter builds on Windows and Linux.

Besides building under these ranges of languages, Ren/C can do so under both GCC and
Clang with zero warnings (with as strict warnings as reasonable).  Significant changes
were required from R3-Alpha's code to do this.  which are being given heavy thought
on how to make things simpler, clearer, and better-checked.  Across the board the code
is more readable than what came in, with notable simplifications and improved checks.

*(Note: Ultimately the goal is that Ren-C will not be something Rebol end-users will
be aware of, but a library facing those building software that links to the evaluator.
Hence systems like Rebol and Ren Garden would be branded as interfaces and consoles
using the core interpreter, and Ren-C would contain no 'main.c'.  Getting to that point
will take a while, and in the meantime Ren-C produces a traditional Rebol executable
as part of its build process.)*


## Features

New features available in Ren-C's console builds (vs. the open-sourced Rebol
codebase of 12-Dec-2012) are:

* Working definitionally-scoped returns in functions.

* HTTPS support as a protocol written in Rebol code, empowered by underlying
cryptography libraries incorporated the C code.  *(Originally contributed by
Saphirion.)*

* A foreign function interface
(["FFI"](https://en.wikipedia.org/wiki/Foreign_function_interface)), which
allows Rebol to load a shared library and then directly call functions in it.
This implementation is based on [libffi](http://sourceware.org/libffi/),
and brings new datatypes for interfacing with native libraries, such as
LIBRARY!, ROUTINE!, and STRUCT!.  *(Originally contributed by Atronix.)*

> Note: Building Ren-C with the FFI currently requires additional steps or
> package, installation, as the FFI library has not been extracted into code
> following Rebol's build process.

* `CALL` with support for standard input/output redirection (also known as
`/INPUT`, `/OUTPUT`, and `/ERROR`).  *(Originally contributed by Atronix.)*

* UDP Network Scheme *(Originally contributed by Atronix.)*

* Serial port support on Linux and Windows.  *(Originally written by Carl
Sassenrath, completed & integrated by Joshua Shireman, extended by Atronix.)*

* Ability to make use of native 64-bit math builtins provided by the
compiler/math library, where available.  *(Originally contributed by Atronix.)*


## Platforms

As of 16-Jul-2015, Ren-C has been verified as reaching the goal of building across the
standards-compliant spectrum of C or C++ without warnings on these desktop platforms:

* Linux 32-bit x86 (`OS_ID=0.4.04`)
* Linux 64-bit x86 (`OS_ID=0.4.40`)
* Windows 32-bit x86 (`OS_ID=0.3.01`)
* Windows 64-bit x86 (`OS_ID=0.3.40`)
* OS/X 32-bit x86 (`OS_ID=0.2.05`)
* OS/X 64-bit x86 (`OS_ID=0.2.40`)

It has additionally been built for:

* Linux 32-bit ARM, on Raspberry Pi (`OS_ID=0.4.20`)
* OS/X 32-bit PowerPC (`OS_ID=0.2.04`)
* HaikuOS 32-bit x86 (`OS_ID=0.5.75`)
* SyllableOS Desktop 32-bit x86 (`OS_ID=0.14.01`)

Here are the warnings enabled (manually in the makefile, at the moment):

> --pedantic -Wextra -Wall -Wchar-subscripts -Wwrite-strings
> -Wdeclaration-after-statement -Wundef -Wformat=2 -Wdisabled-optimization
> -Wcast-qual -Wlogical-op -Wstrict-overflow=5 -Wredundant-decls -Woverflow
> -Wpointer-arith -Wall -Wparentheses -Wmain -Wsign-compare -Wtype-limits
> -Wpointer-sign

These warnings are disabled (manually in the makefile, at the moment):

> -Wno-unused-variable -Wno-unused-parameter -Wno-long-long -Wno-switch


## Viability

It's important to mention that the features written by Saphirion and Atronix
were added using a methodology driven more by customer needs vs. philosophical
or language purity.  Several of the features rely on an incomplete codec
extension model in Rebol 3, which was neither clearly articulated, nor is it
apparent what separation of concerns it set out to guarantee.  Many other
aspects -- such as adding additional device ports -- is not as decoupled or
modular as it should be.

Disclaimer aside, the features reflect concrete needs of the user base, and
*have been used in deployment*.  While the implementations may not be perfect,
they're building in a more rigorous compilation environment, and have already
been organized a bit.  So they can be studied for the proper model of extension
and extraction, starting from a basis of code that does function.


-------------------------------------------------------------------------------margin->|

[100]: https://raw.githubusercontent.com/metaeducation/ren-c/master/ren-c-logo.png
[101]: https://travis-ci.org/metaeducation/ren-c.svg?branch=master
