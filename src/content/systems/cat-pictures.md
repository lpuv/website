---
title: Cat Pictures 1 & 2
designation: Security
summary: "Two free TryHackMe rooms I made, each joined by nearly 14,000 people."
role: Author
period: "2021 — 2022"
status: in service
stack: [TryHackMe, Linux, Gitea, Ansible, OliveTin]
live: https://tryhackme.com/room/catpictures2
order: 12
featured: true
---

## What they are

Two free, Easy-rated TryHackMe rooms I made. You start with an IP address, find the user flag, and then get root. There are cats.

[Cat Pictures](https://tryhackme.com/room/catpictures) came out in 2021, and [Cat Pictures 2](https://tryhackme.com/room/catpictures2) followed in 2022. As of December 2026, about 13,900 people have joined each one!

## How the second one works

*(Spoilers from here on!)*

You start with a photo gallery (it runs Lychee). The metadata of one of the photos leads you to a self-hosted Gitea, which has the Ansible repository that sets up the machine. If you commit a reverse shell to that repository and run the playbook from the OliveTin page, you get a shell.

I wanted to show that anyone who can commit to your infrastructure repo can control your server.

If you get stuck, here is the [official write-up](https://accidental-gravity-57e.notion.site/Cat-Pictures-II-Official-Write-up-7f2958ae464949018966a5f3f0321923).
