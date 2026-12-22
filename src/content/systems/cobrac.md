---
title: CobraC
designation: Compiler
summary: "A C compiler in Python that I'm building to learn how compilers work. Still in progress!"
role: Solo
period: "Nov 2026 — present"
status: ongoing
stack: [Python, C, x86-64 assembly]
repo: https://github.com/lpuv/CobraC
order: 19
featured: true
---

## What it is

A C compiler written in Python that outputs x86-64 assembly. I'm making it to learn how compilers work, following *Writing a C Compiler* by Nora Sandler and testing it with the book's test suite.

## How far along it is

It's still early! As of December 2026, it can compile a program with one function and one `return`, like this:

```c
int main(void) {
    return ~(-43);
}
```

That returns 42. I'm working on binary operators right now. They get parsed, but they don't turn into assembly yet.

## How it works

`gcc` handles the preprocessing, assembling and linking, and I write the parts in between:

1. The lexer turns the source code into tokens.
2. The parser turns the tokens into a tree.
3. The tree gets turned into TACKY, the simpler in-between language from the book.
4. The code generator turns that into assembly.

You can stop it after any of those steps with a flag, which helps a lot with debugging.
