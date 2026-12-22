---
title: Design documents
internalDescription: What a software design document contains, and how to review one as a branch.
tags:
  - git
  - publishing
  - writer
labels:
  - sample-content
seo:
  title: Writing and reviewing software design documents
  description: The sections a design document needs, and how to review it as a branch in a Git-backed project.
display:
  toc: true
  outline: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| A design document explains how a piece of software will be built, before it is built, so that the people who will build, run and support it can disagree with it while disagreeing is still cheap. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxwYXRoIGQ9Ik05MCA2MHYxMjBNOTAgMTAwaDYwTTkwIDE0MGg2ME0xNTAgMTAwdi0wTTE4MCAxMjB2NjBNMTgwIDE1MGg2ME0xODAgMTgwaDYwIiBzdHJva2U9IiNDOUNDRTAiIHN0cm9rZS13aWR0aD0iMi41IiBmaWxsPSJub25lIi8+PHJlY3QgeD0iNDYiIHk9IjM0IiB3aWR0aD0iOTIiIGhlaWdodD0iMzAiIHJ4PSI5IiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cmVjdCB4PSI1OCIgeT0iNDUiIHdpZHRoPSI0MCIgaGVpZ2h0PSI4IiByeD0iNCIgZmlsbD0iIzRGNDZFNSIvPjxyZWN0IHg9IjE0MCIgeT0iODYiIHdpZHRoPSI5MiIgaGVpZ2h0PSIyOCIgcng9IjkiIGZpbGw9IiNGRkZGRkYiIHN0cm9rZT0iI0UyRTRFRSIvPjxyZWN0IHg9IjE1MiIgeT0iOTYiIHdpZHRoPSI0OCIgaGVpZ2h0PSI4IiByeD0iNCIgZmlsbD0iIzM0RDM5OSIvPjxyZWN0IHg9IjE0MCIgeT0iMTI2IiB3aWR0aD0iOTIiIGhlaWdodD0iMjgiIHJ4PSI5IiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cmVjdCB4PSIxNTIiIHk9IjEzNiIgd2lkdGg9IjU2IiBoZWlnaHQ9IjYiIHJ4PSIzIiBmaWxsPSIjRTJFNEVFIi8+PHJlY3QgeD0iMjMyIiB5PSIxMzYiIHdpZHRoPSI5MiIgaGVpZ2h0PSIyNiIgcng9IjkiIGZpbGw9IiNGRkZGRkYiIHN0cm9rZT0iI0UyRTRFRSIvPjxyZWN0IHg9IjI0NCIgeT0iMTQ2IiB3aWR0aD0iNTAiIGhlaWdodD0iNiIgcng9IjMiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSIyMzIiIHk9IjE2OCIgd2lkdGg9IjkyIiBoZWlnaHQ9IjI2IiByeD0iOSIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRTJFNEVFIi8+PHJlY3QgeD0iMjQ0IiB5PSIxNzgiIHdpZHRoPSI0NCIgaGVpZ2h0PSI2IiByeD0iMyIgZmlsbD0iI0UyRTRFRSIvPjxwYXRoIGQ9Ik0xODYgMTU0djI2TTE4NiAxNDloNDZNMTg2IDE4MWg0NiIgc3Ryb2tlPSIjQzlDQ0UwIiBzdHJva2Utd2lkdGg9IjIuNSIgZmlsbD0ibm9uZSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7wn4+X77iPPC90ZXh0Pjwvc3ZnPg==){width="320"} |
| --- | --- |

[d360]: # "/table"

## What a design document contains

[d360]: # 'table fit-width="true" border="inner"'

| Section | Answers |
| :--- | :--- |
| Context | What problem this solves, and for whom |
| Goals and non-goals | What success looks like, and what is deliberately out of scope |
| Proposed design | The components, the data, and how they talk to each other |
| Alternatives considered | What else was weighed, and why it lost |
| Risks and open questions | What could go wrong, and what is not decided yet |
| Rollout | How it reaches users, and how it is undone if it has to be |

[d360]: # "/table"

> [!IMPORTANT]
> **Non-goals are the section reviewers read first**
>
> A goal everyone agrees with settles nothing. A non-goal — "this does not cover offline use" — is where a reviewer discovers the design does not solve the problem they assumed it did.

## Writing it so it gets reviewed

[d360]: # 'table fit-width="true" header="none" cell-valign="r1c1=top;r1c2=top;r2c1=top;r2c2=top" border="none"'

| 1️⃣ **Lead with the decision.**<br>Put the proposed approach in the first paragraph, not on page four. | 2️⃣ **Draw the moving parts.**<br>One diagram of components and data flow replaces pages of prose. |
| --- | --- |
| 3️⃣ **Name the trade-off.**<br>Say what the design gives up, so nobody has to find it for you. | 4️⃣ **Keep it short.**<br>A design nobody finishes reading is approved without being reviewed. |

[d360]: # "/table"

## Reviewing it as a branch

In a <span data-variable="productType">{{variable.productType}}</span> project the design document is a Markdown file, so it is drafted and reviewed the way any other change is: on a branch. Save to branch puts the work in the repository as a commit, and readers see nothing until it is published.

[d360]: # 'mermaid caption="A draft design is reviewed on a branch long before anyone publishes it."'

```mermaid
flowchart LR
  A[Draft on a branch] --> B[Save to branch]
  B --> C[Review]
  C -- changes asked --> A
  C -- agreed --> D[Merge]
  D --> E[Publish]
```

[d360]: # "/mermaid"

The review can happen inside Document360, where reviewers read a rendered diff, or as a pull request in your Git host, next to the code change the design is for. Engineers usually prefer the second; reviewers who are not engineers usually prefer the first.

**Ask a reviewer a specific question.** "Does the retry strategy in Proposed design hold under a network partition?" gets an answer. "Can you look at this design?" gets "looks fine" a fortnight later.

## After the code ships

Update the document to describe what was actually built, or mark it as superseded and link to what replaced it. Its history stays in the repository either way, so the earlier version is still there for anybody who needs to know what was originally proposed.

[d360]: # 'snippet name="deleteMe"'
