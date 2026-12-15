---
title: "Cloudflare Tunnels, part 2: lock apps behind Zero Trust Access and SSH in from anywhere"
date: 2026-12-08
draft: false
tags:
  ["cloudflare", "zero-trust", "ssh", "homelab", "self-hosting"]
description: "Put a login wall in front of self-hosted apps with Cloudflare Access email codes, SSH into your lab through the tunnel, and avoid the config.yml trap."
---

In my Cloudflare Tunnels post I showed how to publish services without opening ports. A tunnel makes a service reachable; it does not decide **who** may reach it. That is what Cloudflare Access is for. This post adds the login wall, remote SSH, and the mistakes I made.

## Decide what gets a public hostname at all

Not everything should be published, even behind Access. My rule:

| Category | Example | Published? |
| --- | --- | --- |
| Family apps with their own login | photo backup, password manager | Yes, app login + Access where clients allow it |
| Personal tools without good auth | docs wiki, dashboards | Yes, only behind Access |
| Infrastructure admin UIs | hypervisor, backup server, firewall | No. LAN or VPN only |

If an admin UI is compromised, everything is. Keep those off the internet entirely.

## Add an Access application (email one-time code)

1. *Zero Trust → Access controls → Applications → Create new application → Self-hosted and private → Add public hostname*.
2. Hostname: `wiki.example.com`.
3. Policy: Action **Allow**, include **Emails** → the addresses you trust.
4. Login method: **One-time PIN**. No identity provider needed; Cloudflare emails a code.
5. Session duration: a week is fine for a personal wiki; shorter for anything sensitive.

Open the hostname in a private window: you should see Cloudflare's login page before any byte of your app.

**Watch out:** mobile apps (password manager clients, photo sync apps) cannot complete a browser login. For those, either rely on the app's own authentication or use Access service tokens where the app supports custom headers.

## SSH through the tunnel

Publish an SSH hostname that points to `ssh://<bastion-ip>:22` and protect it with an Access policy. On your laptop, install `cloudflared` and add to `~/.ssh/config`:

```
Host lab-bastion
    HostName ssh.example.com
    User you
    ProxyCommand cloudflared access ssh --hostname %h

Host lab-*
    ProxyJump lab-bastion
```

The first connection opens a browser for the Access login; after that, `ssh lab-bastion` just works. From the bastion you reach the rest of the lab.

On some Windows/WSL setups `ProxyJump` misbehaved for me. The fallback is a nested ProxyCommand: `ProxyCommand ssh -W %h:%p lab-bastion`.

## The config.yml trap

If you install cloudflared with a **token** (`cloudflared service install <token>`), the tunnel is remotely managed. It ignores the ingress rules in your local `config.yml`. I spent an evening editing a file that did nothing. With a token, configure public hostnames in the Zero Trust dashboard only.

Second trap: when cloudflared runs as a Docker container, `localhost` means the cloudflared container. Point hostnames at the Docker service name (`http://app:3000`) on a shared network instead.

## Checklist

- [ ] Admin UIs have no public hostname
- [ ] Every public hostname without strong app auth has an Access policy
- [ ] SSH goes through Access, never a forwarded port 22
- [ ] Ingress rules managed in one place (dashboard or file, not both)
