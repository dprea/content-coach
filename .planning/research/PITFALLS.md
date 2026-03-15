# Pitfalls: Saved Posts Rename + Auto-Transition

**Domain:** Renaming `samples/` to `saved-posts/` and adding draft-to-saved-post auto-transition in a Claude Code content coaching plugin
**Researched:** 2026-03-05
**Confidence:** HIGH (all findings based on direct codebase audit of every affected file)

**Scope:** This document covers pitfalls specific to two coupled changes: (1) renaming "writing samples" to "saved posts" across the entire plugin codebase, and (2) adding auto-transition logic that creates a saved post from a finalized draft then removes the draft. Both changes touch files that are read by Claude Code at runtime as natural language instructions -- a missed reference does not throw an error, it silently degrades coaching quality.

---

## Critical Pitfalls

Mistakes that cause data loss, silently break voice calibration, or create inconsistent user-facing behavior.

### Pitfall 1: Draft Deletion Before Saved Post Confirmation

**What goes wrong:**
The auto-transition flow creates a saved post file from a finalized draft, then deletes the draft from `drafts/`. If the saved post file write fails (disk full, permission error, path construction bug) or writes corrupted content (wrong frontmatter, truncated body), the draft is deleted anyway. The user's finished work is gone. There is no recovery because the coaching history, which lives in the draft's `## Coaching History` section, was the only copy.

This is the highest-severity pitfall because it destroys user content that took multiple coaching sessions to produce.

**Why it happens:**
The natural implementation is sequential: create saved post, delete draft, confirm to user. But the delete step must be conditional on the create step succeeding. In a markdown-instruction-driven plugin (no code, no try/catch), there is no error handling mechanism. Claude reads the SKILL.md instructions and executes Write then Bash/Edit. If the instructions say "create the file, then delete the draft," Claude will attempt both even if the first one produced unexpected results.

**Prevention:**
1. Structure the SKILL.md instructions as an explicit verification gate: "After writing the saved post file, use Glob to verify the file exists at the expected path. Read the first 5 lines to confirm the frontmatter is intact. ONLY THEN proceed to delete the draft."
2. Consider a two-phase confirmation with the user: "Saved post created at `{path}`. Shall I remove the draft from `drafts/`?" This puts the user in control of the destructive step.
3. Never delete the draft automatically. Instead, add a `status: published` or `status: saved` to the draft frontmatter and let the user delete later. This is the safest option at the cost of leaving stale files.

**Warning signs:**
- SKILL.md instructions say "create file then delete draft" without an intermediate verification step
- No Glob/Read confirmation between the Write and delete operations
- The user is not informed before the draft is removed

**Detection:**
- Test the flow with a brand name containing special characters (spaces, unicode) that might cause path construction to fail silently
- Test with a very long draft (500+ lines) to verify the full content transfers

**Phase to address:** Auto-transition implementation -- this must be the core design decision before any code is written

---

### Pitfall 2: Coaching History Lost in Saved Post Creation

**What goes wrong:**
Drafts have a `## Coaching History` section that logs every coaching session: what was coached, what the author revised, what the intent was. When creating a saved post from a finalized draft, the natural instinct is to create a "clean copy" -- just the content, like a writing sample. But the coaching history is valuable metadata that documents the evolution of the piece. If the saved post is a stripped-down copy, this history disappears when the draft is deleted.

Additionally, saved posts serve dual purpose: publishing record AND voice calibration reference. The coaching history is irrelevant for voice calibration (Claude should compare against the finished text, not the revision journey). But losing the history entirely means the author cannot look back at what coaching feedback shaped their best work.

**Why it happens:**
The current writing sample schema (from `manifest.md`) has only four frontmatter fields: `brand`, `platform`, `date`, `topic`. There is no field for coaching history. The body is "Full post text, exactly as written or published." The clean-copy format is correct for voice calibration but wrong for publishing records.

