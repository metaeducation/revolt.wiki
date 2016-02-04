*(NOTE: This is the start of a document that is trying to move information held in comments out of the implementation.  It is a work in progress.)*

R3-Alpha was written with the intent to build under ANSI C89, maintaining the ability to build on a wide range of legacy systems.  Though a seemingly archaic requirement in 2016, the unique nature of the project's mission has kept it going.  The objective is that the "footprint" of the system--including the toolchain used in its bootstrap--stay within certain limits of overall complexity.

*(In particular, it's desired to work with small compilers like [TCC](https://en.wikipedia.org/wiki/Tiny_C_Compiler), which may be embedded into the interpreter's executable to make it able to bootstrap itself.)*

The Ren-C branch preserved being able to build in C89, but also modified the codebase so that it could also be built in standard C99 and C11...as well as under C++98, C++11, C++14, and C++17.  Relatively few switches are needed for this, though some `#ifdef __cplusplus` with `extern "C" {...}` is unavoidable to make C++ products linker-compatible with C clients:

http://stackoverflow.com/questions/1041866/

In the beginning, C++ support just meant compiling in the lowest common denominator of both C++ and C89 *(which is C89, practically speaking, for the usages in the project)*.  This meant that C++ programs could include the Rebol headers, and helped launch the [Ren-Cpp project](https://github.com/metaeducation/ren-cpp).

The more ambitious application was to make the optional C++ build inject additional analysis into the Rebol codebase.  This meant that variables with types that would be unchecked in the C build would gain special compile-time and run-time behaviors.  No "features" of the intepreter would be dependent on this, but it would help strengthen the codebase by leveraging C++'s abilities.

This wiki is to document the nature of these additional checks.

## C++11 is Required for the Checks

While the C build tries to support very old compilers, the C++ checks do not.  The codebase will still compile as C++98...it just won't trigger any of the special behaviors.  Only a DEBUG build using `--std=c++11` (or later) will get the classes.

The way to think of checks is that they are effectively an "instrumented build".  And as a form of instrumentation, they are not intended to be used in deployment.  It's for development only, and the latest-and-greatest tools available to developers are expected to be at hand for those wishing to use the checks.

*(Note: It wouldn't necessarily be hard to have conditional usage of C++11 features to make most of it work in C++98, there's just little point in the added complexity and `#ifdef`s.)*

## REBVAL vs. REBVAL(*) 

There is an unavoidable aspect of the C++ build being able to instrument Rebol's C codebase.  This is that if it wants to inject a "smart pointer" behavior onto what the C code would have handled as a "raw pointer", the way the pointer is declared must be changed.

If the original code says:

     REBVAL *value;

Then there is way to `#define REBVAL` so that statement would be the definition of a class variable, it will always be a raw pointer.  Though if you were going to be ridiculous, you might be able to turn it into a statement.  :-/

    #include <stdio.h>

    #define REBVAL int temp = 5; int *value = &temp; bar =

    int main(int argc, char* argv[]) {
        int bar;
        REBVAL *value;
        printf("bar=%d\n", bar); // prints bar=5
        return 0;
    }

So if `REBVAL *` cannot become an "augmented pointer" class without changing the sites of invocation, how might it be changed?  One possibility would be to put the pointer in the type:

    #ifdef __cplusplus
        typedef class Rebval_Pointer REBVAL_P; // PVALUE, PREBVAL, etc.
    #else
        typedef struct Reb_Value *REBVAL_P;
    #endif

On the surface that's not so terrible.  But it has a problem in terms of the interactions with `const`.  Once you typedef a pointer, you can't put the `const` into it... so a `const REBVAL_P` would not be what is meant today as a `const REBVAL *`...it would be a `REBVAL * const`.  In other words: the pointer itself would be unchangeable, not the fields of the value it pointed to.

http://stackoverflow.com/a/8504502/211160

Getting past this problem could be done by naming the const versions as well (`REBVAL_P` vs `REBVAL_CP`).  Or a parameterized macro could be used (`P(REBVAL)` vs. `P(const REBVAL)`).

Ren-C chooses a more "edgy" way of doing it--with `REBVAL(*)` and `REBVAL(const *)`.  Keeping the asterisk in the syntax helps make it more obvious that it's not a function call, though context should also make that obvious:

    REBVAL(*) value = NULL;

Though it is a slight burden to have to use it, the ability to solve complex problems in the language hinges upon static and dynamic analysis based on this.  In particular, read:

[Relative Binding and FRAME! Internals](https://github.com/metaeducation/ren-c/wiki/Relative-Binding-and-FRAME!-Internals)

## RELVAL

**SOURCE NOTES, OVERLAP WITH SPECIFIC BINDING WIKI, EDIT **

> One of Rebol's longstanding problems was how to have a single copy of a function body, yet have the words bound in that body on each invocation locate the instance of the function's words that invocation meant.

> The efficient way that had undesirable properties was just to assume the only words you'd ever look up would be for the most recent call on the stack.  This undermined definitional scoping.  Recursive instances lost their guarantees on the idea that passing raw material of blocks with words in them would have fidelity in keeping those words bound to what they meant to them and values they should look up to when the block was built.  Rebol's 'selling point' of being able to pass code around and have the bindings stick (unless explicitly rebound) was lost.

> The inefficient way was to deep copy the function body and rebind the words in it on every invocation to an object that was also created uniquely for that invocation.  This was extra work and created a lot of extra series to be GC'd, inducing a lot of garbage.

> Ren-C's plan uses a single deep copy for function bodies for every instance. To get the requisite unique information for differentiating these common bodies between instances, an extra piece of context information is slipped into the REBVALs, which previously only carried a series handle and an index.  Using free extra space in that REBVAL, the context can be kept along with the series for anyone who enumerates it (and enumerating series is how essentially all REBVALs are reached in user code). 

> A REBVAL which holds information called a WORD! which does not hold the precise binding to where it can find its instance information is said to be "*relatively* bound".

## Indexor

*(TBD: Explain Indexor)*

## Addendum

In truth, Rebol does not build as "pedantic" C89 because it uses the `//` style form of comments.  This is a relatively minor violation, considering the feature was widely supported in compilers prior to the standard.  Additionally, comments could always be stripped out and build the same executable, and if they are then there should be no other warnings with `--std=c89 --pedantic`.

There has been some talk about raising the bar to a subset of widely-supported C99 features as a new baseline.  Key features desired to use would be `inline` to replace some of the more grievous usages of macros, and the ability to initialize variables at their points of declaration in mid-scope.  The annoyance of working around these missing features has not yet reached the point of being seen as provably worth sacrificing the C89 build.