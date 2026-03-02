---
version: 2
last_updated: 2026-02-27
---

# Content Schema

Single source of truth for the content directory: what goes where, what format files use,
and how to extend the system with new brands or content types.

## Directory Structure

| Path | Purpose | Contains |
|------|---------|----------|
| `content/brands/{name}/` | Brand identity and content library | `profile.md`, `samples/`, `best-posts/`, `proven-hooks/`, `ideas/`, `drafts/` |
| `content/brands/{name}/samples/` | Writing samples for voice learning | One `.md` file per post |
| `content/brands/{name}/best-posts/` | Top-performing posts with annotations | One `.md` file per post |
| `content/brands/{name}/proven-hooks/` | Brand's own proven hooks from top content | One `.md` file per hook or collection |
| `content/brands/{name}/ideas/` | Per-brand ideas bank | One `.md` file per idea |
| `content/brands/{name}/drafts/` | Per-brand saved drafts with coaching history | One `.md` file per draft |
| `content/hooks/templates/` | Generic fill-in-the-blank hook formulas | One `.md` file per hook category |
| `content/frameworks/formulas/` | Copywriting framework reference cards | One `.md` file per framework |
| `content/frameworks/playbooks/` | Platform-specific playbooks | One `.md` file per platform |

## Brand Profile Schema

**File:** `content/brands/{name}/profile.md`

**Required frontmatter:**

```yaml
brand: string        # Must match directory name (e.g., "agency")
tagline: string      # One-line positioning statement
platforms:
  primary: [array]   # Main platforms (e.g., [linkedin, newsletter])
  secondary: [array] # Optional secondary platforms (e.g., [twitter])
```

**Required sections:**

- **Voice** -- Tone, personality description, Dos list, Don'ts list
- **Golden Sentences** -- 3-5 sentences that exemplify the brand voice (used as voice anchors)
- **ICP** -- Ideal Customer Profile: role, pain points, goals
- **Content Pillars** -- 3-5 core themes that anchor all content for this brand (used by ideation skill)
- **Platform Preferences** -- Per-platform style, length, and content themes

## Writing Sample Schema

**File:** `content/brands/{name}/samples/{slug}.md`

**Required frontmatter:**

```yaml
brand: string      # Must match directory name
platform: string   # linkedin | twitter | newsletter
date: YYYY-MM-DD   # Date the post was written or published
topic: string      # Brief topic descriptor
funnel_stage: string  # tofu | mofu | bofu (optional -- added in Phase 8)
```

The `funnel_stage` field is optional. Existing samples without it remain valid. When present, it enables TOFU/MOFU/BOFU mix tracking via `/coach:write`.

**Body:** Full post text, exactly as written or published.

## Best-Performing Post Schema

**File:** `content/brands/{name}/best-posts/{slug}.md`

**Required frontmatter:**

```yaml
brand: string        # Must match directory name
platform: string     # linkedin | twitter | newsletter
date: YYYY-MM-DD     # Date published
topic: string        # Brief topic descriptor
metrics_note: string # Why this is "best-performing" (e.g., "2x avg engagement")
funnel_stage: string  # tofu | mofu | bofu (optional -- added in Phase 8)
```

**Required section:**

- **Why It Worked** -- Annotation explaining what made this post perform well
  (hook quality, topic resonance, structure, timing, etc.)

**Body:** Full post text, exactly as published.

## Hook Template Schema

**File:** `content/hooks/templates/{framework}.md`

One file per hook framework category (e.g., `pas.md`, `contrarian.md`, `story.md`,
`curiosity-gap.md`). Each file contains multiple hook templates with fill-in-the-blank
placeholders using curly braces:

```
Most {professionals} think {common belief}. Here's why they're wrong:
```

Templates are grouped by category within each file. No frontmatter required --
the filename is the category identifier.

## Framework Card Schema

**File:** `content/frameworks/formulas/{framework}.md`

One file per copywriting framework (e.g., `pas.md`, `aida.md`, `bab.md`). Each file is
a distilled reference card under 20 lines with the framework's steps and usage guidance.
No frontmatter required -- the filename is the framework identifier.

