# Architecture: Saved Posts Rename and Draft Auto-Transition

**Domain:** Claude Code content coaching plugin -- samples-to-saved-posts rename and draft auto-transition
**Researched:** 2026-03-05
**Confidence:** HIGH (all findings from direct codebase analysis)

## Executive Summary

The `samples/` to `saved-posts/` rename touches 10 files across 6 plugin components, totaling 44 individual text occurrences to change. The draft auto-transition (final draft becomes saved post automatically) requires new logic in write/SKILL.md Step 7 and edit-coaching.md Step 5, plus one new frontmatter field (`saved_as`) in the draft schema. No new files need to be created. No new skills, agents, or directories need to be added to the plugin structure.

The architecture is favorable for this change: all "samples" references are string literals in markdown files with no compiled code, no imports, and no type systems. The primary risk is completeness -- missing one reference creates an inconsistency that confuses Claude at runtime, since Claude reads ALL skill files and will see conflicting terminology.

**Recommended build order:** Rename first (pure refactor, verifiable with grep), then add auto-transition (additive behavior change).

---

## Complete Integration Map

Every file that references "samples", "writing sample", or the `samples/` directory path, organized by component.

### 1. Content Schema -- manifest.md

**File:** `/Users/drea/repos/redhook/content/plugins/coach/content/manifest.md`
**References:** 8 occurrences
**Role in architecture:** Single source of truth for all content schemas. Skills reference this for validation. The rename must update this file first conceptually because it defines what a "saved post" is.

| Line | Current Text | Change Required |
|------|-------------|-----------------|
| 15 | `samples/` in directory table path column | Rename to `saved-posts/` |
| 16 | `content/brands/{name}/samples/` with description "Writing samples for voice learning" | Rename path to `saved-posts/`, update description to "Saved posts for voice learning" |
| 47 | `## Writing Sample Schema` section heading | Rename to `## Saved Post Schema` |
| 49 | `content/brands/{name}/samples/{slug}.md` in file path spec | Rename to `saved-posts/` |
| 61 | "Existing samples without it remain valid" | Change "samples" to "saved posts" |
| 225 | `samples/` in "Adding a New Brand" step 3 | Rename to `saved-posts/` |

**Nature of change:** Pure text replacement. Schema field names (`brand`, `platform`, `date`, `topic`, `funnel_stage`) are identical between the current Writing Sample Schema and the new Saved Post Schema. The schema structure is unchanged -- only the directory name and section heading change.

**New addition for auto-transition:** The Extended Draft Schema section (lines 186-219) needs a new optional frontmatter field:

```yaml
saved_as: string     # Filename of the saved post created by auto-transition (forward link)
```

This follows the existing `promoted_to` pattern from the Idea Schema (line 168) which tracks idea-to-draft lineage.

### 2. Vault Skill -- vault/SKILL.md

**File:** `/Users/drea/repos/redhook/content/plugins/coach/skills/vault/SKILL.md`
**References:** 15 occurrences (highest density of any file)
**Role in architecture:** Contains Workflow A (Writing Sample), the primary path for manually adding voice-reference content. The rename affects labels, paths, user-facing messages, and the workflow heading.

| Line | Current Text | Change Required |
|------|-------------|-----------------|
| 3 | `description: "...add writing samples..."` | Change to "saved posts" |
| 10 | "Add writing samples, best-performing posts..." | Change to "saved posts" |
| 27 | `content/brands/{name}/samples/*.md` (Glob pattern) | Change to `saved-posts/` |
| 35 | `{N} writing samples` (library summary display) | Change to `{N} saved posts` |
| 38 | `1. Writing sample -- a voice reference for calibration` (menu item) | Change to `1. Saved post -- a voice reference for calibration` |
| 43 | `"I want to add a sample"` (intent detection example) | Change to `"I want to save a post"` |
| 47 | `## Workflow A: Writing Sample` (section heading) | Change to `## Workflow A: Saved Post` |
| 51 | `"Paste the full text of the writing sample below"` (user prompt) | Change to `"Paste the full text of the post below"` |
| 53 | `The purpose of writing samples is to capture...` (critical instruction) | Change to "saved posts" |
| 72 | `content/brands/{name}/samples/{slug}.md` (duplicate check Glob) | Change to `saved-posts/` |
| 77 | `content/brands/{name}/samples/{slug}.md` (Write tool path) | Change to `saved-posts/` |
| 90 | `The frontmatter follows the Writing Sample Schema` (schema reference) | Change to "Saved Post Schema" |
| 122 | `differentiator from regular writing samples` (Workflow B context) | Change to "saved posts" |
| 310 | `"Writing sample, best-performing post, or proven hook"` (continuation prompt) | Change to "Saved post, best-performing post, or proven hook" |

