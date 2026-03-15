# Technology Stack: v5.0 Saved Posts

**Project:** content-coach v5.0 (samples-to-saved-posts rename + auto-transition)
**Researched:** 2026-03-05
**Confidence:** HIGH (based on direct reading of all plugin source files)

## Overview

This is not a technology addition. No new libraries, frameworks, or tools are needed. The plugin remains pure markdown + JSON with no build step. This document is a precise change map: every file that needs modification, what changes in each, and the integration points between changes.

The v5.0 milestone has two distinct workstreams:
1. **Rename:** `samples/` to `saved-posts/` and "writing sample" to "saved post" across all files
2. **Auto-transition:** When a draft reaches `final` status, the coach offers to convert it into a saved post

## Complete File Change Map

### Tier 1: Schema and Directory Structure (Change First)

These files define the data model. All other files reference them.

| File | Change Type | What Changes |
|------|-------------|--------------|
| `plugins/coach/content/manifest.md` | Edit | Directory table: `samples/` to `saved-posts/`, "Writing samples for voice learning" to "Saved posts for voice calibration and publishing record". Schema section renamed from "Writing Sample Schema" to "Saved Post Schema". File path pattern from `samples/{slug}.md` to `saved-posts/{slug}.md`. "Adding a New Brand" section: `samples/` to `saved-posts/` |

**manifest.md detailed changes:**

Line 15 -- Directory Structure table row:
- FROM: `content/brands/{name}/samples/` | Writing samples for voice learning
- TO: `content/brands/{name}/saved-posts/` | Saved posts for voice calibration and publishing record

Line 47 -- Schema heading:
- FROM: `## Writing Sample Schema`
- TO: `## Saved Post Schema`

Line 49 -- File path pattern:
- FROM: `**File:** content/brands/{name}/samples/{slug}.md`
- TO: `**File:** content/brands/{name}/saved-posts/{slug}.md`

Line 61 -- Backward compatibility note:
- FROM: "Existing samples without it remain valid"
- TO: "Existing saved posts without it remain valid"

Line 225 -- Adding a New Brand:
- FROM: `samples/`, `best-posts/`, `proven-hooks/`, `ideas/`, `drafts/`
- TO: `saved-posts/`, `best-posts/`, `proven-hooks/`, `ideas/`, `drafts/`

**New field for Saved Post Schema** -- add `source_draft` (optional):
```yaml
source_draft: string  # Filename of the draft this post originated from (optional -- set by auto-transition)
```

This creates a forward link from the draft lifecycle to the saved post, paralleling the existing `source_idea` on drafts and `promoted_to` on ideas.

---

### Tier 2: Skills (Core Behavior Changes)

These files define what the plugin does. Changes here are the functional heart of the milestone.

#### vault SKILL.md -- Rename Workflow A + update paths

| File | Change Type | What Changes |
|------|-------------|--------------|
| `plugins/coach/skills/vault/SKILL.md` | Edit | Workflow A renamed, all `samples/` paths changed, labels updated |

**vault SKILL.md detailed changes:**

Line 3 (description frontmatter):
- FROM: "add writing samples, best-performing posts, or proven hooks"
- TO: "add saved posts, best-performing posts, or proven hooks"

Line 10 (intro paragraph):
- FROM: "Add writing samples, best-performing posts, or proven hooks"
- TO: "Add saved posts, best-performing posts, or proven hooks"

Line 27 (Glob pattern):
- FROM: `content/brands/{name}/samples/*.md`
- TO: `content/brands/{name}/saved-posts/*.md`

Line 35 (library summary):
- FROM: "{N} writing samples"
- TO: "{N} saved posts"

Line 38 (menu option 1):
- FROM: "Writing sample -- a voice reference for calibration"
- TO: "Saved post -- a published post for voice calibration and your publishing record"

Line 47 (heading):
- FROM: `## Workflow A: Writing Sample`
- TO: `## Workflow A: Saved Post`

Line 51 (prompt):
- FROM: "Paste the full text of the writing sample below"
- TO: "Paste the full text of the published post below"

Line 53 (critical note):
- FROM: "The purpose of writing samples is to capture the user's authentic voice"
- TO: "The purpose of saved posts is to capture the user's authentic voice and record what was published"

Lines 72, 77 (file paths):
- FROM: `content/brands/{name}/samples/{slug}.md`
- TO: `content/brands/{name}/saved-posts/{slug}.md`

Line 90 (schema reference):
- FROM: "Writing Sample Schema"
- TO: "Saved Post Schema"

Line 122 (differentiator note):
- FROM: "key differentiator from regular writing samples"
- TO: "key differentiator from regular saved posts"

