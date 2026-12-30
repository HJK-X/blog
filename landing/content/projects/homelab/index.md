---
title: "Homelab"
summary: "A two-node Proxmox cluster and NixOS hosts, defined in code and split into separate networks."
weight: 1
---

**August 2025 – present** · NixOS, Terraform, Proxmox, Tailscale

I wanted to run my own services on machines I could rebuild from a Git repo, instead of servers set up by hand that nobody remembers how to fix.

![Diagram: a Raspberry Pi router sits between the home network and two others. The lab network holds the Proxmox cluster with its app VMs and a backup server. The IoT network has no internet access.](network.svg)

## What I built

- **Virtual machines from code.** Terraform creates each VM on the Proxmox cluster, and a Nix flake defines everything that runs on it.
- **Separate networks.** A Raspberry Pi handles the firewall, NAT, DNS filtering with Pi-hole, and remote access through Tailscale. IoT devices are on their own network with no internet access.
- **Reusable app modules.** Forgejo, Trilium and my own apps are each a NixOS module.
- **Tests that boot real VMs.** Every app has an integration test that starts a throwaway VM and checks that the service answers.