**Nature of change:** Text replacement throughout. Workflow A logic is completely unchanged -- collect content, collect metadata, generate slug, write file, confirm. Only the labels, descriptions, and file paths change.

### 3. Write Skill -- write/SKILL.md

**File:** `/Users/drea/repos/redhook/content/plugins/coach/skills/write/SKILL.md`
**References:** 6 occurrences
**Role in architecture:** The core writing loop. Contains Step 7 (save draft and coaching history) where the auto-transition logic will be added. Also loads saved posts for voice reference in Step 2.

| Line | Current Text | Change Required |
|------|-------------|-----------------|
| 84 | `Writing samples:` (context loading label) | Change to `Saved posts:` |
| 85 | `content/brands/{name}/samples/*.md` (Glob pattern) | Change to `saved-posts/` |
| 86 | `Read 2-3 of the most recent writing samples` | Change to "saved posts" |
| 87 | `"No writing samples found for {brand}..."` (fallback message with vault suggestion) | Change to "No saved posts found" and update vault suggestion |
| 307 | `brand's golden sentences and samples` (voice check criterion) | Change to "saved posts" |
| 422 | `"Save as a writing sample: /coach:vault {brand}"` (Step 7 next steps) | **Replace with auto-transition logic** (see below) |
| 488 | `Mirror writing samples. Compare style against loaded samples.` (voice rule) | Change to "saved posts" |

**Critical change at line 422 (Step 7):** This is where auto-transition logic is added. Currently suggests the user manually run `/coach:vault`. The new behavior: when status reaches `final`, automatically create a saved post from the draft content.

### 4. Write Sub-Files

**File:** `/Users/drea/repos/redhook/content/plugins/coach/skills/write/edit-coaching.md`
**References:** 1 occurrence

| Line | Current Text | Change Required |
|------|-------------|-----------------|
| 181 | `"Save as a writing sample: /coach:vault {brand}"` | **Replace with auto-transition logic** (edit-coaching.md Step 5 can independently set status to `final`) |

**File:** `/Users/drea/repos/redhook/content/plugins/coach/skills/write/critique-rubric.md`
**References:** 1 occurrence

| Line | Current Text | Change Required |
|------|-------------|-----------------|
| 53 | `Compare sentence length patterns against writing samples if loaded` | Change to "saved posts" |

**Files with zero references (no changes needed):**
- `plugins/coach/skills/write/idea-coaching.md`
- `plugins/coach/skills/write/hook-coaching.md`
- `plugins/coach/skills/write/linkedin-guide.md`
- `plugins/coach/skills/write/newsletter-guide.md`

### 5. Brands Skill -- brands/SKILL.md

**File:** `/Users/drea/repos/redhook/content/plugins/coach/skills/brands/SKILL.md`
**References:** 5 occurrences
**Role in architecture:** Creates brand directory structure (including `samples/` -> `saved-posts/`) and displays brand status tables with sample counts.

| Line | Current Text | Change Required |
|------|-------------|-----------------|
| 43 | `Samples: content/brands/{name}/samples/*.md` (Glob for count) | Change to `saved-posts/` and update label |
| 54 | `Samples` column header in brand table | Change to `Saved Posts` |
| 108 | `mkdir -p content/brands/{name}/samples` (bash command) | Change to `saved-posts` |
| 117 | `touch content/brands/{name}/samples/.gitkeep` (bash command) | Change to `saved-posts` |
| 221 | `"Add writing samples: /coach:vault {brand}"` (next steps suggestion) | Change to "Add saved posts" |

### 6. Setup Skill -- setup/SKILL.md

**File:** `/Users/drea/repos/redhook/content/plugins/coach/skills/setup/SKILL.md`
**References:** 1 occurrence

