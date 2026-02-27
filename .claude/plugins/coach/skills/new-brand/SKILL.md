---
name: new-brand
description: "Create a new brand with profile, subdirectories, and content structure. Use when the user wants to add a new brand, create a brand, or set up a new content identity."
argument-hint: "[brand-name]"
allowed-tools: [Read, Write, Edit, Bash, Glob, Grep]
---

# Create New Brand

Create a complete brand directory structure with a profile template and empty subdirectories.

## Step 1: Get brand name

If `$ARGUMENTS[0]` is provided, use it as the brand name. Otherwise ask the user.

Validate the brand name:
- Convert to lowercase
- Replace spaces with hyphens
- Strip any characters that are not lowercase letters, numbers, or hyphens
- Show the normalized name to the user for confirmation

Check if the brand already exists:
- Use Glob: `content/brands/{normalized-name}/profile.md`
- If exists, tell the user: "Brand '{name}' already exists. Use /coach:edit-brand {name} to edit it."
- Stop if duplicate.

Check if content directory exists:
- Use Glob: `content/brands/`
- If content directory does not exist, tell the user: "Content directory not found. Run `/coach:setup` first to initialize the project." Stop here.

## Step 2: Collect minimal info

Ask the user for:
1. **Tagline** -- one-line positioning statement (e.g., "We build digital products that grow businesses")
2. **Primary platforms** -- which platforms this brand publishes on (e.g., linkedin, newsletter, twitter)

These are the only required inputs. All other profile content uses [PLACEHOLDER: ...] markers and can be filled in later with /coach:edit-brand.

## Step 3: Read the manifest schema

Read the plugin-bundled manifest for the Brand Profile Schema:
- Read `.claude/plugins/coach/content/manifest.md`
- Use the Required frontmatter and Required sections as the template structure

Also read an existing profile as structural reference (if one exists):
- Use Glob: `content/brands/*/profile.md` and read the first result
- This gives the exact markdown structure to replicate (headings, subsections, placeholder format)
- If no existing profiles found, use the manifest schema alone to build the template

## Step 4: Create brand directory structure

Use Bash to create all directories:
```bash
mkdir -p content/brands/{name}/samples
mkdir -p content/brands/{name}/best-posts
mkdir -p content/brands/{name}/proven-hooks
mkdir -p content/brands/{name}/ideas
mkdir -p content/brands/{name}/drafts
```

Create .gitkeep files in empty subdirectories:
```bash
touch content/brands/{name}/samples/.gitkeep
touch content/brands/{name}/best-posts/.gitkeep
touch content/brands/{name}/proven-hooks/.gitkeep
touch content/brands/{name}/ideas/.gitkeep
touch content/brands/{name}/drafts/.gitkeep
```

## Step 5: Create profile.md

Use Write to create `content/brands/{name}/profile.md` with:

**YAML frontmatter:**
- `brand:` set to the brand name (matching directory name)
- `tagline:` set to the user-provided tagline
- `platforms.primary:` set to the user-provided platform list
- `platforms.secondary:` set to empty array `[]`

**Body sections** -- replicate the exact structure from the reference profile (Step 3), but replace the brand-specific content with fresh [PLACEHOLDER: ...] markers. Each placeholder should include a descriptive prompt telling the user what to fill in.

Required sections (from manifest): Voice (Tone, Personality, Dos, Don'ts), Golden Sentences, ICP, Platform Preferences.

Generate Platform Preferences subsections based on the user's chosen primary platforms (e.g., if they chose linkedin and newsletter, create ### LinkedIn and ### Newsletter subsections). Also include secondary platforms if any.

CRITICAL: Never fabricate brand voice content. Every content field must use [PLACEHOLDER: descriptive prompt] format. Only the tagline and platforms come from user input.

## Step 6: Confirm creation

Tell the user:
- Brand "{name}" created successfully
- Show the directory structure created
- Remind them: "Run `/coach:edit-brand {name}` to fill in the profile with your brand's voice, golden sentences, and ICP."
- Remind them: "Run `/coach:list-brands` to see all brands."