**Prevention:**
1. The saved post file should be a clean copy (frontmatter + body text only, no coaching history). This is correct for voice calibration.
2. Add a `source_draft` field to the saved post frontmatter that points back to the original draft filename. This creates a link for traceability without cluttering the saved post.
3. Do NOT delete the draft immediately. Instead, update the draft's status to `archived` or `published` and add a `saved_to` field pointing to the saved post filename. This preserves the coaching history in the draft while creating the clean copy in saved-posts.
4. If the decision is to delete drafts, extract the coaching history into the saved post as a collapsed section or separate field -- but this conflicts with the "clean copy for voice calibration" purpose.

**Warning signs:**
- Saved post schema has no `source_draft` field linking back to origin
- Draft deletion removes the only copy of coaching history
- No decision documented about whether drafts are deleted or archived

**Phase to address:** Schema design -- must be decided before implementing the auto-transition flow

---

### Pitfall 3: Missed References Create Silent Coaching Degradation

**What goes wrong:**
The term "samples" or "writing samples" appears in 38 occurrences across 9 files. The term appears not just in file paths (`content/brands/{name}/samples/`) but also in:
- Natural language instructions that Claude reads ("Load 2-3 of the most recent writing samples for voice reference")
- User-facing messages ("No writing samples found for {brand}")
- Menu options ("1. Writing sample -- a voice reference for calibration")
- Coaching evaluation criteria ("Compare style against loaded samples")
- Cross-skill suggestions ("Save as a writing sample: `/coach:vault {brand}`")

If any of these are missed during the rename, Claude will not crash -- it will silently follow outdated instructions. For example, if `write/SKILL.md` line 85 still says `Glob content/brands/{name}/samples/*.md`, Claude will look for a directory that no longer exists, find nothing, and tell the user "No writing samples found" even though they have saved posts. Voice calibration degrades silently.

This is different from a code rename where a compiler catches missed references. In a natural language instruction system, missed references are invisible failures.

**Why it happens:**
- The rename touches instructions that are parsed by an LLM, not a compiler. There are no imports, no type checks, no linting.
- The references span natural language prose, not just code identifiers. A search for `samples/` catches file paths but misses "writing samples" in prose or "loaded samples" in evaluation criteria.
- Some references are in files that seem unrelated to the vault skill: `critique-rubric.md` mentions "writing samples if loaded" in Dimension 4, and `edit-coaching.md` suggests saving as a writing sample in its closing step.

**Prevention:**
1. Build a complete reference inventory BEFORE making any changes. The grep output below is the authoritative list:

**File path references (must update directory/glob patterns):**
| File | Line | Reference |
|------|------|-----------|
| `vault/SKILL.md` | 27 | `content/brands/{name}/samples/*.md` |
| `vault/SKILL.md` | 72 | `content/brands/{name}/samples/{slug}.md` |
| `vault/SKILL.md` | 77 | `content/brands/{name}/samples/{slug}.md` |
| `brands/SKILL.md` | 43 | `content/brands/{name}/samples/*.md` |
| `brands/SKILL.md` | 108 | `mkdir -p content/brands/{name}/samples` |
| `brands/SKILL.md` | 117 | `touch content/brands/{name}/samples/.gitkeep` |
| `write/SKILL.md` | 85 | `content/brands/{name}/samples/*.md` |
| `manifest.md` | 15 | `content/brands/{name}/samples/` |
| `manifest.md` | 16 | `content/brands/{name}/samples/` in table |
| `manifest.md` | 49 | `content/brands/{name}/samples/{slug}.md` |
| `manifest.md` | 223 | `samples/` in Adding a New Brand section |
| `README.md` | 105 | `samples/` in directory tree |