| Line | Current Text | Change Required |
|------|-------------|-----------------|
| 83 | `Add writing samples: /coach:vault [brand]` (next steps) | Change to "Add saved posts" |

### 7. Agent -- agents/coach.md

**File:** `/Users/drea/repos/redhook/content/plugins/coach/agents/coach.md`
**References:** 1 occurrence

| Line | Current Text | Change Required |
|------|-------------|-----------------|
| 100 | `writing samples, best-performing posts, or proven hooks` (skill routing table description) | Change to "saved posts" |

### 8. README.md

**File:** `/Users/drea/repos/redhook/content/README.md`
**References:** 5 occurrences

| Line | Current Text | Change Required |
|------|-------------|-----------------|
| 47 | `add writing samples, best-performing posts` (vault skill description) | Change to "saved posts" |
| 67 | `Your brands, samples, hooks, drafts` (storage model table) | Change to "saved posts" |
| 76 | `Writing samples for voice calibration` (content list) | Change to "Saved posts for voice calibration" |
| 93 | `Add writing samples and best-performing posts` (voice calibration explanation) | Change to "saved posts" |
| 105 | `samples/` in directory tree diagram | Change to `saved-posts/` |

### 9. CHANGELOG.md

**File:** `/Users/drea/repos/redhook/content/CHANGELOG.md`
**References:** 3 occurrences, but only 1 should change

| Line | Current Text | Action |
|------|-------------|--------|
| 15 | `add writing samples` in v4.0.0 description | Update to "saved posts" |
| 34 | `skills/add-sample/` in v4.0.0 Removed section | **DO NOT CHANGE** -- historical record of what was removed |
| 95 | `Content library skills: /coach:add-sample` in v1.0.0 | **DO NOT CHANGE** -- historical record |

CHANGELOG entries for past versions are historical records. Only update the v4.0.0 description and add a new version entry for this change.

### 10. Files With Zero References (No Changes Needed)

- `plugins/coach/.claude-plugin/plugin.json` -- no sample references
- `plugins/coach/settings.json` -- no sample references
- `plugins/coach/content/coaching/coaching-principles.md`
- `plugins/coach/content/coaching/engagement-checklist.md`
- `plugins/coach/content/coaching/hook-calibration.md`
- All files in `plugins/coach/content/hooks/templates/`
- All files in `plugins/coach/content/frameworks/`

---

## Summary: All Files Requiring Changes

| # | File | Occurrences | Change Type |
|---|------|------------|-------------|
| 1 | `plugins/coach/content/manifest.md` | 8 + 1 new field | Rename text + paths + add `saved_as` to draft schema |
| 2 | `plugins/coach/skills/vault/SKILL.md` | 15 | Rename text + paths |
| 3 | `plugins/coach/skills/write/SKILL.md` | 6 | Rename text + paths + NEW auto-transition logic at Step 7 |
| 4 | `plugins/coach/skills/write/edit-coaching.md` | 1 | Rename + NEW auto-transition logic at Step 5 |
| 5 | `plugins/coach/skills/write/critique-rubric.md` | 1 | Rename text |
| 6 | `plugins/coach/skills/brands/SKILL.md` | 5 | Rename text + paths + bash commands |
| 7 | `plugins/coach/skills/setup/SKILL.md` | 1 | Rename text |
| 8 | `plugins/coach/agents/coach.md` | 1 | Rename text |
| 9 | `README.md` | 5 | Rename text + directory tree |
| 10 | `CHANGELOG.md` | 1 (+ new entry) | Update v4.0.0 + add new version entry |

**Total: 10 files, 44 rename occurrences, 1 new schema field, 2 new logic blocks.**

---

## Auto-Transition Architecture

### What It Is

When a draft reaches `final` status, the system automatically creates a saved post from the draft content, confirms the action to the user, and offers draft cleanup.

### Where It Lives

This is NOT a new file. It is new logic added to two existing locations:

1. **write/SKILL.md Step 7** (around lines 391-424) -- primary trigger, covers the write-to-final flow
2. **edit-coaching.md Step 5** (around lines 164-185) -- secondary trigger, covers the edit-to-final flow

### Why Not a Separate Skill or File

