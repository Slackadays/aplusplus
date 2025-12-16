# Welcome to A++!

A++ is a new programming language that Makes Assembly Great Again. It's an extension of the de-facto RISC-V assembly specification that GCC, LLVM, and [Ultrassembler](https://github.com/Slackadays/Chata/tree/main/ultrassembler) support.

A++ fixes issues existing since the very beginning of computer assembly decades ago, including tedious comparison statements, formatting that gets clunky quickly, and more.

# What does it do?

A++ is merely an extension of the afrementioned RISC-V assembly specification. Why RISC-V? In the decades to come, it is likely that all computer ISAs will converge to RISC-V, so putting in effort to anything else will eventually have a -100% ROR. 

The current specification supports individual instructions (one per line) and assembler-level macros like constant declarations, labels for sections, and other features that, albeit useful, are limited.

Here's an example:

```
.equ foobar, 69

addi x3, x3, foobar # x3 += foobar

add x2, x3, x5 # x2 = x3 + x5
```

As you can see, assembly doesn't look like most other programming languages. This is usually for good reason. Why? Assembly is meant to be a 1-to-1 relation to machine code. Machine code is literally the raw instructions encoded as 1s and 0s. There are no concepts of higher level programming language constructs in this space. Therefore, it makes sense to make assembly lack any higher level concepts to emphasize this relation.

But it doesn't have to be this way. For many applications of assembly today, the fact that machine code lacks any concept of higher level constructs doesn't matter, so it doesn't make sense to artifically limit assembly to lack those features. A++ changes this. A++ adds in convenience features like `if` statements and declarations that look and feel like the languages you're likely more used to.

That's the crux of the A++ idea.

# How does it work?

There are two parts to A++:

## Specification

This is where we decide what A++ should look like and how it should behave.

## Implementations

The implementations adhere to the A++ Specification to make it usable in real code. Unlike other languages, say Python, the implementations don't determine the specification.
