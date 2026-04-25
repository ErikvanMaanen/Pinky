---
name: knowledgebase
description: "Capture and maintain persistent GHES/ADO platform knowledge for reuse across sessions."
---

# Skill: Knowledgebase Management

## Description

Defines when and how to persist validated platform knowledge in a project knowledgebase.

## Trigger Conditions

**USE FOR:**
- GHES/ADO behavior questions
- Persisting validated learnings from MCP/web research
- Updating outdated platform notes

**DO NOT USE FOR:**
- One-off temporary notes
- Secrets or environment-specific credentials

---

## Instructions

### Persistence Rules

- Store long-lived learnings in `Knowledgebase/`.
- Add concise entries with source links.
- Mark updates with `> Updated: YYYY-MM-DD` near changed content.
- Keep content actionable and avoid copying full vendor docs.

### Content Quality

- Use tables for comparisons and references.
- Use fenced code blocks for commands and examples.
- Split files by topic if they exceed ~500 lines.

### Suggested Structure

```text
Knowledgebase/
|- README.md
|- GitHub-Enterprise/
|- Azure-DevOps/
```

> Last updated: 2026-04-02
