---
name: coach:brands
description: "Brand management hub: list all brands with status, create new brands, or edit existing profiles. Use when the user wants to see brands, create a brand, or update voice, golden sentences, ICP, or platform preferences."
argument-hint: "[brand-name]"
allowed-tools: [Read, Write, Edit, Bash, Glob, Grep]
---

# Brand Management

List all brands, create new ones, or edit existing profiles -- all from one skill. This replaces the separate list-brands, new-brand, and edit-brand skills.

## Step 1: Discover all brands

Use Glob to find all brand profiles:
- Pattern: `content/brands/*/profile.md`
- Extract the brand name from each path (the directory name between `brands/` and `/profile.md`)

## Step 2: Route based on state and argument

**If no brands found AND no argument:**
- Tell the user: "No brands found. Let's create your first one."
- Jump to **Create Flow** (Step 3)

**If no brands found AND argument provided:**
- Tell the user: "No brands found. Let's create '{argument}'."
- Jump to **Create Flow** (Step 3) with the argument as the brand name

**If brands found:**
1. Display the brand status table (Step 2a) first -- always
2. Then route:
   - If `$ARGUMENTS[0]` matches an existing brand name --> jump to **Edit Flow** (Step 4) for that brand
   - If `$ARGUMENTS[0]` is provided but does NOT match an existing brand --> ask: "'{argument}' doesn't match any existing brand. Want to create it, or did you mean one of the brands above?"
   - If no argument --> ask: "What would you like to do? Create a new brand, or edit an existing one?"

### Step 2a: Brand status table

For each discovered profile, read the file and extract from YAML frontmatter:
- `brand` (name)
- `tagline` (one-line positioning)
- `platforms.primary` (main platforms list)

Count content library files for each brand using Glob:
- Samples: `content/brands/{name}/samples/*.md` -- count matching files (use `*.md` to exclude .gitkeep)
- Best posts: `content/brands/{name}/best-posts/*.md` -- count matching files

Check fill status for each profile:
- Count occurrences of `[PLACEHOLDER:` in the file content using Grep
- 0 occurrences: status is "filled"
- 1+ occurrences: status is "placeholder (N sections need content)"

Present a markdown table:

```
| Brand | Tagline | Primary Platforms | Samples | Best Posts | Profile Status |
|-------|---------|-------------------|---------|------------|----------------|
```

IMPORTANT: Use inline Glob discovery every time this skill runs. Do NOT cache or precompute the brand list.

---

## Create Flow

### Step 3: Create a new brand

#### 3a: Get brand name

If a name was provided (from argument or user input), use it. Otherwise ask the user.

Validate the brand name:
- Convert to lowercase
- Replace spaces with hyphens
- Strip any characters that are not lowercase letters, numbers, or hyphens
- Show the normalized name to the user for confirmation

Check if the brand already exists:
- Use Glob: `content/brands/{normalized-name}/profile.md`
- If exists, tell the user: "Brand '{name}' already exists." and offer to jump to **Edit Flow** (Step 4) for it
- If duplicate and user declines editing: stop

Check if content directory exists:
- Use Glob: `content/brands/`
- If content directory does not exist, tell the user: "Content directory not found. Run `/coach:setup` first to initialize the project." Stop here.

#### 3b: Collect minimal info

Ask the user for:
1. **Tagline** -- one-line positioning statement (e.g., "We build digital products that grow businesses")
2. **Primary platforms** -- which platforms this brand publishes on (e.g., linkedin, newsletter, twitter)

These are the only required inputs. All other profile content uses [PLACEHOLDER: ...] markers and can be filled in later via the Edit Flow.

#### 3c: Read the manifest schema

Read the plugin-bundled manifest for the Brand Profile Schema:
- Read [manifest.md](../../content/manifest.md)
- Use the Required frontmatter and Required sections as the template structure

Also read an existing profile as structural reference (if one exists):
- Use Glob: `content/brands/*/profile.md` and read the first result
- This gives the exact markdown structure to replicate (headings, subsections, placeholder format)
- If no existing profiles found, use the manifest schema alone to build the template

#### 3d: Create brand directory structure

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

#### 3e: Create profile.md

Use Write to create `content/brands/{name}/profile.md` with:

