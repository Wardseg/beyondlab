---
title: "3-2-1 backups for a homelab: Proxmox Backup Server, a NAS and Cloudflare R2"
date: 2026-12-11
draft: false
tags:
  ["proxmox", "backups", "pbs", "cloudflare-r2", "homelab"]
description: "A complete Proxmox Backup Server setup: nightly backups to a NAS, an encrypted offsite copy in S3-compatible object storage, and prune, verify and garbage-collection schedules that do not collide."
---

RAID is not a backup, snapshots are not a backup, and a backup on the same server is barely a backup. Here is how I got to a real 3-2-1 setup: three copies, two media, one offsite, for the cost of a little object storage.

## The architecture

```
Proxmox VE  --nightly-->  PBS datastore "nas" (NFS share on the NAS)
                               |
                         daily sync job
                               v
                    PBS datastore "offsite" (S3 bucket, R2)
```

- **Copy 1:** the live VMs and containers.
- **Copy 2:** PBS datastore on the NAS (different hardware, different disks).
- **Copy 3:** a sync to an S3-compatible bucket in Cloudflare R2 (different building).

PBS runs as a small VM on the same host. That is fine as long as its datastores live elsewhere and you can reinstall PBS from scratch and re-attach them.

## Step 1: one job for everything

In Proxmox VE, create **one** backup job that selects *all* guests, and exclude only the PBS VM itself. New containers are then backed up automatically, without you remembering to add them.

| Setting | Value | Why |
| --- | --- | --- |
| Selection | All, exclude PBS VM | New guests included by default |
| Mode | Snapshot | No downtime |
| Compression | zstd | Fast, good ratio |
| Retention on the job | keep-all | Let PBS prune, in one place |
| Encryption | client-side key | The NAS and the cloud only ever see ciphertext |

**Store the encryption key outside the lab** (password manager plus a printed copy). If the server dies with the only copy of the key, your offsite backups are noise.

## Step 2: the offsite datastore

Recent PBS versions can use S3-compatible object storage as a datastore. Create an R2 bucket and an API token scoped to that bucket only, add the endpoint in PBS, and create the datastore with a local cache directory. Give the cache real disk space: a cache on a tiny root disk fills up and stalls jobs.

Then add a **sync job** that pulls from the NAS datastore into the offsite one daily, after the nightly backup has finished.

## Step 3: schedules that do not fight

PBS has four maintenance jobs. Run them in order, not on top of each other:

| Time | Job | Target | Settings |
| --- | --- | --- | --- |
| 02:30 | Backup | nas | all guests |
| 04:30 | Prune | nas | keep 7 daily, 4 weekly, 6 monthly |
| 06:30 | Sync | nas → offsite | all groups |
| Sat 06:00 | Garbage collection | nas | |
| Sun 08:00 | Verify | nas | skip verified, re-verify after 30 days |
| Sun 10:00 | Prune | offsite | keep 7 daily, 8 weekly, 12 monthly |
| Sun 10:30 | Garbage collection | offsite | |

Prune only marks snapshots for removal; garbage collection frees the space. Keep more history offsite: it is your last line against ransomware that quietly encrypts things for weeks.

## Step 4: consistent app data

Snapshot backups of a running database can catch it mid-write. For SQLite-based apps I run a cron job 15 minutes before the backup that makes a clean copy with `sqlite3 app.db ".backup backup.db"`. The backup then always contains a consistent file.

## Step 5: actually restore something

A backup you have never restored is a hope. Once a month, restore a random container to a new ID, boot it on an isolated bridge, and check the app works. Then delete it. The next post covers alerting, so you know when a job fails without checking.
