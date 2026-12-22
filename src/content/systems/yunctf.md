---
title: YUNCTF challenges
designation: Security
summary: "Forensics challenges I write for the McGill Cybersecurity Club's CTF, including one built around a Linux memory dump."
role: Challenge author
period: "2026 — present"
status: ongoing
stack: [C, Linux, Volatility 3, LiME, OpenSSL]
order: 16
featured: true
---

## What it is

YUNCTF is the McGill Cybersecurity Club's CTF, and it's always running. I write challenges for it, and I play too (I was 1st on the leaderboard as of December 2026).

I won't post any solutions here, since people are still solving these.

## Volatile

You get a 2 GB memory dump from a Linux machine and a Volatility 3 profile. There was a program running on that machine that deleted itself from disk and hid while it ran. You have to find it, figure out what it does, and get the flag.

I wrote the program in C, took the memory dump with LiME, and wrote the guided questions and the write-up. For hiding the process I used libprocesshider, which is an existing open source library.

The trickiest part was making sure you can't just run `strings` on the dump and get the flag. Copies of it can stay behind in a few different parts of memory, so the program has to clean up each of them.

I'm also working on a public release.

## The steganography one

You get a file with a few layers of encoding and encryption to work through. A hex editor will help a lot!
