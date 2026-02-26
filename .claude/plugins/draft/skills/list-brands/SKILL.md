---
name: list-brands
description: "List all available brands with metadata. Use when the user wants to see what brands exist, check their status, or get an overview."
allowed-tools: [Read, Glob, Grep]
---

# List Brands

## Step 1: Discover all brands

Use Glob to find all brand profiles:
- Pattern: `content/brands/*/profile.md`
- Extract the brand name from each path (the directory name between `brands/` and `/profile.md`)
- If no profiles found, tell the user: "No brands found. Create one with /draft:new-brand."

## Step 2: Read each brand's metadata

For each discovered profile, read the file and extract from YAML frontmatter:
- `brand` (name)
- `tagline` (one-line positioning)
- `platforms.primary` (main platforms list)

## Step 3: Check fill status

For each profile, count occurrences of `[PLACEHOLDER:` in the file content:
- 0 occurrences: status is "filled"
- 1+ occurrences: status is "placeholder (N sections need content)"

Use Grep with pattern `\[PLACEHOLDER:` on each profile to get the count.

## Step 4: Display results

Present a markdown table to the user:

```
| Brand | Tagline | Primary Platforms | Status |
|-------|---------|-------------------|--------|
```

After the table, suggest next actions:
- "Run `/draft:edit-brand [name]` to fill in a brand's profile"
- "Run `/draft:new-brand` to create a new brand"

IMPORTANT: Use inline Glob discovery every time this skill runs. Do NOT cache or precompute the brand list. This ensures newly created brands always appear.