Line 310 (continue prompt):
- FROM: "Writing sample, best-performing post, or proven hook"
- TO: "Saved post, best-performing post, or proven hook"

#### write SKILL.md -- Auto-transition at final status + path renames

| File | Change Type | What Changes |
|------|-------------|--------------|
| `plugins/coach/skills/write/SKILL.md` | Edit | `samples/` paths to `saved-posts/`, "writing samples" labels changed, NEW auto-transition behavior at Step 7 when status is `final` |

**write SKILL.md detailed changes:**

Lines 85-87 (voice loading):
- FROM: `content/brands/{name}/samples/*.md` / "writing samples" / "No writing samples found"
- TO: `content/brands/{name}/saved-posts/*.md` / "saved posts" / "No saved posts found"

Line 307 (voice check):
- FROM: "brand's golden sentences and samples"
- TO: "brand's golden sentences and saved posts"

Line 422 (next steps for review/final):
- FROM: `"Save as a writing sample: /coach:vault {brand}"`
- TO: Remove this line -- replaced by auto-transition below

Line 488 (mirror rule):
- FROM: "Mirror writing samples." / "Compare style against loaded samples"
- TO: "Mirror saved posts." / "Compare style against loaded saved posts"

**NEW: Auto-transition logic at Step 7** -- Add after "Update content sections" (after line 401), when status is `final`:

```markdown
**3. Auto-transition to saved post (when status is `final`):**

When the draft reaches `final` status, offer to save it as a published post:

"This draft is done. Want to save it to your saved posts library? It'll serve as both a publishing record and a voice reference for future coaching."

If the author confirms:
1. Read the draft file to extract: brand, platform, date, topic, funnel_stage (if present), and the post content (Hook + Body + CTA assembled)
2. Generate a slug from the topic (same slug rules as vault SKILL.md Step A3)
3. Check for duplicates: Glob `content/brands/{name}/saved-posts/{slug}.md`
4. Create the saved post file at `content/brands/{name}/saved-posts/{slug}.md` with:

   ```yaml
   ---
   brand: {brand-name}
   platform: {platform}
   date: {YYYY-MM-DD}
   topic: {topic}
   source_draft: {draft-filename.md}
   funnel_stage: {funnel_stage}  # only if present in draft
   ---
   ```

   Body: The assembled post content (Hook + Body + CTA) as a single flowing text, formatted for the target platform. Strip the section headings (## Hook, ## Body, ## CTA) -- the saved post is the published form.

5. Delete the draft file using Bash: `rm content/brands/{name}/drafts/{slug}.md`
6. Confirm: "Saved to `content/brands/{name}/saved-posts/{slug}.md`. Draft removed."

If the author declines:
- Leave the draft as-is with `final` status
- Continue to existing "Suggest next steps" flow

If the author wants to save but not delete the draft:
- Create the saved post (steps 1-4 above)
- Keep the draft file
- Confirm: "Saved to saved-posts. Draft kept at `content/brands/{name}/drafts/{slug}.md`."
```

**Renumber existing Step 7 items:** The current "4. Confirm the save" becomes "5. Confirm the save" and "5. Suggest next steps" becomes "6. Suggest next steps". Update the next-steps suggestions to remove the manual vault suggestion (now handled by auto-transition).

#### brands SKILL.md -- Directory name + label changes

| File | Change Type | What Changes |
|------|-------------|--------------|
| `plugins/coach/skills/brands/SKILL.md` | Edit | `samples/` paths to `saved-posts/`, labels updated |

**brands SKILL.md detailed changes:**

Line 43 (Glob pattern):
- FROM: `content/brands/{name}/samples/*.md`
- TO: `content/brands/{name}/saved-posts/*.md`

Line 43 (comment):
- FROM: "Samples:" in the comment
- TO: "Saved posts:"

Line 55 (status table header):
- FROM: `| Samples |`
- TO: `| Saved Posts |`

Line 108 (mkdir):
- FROM: `mkdir -p content/brands/{name}/samples`
- TO: `mkdir -p content/brands/{name}/saved-posts`

Line 117 (touch):
- FROM: `touch content/brands/{name}/samples/.gitkeep`
- TO: `touch content/brands/{name}/saved-posts/.gitkeep`

Line 221 (next steps):
- FROM: "Add writing samples: `/coach:vault {brand}`"
- TO: "Add saved posts: `/coach:vault {brand}`"

#### setup SKILL.md -- Next steps label

| File | Change Type | What Changes |
|------|-------------|--------------|
| `plugins/coach/skills/setup/SKILL.md` | Edit | "writing samples" label changed |

**setup SKILL.md detailed change:**

Line 83:
- FROM: "Add writing samples: `/coach:vault [brand]`"
- TO: "Add saved posts: `/coach:vault [brand]`"

