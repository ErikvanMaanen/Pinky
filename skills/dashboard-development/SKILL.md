---
name: dashboard-development
description: "Standards for dashboard TypeScript/React pages, routing, navigation, and API docs."
---

# Skill: Dashboard Development

## Description

Defines architecture and workflow conventions for dashboard frontend changes.

## Trigger Conditions

**USE FOR:**
- Work in `dashboard/`
- New pages/components/routes/navigation updates
- Dashboard API documentation updates

**DO NOT USE FOR:**
- PowerShell automation rules
- Jira workflow operations

---

## Instructions

### Core Rules

- New functionality should be represented in dashboard UI
- New API endpoints must be documented in `dashboard/README.md`
- Shared UI components must be exported in `ui/index.ts`
- Use typed interfaces; avoid `any`

### New Page Checklist

1. Create page in `dashboard/frontend/src/pages/`
2. Add route in `dashboard/frontend/src/App.tsx`
3. Add navigation item in `dashboard/frontend/src/config/navigation.ts`
4. Document new endpoints in `dashboard/README.md`

### UI Standards

- Use `lucide-react` for icons
- Use process feedback components for long-running tasks

> Last updated: 2026-04-02
