---
title: Requirements documents
internalDescription: Writing requirements that can be checked — stable IDs, acceptance criteria, a template.
tags:
  - git
  - writer
labels:
  - sample-content
seo:
  title: Writing software requirements that can be checked
  description: Stable IDs, testable wording and acceptance criteria, with a template to copy.
display:
  toc: true
  outline: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| A requirement is only useful if somebody can look at the finished software and say whether it is met. Everything on this page is about writing requirements that pass that test. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxwYXRoIGQ9Ik05MCA2MHYxMjBNOTAgMTAwaDYwTTkwIDE0MGg2ME0xNTAgMTAwdi0wTTE4MCAxMjB2NjBNMTgwIDE1MGg2ME0xODAgMTgwaDYwIiBzdHJva2U9IiNDOUNDRTAiIHN0cm9rZS13aWR0aD0iMi41IiBmaWxsPSJub25lIi8+PHJlY3QgeD0iNDYiIHk9IjM0IiB3aWR0aD0iOTIiIGhlaWdodD0iMzAiIHJ4PSI5IiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cmVjdCB4PSI1OCIgeT0iNDUiIHdpZHRoPSI0MCIgaGVpZ2h0PSI4IiByeD0iNCIgZmlsbD0iIzRGNDZFNSIvPjxyZWN0IHg9IjE0MCIgeT0iODYiIHdpZHRoPSI5MiIgaGVpZ2h0PSIyOCIgcng9IjkiIGZpbGw9IiNGRkZGRkYiIHN0cm9rZT0iI0UyRTRFRSIvPjxyZWN0IHg9IjE1MiIgeT0iOTYiIHdpZHRoPSI0OCIgaGVpZ2h0PSI4IiByeD0iNCIgZmlsbD0iIzRGNDZFNSIvPjxyZWN0IHg9IjE0MCIgeT0iMTI2IiB3aWR0aD0iOTIiIGhlaWdodD0iMjgiIHJ4PSI5IiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cmVjdCB4PSIxNTIiIHk9IjEzNiIgd2lkdGg9IjU2IiBoZWlnaHQ9IjYiIHJ4PSIzIiBmaWxsPSIjRTJFNEVFIi8+PHJlY3QgeD0iMjMyIiB5PSIxMzYiIHdpZHRoPSI5MiIgaGVpZ2h0PSIyNiIgcng9IjkiIGZpbGw9IiNGRkZGRkYiIHN0cm9rZT0iI0UyRTRFRSIvPjxyZWN0IHg9IjI0NCIgeT0iMTQ2IiB3aWR0aD0iNTAiIGhlaWdodD0iNiIgcng9IjMiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSIyMzIiIHk9IjE2OCIgd2lkdGg9IjkyIiBoZWlnaHQ9IjI2IiByeD0iOSIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRTJFNEVFIi8+PHJlY3QgeD0iMjQ0IiB5PSIxNzgiIHdpZHRoPSI0NCIgaGVpZ2h0PSI2IiByeD0iMyIgZmlsbD0iI0UyRTRFRSIvPjxwYXRoIGQ9Ik0xODYgMTU0djI2TTE4NiAxNDloNDZNMTg2IDE4MWg0NiIgc3Ryb2tlPSIjQzlDQ0UwIiBzdHJva2Utd2lkdGg9IjIuNSIgZmlsbD0ibm9uZSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7inIU8L3RleHQ+PC9zdmc+){width="320"} |
| --- | --- |

[d360]: # "/table"

## What makes a requirement checkable

[d360]: # 'table fit-width="true" header="none" cell-valign="r1c1=top;r1c2=top;r2c1=top;r2c2=top" border="none"'

| 1️⃣ **One ID.**<br>A stable identifier that tests, designs and tickets can point at. | 2️⃣ **One behaviour.**<br>A single thing the software must do, not three joined by "and". |
| --- | --- |
| 3️⃣ **Testable words.**<br>"Must" and a measurable outcome, never "should be fast" or "user-friendly". | 4️⃣ **Acceptance criteria.**<br>The conditions under which a reviewer would say "yes, this is done". |

[d360]: # "/table"

[d360]: # 'table fit-width="true" border="inner"'

| Uncheckable | Checkable |
| :--- | :--- |
| The export should be fast | REQ-12: an export of 1,000 records completes without the page timing out |
| Users can manage their account | REQ-20: a user can change their email address; REQ-21: a user can delete their account |
| The system handles errors gracefully | REQ-31: a failed upload shows the file name and the reason it failed |

[d360]: # "/table"

> [!IMPORTANT]
> **Never reuse or renumber an ID**
>
> Tests, designs and commit messages already point at REQ-20. If it is withdrawn, mark it withdrawn and keep the number; giving it to a new requirement makes every old reference quietly lie.

## A template

Copy this into a new file for each requirement, or into one file per feature with one block each.

```markdown
## REQ-20: Change email address

**Status:** Proposed | Agreed | Withdrawn
**Owner:** <name>
**Design:** <link to the design document>

### Requirement

A signed-in user can change the email address on their account.

### Acceptance criteria

- Given a signed-in user, when they enter a new address and confirm it,
  then the account uses the new address for sign-in.
- Given an address already used by another account, when the user enters it,
  then the change is refused and the user is told why.

### Out of scope

Changing the address for another user.
```

**Write the acceptance criteria before the requirement text is agreed.** Trying to write "given, when, then" is the fastest way to find out a requirement is vague. If you cannot say how it would be tested, nobody can build it with confidence either.

## Keeping requirements in a repository

Because each requirement is text in a Markdown file, a change to it is a commit that can be reviewed on a branch before it is merged. Put the ID in the commit message — `REQ-20: allow change when address is unverified` — and searching the history for it lists every change to that requirement: what it said, when it changed and who changed it.

```bash
git log --grep="REQ-20"
```

[d360]: # 'snippet name="deleteMe"'
