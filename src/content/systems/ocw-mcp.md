---
title: ocw-mcp
designation: Tooling
summary: "An MCP server that finds MIT OpenCourseWare problem sets and exams by topic."
role: Solo
period: "2026 — present"
status: in service
stack: [Python, MCP, Nix, Poppler]
repo: https://github.com/lpuv/opencourseware
order: 17
featured: true
---

## What it is

MIT OpenCourseWare has lots of problem sets and exams, and I wanted an easy way to find extra practice for whatever my classes are covering. ocw-mcp lets Claude search them by topic, open them, and find the matching solutions.

It's a remote MCP server, so it works as a custom connector in claude.ai and in the mobile apps.

## Some details

- Equations get mangled when you extract text from a PDF, so it can send images of the pages.
- Search leaves out the solution files, so you don't get spoiled.
- Some problem sets are split into several files. It tries to match each one to its solutions, and tells you if some are missing.
- Files are cached on disk.

It's packaged with Nix, so you can try it with `nix run github:lpuv/opencourseware`. My code is under the MIT license, and the course material is MIT's, under CC BY-NC-SA.
