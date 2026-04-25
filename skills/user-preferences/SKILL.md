---
name: user-preferences
description: "Global coding preferences and constraints that apply to all tasks."
---

# Skill: User Preferences

## Description

Defines universal coding and safety constraints for this project. This skill is always loaded.

## Trigger Conditions

**USE FOR:**
- All tasks
- Style and safety decisions when no domain-specific override exists

**DO NOT USE FOR:**
- Nothing; this skill is universal

---

## Instructions

### General Rules

| Rule | Detail |
|------|--------|
| No Unicode in code | Do not use Unicode or emoji in code files |
| Max file size | Keep files under 800 lines; split when needed |
| No secrets in source | Never commit tokens, passwords, or private keys |
| .env required | Keep secrets in `.env` and ignore it in git |
| Error handling | Implement explicit error handling |
| Deprecated APIs | Avoid deprecated APIs |
| Type safety | Do not ignore TypeScript errors |

### Tool Preference

When multiple options exist, prefer:
1. MCP tools
2. Official SDK/library
3. Direct REST calls

> Last updated: 2026-04-02
