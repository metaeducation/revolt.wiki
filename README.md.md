![Ren-C Logo][100]

# Ren/C
[![Build Status][101]](https://travis-ci.org/metaeducation/ren-c)

*(Note: This is the "living" version of the README.md in the root directory of Rebol3's
"Ren-C" branch source.  It is snapshotted periodically to go into the zipped distribution,
but kept up to date here.)*

**Ren-C** is an interim fork of the [Apache 2.0 open-sourced][1] [Rebol][2] codebase.  The
goal of the project isn't to be a new language or a different console, rather to provide
a smooth API for embedding a Rebol interpreter in C programs.  This API would offer
nearly the full range of power that is internally offered to the core, making it
easy to write new clients or REPLs using it.

[1]: http://www.rebol.com/cgi-bin/blog.r?view=0519
[2]: https://en.wikipedia.org/wiki/Rebol

In the process of factoring the project, Ren-C also aspires to solve several of the
major outstanding design problems that were left unfinished in the R3-Alpha codebase.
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

For more information, please visit the FAQ (and feel free to add your own
questions to the bottom of the list):

https://github.com/metaeducation/ren-c/wiki/FAQ

## Community

To promote the Rebol community's participation in public forums, development discussion
for Ren-C generally takes place in the [Rebol and Red StackOverflow Chat][7].

[7]: http://rebolsource.net/go/chat-faq

It is also possible to contact the developers through the [Ren-C GitHub Issues][8]
page.  This should be limited to questions regarding the Ren-C builds specifically, as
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


-------------------------------------------------------------------------------margin->|

[100]: https://raw.githubusercontent.com/metaeducation/ren-c/master/ren-c-logo.png

# Ren/C
[![Build Status][101]](https://travis-ci.org/metaeducation/ren-c)

[101]: https://travis-ci.org/metaeducation/ren-c.svg?branch=master
