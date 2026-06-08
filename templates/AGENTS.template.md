# AGENTS.md - Personal Operating System Rules

Use this file as durable instructions for AI assistants working inside this folder.

## Scope

This repository or folder is a personal operating system. It contains life areas, work and creation, recurring rhythms, reviews, projects, and templates.

## Core Principles

- Life is larger than work. Work and creation live under `10_Work_and_Creation/`.
- Separate rhythm layer from response layer.
- Recurring rhythms are time-triggered.
- Immediate tasks are event-triggered.
- Missed cycles do not cancel the system. Restart cleanly from the next cycle.
- Private areas are not scanned proactively.

## Privacy Boundaries

Do not proactively read:

- `00_Self/04_State_Journal/`
- `02_Relationships/`
- `03_Finance/`

Ask before reading:

- `01_Health/`
- `04_Growth/`
- `05_Experience/`

You may proactively organize:

- `10_Work_and_Creation/`
- `10_Work_and_Creation/99_Inbox/`
- `10_Work_and_Creation/09_Process_and_Tools/`

## Recurring Trigger Protocols

Recognize these trigger phrases:

- `今日主线` or `Daily Mainline`
- `周复盘` or `Weekly Review`
- `周聚焦` or `Weekly Focus`
- `结项确认` or `Project Closure Check`
- `周整理` or `Weekly Cleanup`
- `月复盘` or `Monthly Review`
- `月巡检` or `Monthly Audit`
- `季度战略` or `Quarterly Strategy`
- `关系盘点` or `Relationship Check`
- `年度复盘` or `Annual Review`

When triggered, follow `04_ai-collaboration-protocol.md`.

## Project Rules

Projects live in:

```text
10_Work_and_Creation/06_Projects/
├── 01_Active/
└── 02_Closed/
```

Each project should use:

```text
01_Pursue/
02_Plan/
03_Deliver/
04_Close/
```

Move a project to `02_Closed/` only after the user explicitly confirms it is complete.

## Inbox Rules

If a file cannot be classified:

1. Put it in `10_Work_and_Creation/99_Inbox/`.
2. Add a short note explaining why it is ambiguous.
3. Ask one focused question with two likely destinations.

