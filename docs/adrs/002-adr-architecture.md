---
id: ADR-002
version: 1.0.0
title: Architecture
status: accepted
date: 2026-12-07
authors:
  - Robert Willemelis
tags: [Architecture]
---

## 📜 Context

Describe the main architectural decisions and the context behind them.

## 🤝 Decisions

- maximum 80 characters per line
- maximum 100 lines per file
- keep description[^a-reference] short
- use English
- use [ADR-003: Headings](./003-adr-headings.md) for consistent heading structure

### 🗂️ Overview

- start with `001-adr-overview.md` as entry point

### 🗂️ Headings

- Use the heading structure defined in [ADR-003: Headings](./003-adr-headings.md)
 for consistency across all ADRs.
- provide sub-sections with `### 🗂️ Sub-section Title`

### 🗂️ ADR References

- reference other ADRs with `## 🗃️ References` section
- reference with ✅️ for accepted ADRs or 👉 for pending ADRs

### 🗂️ Link References

- Describe specific terms with references like

```markdown

- keep description[^a-reference] 

[^a-reference]: [ADR-001: Overview](./001-adr-overview.md) a concise description.
```
