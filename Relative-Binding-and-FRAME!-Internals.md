# What is Binding?

In Rebol, **"Binding"** is property of ANY-WORD! values (like `foo`, `foo:`, `:foo`, etc.) that connects them to a storage location where that word's value may be "looked up".  These binding locations are essentially dictionaries.  They match the **"Key"** (the symbol value assigned to the word) to a slot of memory suitable for holding any kind of Rebol value, known as the **"Var"**.

Ren-C formalizes the name for the category of values that may serve as binding targets (e.g. OBJECT!, PORT!, MODULE!, ERROR!) as being called **"Contexts"**

# Specific Binding

Ren-C has named bindings that connect a word to a fixed variable slot to be **"Specific"** bindings.  If the value is updated through one word with a specific binding, then another word with that specific binding will always see that update.

Bindings into OBJECT! are specific in R3-Alpha:

     >> obj: make object! [foo: 10]
     >> word: bind 'foo obj
     >> print get word
     10
     >> obj/foo: 20
     >> print get word

The ability of blocks to code to retain the meaning behind their binding when passed to functions is a cornerstone of the function of Rebol.  It is the reason why users can do things like write control constructs as functions, and use words that are the same as the words in code blocks passed to them to execute.  Continuing with the bound `word` holding `foo`:

    >> test: func [arg /local foo] [
        foo: 10
        code: compose [print foo + (arg)]
        probe code
        do code 
    ]

    >> test word
    [print foo + foo]
    30

The sum comes from 10 and 20.  Nothing had acted on `arg` to rebind it from the understanding of where it should look for the "var" it was was bound to when the caller set it.  So two distinct values could be found through the binding.

# "Dynamic" Binding in R3-Alpha

A FUNCTION! could serve as a binding target in R3-Alpha.  But these functions were not "specifically" bound, they were "dynamically" bound.  This meant no matter how many instances were running at a time, the words bound in that function would only look up their vars in the *most recent invocation*:

    >> foo: function [x code] [
        append code [print x]
        if x > 0 [
            probe code
            do code
            foo (x - 1) code
        ]
    ]

    >> foo 2 []
    [print x]
    2
    [print x print x]
    1 ;-- Notice this is not 2 :-/
    1

This behavior may seem expectable or acceptable to some.  One might even imagine it useful, if designing recursions of a function and wanting to take advantage of it somehow.

Yet from a language point of view, *it undermines some of the most important code the system seeks to enable*: **generic code**.  Imagining utilities like COLLECT or writing one's own versions of control constructs, they are designed specifically to be combined in ways that have not been anticipated.

Consider this: A WHILE loop is not that likely to use its own code in its implementation.  *But* a user of a WHILE loop may well put other WHILE loops inside of it.  One level of the WHILE will be on the stack when another comes later.  If the code and bindings of one level have unexpected impact on another, the composability is harmed.

# R3-Alpha's CLOSURE!

Users of Rebol who were working on generic code and tools ran up against exactly the problem described.  To address the lack of specific binding in function arguments and locals, CLOSURE! was created as an answer:

    >> foo: closure [x code] [
        append code [print x]
        if x > 0 [
            probe code
            do code
            foo (x - 1) code
        ]
    ]

    >> foo 2 []
    [print x]
    2
    [print x print x]
    2 ;-- compare with FUNCTION!, where this was 1
    1

An additional feature of CLOSURE! was that the bindings would persist even when not running, something function couldn't do:

    >> c: closure [x] [return [print x]]
    >> c-code: c 3
    [print x]

    >> do c-code
    3

    >> f: function [x] [return [print x]]
    >> f-code: f 3
    [print x]

    >> do f-code
    *** ERROR
    ** Script error: x word is not bound to a context

# The dark side of CLOSURE!

While CLOSURE! may seem like a sizable improvement, it wasn't considered a replacement for FUNCTION!.  The reason wasn't that FUNCTION's properties were generally desirable, but because of the relative inefficiency.  The reason CLOSURE! worked was a relatively simple implementation: it was creating an OBJECT! for the words on every call, and then deep copying the body and rebinding it to that object.

To put in perspective what the efficiency differential is, this is essentially what CLOSURE! was doing for every call of the function above:

    c: function [x-arg] [
        obj: make object! [x: x-arg]
        body: [return [print x]]
        bind/copy/deep body obj
        do obj 
    ]

That's a deep copy and rebind of the body on *every call*.  With longer code that could be a lot of time.  But not just time...the objects and all the series for the body would then become a burden on the garbage collector.

It was a simple and Rebol-like solution to the problem, but a difficult one for people to accept as the new implementation of FUNCTION!.  It seemed unavoidable because there was no other way to do it.

Or was there?

# The "Unsolvable" Problem 

What the "unsolvable problem" was is essentially the idea of it being impossible to get one bit pattern to mean two things at once, without some other context.  Rebol's implementation model of a WORD! value was 4 things:

* A header (saying it was a REB_WORD and not a REB_INTEGER, for instance)
* A symbol number in a symbol table
* A pointer to the context where the word was bound (or NULL if unbound)
* An index caching the numbered context slot that symbol's value was in

The pattern of bits representing that word lived in the body of another pattern of bits representing the series and all its other values.  With the implementation working how it did, with a single copy of the series in a function body you had to interpret the bits in one way.  You could pick the most recent function call, the oldest one, or pick one at random.  But without some other clue of context, those four pieces of information seen the same in each function call needed some kind of singular decision to know where to get the var data for that word.

Conceived in Ren-C was an ambitious idea to preserve the basic mechanics, disturb the C codebase as little as possible, not copy the bodies or make objects...and get specific binding.  What *wouldn't* be happening would be that when the function finished running, any leaked words would no longer resolve--ever again.

# Relative Binding, Made Specific

Any plan for specificity in such a situation must involve creating a kind of function-relative binding that would lay dormant in the body, that could be made specific when re-assembled with the context.  That is obvious.  The question was how to make the reassembly process lighter-weight than deep copying the body.

One essential question: *How could the system remain simple ANSI C89 while running complex projections and seeing bits in series that weren't there?*  In spite of what might be technically possible, Rebol was an implementation and a purposefully spare one...

The steps are these:

* Establish for each function call a lightweight entity known as a FRAME!  FRAME! is a kind of context that comes into being when an instance of a FUNCTION! is invoked, and holds the arguments and locals specified.  When the function ceases running, any word values that were bound into that frame will no longer be able to be looked up...and will be treated similarly to as if they were unbound *(with a different error message given in some cases)*.  It will have to exist until it is GC'd but may be as small as 2 pointers in size.

... to be continued... late