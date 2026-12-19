---
title: "A self-hosted productivity system: Vikunja for tasks, Karakeep for everything you save"
date: 2026-12-18
draft: false
tags: ["self-hosting", "productivity", "vikunja", "karakeep", "homelab"]
description: "Replace Todoist and Pocket with two self-hosted apps, and wire them into a capture, triage, organise and review loop that actually sticks."
---

Tools do not make you productive; a loop does. Mine has four steps: **capture** everything fast, **triage** it, **organise** what survives, **surface** it when it matters. Two self-hosted apps carry the whole thing.

## The two tools

|                | Vikunja                                                   | Karakeep                                                 |
| -------------- | --------------------------------------------------------- | -------------------------------------------------------- |
| Replaces       | Todoist, Microsoft To Do                                  | Pocket, browser bookmarks, read-later apps               |
| Holds          | Things to **do**                                          | Things to **read, watch or keep**                        |
| Killer feature | CalDAV, so tasks show up in normal calendar and task apps | Automatic AI tagging and full-text search of saved pages |
| Capture from   | Phone app, web, CalDAV clients                            | Browser extension, share sheet on the phone              |

Both run as small Docker Compose stacks in their own containers.

## Vikunja: priorities as an Eisenhower matrix

Vikunja has priorities 1 to 5. I map them to the urgent/important matrix so every task gets a decision, not just a number:

| Priority   | Meaning               | Action                      |
| ---------- | --------------------- | --------------------------- |
| 5 (DO NOW) | Urgent and important  | Today                       |
| 4 (urgent) | Important, scheduled  | Give it a date              |
| 3 (high)   | Urgent, not important | Delegate or batch           |
| 2 (medium) | Neither, but useful   | Someday list                |
| 1 (low)    | Noise                 | Delete at the weekly review |

Sync it to your phone's own task app with CalDAV at `https://tasks.example.com/dav`, using an app password created in Vikunja's settings. Now Siri, Thunderbird or DAVx⁵ can add tasks without opening Vikunja.

## Karakeep: tags that mean an action

Karakeep can tag automatically with an AI model (any OpenAI-compatible API, including cheap hosted models or a local one). Automatic tags are great for search. For workflow I add a handful of my own **action tags**:

- `read-later`: articles I want to read this week
- `watch`: videos and talks
- `reference`: docs I will need again
- `idea-for-blog`: yes, this post started there

The rule: a bookmark without an action tag is archive, and that is fine. Search will find it.

Cost tip for the AI tagging: a small, cheap model is enough. Tagging is short text classification, not reasoning.

## The weekly review (30 minutes, Sunday)

1. Empty the inboxes: phone notes, email flags, Karakeep's untagged items.
2. Every new Vikunja task gets a priority and, if 4 or 5, a date.
3. Delete or archive everything at priority 1.
4. Pick three `read-later` items for the week; archive the rest.
5. Look at next week's calendar and move tasks to fit.

## Why self-host this at all?

Your task list and reading history say a lot about you. Self-hosted, that data stays on your hardware, the apps cannot change their pricing on you, and both fit in under a gigabyte of RAM together.
