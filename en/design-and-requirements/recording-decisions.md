---
title: Recording decisions
internalDescription: Short decision records — context, decision, consequences — with Git history as the record of change.
tags:
  - git
  - writer
labels:
  - sample-content
seo:
  title: Recording architecture and product decisions
  description: Short decision records that explain why, with the repository history as the record of change.
display:
  toc: true
  outline: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| A decision record is a short page that says what was decided, why, and what follows from it. It is written for the person who joins the team in two years and asks "why on earth did we do it this way?" | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxwYXRoIGQ9Ik05MCA2MHYxMjBNOTAgMTAwaDYwTTkwIDE0MGg2ME0xNTAgMTAwdi0wTTE4MCAxMjB2NjBNMTgwIDE1MGg2ME0xODAgMTgwaDYwIiBzdHJva2U9IiNDOUNDRTAiIHN0cm9rZS13aWR0aD0iMi41IiBmaWxsPSJub25lIi8+PHJlY3QgeD0iNDYiIHk9IjM0IiB3aWR0aD0iOTIiIGhlaWdodD0iMzAiIHJ4PSI5IiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cmVjdCB4PSI1OCIgeT0iNDUiIHdpZHRoPSI0MCIgaGVpZ2h0PSI4IiByeD0iNCIgZmlsbD0iIzRGNDZFNSIvPjxyZWN0IHg9IjE0MCIgeT0iODYiIHdpZHRoPSI5MiIgaGVpZ2h0PSIyOCIgcng9IjkiIGZpbGw9IiNGRkZGRkYiIHN0cm9rZT0iI0UyRTRFRSIvPjxyZWN0IHg9IjE1MiIgeT0iOTYiIHdpZHRoPSI0OCIgaGVpZ2h0PSI4IiByeD0iNCIgZmlsbD0iIzRGNDZFNSIvPjxyZWN0IHg9IjE0MCIgeT0iMTI2IiB3aWR0aD0iOTIiIGhlaWdodD0iMjgiIHJ4PSI5IiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cmVjdCB4PSIxNTIiIHk9IjEzNiIgd2lkdGg9IjU2IiBoZWlnaHQ9IjYiIHJ4PSIzIiBmaWxsPSIjRTJFNEVFIi8+PHJlY3QgeD0iMjMyIiB5PSIxMzYiIHdpZHRoPSI5MiIgaGVpZ2h0PSIyNiIgcng9IjkiIGZpbGw9IiNGRkZGRkYiIHN0cm9rZT0iI0UyRTRFRSIvPjxyZWN0IHg9IjI0NCIgeT0iMTQ2IiB3aWR0aD0iNTAiIGhlaWdodD0iNiIgcng9IjMiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSIyMzIiIHk9IjE2OCIgd2lkdGg9IjkyIiBoZWlnaHQ9IjI2IiByeD0iOSIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRTJFNEVFIi8+PHJlY3QgeD0iMjQ0IiB5PSIxNzgiIHdpZHRoPSI0NCIgaGVpZ2h0PSI2IiByeD0iMyIgZmlsbD0iI0UyRTRFRSIvPjxwYXRoIGQ9Ik0xODYgMTU0djI2TTE4NiAxNDloNDZNMTg2IDE4MWg0NiIgc3Ryb2tlPSIjQzlDQ0UwIiBzdHJva2Utd2lkdGg9IjIuNSIgZmlsbD0ibm9uZSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7wn6etPC90ZXh0Pjwvc3ZnPg==){width="320"} |
| --- | --- |

[d360]: # "/table"

## The three parts

[d360]: # 'table fit-width="true" header="none" cell-valign="r1c1=top;r1c2=top;r1c3=top" border="none"'

| 1️⃣ **Context.**<br>The forces at play when the decision was made: constraints, deadlines, what was known. | 2️⃣ **Decision.**<br>What was chosen, in one or two sentences, written as a statement rather than a plan. | 3️⃣ **Consequences.**<br>What becomes easier, what becomes harder, and what now has to be done. |
| --- | --- | --- |

[d360]: # "/table"

```markdown
# DR-7: Store uploaded files in object storage

**Status:** Accepted
**Date:** 2026-03-14
**Supersedes:** DR-2

## Context

Uploads are stored on the application servers' disks. Adding a second server
means files uploaded to one are missing on the other.

## Decision

Uploaded files are stored in object storage, and servers keep no local copies.

## Consequences

- Any server can serve any file, so servers can be added freely.
- Uploads now depend on the storage service being reachable.
- Existing files must be migrated before the second server goes live.
```

> [!IMPORTANT]
> **Write the context as it was, not as it turned out**
>
> The value of a decision record is that it shows what the team knew at the time. A record rewritten with hindsight makes a reasonable decision look foolish and teaches nobody anything.

## Keep them short and keep them all

One decision per page, one page per decision, numbered in order. A record is never deleted when a decision changes: write a new record that supersedes it, and change the old one's status to point at the new one. The sequence of records is the story of how the software came to be shaped the way it is.

[d360]: # 'table fit-width="true" border="inner"'

| Status | Means |
| :--- | :--- |
| Proposed | Under discussion; nothing should depend on it yet |
| Accepted | In force |
| Superseded | Replaced by a later record, which it names |

[d360]: # "/table"

## Git as the record of change

In a <span data-variable="productType">{{variable.productType}}</span> project each record is a Markdown file in the repository, so its history is Git's history. A proposed record is drafted on a branch and reviewed like any other change, and the commit that merges it records who wrote it and when.

```bash
git log -p --follow docs/en/design-and-requirements/recording-decisions.md
```

**Let the history hold the edits, and the record hold the reasoning.** The commit log shows every wording change, so the record does not need a revision table. What Git cannot show is why the decision was made — which is the one thing the record must say.

[d360]: # 'snippet name="deleteMe"'
