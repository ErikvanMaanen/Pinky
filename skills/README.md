# Skills Index

This directory contains the active skills used by `../copilot-instructions.md`.
Each skill lives in its own folder and must be named `SKILL.md`.

---

## Available Skills

| Skill | Path | Load When |
|-------|------|-----------|
| User Preferences | `user-preferences/SKILL.md` | Always |
| PowerShell Coding | `powershell-coding/SKILL.md` | `.ps1`/`.psm1`/`.psd1`, PowerShell, Az module scripting |
| Jira Management | `jira-management/SKILL.md` | Jira tickets/issues, backlog, epic/story/sprint workflows |
| Dashboard Development | `dashboard-development/SKILL.md` | `dashboard/` TypeScript/React UI changes |
| Knowledgebase Management | `knowledgebase/SKILL.md` | GHES/ADO platform questions and persistent learning capture |

---

## Skill Standard

Every `SKILL.md` should include:
1. YAML frontmatter (`name`, `description`)
2. `# Skill: <Name>`
3. `## Description`
4. `## Trigger Conditions` with `USE FOR` and `DO NOT USE FOR`
5. `## Instructions`
6. `> Last updated: YYYY-MM-DD`

---

## Checklist

- [ ] Skill is created at `<skill-name>/SKILL.md`
- [ ] Skill is registered in `../copilot-instructions.md`
- [ ] Trigger conditions are explicit and scoped
- [ ] No secrets are present in skill files
- [ ] File stays below 800 lines
