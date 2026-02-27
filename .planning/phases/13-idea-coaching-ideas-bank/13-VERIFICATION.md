---
phase: 13-idea-coaching-ideas-bank
verified: 2026-02-27T23:00:00Z
status: passed
score: 13/13 must-haves verified
---

# Phase 13: Idea Coaching + Ideas Bank Verification Report

**Phase Goal:** User can explore and develop content ideas through coached discovery -- the coach asks questions to draw out what the author actually thinks, and ideas persist across sessions for later development
**Verified:** 2026-02-27
**Status:** passed
**Re-verification:** No -- initial verification

## Goal Achievement

### Observable Truths (from ROADMAP.md Success Criteria)

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | /coach:idea starts with discovery questions instead of generating idea lists | VERIFIED | Phase A opens with "ONE conversational question" from a pool of seed questions; four explicit NEVER prohibitions block list generation (lines 96-99) |
| 2 | Ideas saved as markdown files per brand with status tracking and browsable by recency, source, or tag | VERIFIED | Phase D writes to `content/brands/{name}/ideas/{slug}.md` with required frontmatter (brand, title, status, source, created, updated, tags); Mode 3 browser supports filter by status/source/tag |
| 3 | Coaching skills proactively surface existing ideas at session start | VERIFIED | Step 3 runs before mode selection: Globs ideas bank, counts by status, surfaces 2-3 most recent, asks "Want to work on an existing idea or explore something new?" |
| 4 | Coaching interaction model validated: coach responds to what the author says, never generates ideas | VERIFIED | Phase B prohibits anything but questions; Phase C explicitly frames captures as "NAMED versions of what the author ALREADY SAID -- not new ideas"; "reflecting vs. generating" distinction stated |

**Score:** 4/4 ROADMAP success criteria verified

### Must-Have Truths (from PLAN.md frontmatter)

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | idea/SKILL.md opens with coaching-principles.md loaded at Step 0 | VERIFIED | Line 14: `Read .claude/plugins/coach/content/coaching/coaching-principles.md at the start of every session` |
| 2 | Proactively surfaces 2-3 most recent ideas from bank at session start with total count by status | VERIFIED | Step 3 (lines 48-73): Glob, count by status, sort descending, surface 2-3 most recent; exact template in SKILL.md |
| 3 | Mode 1 starts with open-ended discovery questions -- not a menu, not a list of AI-generated ideas | VERIFIED | Phase A: "Open with ONE conversational question (or a natural pair) -- not a list. Do NOT present these as a numbered menu." |
| 4 | Mode 1 follows Phase A -> B -> C -> D with coach only reflecting back ideas author articulated | VERIFIED | All four phases present (lines 103, 130, 145, 159); Phase C explicitly: "These are NAMED versions of what the author ALREADY SAID. They are not new ideas." |
| 5 | Mode 1 has explicit prohibitions against generating idea lists, producing titles/hooks, and any AI-generated content | VERIFIED | Lines 96-99: four NEVER statements covering list generation, titles/hooks/angles, numbered idea lists, and brainstorming offers |
| 6 | Mode 2 (Transcript Mining) surfaces specific moments as observations for author to react to | VERIFIED | Mode 2 "Surface moments (not ideas)" section presents as OBSERVATIONS with exact quotes/themes/tensions; prohibits "titled, structured ideas with hooks and funnel stages" |
| 7 | Mode 3 (Ideas Bank Browser) reads frontmatter only for list view, full file only when selected | VERIFIED | List view: "Read frontmatter only (first 10-15 lines)"; view a specific idea: "When the author picks a number, Read the full idea file" |
| 8 | Ideas saved with schema-compliant frontmatter matching manifest v2 | VERIFIED | SKILL.md Phase D schema (brand, title, status, source, source_detail, created, updated, tags) matches manifest v2 required + optional fields exactly |
| 9 | Shaping sub-flow updates status raw->shaped, appends dated coaching notes, follows coaching principles | VERIFIED | Shaping sub-flow: "Change status from raw to shaped", "Update the updated date", "Append a ## Coaching Notes section" with dated H3 subsection |
| 10 | Promotion creates stub draft with source_idea backlink and updates idea with promoted_to + status promoted-to-draft | VERIFIED | Promotion flow: draft stub with `source_idea` field; Edit to idea file: `status: promoted-to-draft`, `promoted_to: {draft-filename}.md`; CRITICAL warning about exact filename matching |
| 11 | allowed-tools includes Write and Edit | VERIFIED | Line 5: `allowed-tools: [Read, Write, Edit, Glob, Grep]` |
| 12 | Old Modes 3 (funnel mix) and 4 (repurpose content) removed entirely | VERIFIED | grep for "Funnel Mix", "funnel-taxonomy", "Repurpose Content", "repurpose-map" returns 0 matches |
| 13 | Slug generation follows new-brand pattern (lowercase, hyphens, strip non-alphanumeric, 50-char, dedup) | VERIFIED | Phase D and Promotion flow both include identical 5-step slug generation rules |

**Score:** 13/13 must-have truths verified

### Required Artifacts

