---
name: draft-edit
description: "Critique and improve a draft. Use when the user pastes existing content and wants feedback, specific rewrite suggestions, or guided step-by-step improvement."
argument-hint: "[brand]"
allowed-tools: [Read, Write, Grep, Glob]
---

# Draft Critique and Edit

Full editing workflow added in Phase 5.

## Steps (stub)

1. Load brand context (if brand specified): `Read content/brands/$ARGUMENTS[0]/profile.md`
2. Analyze the draft against brand voice rules
3. Provide structured critique with specific improvement suggestions
4. Offer rewrite options anchored to golden sentences