The auto-transition is triggered at specific moments in existing flows (status becomes `final`). The logic is simple: read draft content, write a new file in `saved-posts/` using the Saved Post Schema, confirm, offer cleanup. This is approximately 20-30 lines of markdown instruction per location. Creating a separate shared file would add indirection for minimal benefit.

### Data Flow: Draft Final to Saved Post

```
TRIGGER: status changes to "final" (in write Step 7 or edit Step 5)
  |
  v
CHECK: Does draft frontmatter already have "saved_as" field?
  |
  YES --> Skip auto-transition (already done). Proceed to next steps.
  |
  NO
  |
  v
EXTRACT from draft frontmatter:
  - brand
  - platform
  - date (use draft creation date, not transition date)
  - topic
  - funnel_stage (if present)
  |
  v
ASSEMBLE post body from draft sections:
  - Read ## Hook section content
  - Read ## Body section content
  - Read ## CTA section content
  - Concatenate with blank line separators
  - Exclude ## Coaching History entirely
  - Strip the H2 headings themselves
  |
  v
GENERATE slug from topic:
  - Same algorithm used everywhere: lowercase, hyphens, strip, truncate 50 chars, word boundary
  |
  v
CHECK duplicates:
  - Glob: content/brands/{name}/saved-posts/{slug}.md
  - If exists: append -2, -3 etc.
  |
  v
WRITE saved post file:
  content/brands/{name}/saved-posts/{slug}.md
  with Saved Post Schema frontmatter + assembled body
  |
  v
UPDATE draft frontmatter:
  - Add saved_as: {slug}.md
  |
  v
CONFIRM to user:
  - "Your final draft has been saved as a saved post at {path}."
  - Show file path, frontmatter summary, word count
  |
  v
ASK: "Want to keep the draft file for reference, or remove it?"
  - Keep: leave draft as-is (status: final, saved_as: {slug}.md)
  - Remove: delete draft file
  |
  v
PROCEED to remaining next steps
```

### Data Mapping: Draft to Saved Post

| Draft Field | Saved Post Field | Mapping |
|-------------|-----------------|---------|
| `brand` | `brand` | Direct copy |
| `platform` | `platform` | Direct copy |
| `date` | `date` | Direct copy (use draft date, not transition date) |
| `topic` | `topic` | Direct copy |
| `funnel_stage` | `funnel_stage` | Direct copy if present, omit if absent |
| Hook + Body + CTA sections | Post body | Assemble without H2 headings, blank line separated |
| `emotion` | (excluded) | Session metadata, not in Saved Post Schema |
| `goal` | (excluded) | Session metadata, not in Saved Post Schema |
| `source_idea` | (excluded) | Internal lineage, not in Saved Post Schema |
| `status` | (excluded) | Draft lifecycle field, not in Saved Post Schema |
| Coaching History | (excluded) | Internal coaching notes, not part of saved content |

### Body Assembly Detail

The draft stores content in three H2 sections:

```markdown
## Hook

{hook text}

## Body

{body text}

## CTA

{cta text}

## Coaching History
...
```

The saved post body should be the assembled post as the reader would see it:

```
{hook text}

{body text}

{cta text}
```

Strip the `## Hook`, `## Body`, `## CTA` headings. Concatenate with blank line separators. Exclude `## Coaching History` entirely.

---

## Architectural Patterns to Preserve

### Pattern 1: Schema is Source of Truth

All content schemas are defined in `manifest.md`. Skills reference manifest for validation. The rename must update manifest FIRST conceptually -- it defines what "saved post" means.

### Pattern 2: Glob-Based Content Discovery

Skills never hardcode file lists. They use Glob patterns like `content/brands/{name}/samples/*.md` to discover content dynamically. The rename changes the glob pattern string, not the discovery mechanism. All glob patterns using `samples/` become `saved-posts/`.

### Pattern 3: Consistent Slugification

Every skill that creates files uses the same slug algorithm: lowercase, hyphens for spaces, strip non-alphanumeric, truncate at 50 chars on word boundary, deduplicate with -2/-3. The auto-transition reuses this exact algorithm. No new slug logic needed.

### Pattern 4: Progressive Save

The write skill saves after each section (hook, body, CTA). The auto-transition happens at the END of Step 7, after all saves are complete. This preserves the progressive save pattern -- the transition is a post-completion action, not a mid-flow interruption.

### Pattern 5: User Content Is Never Overwritten Silently

