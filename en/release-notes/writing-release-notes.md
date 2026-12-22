---
title: Writing release notes
internalDescription: What a release note records, who reads it, and a template to start from.
tags:
  - publishing
  - writer
labels:
  - sample-content
seo:
  title: Writing release notes for a software product
  description: What to record in each release, how to phrase it, and a template to copy.
display:
  toc: true
  outline: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| A release note is read by somebody deciding whether to upgrade, or by somebody who already did and is wondering why something looks different. Both are in a hurry, so the note has to say what changed and what, if anything, they need to do about it. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxwYXRoIGQ9Ik00MCAxNTBIMzIwIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTEwMCAxNTBjMzAgMCAzMC03MCA3MC03MGg1MGM0MCAwIDQwIDcwIDcwIDcwIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PGNpcmNsZSBjeD0iNzAiIGN5PSIxNTAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMTAwIiBjeT0iMTUwIiByPSI5IiBmaWxsPSIjZmZmIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIvPjxjaXJjbGUgY3g9IjI5MCIgY3k9IjE1MCIgcj0iOSIgZmlsbD0iI2ZmZiIgc3Ryb2tlPSIjNEY0NkU1IiBzdHJva2Utd2lkdGg9IjQiLz48Y2lyY2xlIGN4PSIzMjAiIGN5PSIxNTAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMTcwIiBjeT0iODAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMjIwIiBjeT0iODAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PHJlY3QgeD0iMjIyIiB5PSIzMCIgd2lkdGg9IjEwOCIgaGVpZ2h0PSIzNCIgcng9IjEwIiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cGF0aCBkPSJNMjM2IDQ3bDYgNiAxMi0xMiIgc3Ryb2tlPSIjMzREMzk5IiBzdHJva2Utd2lkdGg9IjMiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxyZWN0IHg9IjI2MiIgeT0iNDQiIHdpZHRoPSI1NCIgaGVpZ2h0PSI2IiByeD0iMyIgZmlsbD0iI0UyRTRFRSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7wn5OdPC90ZXh0Pjwvc3ZnPg==){width="320"} |
| --- | --- |

[d360]: # "/table"

## Who reads it

[d360]: # 'table fit-width="true" header="none" cell-valign="r1c1=top;r1c2=top;r1c3=top" border="none"'

| 1️⃣ **Users.**<br>They want to know what is new, and whether a screen or a habit changes. | 2️⃣ **Administrators.**<br>They decide when to upgrade, and need anything that breaks or needs setting up. | 3️⃣ **Support.**<br>They answer the questions the release raises, so they read it before anybody asks. |
| --- | --- | --- |

[d360]: # "/table"

Write for all three in one note, and say which entries need an action. An entry that needs nobody to do anything can be short; an entry that changes behaviour needs a sentence on what to do.

## What every entry says

[d360]: # 'table fit-width="true" border="inner"'

| Section | What goes in it |
| :--- | :--- |
| Breaking | Anything that stops working the way it did, with what to do instead |
| Added | New features, described by what the reader can now do |
| Changed | Existing behaviour that is different, even when it is an improvement |
| Fixed | Problems that are gone, described as the reader saw them |

[d360]: # "/table"

**Write it from the reader's side, not the team's.** "Reworked the export service" tells a reader nothing. "Exports now include archived items; filter them out if your report should not count them" tells them whether their report is about to change.

## A template to start from

```markdown
## 4.2 — 2026-07-01

**Breaking**

- Saved filters created before 4.0 no longer load. Re-create them from the Filters panel.

**Added**

- Export to CSV from any list view, so a list can be shared with people outside the product.

**Changed**

- The default date range is now the last 30 days rather than all time.

**Fixed**

- Search ignored the status filter when results fitted on one page.
```

Put breaking changes first. It is the only section some readers read, and an upgrade turns into an incident when it is buried under a page of additions.

## Linking to the rest of the documentation

Each entry that adds or changes something links to the page that describes it. Because the release note and those pages are files in the same repository, the note and the pages it links to can be changed together, on one branch, and reviewed as one change.

> [!WARNING]
> **Never delete old release notes**
>
> Somebody upgrading from three releases back needs the whole path. Collapse older entries or move them to a page per year, but keep them.

[d360]: # 'snippet name="deleteMe"'