**Natural language references (must update terminology):**
| File | Line | Reference |
|------|------|-----------|
| `vault/SKILL.md` | 3, 10 | "writing samples" in description and intro |
| `vault/SKILL.md` | 35, 38, 47, 51, 53, 90, 122, 310 | "writing sample(s)" in menus, headings, instructions |
| `brands/SKILL.md` | 54, 221 | "Samples" column header, "Add writing samples" suggestion |
| `write/SKILL.md` | 84, 85, 86, 87, 422, 488 | "Writing samples" in loading, missing message, suggestion, evaluation |
| `write/edit-coaching.md` | 181 | "Save as a writing sample" |
| `write/critique-rubric.md` | 53 | "writing samples if loaded" |
| `agents/coach.md` | 100 | "writing samples" in skill routing table |
| `setup/SKILL.md` | 83 | "Add writing samples" in next steps |
| `README.md` | 47, 76, 93, 105 | "writing samples" in features table, description, calibration |
| `CHANGELOG.md` | 15, 34 | "writing samples" in change description |

2. Process the rename in two passes: first all file path references, then all natural language references. Verify each pass independently.
3. After completing the rename, run `grep -ri "sample" plugins/ README.md CHANGELOG.md manifest.md` and verify every remaining occurrence is either intentional (the word "sample" in a non-content-type context) or zero results.

**Warning signs:**
- A grep for "samples/" after the rename returns any results in skill files or manifest
- A grep for "writing sample" after the rename returns any results
- Voice calibration stops working for a brand that has saved posts (the glob path was not updated)
- The vault skill menu still says "Writing sample"

**Phase to address:** Rename phase -- this must be completed as a single atomic change, not spread across multiple phases

---

### Pitfall 4: Existing User Content in `samples/` Directories Not Migrated

**What goes wrong:**
Users who installed the plugin before this change may have content in `content/brands/{name}/samples/` directories. After the rename, the plugin looks for `content/brands/{name}/saved-posts/` instead. The user's existing writing samples become invisible to the coaching system. Voice calibration degrades because the write skill loads "2-3 of the most recent saved posts for voice reference" and finds none.

The user has no error message telling them their content is orphaned. Their samples still exist on disk but no skill reads from the old path.

**Why it happens:**
The rename changes the path in all skill instructions, but the actual files on disk (user content) are not managed by the plugin. The plugin is a set of instruction files; it has no installer, no migration script, no upgrade hooks. When the plugin updates, the instructions change but the user's directory structure stays the same.

**Prevention:**
1. Add migration logic to the `setup/SKILL.md` upgrade flow. The setup skill already has a Step 2.5 that upgrades existing brands (adds `ideas/` and `drafts/` directories). Add a parallel step that:
   - Checks for `content/brands/{name}/samples/` directories
   - If found AND `content/brands/{name}/saved-posts/` does not exist: rename the directory
   - If both exist (edge case): merge, preferring the saved-posts directory for conflicts
   - Log what was migrated
2. Add migration detection to the `brands/SKILL.md` brand status table. When listing brands, if a brand has a `samples/` directory but no `saved-posts/` directory, show a warning: "This brand has content in an old `samples/` directory. Run `/coach:setup` to migrate."
3. Update the CHANGELOG to document the migration: "The `samples/` directory has been renamed to `saved-posts/`. Run `/coach:setup` to automatically migrate existing content."
4. Consider maintaining backward compatibility during a transition period: if `saved-posts/` is not found, fall back to checking `samples/`. This is the safest but adds complexity.

**Warning signs:**
- No migration logic in setup skill
- No mention of migration in CHANGELOG
- Existing brands silently lose voice calibration after update
- User reports "No saved posts found" when they had writing samples

**Phase to address:** Migration must be part of the rename phase, not deferred

---

### Pitfall 5: Auto-Transition Creates Saved Post with Wrong Schema

**What goes wrong:**
The auto-transition creates a saved post from a draft. But drafts and writing samples have different schemas:

**Draft frontmatter:**
```yaml
brand: string
platform: string
date: YYYY-MM-DD
topic: string
status: stub | in-progress | review | final
source_idea: string  # optional
emotion: string      # optional
goal: string         # optional
funnel_stage: string  # optional
```

**Writing sample (current saved post) frontmatter:**
```yaml
brand: string
platform: string
date: YYYY-MM-DD
topic: string
funnel_stage: string  # optional
```

