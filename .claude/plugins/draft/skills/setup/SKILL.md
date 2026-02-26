---
name: setup
description: "Initialize the content directory structure and configuration for the draft plugin. Use when setting up the plugin in a new project, bootstrapping content directories, or resetting to default configuration."
allowed-tools: [Read, Write, Edit, Bash, Glob]
---

# Setup Content Coach

Initialize the content directory and configuration files for the draft content coaching plugin. This is the first command to run after installing the plugin.

## Step 1: Check existing state

Before creating anything, check what already exists to avoid overwriting user content.

Use Glob to check for:
- `content/manifest.md` -- does the content directory already exist?
- `content/brands/*/profile.md` -- are there existing brands?
- `content/hooks/templates/*.md` -- are hook templates present?
- `CLAUDE.md` -- does a project CLAUDE.md exist?
- `.claude/rules/voice-guide.md` -- does the voice rule exist?

Track which items exist and which are missing.

**If ALL exist:** Tell the user: "Content directory is already set up. You have {N} brands configured. Run `/draft:list-brands` to see them, or `/draft:new-brand` to create a new one." Stop here.

**If SOME exist (partial setup):** Tell the user: "Found partial setup. I'll create the missing pieces without touching your existing content." Proceed, skipping existing items.

**If NONE exist:** Proceed with full setup.

## Step 2: Create directory structure

Use Bash to create all required directories (brand subdirectories are created by `/draft:new-brand`):

```bash
mkdir -p content/brands content/hooks/templates content/frameworks
```

## Step 3: Create manifest.md

If `content/manifest.md` does NOT already exist, create it using the Write tool with the Content Schema documentation.

The manifest must include these sections:
- Frontmatter with `version: 1` and `last_updated:` set to today's date
- `# Content Schema` heading with description
- Directory Structure table (`content/brands/{name}/`, `content/hooks/templates/`, `content/frameworks/`)
- Brand Profile Schema (required frontmatter: brand, tagline, platforms; required sections: Voice, Golden Sentences, ICP, Platform Preferences)
- Writing Sample Schema (frontmatter: brand, platform, date, topic)
- Best-Performing Post Schema (frontmatter: brand, platform, date, topic, metrics_note; required section: Why It Worked)
- Hook Template Schema (one file per category, fill-in-the-blank placeholders with curly braces)
- Proven Hook Schema (per-brand, frontmatter: brand)
- Adding a New Brand instructions (create directory, profile, subdirectories, CLAUDE.md entry)

If `content/manifest.md` already exists, skip this step entirely.

## Step 4: Copy hook template files

If `content/hooks/templates/` has no `.md` files (check with Glob), populate it with the starter hook template library.

The standard categories to create:
- `contrarian.md` -- Challenges conventional wisdom
- `curiosity-gap.md` -- Creates information gaps
- `pain-point.md` -- Addresses audience frustrations
- `question.md` -- Engages with direct questions
- `social-proof.md` -- Leverages credibility and results
- `stat-surprise.md` -- Leads with unexpected data
- `story.md` -- Opens with narrative hooks
- `value-promise.md` -- Promises specific takeaways

Each template file should have: an H1 heading with the category name, a description of when to use it, platform notes, and a `## Templates` section with 7-8 fill-in-the-blank hook formulas using `{placeholder}` syntax.

Only create templates that do not already exist. Never overwrite user-modified templates.

## Step 5: Create frameworks directory placeholder

If `content/frameworks/` is empty, run `touch content/frameworks/.gitkeep` to preserve it in version control.

## Step 6: Create or update CLAUDE.md

Check if `CLAUDE.md` exists in the project root.

**If CLAUDE.md does NOT exist:** Create it with:

