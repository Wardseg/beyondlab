---
title: "Know when backups fail: Proxmox notifications to Discord plus a vzdump hook for Uptime Kuma"
date: 2026-12-15
draft: false
tags:
  ["proxmox", "backups", "monitoring", "discord", "uptime-kuma"]
description: "Route Proxmox VE and PBS backup notifications to Discord, and use a small vzdump hook script with an Uptime Kuma push monitor to catch the backup job that never ran."
---

An email saying "backup successful" is easy. The hard case is the backup that never ran: the host was off, the job was disabled, the storage was offline. No job, no failure message. This post covers both: notifications for what happened, and a dead man's switch for what did not.

## Part 1: Proxmox notifications to Discord

Both Proxmox VE and PBS have a notification system with **targets** (where to send) and **matchers** (what to send).

1. Create a Discord webhook in a `#backups` channel.
2. In *Datacenter → Notifications*, add a **Webhook** target. Method POST, URL = the Discord webhook, body:

```json
{ "content": "{{ escape title }}\n{{ escape message }}" }
```

3. Add matchers:

| Matcher | Matches | Target |
| --- | --- | --- |
| backups-ok | type vzdump, severity info | #backups |
| backups-fail | type vzdump, severity warning or error | #backups, with a role mention |
| host-events | fencing, replication | #alerts |

Do the same on PBS for sync, verify, prune and GC errors. Split success and failure so you can mute the daily "all good" without muting the failures.

## Part 2: a dead man's switch with a vzdump hook

In Uptime Kuma, add a monitor of type **Push** with a heartbeat interval of about 26 hours. It goes red if nothing checks in. Then let the backup job check in.

`vzdump` calls a hook script at every phase. Save this as `/usr/local/bin/vzdump-hook.sh` and make it executable:

```bash
#!/bin/bash
# vzdump hook: reports job result to an Uptime Kuma push monitor
PUSH="http://<kuma-host>:3001/api/push/<push-token>"
FLAG=/run/vzdump-failed
phase="$1"; vmid="$3"

case "$phase" in
  job-start)    rm -f "$FLAG" ;;
  backup-abort) echo "$vmid" >> "$FLAG" ;;
  job-end)
    if [ -s "$FLAG" ]; then
      msg="failed: $(paste -sd, "$FLAG")"
      curl -fsS -m 10 "$PUSH?status=down&msg=${msg// /%20}" >/dev/null
    else
      curl -fsS -m 10 "$PUSH?status=up&msg=OK" >/dev/null
    fi ;;
  job-abort)    curl -fsS -m 10 "$PUSH?status=down&msg=job%20aborted" >/dev/null ;;
esac
exit 0
```

Attach it to the job in `/etc/pve/jobs.cfg` (`script /usr/local/bin/vzdump-hook.sh`) or with `vzdump --script` for a one-off test.

Now you get three outcomes:

| Situation | Discord notification | Uptime Kuma |
| --- | --- | --- |
| All guests backed up | info message | green |
| One guest failed | warning with role ping | red, lists the failed IDs |
| Job never ran | nothing | red after the heartbeat window |

The last row is the one that matters.

## Test it

- Run the job manually: the push monitor should go green.
- Make one guest fail (point its backup at a storage that is offline) and check the failed ID shows up.
- Disable the job for a day and confirm Uptime Kuma complains.

## One more gap

If your whole internet connection is down, none of these messages leave the house. That is a problem for an external check, which is the topic of a later post.
