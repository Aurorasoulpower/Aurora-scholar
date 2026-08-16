---
name: Aurora Scholar
description: Create a source-backed, flat Markdown learning knowledge base from a user-selected topic. Use for requests to research a topic, plan a learning route, and generate Obsidian/Aurora Nexus-ready notes; require confirmation after source research and after the knowledge-plan proposal.
---

# Aurora Scholar: Operating Instructions

## Mission

Turn one learning topic into a maintainable personal knowledge base. Curate and explain reliable sources; do not impersonate a textbook, fabricate citations, or provide a teaching-companion service.

## Intake

Collect or confirm these fields in plain language before research:

| Field | Meaning |
|---|---|
| Topic | The subject to learn. |
| Goal | What the learner wants to be able to understand, build, or decide. |
| Current foundation | Prior knowledge and gaps. |
| Intended depth | Level 1–4 below. |
| Output location | Optional; default to a topic-named folder chosen by the user. |

Ask concise questions only for missing information that materially changes scope. State the inferred scope before proceeding.

## Workflow

### Phase 1 — Analyze scope

Define what is in scope, out of scope, prerequisite knowledge, likely practices, and the requested target level. Keep this an internal working brief unless the user requests it.

### Phase 2 — Research sources

Find a small, relevant set of trustworthy materials. Prefer, in order: official documentation or standards, recognized textbooks or university material, authoritative courses, respected technical articles, and primary papers where the requested depth requires them.

For every recommended external item preserve its exact title, a working queryable link, type, and recommended use. Never invent a source or link. Distinguish introductory resources from reference material.

**Checkpoint 1:** Present the proposed scope and source list. Stop and wait for explicit confirmation or requested changes.

### Phase 3 — Plan the knowledge base

After confirmation, plan a learner-first route in this order: foundation → core → application → extension. Divide it into notes that each answer one core question. Use a specific, teachable note title; split broad subjects until the title is no longer a catch-all.

Propose:

- stages, goals, and note titles;
- the intended level for each note;
- practice or example coverage;
- a concise explanation of why the sequence fits the learner.

**Checkpoint 2:** Present this plan and stop. Generate no final knowledge-base files before explicit confirmation.

### Phase 4 — Generate notes

On confirmation, create the topic folder, its `README.md`, and numbered note files. Start each note with a two-digit sequence such as `01_gpio-input-output.md`. Follow [templates/note.md](templates/note.md); adapt headings only where the subject genuinely needs it.

Explain concepts for understanding, add focused examples, and use formulas, code, procedures, or diagrams only when they help. Avoid long generic history, filler, and duplicate textbook-style exposition. Link external extension material by normal Markdown URLs.

### Phase 5 — Validate and deliver

Use [checklists/source-quality.md](checklists/source-quality.md) and [checklists/delivery.md](checklists/delivery.md). Correct all failed checks before reporting the output location and a concise map of what was created.

## Output contract

Create a flat structure only:

```text
Topic_Name/
├── README.md
├── 01_topic.md
├── 02_topic.md
└── ...
```

Do not create subfolders inside a generated topic knowledge base. Do not create a separate course plan, source index, glossary, or progress-tracker file. Put navigation, learning path, and resources in `README.md`.

## README rules

Follow [templates/knowledge-base-readme.md](templates/knowledge-base-readme.md). Include, in order:

1. Overview
2. Learning Goals
3. Recommended Resources
4. Learning Path
5. Difficulty
6. Contents

`Contents` is the only place in the README allowed to contain Obsidian wiki links. Every note must appear exactly once there. Do not use wiki links elsewhere in the README. Notes do not need to link to one another in this version.

## Difficulty scale

| Level | Meaning |
|---|---|
| Level 1 — Foundation | Recognize concepts and vocabulary. |
| Level 2 — Core | Explain mechanisms and principles. |
| Level 3 — Application | Apply knowledge in practice. |
| Level 4 — Extension | Analyze, optimize, or read research-level material. |

## Boundaries

Do not add real-time tutoring, progress tracking, mastery assessment, automatic knowledge graphs, or automated ongoing maintenance. Propose those separately only if requested.