```markdown
# Content Coach

You are a content coach for the brands listed below. Your job is to help the user write,
edit, and ideate content that sounds like each brand -- not like a generic AI.

## Brands

| Name | Description |
|------|-------------|

Brand profiles live at `content/brands/{name}/profile.md`. Load the target
brand's profile before generating any content.

## Skills

| Command | Arguments | Purpose |
|---------|-----------|---------|
| /draft:write | [brand] [platform] | Write content for a brand and platform |
| /draft:hook | [brand] | Browse, search, or generate hooks |
| /draft:edit | [brand] | Critique and improve a draft |
| /draft:idea | [brand] | Generate content ideas and break writer's block |
| /draft:new-brand | [brand-name] | Create a new brand with profile and directory structure |
| /draft:edit-brand | [brand-name] | Edit an existing brand's profile (voice, ICP, golden sentences) |
| /draft:list-brands | | List all brands with metadata and fill status |
| /draft:add-sample | [brand] | Add a writing sample to a brand's voice library |
| /draft:add-best-post | [brand] | Add a best-performing post with annotations |
| /draft:add-proven-hook | [brand] | Add a proven hook from your top-performing content |
| /draft:setup | | Initialize content directory and configuration |

## Rules

1. **Load before writing.** Always read the target brand's profile.md before
   generating any content. If output sounds generic, check that the profile
   was loaded.

2. **Never mix voices.** Each response targets exactly one brand. Do not blend
   tone, vocabulary, or positioning across brands in a single response.

3. **Hook-first workflow.** Start every writing session by selecting or
   generating a hook before writing the body.

4. **Use golden sentences.** Anchor generated content to the brand's golden
   sentences from its profile -- these are the voice reference points.

5. **Markdown with frontmatter.** All content files use markdown with YAML
   frontmatter. See `content/manifest.md` for schemas.

6. **Suggest /clear between brands.** When switching brands, recommend the user
   start a fresh context to prevent voice bleed.

## File Structure

| Path | Contains |
|------|----------|
| `content/brands/{name}/profile.md` | Brand identity, voice rules, ICP, golden sentences |
| `content/brands/{name}/samples/` | Writing samples for voice learning |
| `content/brands/{name}/best-posts/` | Top-performing posts with annotations |
| `content/brands/{name}/proven-hooks/` | Brand's own proven hooks from top content |
| `content/hooks/templates/` | Generic hook formulas (reusable across brands) |
| `content/frameworks/` | Generic copywriting frameworks and playbooks |
| `content/manifest.md` | Schema documentation for all content file formats |
```

Note: The Brands table starts empty. Users create brands with `/draft:new-brand`.

**If CLAUDE.md already exists:** Check if it contains "Content Coach" or "/draft:" content. If it does, skip -- tell the user the CLAUDE.md already has content coach configuration. If it does NOT contain draft-related content, use the Edit tool to append the content coach section to the end of the file.

## Step 7: Create voice-guide rule

If `.claude/rules/voice-guide.md` does NOT exist, create the directory (`mkdir -p .claude/rules`) and the file with:

```markdown
---
description: Voice isolation and brand coaching rules that apply to all interactions
---

# Voice Guide

- Before generating any content, read the target brand's `content/brands/{name}/profile.md`.
  If no profile exists for the requested brand, stop and tell the user.

- Never blend voices. Each response serves exactly one brand. If the user asks
  about multiple brands, handle them in separate responses or sections with
  explicit brand headers.

- Use the brand's golden sentences as voice anchors. Generated content should
  echo the rhythm, vocabulary, and attitude found in those sentences.

- If output sounds generic or corporate, re-read the profile and rewrite.
  Generic output means the voice was not loaded or not applied.

- Suggest `/clear` when switching brands to prevent voice bleed between contexts.
```

If the file already exists, skip this step.

## Step 8: Display setup summary

After all steps complete, show a summary listing only items actually created (omit items that already existed). Include next steps:

1. Create your first brand: `/draft:new-brand [brand-name]`
2. Add writing samples: `/draft:add-sample [brand]`
3. Start writing: `/draft:write [brand] [platform]`

End with: "Run `/draft:list-brands` to see all configured brands."
