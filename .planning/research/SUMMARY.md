# Project Research Summary

**Project:** Redhook Content Coach — v5.0 Saved Posts
**Domain:** Claude Code content coaching plugin — rename + draft lifecycle auto-transition
**Researched:** 2026-03-05
**Confidence:** HIGH

## Executive Summary

The v5.0 Saved Posts milestone is a well-bounded internal refactoring of an existing, fully understood system. It has two workstreams: (1) rename `samples/` to `saved-posts/` and "writing sample" to "saved post" across 10 files and 44 occurrences, and (2) add auto-transition logic that converts a finalized draft into a saved post, prompts the user to confirm, and removes the draft. No new technologies, libraries, or plugin components are needed. The plugin remains pure markdown + JSON with no build step. All changes are text edits to existing `.md` files.

The recommended approach is to execute the rename first as a pure refactor — verifiable by a single grep sweep — then add the auto-transition as a purely additive behavior block in two existing skill files. These workstreams must stay separate because the rename is a completeness problem (detectable by text search) while the auto-transition is a logic problem (requires behavioral tracing). The order is also a hard dependency: the auto-transition writes to `saved-posts/` and references "Saved Post Schema," and neither exists in the codebase until the rename is complete.

The critical risks are not complexity but completeness and data safety. In a natural language instruction system, a missed rename reference causes silent coaching degradation rather than an error — Claude will look in a directory that no longer exists and find nothing. The auto-transition's create-then-delete data flow is the one operation that can permanently destroy user content: a saved post must be written and confirmed before the draft is removed. Both risks have clear, low-effort preventions: systematic grep verification for the rename, and an explicit verification gate (Glob + Read before delete) for the auto-transition.

---

## Key Findings

### Recommended Stack

No technology additions. The complete change surface is 10 files, 44 rename occurrences, 2 new logic blocks, and 1 new frontmatter field. See STACK.md for exact line numbers and before/after text for every change.

**Files changed by tier:**
- `plugins/coach/content/manifest.md`: Schema source of truth — rename + add `source_draft` to saved post schema and `saved_as` to draft schema
- `plugins/coach/skills/vault/SKILL.md`: Highest occurrence count (15 refs) — rename text and paths throughout, no logic change
- `plugins/coach/skills/write/SKILL.md`: Voice calibration path rename + NEW auto-transition logic at Step 7
- `plugins/coach/skills/write/edit-coaching.md`: 1 rename + NEW auto-transition logic at Step 5
- `plugins/coach/skills/brands/SKILL.md`: Rename glob patterns, table headers, bash commands
- `plugins/coach/skills/setup/SKILL.md`: 1 rename + NEW migration logic for existing `samples/` directories
- `plugins/coach/skills/write/critique-rubric.md`: 1 rename
- `plugins/coach/agents/coach.md`: 1 rename
- `README.md`: 5 renames including directory tree
- `CHANGELOG.md`: 1 rename in v4.0.0 entry + new v5.0.0 entry (historical entries left intact)

**Version bump:** Both `plugins/coach/.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` bump from 4.0.0 to 5.0.0. The directory rename is a breaking change for existing users — semantic versioning requires a major bump.

### Expected Features

**Must have (table stakes) — all 9 required for v5.0 to be coherent:**
- TS-1: Directory rename (`samples/` to `saved-posts/`) — foundation, everything else depends on it
- TS-2: Vault Workflow A relabeling — labels must match the concept everywhere the user sees them
- TS-3: Schema update in manifest — single source of truth must match the implementation
- TS-4: Voice calibration path update — functional break if missed; write skill finds nothing
- TS-5: Auto-transition prompt — the headline new behavior; coach asks, user confirms
- TS-6: Clean copy creation — strip section headers, coaching history, and draft-only fields; polluted saved posts corrupt voice calibration
- TS-7: Draft removal after transition — prevents duplicate content; draft served its purpose
- TS-8: Slug generation for auto-transitioned posts — must reuse same algorithm as vault (deduplication included)
- TS-9: Idea backlink update — `promoted_to` on source idea must point at saved post, not the now-deleted draft