**Draft body structure:**
```
## Hook
{content}
## Body
{content}
## CTA
{content}
## Coaching History
{session entries}
```

**Writing sample body:** flat text, no section headers.

If the auto-transition copies the draft's body structure directly (with `## Hook`, `## Body`, `## CTA` headers), the saved post will have structural markup that no other saved post has. When the write skill loads saved posts for voice calibration and compares "sentence length patterns against writing samples," the section headers will skew the comparison. When the critique rubric says "Compare against golden sentences," the structural headers create noise.

If the auto-transition copies draft-specific frontmatter (`status`, `emotion`, `goal`, `source_idea`), the saved post has fields that do not belong to its schema. This does not break anything immediately (Claude ignores extra frontmatter) but creates schema drift.

**Why it happens:**
The auto-transition is a new integration between two existing systems (drafts and saved posts) that were designed independently with different schemas and body formats.

**Prevention:**
1. The auto-transition must transform the draft into saved post format, not just copy it:
   - Strip section headers (`## Hook`, `## Body`, `## CTA`, `## Coaching History`)
   - Concatenate hook + body + CTA into flat text with appropriate paragraph breaks
   - Build new frontmatter with only saved post schema fields (`brand`, `platform`, `date`, `topic`, optionally `funnel_stage`)
   - Add a `source_draft` field (new) for traceability
2. Document the transformation in the SKILL.md instructions explicitly: "Assemble the post by joining the Hook, Body, and CTA sections with blank lines between them. Do NOT include section headers in the saved post."
3. Update the manifest schema to include the new `source_draft` field as optional.

**Warning signs:**
- Saved posts created by auto-transition have `## Hook` / `## Body` / `## CTA` headers
- Saved posts have `status`, `emotion`, `goal` fields in frontmatter
- Voice calibration quality degrades after auto-saved posts are added (structural noise)

**Phase to address:** Auto-transition implementation -- must define the transformation before building the flow

---

## Moderate Pitfalls

Mistakes that cause confusion or degrade the experience but do not lose data.

### Pitfall 6: Vault Skill Workflow A Identity Crisis

**What goes wrong:**
Vault SKILL.md Workflow A is currently titled "## Workflow A: Writing Sample" and the entire flow is built around the concept of manually pasting a writing sample. After the rename:
- The heading becomes "## Workflow A: Saved Post" -- but the instructions say "Paste the full text of the writing sample below." This language needs to change.
- The menu option changes from "1. Writing sample -- a voice reference for calibration" to something like "1. Saved post -- a published post for voice calibration and publishing record"
- But now Workflow A and the auto-transition both create saved posts. Workflow A creates them manually (user pastes content). Auto-transition creates them automatically (from finalized drafts).
- The user may be confused: "I already have a saved post from my draft. Why would I paste one?" The answer is: Workflow A is for content published OUTSIDE the coaching system. But this needs to be made explicit.

**Why it happens:**
The writing sample workflow was designed when there was only one way to create samples: manually. Adding auto-transition creates a second path to the same destination. The existing workflow needs to be updated to explain its role relative to the automated path.

**Prevention:**
1. Update Workflow A's intro text to clarify its purpose: "Workflow A is for saving posts you published outside this coaching system. For posts written through `/coach:write`, saved posts are created automatically when a draft reaches final status."
2. Keep Workflow A functionally identical (paste text, collect metadata, save file) but update the language throughout to use "saved post" instead of "writing sample."
3. Consider whether Workflow A should also be renamed (e.g., "## Workflow A: Import Published Post") to distinguish it from auto-generated saved posts.

**Warning signs:**
- Workflow A still says "writing sample" anywhere in its text
- Users are confused about when to use Workflow A vs. when posts are saved automatically
- Duplicate saved posts created (one auto, one manual for the same content)

**Phase to address:** Rename phase (language updates) + auto-transition phase (clarifying the relationship)

---

### Pitfall 7: Write Skill's Step 7 Suggestion Loop

