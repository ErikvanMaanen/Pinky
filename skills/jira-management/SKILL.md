---
name: jira-management
description: "Jira ticket workflows and MCP usage, configured through environment variables."
---

# Skill: Jira Management

## Description

Defines Jira issue creation, update, and verification workflows. Project defaults are read
from root `.env` variables and must not be hardcoded.

## Trigger Conditions

**USE FOR:**
- Jira ticket/issue creation and updates
- Backlog, epic, story, sprint, board work
- Issue keys (for example `VRCO-12345`)

**DO NOT USE FOR:**
- GitHub Issues
- Non-Jira planning tasks

---

## Instructions

### Environment Variables

Load Jira defaults from root `.env`:

| Variable | Purpose |
|----------|---------|
| `JIRA_SERVER` | Jira host |
| `JIRA_PERSONAL_TOKEN` | Jira personal access token |
| `JIRA_DEFAULT_PROJECT` | Default project key |
| `JIRA_DEFAULT_EPIC_LINK` | Epic link field value |
| `JIRA_DEFAULT_COMPONENTS` | Comma-separated components |
| `JIRA_DEFAULT_LABEL` | Default label |
| `JIRA_DEFAULT_ASSIGNEE` | Default assignee |

### Ticket Creation Pattern

1. Create issue with project, summary, type, assignee, components, and label.
2. Link Epic by setting `customfield_13061` via update call.
3. Verify fields after creation (`components`, `labels`, assignee, epic link).

### Known MCP Quirks

- Batch create can ignore labels/epic link; apply follow-up updates per issue.
- Transition by ID, not display name.
- Re-verify status/fields after update calls.

### Security

- Never hardcode PATs or secrets.
- Keep token values only in root `.env`.

> Last updated: 2026-04-02