**YAML frontmatter:**
- `brand:` set to the brand name (matching directory name)
- `tagline:` set to the user-provided tagline
- `platforms.primary:` set to the user-provided platform list
- `platforms.secondary:` set to empty array `[]`

**Body sections** -- replicate the exact structure from the reference profile (Step 3c), but replace the brand-specific content with fresh [PLACEHOLDER: ...] markers. Each placeholder should include a descriptive prompt telling the user what to fill in.

Required sections (from manifest): Voice (Tone, Personality, Dos, Don'ts), Golden Sentences, ICP, Platform Preferences.

Generate Platform Preferences subsections based on the user's chosen primary platforms (e.g., if they chose linkedin and newsletter, create ### LinkedIn and ### Newsletter subsections). Also include secondary platforms if any.

CRITICAL: Never fabricate brand voice content. Every content field must use [PLACEHOLDER: descriptive prompt] format. Only the tagline and platforms come from user input.

#### 3f: Confirm creation

Tell the user:
- Brand "{name}" created successfully
- Show the directory structure created
- Offer: "Want to fill in the profile now?" --> if yes, jump to **Edit Flow** (Step 4) for the new brand
- Remind them: "Run `/coach:brands {name}` any time to edit the profile."

---

## Edit Flow

### Step 4: Edit an existing brand's profile

#### 4a: Resolve brand

If entering from Create Flow or from argument match, the brand is already resolved.

Otherwise:
- List discovered brands and ask which to edit

Verify the brand exists:
- Check that `content/brands/{name}/profile.md` exists
- If not found, offer to create it (jump to Create Flow)

#### 4b: Load current profile

Read `content/brands/{name}/profile.md` in full.

#### 4c: Present section menu

Show the user the profile's editable sections with their current status:

1. **Voice** (Tone, Personality, Dos, Don'ts) -- [filled / has N placeholders]
2. **Golden Sentences** -- [filled / has N placeholders]
3. **ICP** (Role, Pain Points, Goals, Awareness Level) -- [filled / has N placeholders]
4. **Platform Preferences** -- [filled / has N placeholders]
5. **Frontmatter** (tagline, platforms) -- [current tagline shown]

For each section, count `[PLACEHOLDER:` occurrences within that section to determine status. Section boundaries are defined by `##` headings -- count placeholders from one `##` heading to the next.

Ask: "Which section would you like to edit? (Enter number or section name)"

#### 4d: Edit the chosen section

Show the current content of the selected section (everything from its `##` heading to the next `##` heading).

For sections with [PLACEHOLDER: ...] markers, highlight what needs to be filled in.

Ask the user to provide the new content. Guide them conversationally:

**For Voice:** Ask about tone adjectives, personality description, then dos and don'ts one at a time.
**For Golden Sentences:** Ask for 3-5 example sentences that capture the brand voice. Explain these are used as voice anchors when generating content.
**For ICP:** Ask about target role, their pain points, their goals, and awareness level.
**For Platform Preferences:** For each platform in the profile, ask about post style, typical length, and content themes.
**For Frontmatter:** Ask what to change (tagline, add/remove platforms).

#### 4e: Apply the edit

Use the Edit tool to replace ONLY the section being edited in profile.md.

Strategy: Identify the section boundaries:
- Start: The `##` heading for the section (e.g., `## Voice`, `## Golden Sentences`)
- End: The next `##` heading (or end of file for the last section)

Replace the old section content with the new content from the user, preserving the heading and markdown structure.

CRITICAL: Use the Edit tool, not Write. Only replace the specific section. Do not touch other sections.

For frontmatter edits: Use Edit to replace specific frontmatter fields. Be precise -- only change the fields the user requested.

#### 4f: Offer to continue

After the edit is applied, ask:
- "Section updated. Would you like to edit another section?"
- If yes, return to Step 4c (show section menu again with updated status)
- If no, confirm: "Profile updated."

Suggest next steps:
- "Add writing samples: `/coach:vault {brand}`"
- "Start writing: `/coach:write {brand}`"

## Important Notes

- Never generate content for the user. If they ask you to "fill in" a section, ask them to provide the content. You can offer examples or suggestions, but the user provides the final content.
- Exception: If the user explicitly asks you to draft content for a section based on information they've provided, you may do so -- but always show it for approval before writing to the file.
- Always preserve markdown structure (headings, lists, formatting) when editing sections.
