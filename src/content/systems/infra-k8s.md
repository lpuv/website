---
title: infra-k8s
designation: Infrastructure
summary: "The single-node Kubernetes cluster my homelab used to run on."
role: Solo
period: "2025"
status: archived
stack: [Kubernetes, Shell, Docker]
repo: https://github.com/lpuv/infra-k8s
order: 40
featured: false
---

## What it was

My homelab used to run on a single-node Kubernetes cluster. I liked having everything written down and letting the cluster set itself up from that.

## Why I stopped

It was a lot of work for one machine! Keeping Kubernetes itself running took more effort than the things I was running on it, and every upgrade was a whole event.

I moved to NixOS in [nix-lab](/systems/nix-lab/), where I still get to write everything down in one place. I also wrote [a note about it](/log/leaving-kubernetes/).
