---
title: YUNCTF challenges
designation: Security
summary: Forensics challenges for the McGill Cybersecurity Club's always-on CTF, including a Linux memory dump with a process that doesn't want to be found.
role: Challenge author
period: "2026 — present"
status: ongoing
stack: [C, Linux, Volatility 3, LiME, OpenSSL]
order: 16
featured: true
---

## What it is

YUNCTF is the McGill Cybersecurity Club's always-on Capture the Flag platform. I write challenges for it. I also play, and I was first on the leaderboard as of December 2026.

No solutions here. People are still solving these.

## Volatile

You get a 2 GB memory image from a Linux machine and a Volatility 3 profile to read it with. Something was running on that machine. It deleted itself from disk, and it was hiding while it ran. Find it, work out what it does, and recover the flag.

I wrote the binary in C, captured the image with LiME, and wrote the guided questions and the write-up. The part that hides the process is libprocesshider, an existing open-source library.

Most of the work went into closing shortcuts. A flag in a memory dump leaves copies everywhere: in the binary, in the page cache, in memory that was freed but never cleared. If any of them survives, `strings` solves the challenge. I scrubbed them until a raw search of the final image found nothing.

A public release is in progress.

## The steganography one

A file that isn't what it says it is, with a few layers underneath. It's built so that a hex editor and some patience get you further than running every tool you have.
