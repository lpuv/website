---
title: hackwatch
designation: Tooling
summary: "A self-hosted service that watches for new ROM hack releases, patches them, and installs them once I approve."
role: Solo
period: "2026 — present"
status: in service
stack: [Python, FastAPI, Docker, Pushover, Syncthing]
repo: https://github.com/lpuv/hackwatch
order: 14
featured: true
---

## Why I made it

I play ROM hacks on a handheld, and keeping them up to date by hand is annoying. You have to check for a new version, patch a clean copy of the game, copy it over, and rename your save so it still loads.

## What it does

hackwatch checks GitHub releases and web pages for new versions. When it finds one, it patches the game ahead of time and sends me a notification with a link. If I tap Update, it:

1. checks that the save hasn't changed in the last 15 minutes (I might be playing!)
2. backs up my saves
3. archives the old version and installs the new one
4. renames the saves to match
5. tells me when Syncthing has sent the new file to my handheld

If something fails, it puts everything back how it was.

## How it works

It's written in Python with FastAPI and runs in Docker. I wrote the BPS, UPS and IPS patching in pure Python, and xdelta patches use `xdelta3`. It can also handle hacks that are built on top of other hacks.

There are 150+ tests, because I would really like to not lose my saves.
