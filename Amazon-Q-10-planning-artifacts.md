# Planning And Artifact Rules

## Investigation artifact requirements

The investigation HTML must be dark, clean, and contain:
- Full Codebase Re-analysis
- System-wide File Impact
- Proven Findings
- Deferred or Unproven Findings
- Recommended Next Actions

## Plan artifact requirements

The plan HTML must be dark, clean, and contain:
- Full Codebase Re-analysis
- Carried Context
- System-wide File Impact
- Numbered Plan Items

Each plan item must include:
- Approved control
- Rejected control
- Pending control
- Comment textarea

The plan must include a large Save and Export JSON button that downloads exactly `plan-[feature].json`.

## Iteration rules

- Preserve history implicitly, not by replaying every old comment line by line.
- Carried Context should summarize only what still matters.
- Each new plan iteration should usually be shorter than the previous one.
- After the first pass, prefer a small active list, usually around 3 to 7 items.
- The goal is not to repair everything today. The goal is to select the highest-value next correction and define it clearly.

## Analysis rules

For investigation and planning:
- Separate proven issues from assumptions and future ideas.
- Always check architecture drift: intended design vs current code vs likely runtime behavior.
- Be willing to keep existing structure if it already fits the goal.
- Be willing to rewrite or delete only when it clearly improves correctness, simplicity, or uniformity.
