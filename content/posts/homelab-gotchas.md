---
title: "12 homelab gotchas that each cost me an evening"
date: 2026-12-03
draft: false
tags:
  ["homelab", "proxmox", "docker", "cloudflare", "opnsense"]
description: "Short, specific lessons from a year of running Proxmox, OPNsense, Docker and Cloudflare at home. Read them before they cost you an evening too."
---

Every item on this list cost me at least one evening. Each has a one-line fix. Bookmark it, and add your own to your homelab wiki.

## Proxmox and containers

**1. Wrong ownership on `authorized_keys` locks you out.** Injecting SSH keys with a quick `pct exec` left files with the wrong owner, and SSH silently refused the key. Always finish with `chown root:root ~/.ssh ~/.ssh/authorized_keys`, `chmod 700 ~/.ssh`, `chmod 600 ~/.ssh/authorized_keys`.

**2. Never edit network files inside an LXC.** Proxmox rewrites them at boot. Use `pct set <vmid> --net0 …` on the host.

**3. A distribution upgrade can break Docker networking.** After `apt dist-upgrade` in a container, Docker's NAT chain was missing (`iptables: No chain/target/match`). Fix: `systemctl restart docker`. Now part of my patch routine.

**4. Hardlinks need one filesystem.** Two folders mounted separately are two filesystems, even if they live on the same NAS share. Mount the common parent once.

## Networking and storage

**5. NAT changes what your NAS sees.** Behind a firewall VM, NFS requests arrive from the firewall's or host's address, not the container's. Write NFS rules for that address.

**6. Do not route the hypervisor through its own firewall VM.** If that VM breaks, the host cannot reach the internet to fix it. Keep the host's gateway on the physical network.

## Cloudflare

**7. A token-installed tunnel ignores `config.yml`.** Remotely managed tunnels take their routes from the Zero Trust dashboard only.

**8. In a containerised cloudflared, `localhost` is cloudflared itself.** Use Docker service names on a shared network.

**9. Cloudflare caches your dashboard's custom CSS.** Purge it and add a cache-bypass rule for config paths.

## Apps

**10. Gmail app passwords die when you change your Google password.** If your password manager's e-mail invites stop working, that is why. Re-create the app password.

**11. When a password manager client shows an empty vault, update the server first.** Client updates sometimes need a newer server API.

## Debugging itself

**12. `curl -s` hides the error you are looking for.** Silent mode suppresses connection failures. Use `curl -sS` (show errors), or append `; echo "exit: $?"` to see the exit code.

Bonus rule, the most expensive one to learn: **before trying a new fix, check how it worked last time.** I once went in circles on an NFS problem for hours, while the working configuration was in my own notes. Which is why I keep a homelab wiki now (see my MkDocs post).