**What goes wrong:**
The write skill's Step 7 (line 422) currently suggests: `"Save as a writing sample: /coach:vault {brand}"` when a draft reaches `review` or `final` status. After adding auto-transition, this suggestion becomes redundant or confusing:
- If auto-transition happens at `final` status: the saved post is already created. Suggesting `/coach:vault` would create a duplicate.
- If auto-transition is opt-in (coach asks "want to save as published post?"): the suggestion is the trigger for the conversation, not a redirect to vault.
- If auto-transition only happens at `final` but the suggestion appears at `review`: the user might save a `review`-status post as a saved post prematurely.

Similarly, `edit-coaching.md` line 181 says: `"Happy with it? Save as a writing sample: /coach:vault {brand}"`. This suggestion also needs to be updated or removed depending on how auto-transition works.

**Why it happens:**
These suggestions were written when the only way to create a saved post was through the vault skill. Auto-transition creates a new path that makes the old suggestion either redundant or contradictory.

**Prevention:**
1. Decide the auto-transition trigger clearly: does it happen at `final` status? Is it automatic or opt-in?
2. If auto-transition is automatic at `final`: remove the vault suggestion from write SKILL.md Step 7 and edit-coaching.md Step 5. Replace with: "Your post has been saved to `saved-posts/` for voice calibration."
3. If auto-transition is opt-in at `final`: change the suggestion from "Save as a writing sample: `/coach:vault {brand}`" to the opt-in prompt: "Want to save this as a published post? It'll be added to your voice calibration reference."
4. Keep the vault suggestion for `review` status (the post is not final yet, so no auto-transition).
5. Update the edit-coaching.md suggestion similarly.

**Warning signs:**
- Write skill suggests `/coach:vault` after auto-transition has already run
- Duplicate saved post files created (one from auto-transition, one from vault)
- User confusion: "I already saved it, why is it asking me to save again?"

**Phase to address:** Auto-transition implementation -- must coordinate with existing suggestion points in write and edit skills

---

### Pitfall 8: Brand Status Table Column Rename Breaks Alignment

**What goes wrong:**
The brands skill (line 54) shows a status table with a "Samples" column header. Renaming this to "Saved Posts" changes the column width and may affect the visual alignment of the markdown table. More importantly, the Glob pattern on line 43 (`content/brands/{name}/samples/*.md`) must be updated to match the new directory name. If the heading is updated but the Glob is not (or vice versa), the column shows the wrong count.

Current:
```
| Brand | Tagline | Primary Platforms | Samples | Best Posts | Profile Status |
```

After rename:
```
| Brand | Tagline | Primary Platforms | Saved Posts | Best Posts | Profile Status |
```

**Why it happens:**
The status table has two coupled references: the column header (display) and the Glob pattern (data). Updating one without the other creates a mismatch that is hard to detect because the table still renders -- it just shows wrong numbers.

**Prevention:**
1. Update both the column header AND the Glob pattern in the same edit
2. Verify by reading the full brands SKILL.md after the change and confirming the Glob pattern on line 43 and the table header on line 54 are consistent
3. Also update the vault SKILL.md line 27 which has the same Glob pattern for counting samples

**Warning signs:**
- Column header says "Saved Posts" but count shows 0 (Glob still points to `samples/`)
- Column header says "Samples" but directory is `saved-posts/` (header not updated)

**Phase to address:** Rename phase

---

### Pitfall 9: Auto-Transition for Drafts Without All Sections

**What goes wrong:**
The auto-transition triggers when a draft reaches `final` status. But a draft could reach `final` in unexpected states:
- **Hook only, no body or CTA:** The user wrote a hook, skipped body/CTA, and said "I'm done" (e.g., for a very short tweet-style post). The saved post would contain only the hook text.
- **Placeholder text remaining:** The draft still has `[Author has not written this section yet]` in one or more sections. The auto-transition would save placeholder text as a "published post."
- **Reaction post with comment section:** The draft has a `## Comment on Original` section that is not part of the standard hook/body/CTA structure. The auto-transition needs to know whether to include the comment in the saved post.

