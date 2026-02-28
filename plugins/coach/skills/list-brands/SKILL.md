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
- If no profiles found, tell the user: "No brands found. Create one with /coach:new-brand."

## Step 2: Read each brand's metadata

For each discovered profile, read the file and extract from YAML frontmatter:
- `brand` (name)
- `tagline` (one-line positioning)
- `platforms.primary` (main platforms list)

## Step 3: Count content library files

For each brand, use Glob to count content files:
- Samples: `content/brands/{name}/samples/*.md` -- count matching files
- Best posts: `content/brands/{name}/best-posts/*.md` -- count matching files

IMPORTANT: Use the `*.md` suffix (not `*`) to exclude .gitkeep files from the count.

If no .md files match, the count is 0.

## Step 4: Check fill status

For each profile, count occurrences of `[PLACEHOLDER:` in the file content:
- 0 occurrences: status is "filled"
- 1+ occurrences: status is "placeholder (N sections need content)"

Use Grep with pattern `\[PLACEHOLDER:` on each profile to get the count.

## Step 5: Display results

Present a markdown table to the user:

```
| Brand | Tagline | Primary Platforms | Samples | Best Posts | Profile Status |
|-------|---------|-------------------|---------|------------|----------------|
```

The "Samples" and "Best Posts" columns show the integer count from Step 3. "Profile Status" shows the fill status from Step 4.

After the table, suggest next actions:
- "Run `/coach:edit-brand [name]` to fill in a brand's profile"
- "Run `/coach:new-brand` to create a new brand"
- "Run `/coach:add-sample [name]` to add a writing sample"
- "Run `/coach:add-best-post [name]` to add a best-performing post"

IMPORTANT: Use inline Glob discovery every time this skill runs. Do NOT cache or precompute the brand list. This ensures newly created brands always appear.
