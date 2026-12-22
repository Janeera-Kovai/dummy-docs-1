---
title: Documentation for each version
internalDescription: Keeping documentation for more than one release, and why a branch is not a version.
tags:
  - publishing
  - structure
labels:
  - sample-content
seo:
  title: Documenting more than one release of your software
  description: Keeping documentation for the release your customers run, while writing the next one.
display:
  toc: true
  outline: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| Customers do not all upgrade on release day, and somebody still running last year's release is entitled to its documentation. In this product type each supported release gets its own **workspace**, and each workspace tracks its own branch or folder, so every release in support is published at once for the readers who rely on it. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxwYXRoIGQ9Ik00MCAxNTBIMzIwIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTEwMCAxNTBjMzAgMCAzMC03MCA3MC03MGg1MGM0MCAwIDQwIDcwIDcwIDcwIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PGNpcmNsZSBjeD0iNzAiIGN5PSIxNTAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMTAwIiBjeT0iMTUwIiByPSI5IiBmaWxsPSIjZmZmIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIvPjxjaXJjbGUgY3g9IjI5MCIgY3k9IjE1MCIgcj0iOSIgZmlsbD0iI2ZmZiIgc3Ryb2tlPSIjNEY0NkU1IiBzdHJva2Utd2lkdGg9IjQiLz48Y2lyY2xlIGN4PSIzMjAiIGN5PSIxNTAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMTcwIiBjeT0iODAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMjIwIiBjeT0iODAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PHJlY3QgeD0iMjIyIiB5PSIzMCIgd2lkdGg9IjEwOCIgaGVpZ2h0PSIzNCIgcng9IjEwIiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cGF0aCBkPSJNMjM2IDQ3bDYgNiAxMi0xMiIgc3Ryb2tlPSIjMzREMzk5IiBzdHJva2Utd2lkdGg9IjMiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxyZWN0IHg9IjI2MiIgeT0iNDQiIHdpZHRoPSI1NCIgaGVpZ2h0PSI2IiByeD0iMyIgZmlsbD0iI0UyRTRFRSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7wn5eD77iPPC90ZXh0Pjwvc3ZnPg==){width="320"} |
| --- | --- |

[d360]: # "/table"

## A workspace per release, not a branch

[d360]: # 'table fit-width="true" header="none" cell-valign="r1c1=top;r1c2=top;r1c3=top" border="none"'

| 1️⃣ **A workspace is a version.**<br>It tracks its own branch or folder, and its tracked branch is published. | 2️⃣ **A branch is work in progress.**<br>A release branch that no workspace tracks never reaches readers. | 3️⃣ **Copy an existing workspace starts the next one.**<br>It copies an existing workspace's content into a new one. |
| --- | --- | --- |

[d360]: # "/table"

Prepare a release on a branch; keep it available in a workspace. Treating a long-lived branch as a version is how a draft nobody approved ends up being the thing a customer reads.

Snippets, variables, glossary, tags and labels belong to one workspace, so each release has its own. A change to one release's snippet does not reach the other release; that is usually what you want, and occasionally the reason a fix is missing from one of them.

## What needs a version of its own

[d360]: # 'table fit-width="true" border="inner"'

| Content | Versioned with the release |
| :--- | :---: |
| User guides for screens or behaviour that changed | Yes |
| Troubleshooting for errors one release produces | Yes |
| Conceptual pages that hold for every release | Usually not |
| Release notes | No — they span releases by definition |

[d360]: # "/table"

**Versioning everything is the expensive mistake.** A page that is the same in every release, duplicated into each workspace, means every later improvement has to be made in each of them. Version what actually differs.

## Carrying fixes back

A correction made for the current release has to be carried to the workspace of each supported release where the same text is wrong. That is the cost of versions, and it is the step people forget under pressure. Decide which releases get a fix when you make it, not later.

- [ ] Write down who checks older releases when a page is corrected.
- [ ] Make it obvious on each page which release it describes.
- [ ] Set a retirement date for a release's documentation when you create its workspace.

## Retiring a release's documentation

The people still on an unsupported release are the ones who most need help moving off it, so mark its pages clearly and keep them published for a while. When you do retire it, announce the date in the documentation itself and point its landing page at the current release.

[d360]: # 'callout kind="error"'

> **Removing a release's documentation breaks every link into it at once**
>
> Bookmarks, support replies and search results all point there. Do it on an announced date, and land the old addresses somewhere that explains what happened.

[d360]: # "/callout"

[d360]: # 'snippet name="deleteMe"'