The system checks for duplicates before writing (Glob for existing slug). The auto-transition must also check for slug collisions in `saved-posts/`.

### Pattern 6: Forward Links for Content Lineage

Ideas use `promoted_to` to link to the draft they became. Drafts should use `saved_as` to link to the saved post they became. This creates a traceable lineage: idea -> draft -> saved post.

### Pattern 7: Explicit User Confirmation

The coaching philosophy is user-in-control. The auto-transition MUST include explicit confirmation output (file path, frontmatter, word count) matching vault's Workflow A5 confirmation pattern. The user should see what was created and decide on draft cleanup.

---

## Anti-Patterns to Avoid

### Anti-Pattern 1: Partial Rename

**What:** Renaming some references but missing others.
**Why bad:** Claude reads ALL skill files. If `vault/SKILL.md` says "saved posts" but `write/SKILL.md` still says "writing samples," Claude will be confused about terminology and may present inconsistent language to the user.
**Prevention:** Use the integration map above as a checklist. After all changes, grep the entire plugin directory for "sample" (case-insensitive) and confirm only CHANGELOG historical entries remain.

### Anti-Pattern 2: Silent Auto-Transition

**What:** Creating the saved post without telling the user what happened.
**Why bad:** The coaching philosophy centers the user in every decision. Content appearing in their directory without clear explanation erodes trust.
**Prevention:** The auto-transition MUST show: file path where saved, frontmatter written, word count. Then ask about draft cleanup. Match the confirmation pattern from vault Workflow A5.

### Anti-Pattern 3: Duplicating Full Vault Logic in Write

**What:** Copy-pasting vault Workflow A's entire flow (collect content, collect metadata, generate slug, etc.) into write Step 7.
**Why bad:** Creates two places to maintain saved post creation logic. If the schema changes, both must be updated.
**Prevention:** The auto-transition is SIMPLER than vault Workflow A because it skips steps that the write flow already completed: content is in the draft, metadata is in the frontmatter, no user input needed. The auto-transition is roughly 20-30 lines of instruction: extract, slug, check duplicates, write, confirm, offer cleanup.

### Anti-Pattern 4: Changing CHANGELOG History

**What:** Updating past version entries in CHANGELOG to say "saved posts" instead of "writing samples."
**Why bad:** CHANGELOG is a historical record. v1.0.0 really did have `/coach:add-sample`. Changing history makes the changelog unreliable.
**Prevention:** Only update the v4.0.0 description and add a new version entry. Leave v1.0.0, v2.0.0, v3.0.0, v3.1.0 entries exactly as-is.

### Anti-Pattern 5: Auto-Transition Without Idempotency Guard

**What:** Running the auto-transition every time the user opens a `final` draft, creating duplicate saved posts.
**Why bad:** If the user resumes a `final` draft for further editing (edit-coaching.md supports this), the auto-transition would fire again.
**Prevention:** Add `saved_as` field to draft frontmatter after transition. Check for this field before running auto-transition. If present, skip.

---

## Build Order Recommendation

**Rename first, then add auto-transition.**

### Rationale

1. **The rename is a pure refactor with zero behavior change.** Every occurrence is a string replacement. This can be verified with a single grep command. If something breaks, the cause is obvious (missed a reference).

2. **The auto-transition depends on the rename being complete.** The new logic writes to `saved-posts/` and references the "Saved Post Schema." If the auto-transition is added first, it would reference a directory and schema name that don't exist yet in the rest of the codebase.

3. **Atomic verification.** After the rename, grep for "sample" across all plugin files and verify zero non-CHANGELOG hits. This clean checkpoint confirms completeness before adding new behavior.

4. **The auto-transition is purely additive.** It adds new lines to write/SKILL.md Step 7 and edit-coaching.md Step 5. It does not modify existing behavior -- it extends it with a conditional block that only fires when status becomes `final`.

### Suggested Phase Breakdown

**Phase 1: Rename (all 10 files, 44 occurrences)**

