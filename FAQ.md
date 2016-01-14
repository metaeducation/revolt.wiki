## What is this page?

> This is a page where FAQ questions will be answered.  Add a question and, if you feel you know the answer to it, the answer as well.  (It's a wiki, so [Be Bold](https://en.wikipedia.org/wiki/Wikipedia:Be_bold))


## What kind of question is okay to ask here?

> There are no bad questions--only questions that will be edited out of this wiki and not answered *(or answered in chat)*.


## What platforms does Ren-C run on?

In theory Ren-C can be built for any platform that has support for ANSI C89 *(with the caveat that the compiler also support C++ style `// comments`... though one could easily strip all the comments out if one wanted to and then build)*.

As of 16-Jul-2015, Ren-C has been verified as reaching the goal of building across the standards-compliant spectrum of C or C++ without warnings on these desktop platforms:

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


## If Ren-C is a library, why does it have an R3 console?

Having a console built as part of the Ren-C process is an interim situation.  It's not clear how long it will be there, yet still it was enhanced with line continuations...because they were a user contribution which it seemed there was no harm in accepting.  *(Though it does then mean responding to bug reports in that code, but it's not much code.)*

Keeping the familiar R3-Alpha console alive helps make existing users more able to see the benefits of the work and use it as a replacement.  Having it as part of the build process keeps the turnkey build working and letting people clone/download only one repository instead of building the library and then the console.  But as a glimpse of future direction, consider that [it has been shown](http://chat.stackoverflow.com/transcript/message/27539661#27539661) that a basic multi-line editor can be written as tersely as:

    forever [
        do form collect [
            while [not empty? keep input] [
                keep newline
            ]
        ]
    ]

Combine that with Ren-C offering an ability to fully transport all raw bytes (not just UTF-8) to the standard output...which could be used to do cursor control on terminals that required it.  And with FFI (or just a few specialized hooks) the Windows console code could be called too.  A good text console could be mostly all Rebol, with little to no C.

More hefty IDEs like [Ren Garden](http://rencpp.hostilefork.com/) will use Ren-C's linkage to build a different environment, leveraging existing UI libraries.  [R3/View](http://www.atronixengineering.com/downloads) will continue to exist as well.  But the future direction for mainline text console development will be to push as much of it as possible away from the C, and this will hopefully be the "Rebol" branded console experience.

## I'm seeing "assertion" crashes in Ren-C that were never in R3-Alpha, is it more brittle?

While to a casual observer it may seem that Ren-C has more kinds of crashes and strange outputs, this is Unlike R3-Alpha, *Ren-C has a debug build*.  This adds extra code that brings both size and slowness.  **And for now, you SHOULD be using it**--that's why it's on by default.

It is requested at this time that stakeholders do not turn off these additional alarms, checks, and reporting.  Leaving it in means that while you run, you are helping to give valuable feedback about anything suspicious going on.  These assertions help the big picture of making it easier to ["Modify with Confidence"](https://trello.com/c/27zkBP58).

But if things in R3-Alpha get broken sometimes, it should be mentioned that Ren-C is not a "mere bugfix" build.  It is a *large scale rewrite* of the core portions, making foundational changes.  The assertions are a reason why the changes can be made at all.  They're also a ballast for the future, so that developers who wish to modify the C code in the future will be quickly warned if they make mistakes and have the "living rules" of the system feed back to them on their designs.

Users can confirm that not only has Ren-C fixed many outstanding issues from R3-Alpha, but that new crashing issues can be diagnosed and handled much more quickly.  This is because the asserts pinpoint the problem as close to the source as possible.

## What explains the increase of the size of the R3 executable?

> On the same OS (for example windows) R3 binaries size are increasing.
>
> * From rebolsource.net: 552kb
> * From ren-c (10-DEC-2015): 905kb
> * From ren-c (13-JAN-2016): 1308kb

If you noticed a recent change that drastic, check your makefile for [optimization settings](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html).  If you changed it to `-O0` at one point and didn't change it back to `-O2`, that would explain the difference between those sizes.

But on a more general point: there is nothing intrinsic to the methods of Ren-C that will make its core portions larger than R3-Alpha.  It is actually anticipated to not only correct foundational flaws and be more reliable, but be faster and smaller as well.  Yet today's Ren-C is intrinsically bigger than R3-Alpha because it was extracted from Atronix Engineering's codebase...which in turn had come from Saphirion AG's codebase.  While some GUI code could be taken out, not all of it could--there still are some services which are awaiting factorization from core, but still there so that things like [Atronix's ZOE](http://www.atronixengineering.com/zoe) can run on Ren-C in the near term.

Beyond a few of the "R3-View" GUI parts that couldn't be factored out entirely yet, some increases in size were simply unavoidable.  For instance: the inclusion of cryptography libraries needed for HTTPS...where HTTPS was considered a non-negotiable feature by basically everyone.  But one known "bad" situation is that there are two PNG-decoding codebases and consequently two zlib decompression methods--this arose from a bug in R3-Alpha's PNG decoding that led Saphirion to add another library without unhooking the old one from where it was being used.  That could be addressed by a motivated individual with some time, who would decide which is the better library to be kept and how to make the cuts.  But it is not on the critical path of issues being addressed *(feel free to volunteer, though!)*

Also, see the question about the debug build.  You should be running a basic debug build, but there's little limits to how big a debug build can get, if you keep adding in instrumentation.  On one Kubuntu 64-bit machine on hand, r3 is `14944640 bytes`.  But that includes debug symbols, a zero optimization level (`-O0`) to aid in variable inspection and debugging, linking in the "address sanitizer" and "undefined behavior santitizer" [from Google](https://github.com/google/sanitizers), and the FFI.  After turning all those things off, the r3 that comes back is `818024 bytes`, FWIW.

In any case, this question brings up an important point--which is that Ren-C is a developer oriented library in a state of development.  At present, one must know a bit about makefiles and C to really get into evaluating it.  By all means do feel free to gather data, but please DO ask questions before making assumptions (that's what this list is for).  If you *are* going to compare size or speed, do not do it without knowing what you're looking at.