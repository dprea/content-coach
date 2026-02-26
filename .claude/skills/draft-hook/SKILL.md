---
name: draft-hook
description: "Browse, search, or generate hooks from the hook database. Use when the user wants hook inspiration, wants to find a specific hook type, or needs to generate new hooks."
argument-hint: "[brand]"
allowed-tools: [Read, Write, Grep, Glob]
---

# Hook Browser and Generator

Full hook workflow added in Phase 6.

## Steps (stub)

1. Load brand context: `Read content/brands/$ARGUMENTS[0]/profile.md`
2. Browse hook templates from content/hooks/templates/
3. Check proven hooks from content/brands/$ARGUMENTS[0]/proven-hooks/
4. Generate or adapt hooks matching brand voice