**Required sections:**

- **H1 heading** with framework name (e.g., `# PAS: Problem-Agitate-Solution`)
- **Description** -- 1-3 line summary of the formula
- **Steps** (or Checklist / The Levels / The Stages) -- numbered, actionable instructions
- **When to Use** -- bullet list of content situations where this framework fits
- **Pairs With** -- cross-references to relevant hook template or framework files by path

## Platform Playbook Schema

**File:** `content/frameworks/playbooks/{platform}.md`

One file per platform (e.g., `linkedin.md`, `newsletter.md`). Each file contains
platform-specific formatting rules, best practices, and algorithm considerations
under 60 lines. No frontmatter required -- the filename is the platform identifier.

**Required elements:**

- **H1 heading** with platform name (e.g., `# LinkedIn Playbook`)
- **Last verified** date (e.g., `**Last verified:** 2026-02`) for staleness tracking
- **Multiple sections** covering character limits, formatting, algorithm/engagement rules, and post structure

## Proven Hook Schema

**File:** `content/brands/{name}/proven-hooks/{slug}.md`

Proven hooks live with their brand (not in a shared directory) because they are
brand-specific voice artifacts. Each file contains hooks extracted from the brand's
top-performing posts with notes on why they worked.

**Required frontmatter:**

```yaml
brand: string  # Must match directory name
```

**Body:** List of proven hooks with annotations.

## Idea Schema

**File:** `content/brands/{name}/ideas/{slug}.md`

**Required frontmatter:**

```yaml
brand: string           # Must match directory name
title: string           # Working title for the idea
status: string          # raw | shaped | promoted-to-draft
source: string          # conversation | transcript | brain-dump | reaction | session
created: YYYY-MM-DD     # Date idea was captured
updated: YYYY-MM-DD     # Date idea was last modified
```

**Optional frontmatter:**

```yaml
source_detail: string   # Context for the source (e.g., "sales call 2026-02-27")
tags: [array]           # Freeform tags for browsing/filtering
promoted_to: string     # Filename of the draft this idea became (forward link)
```

**Required sections:**

- **Core Idea** -- The raw idea, question, or insight as captured

**Optional sections:**

- **Coaching Notes** -- Append-only log of coaching interactions, with dated H3 subsections

**Status lifecycle:**
- `raw` -- idea as initially captured, unprocessed
- `shaped` -- idea has been developed through coaching (questions explored, angle sharpened)
- `promoted-to-draft` -- idea has graduated to a draft file (set `promoted_to` field to the draft filename)

## Extended Draft Schema

**File:** `content/brands/{name}/drafts/{slug}.md`

**Required frontmatter:**

```yaml
brand: string           # Must match directory name
platform: string        # linkedin | newsletter
date: YYYY-MM-DD        # Date draft was created
topic: string           # Brief topic descriptor
status: string          # stub | in-progress | review | final
```

**Optional frontmatter:**

```yaml
source_idea: string     # Filename of the source idea (backlink to ideas bank)
emotion: string         # Emotional intent set by author at session start
goal: string            # Post goal set by author at session start
funnel_stage: string    # tofu | mofu | bofu
```

**Body:** Draft content sections (hook, body, CTA as authored by the user).

**Optional sections:**

- **Coaching History** -- Append-only log of coaching session context, decisions, and next steps. Each session is a dated H3 subsection.

**Status lifecycle:**
- `stub` -- idea promoted to draft but no content yet
- `in-progress` -- author is actively writing
- `review` -- author considers this complete, requesting final coaching evaluation
- `final` -- coaching complete, author is satisfied

**Backward compatibility:** Old drafts with `status: draft` are treated as `status: in-progress`.

## Adding a New Brand

1. Create directory: `content/brands/{brand-name}/`
2. Create `profile.md` following the Brand Profile Schema above
3. Create empty subdirectories: `samples/`, `best-posts/`, `proven-hooks/`, `ideas/`, `drafts/`
4. Add a one-line entry to CLAUDE.md's brand list
5. No skill files need editing -- skills read brand profiles dynamically from the path pattern
