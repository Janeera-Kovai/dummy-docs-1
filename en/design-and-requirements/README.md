---
type: page
title: Design and requirements
icon: 📐
tags:
  - git
  - writer
labels:
  - sample-content
seo:
  title: Design and requirements documents in a Document360 Lotus project
  description: Design documents, requirements and decision records kept beside the code they describe.
display:
  toc: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| The documents a team writes before it builds: what the software must do, how it will do it, and why one option was chosen over another. In a <span data-variable="productType">{{variable.productType}}</span> project they are Markdown files in the same kind of repository as the rest of your documentation. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxwYXRoIGQ9Ik05MCA2MHYxMjBNOTAgMTAwaDYwTTkwIDE0MGg2ME0xNTAgMTAwdi0wTTE4MCAxMjB2NjBNMTgwIDE1MGg2ME0xODAgMTgwaDYwIiBzdHJva2U9IiNDOUNDRTAiIHN0cm9rZS13aWR0aD0iMi41IiBmaWxsPSJub25lIi8+PHJlY3QgeD0iNDYiIHk9IjM0IiB3aWR0aD0iOTIiIGhlaWdodD0iMzAiIHJ4PSI5IiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cmVjdCB4PSI1OCIgeT0iNDUiIHdpZHRoPSI0MCIgaGVpZ2h0PSI4IiByeD0iNCIgZmlsbD0iIzRGNDZFNSIvPjxyZWN0IHg9IjE0MCIgeT0iODYiIHdpZHRoPSI5MiIgaGVpZ2h0PSIyOCIgcng9IjkiIGZpbGw9IiNGRkZGRkYiIHN0cm9rZT0iI0UyRTRFRSIvPjxyZWN0IHg9IjE1MiIgeT0iOTYiIHdpZHRoPSI0OCIgaGVpZ2h0PSI4IiByeD0iNCIgZmlsbD0iIzgxOENGOCIvPjxyZWN0IHg9IjE0MCIgeT0iMTI2IiB3aWR0aD0iOTIiIGhlaWdodD0iMjgiIHJ4PSI5IiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cmVjdCB4PSIxNTIiIHk9IjEzNiIgd2lkdGg9IjU2IiBoZWlnaHQ9IjYiIHJ4PSIzIiBmaWxsPSIjRTJFNEVFIi8+PHJlY3QgeD0iMjMyIiB5PSIxMzYiIHdpZHRoPSI5MiIgaGVpZ2h0PSIyNiIgcng9IjkiIGZpbGw9IiNGRkZGRkYiIHN0cm9rZT0iI0UyRTRFRSIvPjxyZWN0IHg9IjI0NCIgeT0iMTQ2IiB3aWR0aD0iNTAiIGhlaWdodD0iNiIgcng9IjMiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSIyMzIiIHk9IjE2OCIgd2lkdGg9IjkyIiBoZWlnaHQ9IjI2IiByeD0iOSIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRTJFNEVFIi8+PHJlY3QgeD0iMjQ0IiB5PSIxNzgiIHdpZHRoPSI0NCIgaGVpZ2h0PSI2IiByeD0iMyIgZmlsbD0iI0UyRTRFRSIvPjxwYXRoIGQ9Ik0xODYgMTU0djI2TTE4NiAxNDloNDZNMTg2IDE4MWg0NiIgc3Ryb2tlPSIjQzlDQ0UwIiBzdHJva2Utd2lkdGg9IjIuNSIgZmlsbD0ibm9uZSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7wn5OQPC90ZXh0Pjwvc3ZnPg==){width="320"} |
| --- | --- |

[d360]: # "/table"

[d360]: # 'table fit-width="true" header="none" cell-valign="r1c1=top;r1c2=top;r1c3=top" border="none"'

| 🏗️ **[Design documents](design-documents.md)**<br>What a design document contains, and how it is reviewed on a branch | ✅ **[Requirements documents](requirements-documents.md)**<br>How to write requirements somebody can check | 🧭 **[Recording decisions](recording-decisions.md)**<br>Short decision records, and Git as the record of change |
| --- | --- | --- |

[d360]: # "/table"

[d360]: # 'snippet name="deleteMe"'

## Why these belong beside the code

A design document is reviewed by the same engineers who review the code, and it goes stale the moment the code moves on without it. Keeping it as a file in a repository means a change to it arrives the way a code change arrives, and `git log` answers "when did we decide this?" without anybody keeping a separate register.

> [!TIP]
> **Write the document before the code, not after it**
>
> A design written after the build describes what happened. A design written before it is the cheapest place to find out you were about to build the wrong thing — a paragraph is easier to change than a service.

## Three documents, three jobs

Requirements say *what* and are checked against the finished product. Designs say *how* and are argued over before it exists. Decision records say *why* and are read years later by somebody who was not in the room. Mixing the three into one long page is the most common reason none of them gets read.