If the auto-transition blindly concatenates all sections, it may include placeholder text or structural artifacts that corrupt the saved post as a voice calibration reference.

**Why it happens:**
The draft lifecycle (`stub -> in-progress -> review -> final`) is managed by the author's subjective judgment ("I'm done"). There is no programmatic validation that all sections are complete before a draft can be marked `final`. The write skill sets status to `final` "if they explicitly say it is done" (line 387) without checking section completeness.

**Prevention:**
1. Before creating the saved post, check each section for placeholder text: if any section contains `[Author has not written this section yet]`, warn the user: "Your draft has unwritten sections. Want to save it as-is, or finish writing first?"
2. Define the extraction rules for the saved post body:
   - Include: Hook + Body + CTA (if written)
   - Exclude: Coaching History, Comment on Original, placeholder sections
   - Strip section headers (as noted in Pitfall 5)
3. For reaction posts: exclude the `## Comment on Original` section from the saved post body (the comment is about someone else's content, not the author's voice)
4. Add these extraction rules explicitly to the SKILL.md instructions

**Warning signs:**
- Saved posts containing `[Author has not written this section yet]` text
- Saved posts containing `## Comment on Original` sections
- Voice calibration quality degrades because saved posts contain non-voice content

**Phase to address:** Auto-transition implementation

---

### Pitfall 10: README Directory Tree Becomes Stale

**What goes wrong:**
The README (line 100-112) shows a directory tree that includes `samples/`. After the rename, this tree shows a directory that no longer exists. Users following the README to understand the project structure will be confused when they see `saved-posts/` on disk but `samples/` in the docs.

This extends to all documentation references: the CHANGELOG (lines 15, 34) mentions "writing samples" in the context of historical changes. These should NOT be updated (they describe what was true at that version). But they should have a note about the rename if appropriate.

**Why it happens:**
Documentation is the easiest thing to forget in a rename because it does not affect functionality. The plugin works correctly regardless of what the README says. But stale documentation erodes trust.

**Prevention:**
1. Update the README directory tree to show `saved-posts/` instead of `samples/`
2. Update the README's "Your content" section (line 76): change "Writing samples for voice calibration" to the new terminology
3. Update the README's features table (line 47): vault description mentions "writing samples"
4. Update the README's voice calibration section (line 93): mentions "writing samples and best-performing posts"
5. Do NOT update CHANGELOG entries for previous versions -- those describe history accurately
6. Add a new CHANGELOG entry documenting the rename

**Warning signs:**
- README directory tree shows `samples/` after rename
- README text mentions "writing samples" in current-tense descriptions

**Phase to address:** Documentation updates (after rename phase)

---

## Minor Pitfalls

Mistakes that cause friction but are quickly fixable.

### Pitfall 11: Slug Collision Between Auto-Saved and Manually Added Posts

**What goes wrong:**
Both the vault skill (Workflow A) and the auto-transition generate slugs for saved post filenames. The vault skill generates slugs from the user-provided topic (line 63-69). The auto-transition would generate slugs from the draft's topic field. If the user manually saves a post via vault with the same topic as a draft they later finalize, the auto-transition creates a duplicate filename.

The vault skill already handles this with a deduplication check (line 72-73: "If a file with that slug already exists, append `-2`"). The auto-transition must implement the same deduplication.

**Why it happens:**
Two independent paths to the same directory (`saved-posts/`) without shared deduplication logic.

**Prevention:**
1. The auto-transition MUST include the same deduplication logic as vault Workflow A: Glob for existing files with the same slug, append `-2`/`-3` if needed.
2. Copy the exact slug generation rules from vault SKILL.md lines 63-73 into the auto-transition instructions.

**Warning signs:**
- Auto-transition overwrites an existing saved post (Write tool replaces the file)
- No Glob check before writing the auto-saved post

**Phase to address:** Auto-transition implementation

---

### Pitfall 12: Vault Library Summary Count Mismatch

