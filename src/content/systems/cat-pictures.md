---
title: Cat Pictures 1 & 2
designation: Security
summary: Two free TryHackMe rooms I wrote. Each one has been joined by nearly 14,000 people.
role: Author
period: "2021 — 2022"
status: in service
stack: [TryHackMe, Linux, Gitea, Ansible, OliveTin]
live: https://tryhackme.com/room/catpictures2
order: 12
featured: true
---

## What they are

Two Easy-rated boot-to-root machines on TryHackMe. You get an IP address, and you work your way to a user flag and then root.

[Cat Pictures](https://tryhackme.com/room/catpictures) came out in 2021. Its whole description is "I made a forum where you can post cute cat pictures!" [Cat Pictures 2](https://tryhackme.com/room/catpictures2) followed in 2022, now with more cat pictures.

As of December 2026, about 13,900 people have joined each one.

## What the second one is about

*(Spoilers from here on.)*

It starts as a photo gallery. One of the photos has more in its metadata than it should, and that leads to a self-hosted Gitea with an infrastructure repository in it. Ansible uses that repository to configure the host.

So you don't have to break into the host. You commit to the repository, trigger the Ansible run, and the automation runs your code for you.

That's the idea I wanted people to leave with: whoever can commit to the infrastructure repo controls the machine. The repo deserves the same protection as root.

The [official write-up](https://accidental-gravity-57e.notion.site/Cat-Pictures-II-Official-Write-up-7f2958ae464949018966a5f3f0321923) has the full path.
