---
title: CobraC
designation: Compiler
summary: A C compiler in Python, built to learn how compilers work. Very much in progress.
role: Solo
period: "Nov 2026 — present"
status: ongoing
stack: [Python, C, x86-64 assembly]
repo: https://github.com/lpuv/CobraC
order: 19
featured: true
---

## What it is

A C compiler written in Python that emits x86-64 assembly. I'm following Nora Sandler's *Writing a C Compiler* and testing against the book's test suite.

## Where it is

As of December 2026, it compiles a program with one function and one `return` statement. This works:

```c
int main(void) {
    return ~(-43);
}
```

It returns 42. Binary operators are parsed and lowered to the intermediate representation, but they don't produce assembly yet.

## How it works

`gcc` does the preprocessing, assembling and linking. Everything in between is mine to get wrong:

1. The lexer turns source into tokens.
2. The parser turns tokens into a tree, with precedence climbing for binary operators.
3. The tree is lowered to TACKY, the book's three-address representation.
4. Code generation turns that into assembly, gives every temporary a stack slot, and fixes the instructions x86 won't accept.

Each stage has a flag that stops the compiler there, so I can see which one broke.