| Artifact | Expected | Status | Details |
|----------|----------|--------|---------|
| `.claude/plugins/coach/skills/idea/SKILL.md` | Coaching-first ideation skill with 3 modes, ideas bank CRUD, proactive surfacing, idea promotion | VERIFIED | 397 lines; complete rewrite committed as `050e932`; no stubs, no TODOs |
| `.claude/plugins/coach/content/coaching/coaching-principles.md` | Coaching stance and anti-AI-ism rules loaded at Step 0 | VERIFIED | 85 lines; exists and is substantive; referenced by SKILL.md Step 0 with exact path |
| `.claude/plugins/coach/content/manifest.md` | v2 schema defining idea and draft file format | VERIFIED | v2 (`version: 2`); Idea Schema section present with all required and optional fields; Draft Schema with source_idea backlink field |

### Key Link Verification

| From | To | Via | Status | Details |
|------|----|----|--------|---------|
| idea/SKILL.md | coaching-principles.md | Step 0 Read call | WIRED | Exact path specified: `.claude/plugins/coach/content/coaching/coaching-principles.md`; loaded once at session start |
| idea/SKILL.md | content/brands/{name}/ideas/*.md | Phase D Write + Mode 3 Glob/Read | WIRED | Phase D creates idea files; Mode 3 Globs and reads frontmatter; Step 3 proactively surfaces |
| idea/SKILL.md | content/brands/{name}/drafts/*.md | Promotion flow Write | WIRED | Promotion creates stub draft at correct path with source_idea backlink |
| idea/SKILL.md | manifest.md | Schema compliance | WIRED | SKILL.md idea frontmatter (brand, title, status, source, source_detail, created, updated, tags, promoted_to) matches manifest v2 exactly; draft frontmatter (brand, platform, date, topic, status, source_idea) matches extended draft schema |

### Requirements Coverage

| Requirement | Description | Status | Evidence |
|-------------|-------------|--------|---------|
| RWRK-04 | /coach:idea rewritten to coaching-first ideation | SATISFIED | Complete rewrite: Phase A/B/C/D, four NEVER prohibitions, reflecting not generating |
| PRST-03 | Ideas bank -- per-brand ideas as markdown with status tracking and source tagging | SATISFIED | Phase D writes schema-compliant idea files with status (raw/shaped/promoted-to-draft) and source fields |
| PRST-04 | Ideas bank retrieval -- proactive surfacing at session start, browsable by recency/source/tag | SATISFIED | Step 3 proactive surfacing; Mode 3 browser with filter by status/source/tag and sort by updated date |

### Anti-Patterns Found

| File | Line | Pattern | Severity | Impact |
|------|------|---------|----------|--------|
| SKILL.md | 44 | "placeholder" mention | Info | Not a stub -- this is instructional text about handling profiles with placeholder content (`[PLACEHOLDER`). Legitimate use. |

No blocker anti-patterns found. The only "placeholder" mention is instruction text about how to handle user brand profiles that contain placeholder text -- not a placeholder in the skill itself.

### Human Verification Required

#### 1. Discovery Interaction Flow

**Test:** Run `/coach:idea {brand}` and observe whether Claude opens with a single conversational question or a list of questions/ideas.
**Expected:** One conversational question (or a natural pair), not a numbered list. Something like "What's been on your mind lately? Any conversations, frustrations, or moments where you thought 'someone needs to hear this'?"
**Why human:** The conversational feel of Phase A depends on Claude's execution, which can't be verified by reading the SKILL.md alone.

#### 2. Idea Capture and File Save

**Test:** Complete a discovery conversation and confirm an idea. Verify the idea file is written at `content/brands/{name}/ideas/{slug}.md` with correct frontmatter.
**Expected:** File exists with brand, title, status: raw, source: conversation, source_detail, created, updated, tags fields -- matching manifest v2 schema exactly.
**Why human:** File write operations require a live session to verify.

#### 3. Proactive Surfacing on Non-Empty Ideas Bank

**Test:** After saving at least one idea, start a new session with `/coach:idea {brand}`. Verify the session starts by showing idea count and 2-3 most recent ideas before offering mode selection.
**Expected:** "You have N ideas in your bank for {brand}: X raw, Y shaped, Z promoted. Here are the most recent: ..."
**Why human:** Requires a live session with existing idea files.

#### 4. Anti-Generation Enforcement

**Test:** During a Discovery Coaching session, ask the coach to "just give me some ideas." Verify the coach redirects instead of generating a list.
**Expected:** Redirect like "I could list ideas, but they'd be mine, not yours. The best content comes from what YOU actually think. Let me ask you something instead..."
**Why human:** Behavioral enforcement of prohibitions requires runtime observation.

### Gaps Summary

No gaps. All 13 must-have truths verified against the actual code. The SKILL.md is a complete, substantive 397-line rewrite with no stubs, no TODOs, and no orphaned references. All three key links (coaching-principles.md, ideas bank, manifested schemas) are explicitly wired. Old modes (funnel mix, repurpose content) are absent. Human verification is recommended for the four behavioral items above before marking requirements as complete in REQUIREMENTS.md.

**Note on REQUIREMENTS.md status:** RWRK-04, PRST-03, and PRST-04 still show as `[ ]` (Pending) in REQUIREMENTS.md. The code satisfies these requirements -- the checkbox status should be updated as a housekeeping step.

---
_Verified: 2026-02-27_
_Verifier: Claude (gsd-verifier)_
