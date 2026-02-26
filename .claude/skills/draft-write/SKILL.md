---
name: draft-write
description: "Write content for a specific brand and platform. Use when the user wants to create a new post, article, newsletter, or any written content."
argument-hint: "[brand] [platform]"
allowed-tools: [Read, Write, Grep, Glob]
---

# Write Content

Full writing workflow added in Phase 4.

## Steps (stub)

1. Load brand context: `Read content/brands/$ARGUMENTS[0]/profile.md`
2. Select or generate a hook (invoke /draft-hook)
3. Draft content for the specified platform ($ARGUMENTS[1])
4. Apply brand voice rules and golden sentence anchoring
5. Save draft with proper frontmatter per content/manifest.md
