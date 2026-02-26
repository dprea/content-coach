---
version: 1
last_updated: 2026-02-26
---

# Content Schema

Single source of truth for the content directory: what goes where, what format files use,
and how to extend the system with new brands or content types.

## Directory Structure

| Path | Purpose | Contains |
|------|---------|----------|
| `content/brands/{name}/` | Brand identity and content library | `profile.md`, `samples/`, `best-posts/`, `proven-hooks/` |
| `content/brands/{name}/samples/` | Writing samples for voice learning | One `.md` file per post |
| `content/brands/{name}/best-posts/` | Top-performing posts with annotations | One `.md` file per post |
| `content/brands/{name}/proven-hooks/` | Brand's own proven hooks from top content | One `.md` file per hook or collection |
| `content/hooks/templates/` | Generic fill-in-the-blank hook formulas | One `.md` file per hook category |
| `content/frameworks/` | Generic copywriting frameworks and playbooks | Reference `.md` files |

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
- **Platform Preferences** -- Per-platform style, length, and content themes

## Writing Sample Schema

**File:** `content/brands/{name}/samples/{slug}.md`

**Required frontmatter:**

```yaml
brand: string      # Must match directory name
platform: string   # linkedin | twitter | newsletter
date: YYYY-MM-DD   # Date the post was written or published
topic: string      # Brief topic descriptor
```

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

## Adding a New Brand

1. Create directory: `content/brands/{brand-name}/`
2. Create `profile.md` following the Brand Profile Schema above
3. Create empty subdirectories: `samples/`, `best-posts/`, `proven-hooks/`
4. Add a one-line entry to CLAUDE.md's brand list
5. No skill files need editing -- skills read brand profiles dynamically from the path pattern