#### edit-coaching.md -- Save suggestion label

| File | Change Type | What Changes |
|------|-------------|--------------|
| `plugins/coach/skills/write/edit-coaching.md` | Edit | "writing sample" suggestion updated |

**edit-coaching.md detailed change:**

Line 181:
- FROM: "Save as a writing sample: `/coach:vault {brand}`"
- TO: "Save as a published post: `/coach:vault {brand}`"

#### critique-rubric.md -- Writing samples reference

| File | Change Type | What Changes |
|------|-------------|--------------|
| `plugins/coach/skills/write/critique-rubric.md` | Edit | "writing samples" reference updated |

**critique-rubric.md detailed change:**

Line 53:
- FROM: "Compare sentence length patterns against writing samples if loaded"
- TO: "Compare sentence length patterns against saved posts if loaded"

---

### Tier 3: Agent (Routing Table)

| File | Change Type | What Changes |
|------|-------------|--------------|
| `plugins/coach/agents/coach.md` | Edit | Vault skill description updated |

**coach.md detailed change:**

Line 100:
- FROM: "Author has content to save -- writing samples, best-performing posts, or proven hooks"
- TO: "Author has content to save -- saved posts, best-performing posts, or proven hooks"

---

### Tier 4: Documentation and Distribution

| File | Change Type | What Changes |
|------|-------------|--------------|
| `README.md` | Edit | All "writing samples" references and directory tree updated |
| `CHANGELOG.md` | Edit | New v5.0.0 entry added |
| `plugins/coach/.claude-plugin/plugin.json` | Edit | Version bump 4.0.0 to 5.0.0 |
| `.claude-plugin/marketplace.json` | Edit | Version bump 4.0.0 to 5.0.0 |

**README.md detailed changes:**

Line 47 (skills table):
- FROM: "add writing samples, best-performing posts, or proven hooks"
- TO: "add saved posts, best-performing posts, or proven hooks"

Line 67 (storage table):
- FROM: "Your brands, samples, hooks, drafts"
- TO: "Your brands, saved posts, hooks, drafts"

Line 76:
- FROM: "Writing samples for voice calibration"
- TO: "Saved posts for voice calibration and publishing record"

Line 93:
- FROM: "Add writing samples and best-performing posts"
- TO: "Add saved posts and best-performing posts"

Lines 105 (directory tree):
- FROM: `├── samples/                  # Writing samples for voice calibration`
- TO: `├── saved-posts/              # Saved posts: publishing record + voice calibration`

---

### Tier 5: Planning Files (Internal Only)

These are not shipped with the plugin but should be updated for project consistency.

| File | Change Type | What Changes |
|------|-------------|--------------|
| `.planning/PROJECT.md` | Edit | Active requirements checkbox items, Context section |
| `.planning/STATE.md` | Edit | Progress tracking for v5.0 |

---

## What NOT to Change

| File/Area | Why Leave Alone |
|-----------|----------------|
| `plugins/coach/skills/write/hook-coaching.md` | Does not reference samples or writing samples. Verified by grep. |
| `plugins/coach/skills/write/idea-coaching.md` | Does not reference samples or writing samples. Verified by grep. |
| `plugins/coach/skills/write/linkedin-guide.md` | Platform formatting only. No sample references. |
| `plugins/coach/skills/write/newsletter-guide.md` | Platform formatting only. No sample references. |
| `plugins/coach/content/hooks/templates/*.md` | Hook templates. No sample references. |
| `plugins/coach/content/frameworks/**/*.md` | Copywriting frameworks. No sample references. |
| `plugins/coach/content/coaching/*.md` | Coaching principles, engagement checklist, hook calibration. No sample references. |
| `plugins/coach/settings.json` | Agent setting only. No content references. |
| Best-performing post schema | Unchanged. Best posts remain a separate concept from saved posts. |
| Proven hook schema | Unchanged. No relationship to the rename. |
| Idea schema | Unchanged. Ideas promote to drafts, not directly to saved posts. |
| Draft schema | Mostly unchanged. The `final` status meaning shifts (triggers auto-transition offer) but the schema fields remain the same. |
| `funnel_stage` on samples/saved posts | Already optional. No change needed to the field itself. |

## Integration Points

### Auto-Transition Data Flow

The auto-transition creates a new data flow that must be consistent:

```
Draft (final) --> Saved Post (new file) --> Draft (deleted)
```