File order (dependency-aware):
1. `manifest.md` -- update schema name, paths, add `saved_as` to draft schema
2. `vault/SKILL.md` -- highest occurrence count, update all 15 references
3. `brands/SKILL.md` -- update glob patterns, table headers, bash commands
4. `write/SKILL.md` -- update paths, labels, voice rules (but NOT Step 7 behavior yet)
5. `write/edit-coaching.md` -- update 1 reference (but NOT Step 5 behavior yet)
6. `write/critique-rubric.md` -- update 1 reference
7. `setup/SKILL.md` -- update 1 reference
8. `agents/coach.md` -- update 1 reference
9. `README.md` -- update 5 references including directory tree
10. `CHANGELOG.md` -- update v4.0.0 entry, add new version entry

Verification: `grep -ri "sample" plugins/coach/ README.md` -- confirm only CHANGELOG historical entries remain.

**Phase 2: Auto-transition (write/SKILL.md Step 7 + edit-coaching.md Step 5)**

1. Add auto-transition conditional block to write/SKILL.md Step 7 (after status update, before next steps)
2. Update Step 7's "suggest next steps" block (remove manual vault suggestion for `final` status, since auto-transition handles it)
3. Add auto-transition conditional block to edit-coaching.md Step 5 (when status is set to `final`)
4. Update edit-coaching.md Step 5's next steps (remove "Save as a saved post" suggestion when auto-transition fires)

Verification: Trace the complete flow from draft creation through final status to saved post creation. Verify idempotency guard (saved_as field prevents double transition).

---

## Edge Cases

### Edge Case 1: Draft Has Empty Sections at Final

A draft at `final` status should always have content (the write skill fills sections progressively). But if a section still contains the placeholder text, the auto-transition should detect this and warn.

**Detection:** Check if any section contains `[Author has not written this section yet]`.
**Behavior:** Skip auto-transition, warn: "Draft has empty sections -- skipping auto-save to saved posts. Complete all sections first."

### Edge Case 2: Slug Collision With Existing Saved Post

The draft topic might produce a slug that already exists in `saved-posts/`. Handled by the standard deduplication pattern: append `-2`, `-3`, etc.

### Edge Case 3: Draft Already Transitioned

If the user runs `/coach:write` on a draft that is already `final` and has already been transitioned, the auto-transition must not create a duplicate.

**Detection:** Check if draft frontmatter has `saved_as` field. If present, skip auto-transition.
**Follows precedent:** The ideas bank uses `promoted_to` for the same pattern.

### Edge Case 4: Edit Stage Sets Final Independently

The edit-coaching.md Step 5 can set status to `final` independently from write Step 7. The auto-transition logic must be present in both locations.

### Edge Case 5: User Existing Installations

If users already have `samples/` directories with content, the rename creates a breaking change. Their existing glob patterns will fail to find content in the old directory.

**Mitigation option A:** Add migration logic to setup/SKILL.md (similar to Step 2.5's existing upgrade pattern for ideas/drafts directories) that renames `samples/` to `saved-posts/` for each existing brand.
**Mitigation option B:** Treat as a major version bump (v5.0.0) with migration instructions in CHANGELOG.
**Recommendation:** Both. Add the migration step AND bump the version. The setup skill already has an upgrade path pattern.

---

## Sources

All findings from direct codebase analysis of the following files:

- `/Users/drea/repos/redhook/content/plugins/coach/content/manifest.md` -- schema definitions, directory structure
- `/Users/drea/repos/redhook/content/plugins/coach/skills/vault/SKILL.md` -- vault skill with Workflow A (writing sample flow)
- `/Users/drea/repos/redhook/content/plugins/coach/skills/write/SKILL.md` -- write skill with Steps 2 and 7
- `/Users/drea/repos/redhook/content/plugins/coach/skills/write/edit-coaching.md` -- edit coaching with Step 5
- `/Users/drea/repos/redhook/content/plugins/coach/skills/write/critique-rubric.md` -- evaluation rubric
- `/Users/drea/repos/redhook/content/plugins/coach/skills/brands/SKILL.md` -- brand management, directory creation
- `/Users/drea/repos/redhook/content/plugins/coach/skills/setup/SKILL.md` -- setup with upgrade pattern
- `/Users/drea/repos/redhook/content/plugins/coach/agents/coach.md` -- agent routing table
- `/Users/drea/repos/redhook/content/README.md` -- user-facing documentation
- `/Users/drea/repos/redhook/content/CHANGELOG.md` -- version history
- Grep results for `sample|writing.?sample|samples/` across the full repository
