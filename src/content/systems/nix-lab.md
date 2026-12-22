---
title: nix-lab
designation: Homelab
summary: "My homelab: one Proxmox server and twelve NixOS containers, all set up from one flake."
role: Solo
period: 2024 — present
status: operational
stack: [NixOS, Nix flakes, Proxmox, LXC]
repo: https://github.com/lpuv/nix-lab
order: 13
featured: true
---

## What it is

My homelab is one Proxmox server called `pinwheel`, running twelve NixOS containers: `ipa`, `panel`, `dns`, `media`, `cfproxy`, `trilium`, `finance`, `twitch-miner`, `changes`, `timeline`, `home`, and `monitor`. All of them are configured from one flake.

The server is a SER8 with a Ryzen 7 8745HS, 27 GiB of RAM, and a 2.32 TiB ZFS pool.

## Why NixOS

I used to install everything by hand, and I had to rely on my memory and some half-written notes to know how it all worked. Now the setup for each container is written down in the repo, so I can rebuild any of them. (I also tried [Kubernetes](/systems/infra-k8s/) for a while.)

## What's hard

- **Containers:** networking and isolation work differently than in a VM, and a bad bind mount can cause problems on the host too.
- **Secrets:** they can't go in the flake, and I still haven't found a way of handling them that I love.
- **Setting up from scratch:** the first install is the one step I still can't reproduce from the repo.

If I started over, I would set up impermanence from the beginning, because adding it later is a pain.