Key integration points:
1. **Draft frontmatter to saved post frontmatter:** brand, platform, date, topic, funnel_stage carry over. New field: `source_draft`.
2. **Draft body to saved post body:** The three sections (Hook, Body, CTA) must be assembled into a single flowing text. Section headings (## Hook, ## Body, ## CTA) are stripped. The Coaching History section is NOT included in the saved post.
3. **Draft deletion:** The draft file is removed after saved post creation (with author consent). This means `/coach:write` will no longer show it as a resumable draft.
4. **Bidirectional linking not needed for drafts:** Unlike ideas (which keep `promoted_to` because the idea remains), drafts are deleted. The `source_draft` field on the saved post is a historical reference, not a live link.

### Voice Calibration Continuity

The rename must not break voice loading in the write skill:
- `write SKILL.md` Step 2 Part A loads saved posts for voice reference via Glob
- The Glob pattern changes from `samples/*.md` to `saved-posts/*.md`
- Auto-transitioned posts land in `saved-posts/` and are immediately available for voice calibration
- This creates a virtuous cycle: write -> coach -> finalize -> saved post -> better voice reference next time

### Setup and Brand Creation Paths

Two paths create the `saved-posts/` directory:
1. `/coach:setup` Step 2.5 (upgrade existing brands) -- needs to create `saved-posts/` instead of `samples/`
2. `/coach:brands` Create Flow Step 3d -- creates brand directories including `saved-posts/`

**Migration consideration for existing users:** The setup skill's Step 2.5 already handles upgrading existing brands with new directories. A migration step should be added:
- If `content/brands/{name}/samples/` exists AND `content/brands/{name}/saved-posts/` does not exist: rename (move) `samples/` to `saved-posts/`
- If both exist (edge case): warn the user and do not auto-merge

This migration logic belongs in `setup SKILL.md` Step 2.5, extending its existing upgrade pattern.

## Saved Post Schema (Final Form)

After this milestone, the Saved Post Schema in manifest.md should read:

```yaml
# Required frontmatter
brand: string      # Must match directory name
platform: string   # linkedin | twitter | newsletter
date: YYYY-MM-DD   # Date the post was written or published
topic: string      # Brief topic descriptor

# Optional frontmatter
funnel_stage: string    # tofu | mofu | bofu
source_draft: string    # Filename of the draft this post originated from
```

Body: Full post text, exactly as written or published.

The schema is identical to the old Writing Sample Schema plus one optional field (`source_draft`). This is intentional -- saved posts are a superset of writing samples with an additional origin-tracking capability.

## Version Bump

Both distribution files need version updates:

| File | From | To |
|------|------|-----|
| `plugins/coach/.claude-plugin/plugin.json` | 4.0.0 | 5.0.0 |
| `.claude-plugin/marketplace.json` | 4.0.0 | 5.0.0 |

Major version bump (4 to 5) because:
- Directory rename is a breaking change for any user with existing `samples/` directories
- Migration path exists (setup skill handles it) but the change is not backward-compatible without running setup

## Alternatives Considered

| Decision | Chosen | Alternative | Why Not |
|----------|--------|-------------|---------|
| Delete draft on transition | Yes (with consent) | Keep draft alongside saved post | Drafts contain coaching history which is session scaffolding, not publishing record. Keeping both creates confusion about which is canonical. |
| `source_draft` field | Optional on saved post | Bidirectional linking (also add `promoted_to` on draft) | Draft gets deleted, so a forward link on the draft has no consumer. One-directional reference on the surviving file is sufficient. |
| Slug generation for auto-transition | Reuse draft topic | Use draft filename slug directly | Draft slug and saved-post slug follow the same rules, but deduplication must be checked against `saved-posts/` directory, not `drafts/`. Regenerating from topic is safer. |
| Migration in setup skill | Rename directory | Copy files and leave samples/ | Leaves stale data. Clean rename is simpler and the setup skill already has an upgrade pattern. |
| Major version bump | 5.0.0 | 4.1.0 | Directory rename breaks existing paths. Semantic versioning says this is a major change. |

## Sources

All findings based on direct reading of the plugin source files in `/Users/drea/repos/redhook/content/`:

- `plugins/coach/content/manifest.md` -- schema definitions, directory structure
- `plugins/coach/skills/vault/SKILL.md` -- vault skill with Workflow A (writing sample)
- `plugins/coach/skills/write/SKILL.md` -- write skill with draft lifecycle and voice loading
- `plugins/coach/skills/write/edit-coaching.md` -- edit stage with save suggestion
- `plugins/coach/skills/write/critique-rubric.md` -- evaluation rubric with sample reference
- `plugins/coach/skills/brands/SKILL.md` -- brand management with directory creation
- `plugins/coach/skills/setup/SKILL.md` -- setup with directory bootstrapping
- `plugins/coach/agents/coach.md` -- agent routing table
- `README.md` -- user-facing documentation
- `CHANGELOG.md` -- version history
- `.planning/PROJECT.md` -- project context and milestone definition