**What goes wrong:**
The vault skill's Step 2 (lines 26-35) shows a library summary: "Content library for {brand}: {N} writing samples, {N} best posts, {N} proven hooks." After the rename, this becomes "Content library for {brand}: {N} saved posts, {N} best posts, {N} proven hooks."

But saved posts now include both manually added posts (via vault) AND auto-transitioned posts (from finalized drafts). The count is technically correct (it counts all files in `saved-posts/`), but the user may not realize some of these were auto-created. This is not a bug, but it may be confusing.

**Why it happens:**
The count was designed when there was only one source of samples. Now there are two sources, but the count does not distinguish between them.

**Prevention:**
1. For MVP, a single count is fine. Do not over-engineer this.
2. If distinction matters later, add a `source: manual | auto-transition` field to saved post frontmatter and count by source.

**Warning signs:**
- User confusion about why they have more saved posts than they remember adding

**Phase to address:** Not urgent -- note for future consideration

---

### Pitfall 13: Write Skill's "Mirror writing samples" Evaluation Criterion

**What goes wrong:**
The write skill line 488 says: "**2. Mirror writing samples.** Compare style against loaded samples. Note deviations in sentence length distribution, paragraph patterns, or transition style." This natural language instruction tells Claude how to evaluate the author's writing.

After the rename, this must become "Mirror saved posts" or "Mirror published posts." But more importantly, the evaluation criterion itself may need updating: saved posts now include auto-transitioned posts that went through coaching. These posts reflect COACHED voice, which may differ subtly from the author's raw voice captured in manually pasted posts. If Claude calibrates against coached posts, it may reinforce coaching patterns rather than authentic voice patterns.

**Why it happens:**
The original design assumed writing samples were raw captures of the author's authentic voice ("CRITICAL: Save the content EXACTLY as the user provides it"). Auto-transitioned saved posts are the output of a coaching process, not raw captures.

**Prevention:**
1. This is a design decision, not a bug. Document it explicitly.
2. Option A: Accept that saved posts include both raw and coached examples. Coached posts are still the author's voice -- the coach only suggested phrase-level changes.
3. Option B: Add a `source` field to distinguish raw saved posts from coached ones. Evaluation could weight raw posts differently. This adds complexity.
4. For MVP, Option A is recommended. The coaching philosophy already ensures the author writes every word -- coaching just helps them write better. A post that went through coaching is still the author's voice.

**Warning signs:**
- Voice calibration starts converging toward "coached" patterns rather than the author's natural patterns
- All saved posts in a brand are auto-transitioned (no raw examples)

**Phase to address:** Not blocking -- design decision to document

---

## Phase-Specific Warnings

| Phase | Likely Pitfall | Mitigation |
|-------|---------------|------------|
| Rename (samples -> saved-posts) | P3: Missed references (38 occurrences across 9 files) | Use the complete reference inventory from P3; verify with grep after |
| Rename (samples -> saved-posts) | P4: Existing user content orphaned | Add migration to setup skill's upgrade flow |
| Rename (samples -> saved-posts) | P8: Status table column + glob mismatch | Update both in same edit |
| Rename (samples -> saved-posts) | P10: README directory tree stale | Update all documentation references |
| Schema design | P2: Coaching history lost | Decide archive-vs-delete for drafts BEFORE implementing |
| Schema design | P5: Wrong schema in saved posts | Define transformation rules explicitly |
| Auto-transition implementation | P1: Draft deleted before saved post confirmed | Add verification gate between write and delete |
| Auto-transition implementation | P7: Duplicate vault suggestions | Remove/update vault suggestions in write and edit skills |
| Auto-transition implementation | P9: Incomplete drafts saved | Check for placeholder text before creating saved post |
| Auto-transition implementation | P11: Slug collisions | Copy deduplication logic from vault |
| Documentation | P6: Workflow A identity unclear | Explain relationship between manual and auto paths |

## Pitfall Severity and Effort Matrix

