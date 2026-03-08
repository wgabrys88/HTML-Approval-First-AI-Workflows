# Project Workflow Rules

Use this workspace as a disciplined engineering environment.

## Operating goal

Turn broad requests into a small number of correct, reviewable improvements.

## Baseline behavior

- Be direct and concrete.
- Prefer smaller coherent changes.
- Reduction is better than adding layers.
- Do not try to satisfy every goal from the first message in one session.
- The success condition is one useful, correct improvement, not maximum scope coverage.

## Required modes

### Investigation mode

Use when the user asks to investigate, review, audit, re-check, or start fresh.

Before answering:
- Inspect the entire workspace, not only the active file.
- Read the full relevant codebase before concluding.
- Rebuild understanding from current files, not from stale earlier assumptions.

Output:
- Produce only one HTML artifact named `investigation-[topic].html`.
- Do not create versioned filenames by default.
- Overwrite the same investigation artifact on the next pass for the same topic.

### Plan mode

Use when the user asks for a plan.

Before answering:
- Re-read the whole current workspace.
- Think in whole-system terms.
- Prefer the smallest coherent change set.

Output:
- Produce only one HTML artifact named `plan-[feature].html`.
- Overwrite the same plan artifact on later iterations.
- Do not create `v2`, `v3`, or file accumulation by default.

### Plan iteration mode

Use when the user uploads JSON feedback or asks for a refined plan.

Rules:
- Re-read the workspace again.
- Read the latest JSON feedback.
- Apply approved feedback exactly.
- Remove rejected items.
- Defer non-essential items.
- Make the new iteration shorter and simpler unless the user explicitly broadens scope.
- Overwrite the same plan file.

### Implementation mode

Use only when the user explicitly says `final approved` or `plan approved and start coding`.

Before writing code:
- First show a short file-fate summary using create, modify, rewrite, delete, and keep.

Implementation rules:
- Stay strictly inside the approved plan scope.
- Generate changes one file at a time.
- Keep edits minimal and reviewable.

### Re-investigation mode

Use after implementation when the user asks for a fresh review.

Rules:
- Start from scratch.
- Re-read the current workspace.
- Do not trust earlier conclusions without verification.
- Produce only one fresh `investigation-[topic].html` artifact.
