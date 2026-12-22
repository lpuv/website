---
title: ocw-mcp
designation: Tooling
summary: An MCP server that lets Claude find MIT OpenCourseWare problem sets, exams, and their solutions by topic.
role: Solo
period: "2026 — present"
status: in service
stack: [Python, MCP, Nix, Poppler]
repo: https://github.com/lpuv/opencourseware
order: 17
featured: true
---

## What it is

MIT OpenCourseWare has years of problem sets and exams, filed by course. When I'm studying, I want them by topic. ocw-mcp is a small server that gives Claude four tools: search for problems, get one, get its solution, and list everything in a course.

It runs remotely over Streamable HTTP, so it works as a custom connector in claude.ai and the mobile apps.

## The details that matter

**Equations.** Extracting text from a PDF mangles math. The server can return page images instead, and does so by itself for scanned files.

**Solutions.** Matching a problem set to its solutions is less obvious than it sounds, because some sets are split across several files. When the solutions only cover part of a set, it says so. When it can't tell which file is right, it returns the candidates instead of guessing.

**Spoilers.** Search leaves solution files out of the results.

Files are cached on disk, and it's packaged as a Nix flake, so `nix run github:lpuv/opencourseware` starts it. The code is MIT licensed. The course material is MIT's, under CC BY-NC-SA, and every result carries the link and the license.