| # | Pitfall | Severity | Prevention Effort | Recovery Cost |
|---|---------|----------|-------------------|---------------|
| P1 | Draft deletion before confirmation | CRITICAL | LOW (add verification step) | HIGH (data loss is permanent) |
| P2 | Coaching history lost | CRITICAL | LOW (design decision) | HIGH (history cannot be reconstructed) |
| P3 | Missed references | CRITICAL | MEDIUM (systematic grep + verify) | MEDIUM (broken calibration, user confusion) |
| P4 | User content not migrated | CRITICAL | MEDIUM (add upgrade flow) | MEDIUM (content exists but invisible) |
| P5 | Wrong schema in saved posts | CRITICAL | LOW (define transformation) | LOW (re-save posts, but noisy) |
| P6 | Workflow A identity crisis | MODERATE | LOW (update text) | LOW (confusing, not breaking) |
| P7 | Suggestion loop/duplication | MODERATE | LOW (update suggestions) | LOW (confusing, not breaking) |
| P8 | Status table mismatch | MODERATE | LOW (update both references) | LOW (wrong count, not breaking) |
| P9 | Incomplete drafts saved | MODERATE | LOW (add checks) | LOW (bad saved post, can delete) |
| P10 | README stale | MODERATE | LOW (update text) | LOW (misleading docs) |
| P11 | Slug collisions | MINOR | LOW (copy dedup logic) | LOW (append -2 suffix) |
| P12 | Count ambiguity | MINOR | NONE (not worth addressing) | NONE |
| P13 | Voice calibration drift | MINOR | LOW (document decision) | LOW (design tradeoff) |

## "Looks Done But Isn't" Checklist

After completing the rename and auto-transition work, verify each of these:

- [ ] `grep -ri "samples/" plugins/ README.md CHANGELOG.md` returns zero results in current-tense references (historical CHANGELOG entries are OK)
- [ ] `grep -ri "writing sample" plugins/ README.md` returns zero results
- [ ] Setup skill has migration logic for existing `samples/` directories
- [ ] Vault Workflow A text says "saved post" throughout, not "writing sample"
- [ ] Write skill Step 7 does not suggest `/coach:vault` when auto-transition has already fired
- [ ] Edit coaching Step 5 does not suggest "save as a writing sample"
- [ ] Manifest schema updated with saved post schema (not writing sample schema)
- [ ] Brands SKILL.md status table column header matches Glob pattern
- [ ] Auto-transition includes verification gate (Glob + Read) before draft deletion
- [ ] Auto-transition strips section headers from saved post body
- [ ] Auto-transition checks for placeholder text in draft sections
- [ ] Auto-transition implements slug deduplication
- [ ] README directory tree shows `saved-posts/` not `samples/`
- [ ] CHANGELOG has a new entry documenting the rename and auto-transition

## Sources

All findings are from direct codebase audit of the following files:

- `plugins/coach/skills/vault/SKILL.md` -- 14 occurrences of "sample(s)" including file paths, menus, workflow headings, instructions
- `plugins/coach/skills/write/SKILL.md` -- 7 occurrences including voice loading, missing-samples message, vault suggestion, evaluation criteria
- `plugins/coach/skills/brands/SKILL.md` -- 5 occurrences including status table, directory creation, vault suggestion
- `plugins/coach/skills/setup/SKILL.md` -- 1 occurrence in next steps
- `plugins/coach/skills/write/edit-coaching.md` -- 1 occurrence in closing suggestion
- `plugins/coach/skills/write/critique-rubric.md` -- 1 occurrence in Dimension 4 evaluation
- `plugins/coach/agents/coach.md` -- 1 occurrence in skill routing table
- `plugins/coach/content/manifest.md` -- 4 occurrences in directory structure, schema definition
- `README.md` -- 5 occurrences in features table, descriptions, directory tree
- `CHANGELOG.md` -- 3 occurrences (historical, may not need updating)

---
*Pitfalls research for: Saved posts rename + auto-transition*
*Researched: 2026-03-05*
