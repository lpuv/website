---
title: hackwatch
designation: Tooling
summary: Watches for new ROM hack releases, patches them ahead of time, and installs them only when I say so.
role: Solo
period: "2026 — present"
status: in service
stack: [Python, FastAPI, Docker, Pushover, Syncthing]
repo: https://github.com/lpuv/hackwatch
order: 14
featured: true
---

## The problem

ROM hacks get updates, but nothing tells you. You find the new version, patch a clean copy of the game, move it to the handheld, and rename the save so it still loads. Get one step wrong and you lose the save.

## What it does

hackwatch follows GitHub releases and ordinary web pages. When a new version shows up, it checks the download, builds the patched file ahead of time, and sends me a notification with a link to a small approval page. Nothing is installed until I tap Update.

Then it:

1. refuses if that game's save changed in the last 15 minutes, because I'm probably playing it
2. backs up the saves
3. archives the old version and installs the new one
4. renames the saves to match
5. tells me when Syncthing has the file on the handheld

If any step fails, it rolls back.

## What's in it

The BPS, UPS and IPS patchers are pure Python and check their CRCs. xdelta patches go through `xdelta3`.

Some hacks are built on top of other hacks. If a new base comes out and the next patch doesn't support it yet, hackwatch waits instead of building something broken.

It ships as a Docker image, with more than 150 tests. A tool that touches save files needs them.
