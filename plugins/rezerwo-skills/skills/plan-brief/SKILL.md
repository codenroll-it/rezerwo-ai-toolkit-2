---
name: plan-brief
description: Turns an existing plan in .plans/<TICKET>.md into a short brief for a human, with Mermaid diagrams and a decision table. Use when the user asks for a plan brief or says the plan is hard to read ("zrób brief do REZ-101", "plan jest nieczytelny", "human brief", "pokaż zmiany z planu na diagramie"). Not for creating or reviewing a plan.
allowed-tools: Read, Grep, Glob, Write
---

# Plan brief

1. Read `.plans/<TICKET>.md`. If it does not exist, say so and stop. Do not write any file.
2. Write `.plans/<TICKET>-brief.md`. Do not change the plan.
3. Use only facts from the plan. Put gaps under "Open questions".

## Format

Use these headings, in this order. Write in English.

- `## Goal` – max 3 sentences.
- `## Changes` – one Mermaid flowchart, max 10 nodes, short names.
- `## Database` – a Mermaid erDiagram. Omit the section if the plan has no schema change.
- `## Decisions` – table `Decision | Pros | Cons`.
- `## How to verify` – max 5 checks.
- `## Open questions`

## Style

ASD-STE100: sentences up to 20 words, active voice, one term for one thing.
The brief fits in 80 lines. No code blocks other than Mermaid.

Reply with the file path only.
