# Aurora Scholar

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC--BY--4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

A platform-neutral Agent skill that turns a learning topic into a source-backed, reusable Markdown knowledge base for Obsidian or Aurora Nexus. It plans before writing, asks for approval twice, and produces a clean README-led map of content rather than an overgrown course package.

## What it creates

```text
Topic_Name/
├── README.md             # Sole entry point and MOC
├── 01_focused-topic.md
├── 02_focused-topic.md
└── ...
```

Each note covers one focused knowledge point. The generated `README.md` contains the overview, goals, reliable resources, learning path, difficulty scale, and the only Obsidian wiki-link navigation area.

## Quick start

1. Give your Agent this repository or paste the contents of [SKILL.md](SKILL.md) into its instructions.
2. Copy and fill in the following request:

```text
Use Aurora Scholar to create a knowledge base.

Topic: {topic}
Goal: {what I want to understand, build, or decide}
Current foundation: {what I already know}
Intended depth: {Level 1–4}
Output location: {optional folder}

Follow SKILL.md. First research sources and stop at Checkpoint 1.
```

3. Review the proposed scope and sources at Checkpoint 1.
4. Review the learning path and note plan at Checkpoint 2.
5. Let the Agent generate and validate the final topic folder only after both approvals.

See [the Python-functions example](examples/python-functions/README.md) for a compact expected output.

## Package map

- [SKILL.md](SKILL.md): canonical workflow and non-negotiable rules
- [templates/](templates/): reusable output templates
- [checklists/](checklists/): source and delivery quality gates
- [examples/](examples/): small, complete reference outputs
- [POLICY.md](POLICY.md): attribution, source, and copyright boundaries
- [CONTRIBUTING.md](CONTRIBUTING.md): how to improve the project

## Scope

Aurora Scholar creates knowledge assets. It does not provide ongoing tutoring, progress tracking, mastery assessment, automatic knowledge graphs, or automatic maintenance.

## License and attribution

This project is licensed under [Creative Commons Attribution 4.0 International](LICENSE). You may share and adapt it, including commercially, as long as you give appropriate credit, link the license, and indicate changes. Suggested attribution: “Aurora Scholar by Aurora (刘矗), CC BY 4.0.”

Third-party sources linked by generated knowledge bases remain subject to their own terms. Read [POLICY.md](POLICY.md) before contributing examples or references.

## Status

Version 0.1.0 — initial public-release preparation. See [CHANGELOG.md](CHANGELOG.md).