**Should ship (low-cost polish):**
- DF-1: `source_draft` field on saved posts — one field, zero behavior change, full traceability
- DF-2: Confirmation preview before transition — natural pause point, prevents the "I wanted to change something" edge case
- DF-5: Date override on transition — draft date is creation date; saved post date should be publication date

**Defer to v5.x:**
- DF-3: Reaction post comment handling — edge case within an edge case
- DF-4: Draft count messaging after transition — nice-to-have polish
- DF-6: Bulk vault of existing final drafts — migration convenience for a plugin with few users

**Anti-features (explicitly off the table):**
- Silent auto-transition without user consent — removes author agency; the coach suggests, the author decides
- Publishing integration (API calls to LinkedIn, newsletters) — out of scope per PROJECT.md
- Analytics on saved posts — that is what `best-posts/` is for; keeping them distinct is intentional
- Draft archival instead of deletion — creates stale files that no skill reads and no user visits
- Status lifecycle on saved posts — saved posts are immutable records; they do not change state
- Coaching history carried into saved posts — contaminates voice calibration with non-voice content

See FEATURES.md for full edge case inventory per feature and the complete feature dependency tree.

### Architecture Approach

The architecture is favorable: all changes are string replacements in markdown files with no compiler, no imports, and no type system. The auto-transition adds approximately 25-30 lines of instruction to two existing skill files — it is not a new file, skill, or agent. Key patterns to preserve: schema-as-source-of-truth (update manifest first), glob-based content discovery (every path change is a glob string update), consistent slugification (reuse vault's existing algorithm), and explicit user confirmation before any destructive operation.

**Components by role:**
1. `manifest.md` — defines what "saved post" means; must be updated first conceptually
2. `vault/SKILL.md` — manual path into `saved-posts/`; rename and label updates only, logic unchanged
3. `write/SKILL.md` + `edit-coaching.md` — automated path into `saved-posts/`; rename plus new auto-transition logic
4. `brands/SKILL.md` + `setup/SKILL.md` — directory creation and migration; rename plus new migration step
5. `agents/coach.md` — routing table; 1 rename

**Auto-transition data flow:**
```
Draft (status: final) -> check for saved_as field (idempotency guard)
  -> extract frontmatter fields -> assemble clean body (Hook + Body + CTA, no H2 headers)
  -> generate slug -> check duplicates in saved-posts/ -> write saved post file
  -> update draft with saved_as field -> show confirmation to user
  -> offer draft deletion (user decides)
```

**Idempotency guard:** Before running auto-transition, check if draft frontmatter already has `saved_as` field. If present, skip. This prevents double-transition when a user reopens a finalized draft. Mirrors the existing `promoted_to` pattern on ideas.

See ARCHITECTURE.md for the complete line-by-line change table (44 occurrences across 10 files) and the full data mapping from draft fields to saved post fields.

### Critical Pitfalls

1. **Draft deleted before saved post is verified** (P1, CRITICAL) — structure the SKILL.md instructions as a verification gate: write saved post, Glob to confirm it exists, Read to confirm frontmatter is intact, THEN offer draft deletion. Never delete first. The draft contains the only copy of coaching history.

2. **Missed rename reference causes silent voice calibration failure** (P3, CRITICAL) — 44 occurrences across 10 files span file paths, natural language prose, menu options, evaluation criteria, and cross-skill suggestions. Use the grep inventory in PITFALLS.md as a definitive checklist. After all changes, `grep -ri "sample" plugins/ README.md CHANGELOG.md` must return zero current-tense hits.

3. **Existing user content in `samples/` directories becomes invisible** (P4, CRITICAL) — after the rename, the write skill looks for `saved-posts/` and finds nothing in the old `samples/` directory. Add migration logic to `setup/SKILL.md` Step 2.5: if `samples/` exists and `saved-posts/` does not, rename the directory. Document the migration in CHANGELOG.

4. **Auto-transition creates saved post with wrong schema** (P5, CRITICAL) — the saved post body must be assembled (Hook + Body + CTA concatenated, H2 headers stripped, coaching history excluded) not copied. Draft-only frontmatter fields (`status`, `emotion`, `goal`, `source_idea`) must be excluded from the saved post frontmatter.

5. **Incomplete draft sections saved as published content** (P9, MODERATE) — check for placeholder text `[Author has not written this section yet]` before executing auto-transition. Warn the user; do not silently save placeholder text as a voice calibration reference.

See PITFALLS.md for the complete severity matrix (13 pitfalls) and the "Looks Done But Isn't" verification checklist.

---

## Implications for Roadmap

A two-phase structure is strongly recommended, mapping directly to the two workstreams identified across all four research files. The phases have a hard sequential dependency.

### Phase 1: Rename

**Rationale:** The rename is a pure refactor — zero behavior change, verifiable by grep, no risk of data loss. It must come first because the auto-transition references `saved-posts/` and "Saved Post Schema," which do not exist in the codebase until the rename is complete. Completing the rename as a single atomic change enables clean verification before any new behavior is added. The migration logic for existing users belongs here because it is part of the rename's user-facing impact.

**Delivers:** Coherent, consistent terminology throughout the plugin. Every user-facing label, file path, and glob pattern uses "saved posts" and `saved-posts/`. Voice calibration continues to work because the path update is included. New brand creation lands in `saved-posts/`. Existing users who run `/coach:setup` have their `samples/` directory migrated automatically.

**Addresses:** TS-1, TS-2, TS-3, TS-4 (foundational table stakes for everything else)

**Avoids:**
- P3 (missed references): complete inventory exists; process in dependency order and verify with grep
- P4 (user content migration): add migration step to setup/SKILL.md in this phase
- P8 (status table mismatch): update brands SKILL.md glob and column header in the same edit
- P10 (stale README): update all documentation references including directory tree

**File order within phase (dependency-aware, schema-first):**
1. `manifest.md` — schema source of truth, updated first
2. `vault/SKILL.md` — highest occurrence count (15 refs)
3. `brands/SKILL.md` — directory creation + status table
4. `write/SKILL.md` — rename only, no behavior change yet
5. `write/edit-coaching.md` — rename only
6. `write/critique-rubric.md`
7. `setup/SKILL.md` — rename + migration logic
8. `agents/coach.md`
9. `README.md`
10. `CHANGELOG.md` — update v4.0.0 entry + add v5.0.0 entry; historical entries left intact

**Verification gate:** After all Phase 1 edits, run `grep -ri "sample" plugins/ README.md CHANGELOG.md` and confirm zero current-tense hits remain.

### Phase 2: Auto-Transition

**Rationale:** The auto-transition is purely additive — it adds a conditional block to two existing files. It depends on Phase 1 being complete (writes to `saved-posts/`, references "Saved Post Schema"). Keeping it in a separate phase isolates any logic errors from the rename work and allows behavioral testing with a clean baseline.

**Delivers:** When a draft reaches `final` status (from either the write skill Step 7 or the edit-coaching Step 5), the coach assembles a clean saved post, writes it to `saved-posts/`, confirms the result to the user, and offers draft deletion. Ideas that sourced the draft get their `promoted_to` field updated to the saved post filename. The manual vault suggestion in write Step 7 and edit-coaching Step 5 is removed for `final` status (auto-transition handles it now).

**Addresses:** TS-5, TS-6, TS-7, TS-8, TS-9, DF-1, DF-2, DF-5

**Avoids:**
- P1 (draft deletion before verification): Glob + Read gate between Write and delete operations
- P5 (wrong schema): explicit transformation rules in SKILL.md; strip headers, exclude coaching history, exclude draft-only fields
- P7 (suggestion loop): remove manual `/coach:vault` suggestion from write Step 7 and edit-coaching Step 5 for `final` status
- P9 (incomplete drafts): check for placeholder text before executing transition

**Implementation points within phase:**
1. `write/SKILL.md` Step 7 — primary trigger (write-to-final flow); add auto-transition block after status update
2. `write/edit-coaching.md` Step 5 — secondary trigger (edit-to-final flow); add same auto-transition block
3. Both locations: add Vault Workflow A clarification ("Workflow A is for posts published outside this system; posts written through `/coach:write` are saved automatically")

### Phase Ordering Rationale

- Phase 1 before Phase 2 is a hard dependency: auto-transition code references directory names and schema names that only exist after Phase 1 runs.
- The two phases map to distinct failure modes: Phase 1 failures are missed text replacements (grep-detectable); Phase 2 failures are logic errors (require behavioral tracing).
- Keeping the rename atomic means it can be verified completely and cleanly before any new logic is layered on top.

### Research Flags

**Standard patterns — no additional research needed:**
- **Phase 1 (Rename):** Straightforward text replacement. The complete reference inventory is documented in PITFALLS.md (P3) and ARCHITECTURE.md. All correct values are known.
- **Phase 2 (Auto-Transition):** Body assembly, slug generation, and slug deduplication all reuse patterns already present in vault/SKILL.md. Data flow and field mapping are fully documented in ARCHITECTURE.md. No external research needed.

Neither phase requires `/gsd:research-phase` — all patterns are internal to the existing codebase and fully documented in the research files.

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Direct codebase analysis — every file and line number confirmed by grep and file reads |
| Features | HIGH | Complete inventory from grep + schema analysis; edge cases derived from existing system behavior, not speculation |
| Architecture | HIGH | Complete integration map from direct file reading; 44 occurrences catalogued by file and line; data flow fully specified |
| Pitfalls | HIGH | All pitfalls from direct codebase audit; no speculative risks; all prevention strategies are low-effort |

**Overall confidence:** HIGH

### Gaps to Address

All gaps are minor design decisions, not missing research. They are resolved by choices already documented:

- **Draft deletion vs. keeping:** Research recommends delete (with user consent), not archive. The `saved_as` field on the draft and `source_draft` on the saved post provide traceability without retaining stale files. Decision is documented; implement as specified in ARCHITECTURE.md.

- **Date field behavior:** Draft `date` is creation date; saved post should use publication date. DF-5 recommends asking the user at transition time — one lightweight question, accept "yes" or a new date. This is a should-ship item.

- **Vault Workflow A clarification text:** After auto-transition exists, Workflow A needs one intro sentence explaining it is for posts published outside the coaching system. One-line addition; address in Phase 2 when updating the vault suggestion.

- **Version bump bookkeeping:** Both `plugin.json` and `marketplace.json` need updating from 4.0.0 to 5.0.0. The directory rename is a breaking change — major version bump is correct per semantic versioning.

---

## Sources

### Primary (HIGH confidence — direct codebase analysis)
- `plugins/coach/content/manifest.md` — schema definitions, directory structure, field specifications
- `plugins/coach/skills/vault/SKILL.md` — vault workflow, slug algorithm, file write patterns
- `plugins/coach/skills/write/SKILL.md` — draft lifecycle, voice calibration loading, Step 7 next-steps
- `plugins/coach/skills/write/edit-coaching.md` — edit stage close, vault suggestion
- `plugins/coach/skills/write/critique-rubric.md` — voice evaluation criterion
- `plugins/coach/skills/brands/SKILL.md` — brand listing, directory creation, status table
- `plugins/coach/skills/setup/SKILL.md` — setup flow, Step 2.5 upgrade pattern
- `plugins/coach/agents/coach.md` — agent routing table
- `README.md` — user-facing documentation
- `CHANGELOG.md` — version history
- `.planning/PROJECT.md` — out-of-scope decisions, milestone definition
- Grep results for `sample|writing.?sample|samples/` across the full repository

### Secondary (MEDIUM confidence — external domain reference)
- [CMS state transitions — Veeva Vault](https://platform.veevavault.help/en/gr/2357/) — lifecycle state patterns, cancel/decline flows
- [Content moderation states — Drupal](https://www.drupal.org/project/drupal/issues/1123696) — draft vs. published semantics
- [Colorado CMS — Published vs Draft vs Archived](https://cms.colorado.gov/saving-as-published-vs-draft-vs-archived) — status transition terminology

---
*Research completed: 2026-03-05*
*Supersedes: v3.0 SUMMARY.md (2026-02-27, distribution milestone)*
*Ready for roadmap: yes*
