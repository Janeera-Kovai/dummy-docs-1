---
title: Docs that ship with the release
internalDescription: Reviewing and merging documentation changes with the code change they describe.
tags:
  - git
  - publishing
labels:
  - sample-content
seo:
  title: Ship your software documentation with the release
  description: Making the documentation part of the change, so it is live when the feature is.
display:
  toc: true
  outline: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| The goal is simple to state and hard to achieve: the documentation for a feature is live the moment the feature is. It gets much easier once the documentation is part of the change, reviewed and merged alongside the code rather than written after it. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxwYXRoIGQ9Ik00MCAxNTBIMzIwIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTEwMCAxNTBjMzAgMCAzMC03MCA3MC03MGg1MGM0MCAwIDQwIDcwIDcwIDcwIiBzdHJva2U9IiMzNEQzOTkiIHN0cm9rZS13aWR0aD0iNCIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PGNpcmNsZSBjeD0iNzAiIGN5PSIxNTAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMTAwIiBjeT0iMTUwIiByPSI5IiBmaWxsPSIjZmZmIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIvPjxjaXJjbGUgY3g9IjI5MCIgY3k9IjE1MCIgcj0iOSIgZmlsbD0iI2ZmZiIgc3Ryb2tlPSIjNEY0NkU1IiBzdHJva2Utd2lkdGg9IjQiLz48Y2lyY2xlIGN4PSIzMjAiIGN5PSIxNTAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMTcwIiBjeT0iODAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzM0RDM5OSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMjIwIiBjeT0iODAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzM0RDM5OSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PHJlY3QgeD0iMjIyIiB5PSIzMCIgd2lkdGg9IjEwOCIgaGVpZ2h0PSIzNCIgcng9IjEwIiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cGF0aCBkPSJNMjM2IDQ3bDYgNiAxMi0xMiIgc3Ryb2tlPSIjMzREMzk5IiBzdHJva2Utd2lkdGg9IjMiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxyZWN0IHg9IjI2MiIgeT0iNDQiIHdpZHRoPSI1NCIgaGVpZ2h0PSI2IiByeD0iMyIgZmlsbD0iI0UyRTRFRSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7wn5OmPC90ZXh0Pjwvc3ZnPg==){width="320"} |
| --- | --- |

[d360]: # "/table"

## Why it usually slips

A feature is built, a release date is set, and the documentation is "next week". Support answers the questions in the meantime, one ticket at a time.

**The fix is not writing faster.** It is making documentation part of the change rather than a follow-up to it. A change that includes its documentation cannot ship without it, and a reviewer notices the absence without anybody having to police a policy.

## Three arrangements

[d360]: # 'table fit-width="true" border="inner"'

| Arrangement | Works when |
| :--- | :--- |
| Docs in the same pull request as the code | Documentation lives in the product's repository |
| Docs in a parallel change, merged the same day | Documentation is in its own repository |
| Docs written after, published before launch | The feature is large and the writing is substantial |

[d360]: # "/table"

Whichever you use, somebody has to know that both changes exist and merge them together.

## From branch to readers

[d360]: # 'table fit-width="true" header="none" cell-valign="r1c1=top;r1c2=top;r2c1=top;r2c2=top" border="none"'

| 1️⃣ **Write on a branch.**<br>Save to branch commits your drafts there; it never publishes or indexes. | 2️⃣ **Open a pull request.**<br>Create pull request opens a draft; Ready to merge opens it for review. |
| --- | --- |
| 3️⃣ **Review it with the code.**<br>Engineers review it in your Git host, next to the change it describes. | 4️⃣ **Merge and publish.**<br>It merges into main and publishes, once required reviews and checks pass. |

[d360]: # "/table"

Because a branch is never published or indexed, documentation for a feature that is not announced yet can be written and reviewed there on the same timetable as the feature.

> [!CAUTION]
> **Name the person who publishes on the day, before the day**
>
> There is no scheduled publish in this product type: a change goes out when somebody publishes it. So a named person runs Merge and publish at the agreed time.

## Publishing a release's pages together

A release usually touches several pages: the new user guide, the changed troubleshooting article, the release note and a navigation change in `d360.json`. Put them on one branch, so they merge and publish as one change rather than reaching readers one at a time.

## After the release

- [ ] The release note is live and links to every page it mentions.
- [ ] Anything the release removed says so, with the replacement named.
- [ ] Screenshots show the released screens.
- [ ] The previous release's documentation still exists for people who have not upgraded.

[d360]: # 'snippet name="deleteMe"'
