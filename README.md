![Approval-First AI Workflows](repo-social-preview.png)

# Approval-First AI Workflows

Human-in-the-loop rules and publishing-ready prompts for ChatGPT, Grok, Amazon Q, and Claude-style coding assistants.

This repository helps people replace vague code-first AI sessions with a tighter loop:

**investigate -> plan in HTML -> review offline -> approve with JSON -> implement exactly -> re-investigate**

The core idea is simple:
- make the AI read the whole project first
- force it to create a reviewable HTML plan instead of jumping into code
- let the user approve, reject, and comment outside the chat
- keep each iteration smaller and clearer than the last
- implement only after final approval

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'background': '#ffffff', 'primaryColor': '#eef7ee', 'primaryTextColor': '#15351f', 'primaryBorderColor': '#4a8f5d', 'lineColor': '#4a8f5d', 'secondaryColor': '#fdeeee', 'secondaryTextColor': '#5a1820', 'secondaryBorderColor': '#c95b67', 'tertiaryColor': '#f7f7f9', 'fontFamily': 'Inter, Segoe UI, Arial, sans-serif'}}}%%
flowchart LR
    subgraph A[Legacy code-first workflow]
        A1[Big request] --> A2[Immediate coding]
        A2 --> A3[Misread scope]
        A3 --> A4[Fix and retry]
        A4 --> A5[Session ends with partial or chaotic result]
    end

    subgraph B[Approval-first workflow]
        B1[Whole codebase read] --> B2[HTML plan snapshot]
        B2 --> B3[Approve reject comment]
        B3 --> B4[Next plan gets shorter and sharper]
        B4 --> B5[Exact implementation of approved scope]
        B5 --> B6[Fresh re-investigation]
    end
```

## Why this works

Most AI coding sessions fail for predictable reasons:
- the model starts coding before it fully understands the project
- the user cannot review the plan clearly outside the chat stream
- scope keeps expanding inside one conversation
- good context gets lost between sessions

This workflow solves that by turning the plan into a portable artifact.

The HTML plan is not just a draft. It becomes a **review surface** and a **snapshot of the conversation state**:
- a user can open it later
- approve only what matters now
- reject or defer the rest
- export the decisions as JSON
- continue in a later chat without rebuilding the whole context from memory

## What is inside

- provider-specific project instructions for ChatGPT
- provider-specific project instructions for Grok
- Amazon Q rule files for project-scoped coding workflows
- revised coding rules
- revised planning activity rules
- examples of investigation and planning output structure

## Recommended usage

1. Start with an investigation request.
2. Require a full codebase read.
3. Ask for one HTML plan file only.
4. Review the plan outside the chat.
5. Export JSON feedback.
6. Upload the JSON and request the next iteration.
7. Keep each iteration smaller.
8. Trigger coding only after final approval.
9. Re-investigate after implementation.

## Repository structure

```text
.
├── chatgpt-5.4-project-customization.md
├── grok-4.20-beta-2-project-customization.md
├── amazon-q-vscode-rules/
│   ├── 00-workflow.md
│   ├── 10-planning-artifacts.md
│   └── 20-coding-implementation.md
└── repo-social-preview.png
```
