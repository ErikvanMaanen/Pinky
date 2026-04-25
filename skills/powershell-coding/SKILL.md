---
name: powershell-coding
description: "PowerShell conventions for scripts and modules, including interpolation, errors, and structure."
---

# Skill: PowerShell Coding

## Description

Provides standards for writing and reviewing PowerShell scripts and modules.

## Trigger Conditions

**USE FOR:**
- `.ps1`, `.psm1`, `.psd1` files
- PowerShell functions/modules
- Az module scripting

**DO NOT USE FOR:**
- Bash/Python/non-PowerShell scripting
- Generic frontend/backend code outside PowerShell

---

## Instructions

### Style

- Use PascalCase for functions, parameters, variables
- Use Verb-Noun function names
- Use `elseif` (not `else if`)
- Use tab indentation where supported

### String Interpolation

Use braces/subexpressions around variables in double-quoted strings when followed by
special characters (`_`, `:`, `?`, `-`, `@`, `#`).

Examples:
```powershell
"$($object._links)"
"${Id}: error"
"${Url}?param=value"
```

### Function Design

- Public functions use `[CmdletBinding()]`
- Include comment-based help for public functions
- Return objects for data retrieval functions

### Error Handling

- Use `try/catch` for error-prone operations
- Redact secrets in output (`[REDACTED]`)
- Use `Write-Warning` for recoverable issues

### JSON And Idempotency

- Use `ConvertTo-Json -Depth 100`
- Prefer idempotent update behavior (`-Overwrite`/`-Update` patterns)

> Last updated: 2026-04-02
