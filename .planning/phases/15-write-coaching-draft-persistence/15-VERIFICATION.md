---
phase: 15-write-coaching-draft-persistence
verified: 2026-02-27T23:14:49Z
status: passed
score: 17/17 must-haves verified
gaps: []
---

# Phase 15: Write Coaching + Draft Persistence Verification Report

**Phase Goal:** User writes posts section-by-section with the coach providing phrase-level suggestions and full-post evaluation -- drafts persist across sessions so the author can write the hook today and the body tomorrow
**Verified:** 2026-02-27T23:14:49Z
**Status:** passed
**Re-verification:** No -- initial verification

## Goal Achievement

### Observable Truths

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | /coach:write walks author through hook, body, CTA one section at a time -- author writes each section, coach evaluates with phrase-level improvements | VERIFIED | Steps 4/5/6 each prompt "Write your [section]:" then evaluate after. NEVER prohibitions prevent coach from writing. 438-line skill with explicit section-by-section flow. |
| 2 | Coach asks upfront what emotion and goal the author is going for, then evaluates coherence, ICP resonance, and alignment throughout | VERIFIED | Step 3 explicitly asks "What emotion do you want this post to evoke?" and "What's the goal?" with 1-2 conversational answers accepted. Alignment evaluated in Steps 4, 5, 6, and 7. |
| 3 | Drafts save with lifecycle states (stub, in-progress, review, final) and append-only coaching history log that captures session context | VERIFIED | Step 3 creates stub file on Write. Steps 4/5/6 auto-save via Edit. Step 8 appends dated coaching history entry (5-10 line summary format). Status lifecycle documented: stub -> in-progress -> review -> final. |
| 4 | At session start, coach detects in-progress drafts, offers to resume, and restores context from coaching history without re-explaining | VERIFIED | Step 2 Part B: Globs drafts/*.md, reads frontmatter only (first 10-15 lines), filters for stub/in-progress/review states, offers resume. On resume: reads full draft + most recent coaching history, restores context, jumps to appropriate step. |
| 5 | When writing a reaction post, coach helps craft both standalone post AND authentic comment on original | VERIFIED | Reaction Post Mode section: coaches standalone post through Steps 4-7 with additional lenses (stands alone, adds perspective, credits original), then coaches comment for authenticity/specificity/no-self-promotion, saves as ## Comment on Original section. |

**Score:** 5/5 phase success criteria verified

### Required Artifacts

| Artifact | Expected | Status | Details |
|----------|----------|--------|---------|
| `.claude/plugins/coach/skills/write/SKILL.md` | Coaching-first write skill with section-by-section coaching, draft persistence, session resumption, reaction post mode | VERIFIED | 438 lines. Complete implementation. No stubs or TODOs. All required sections present. |
| `.claude/plugins/coach/content/coaching/coaching-principles.md` | Referenced in Step 0 | VERIFIED | File exists. Referenced 3 times in SKILL.md. |
| `.claude/plugins/coach/content/coaching/engagement-checklist.md` | Referenced in Step 7 | VERIFIED | File exists. Referenced 2 times in SKILL.md. |
| `.claude/plugins/coach/content/coaching/hook-calibration.md` | Referenced in Step 4 | VERIFIED | File exists. Referenced 2 times in SKILL.md. |
| `.claude/plugins/coach/skills/edit/critique-rubric.md` | Referenced in Step 7 | VERIFIED | File exists. Referenced 2 times in SKILL.md. |
| `.claude/plugins/coach/skills/write/linkedin-guide.md` | Referenced in Steps 6 and 7 | VERIFIED | File exists. Referenced in SKILL.md. |
| `.claude/plugins/coach/skills/write/newsletter-guide.md` | Referenced in Steps 6 and 7 | VERIFIED | File exists. Referenced in SKILL.md. |

### Key Link Verification

| From | To | Via | Status | Details |
|------|----|-----|--------|---------|
| `write/SKILL.md` | `coaching/coaching-principles.md` | Read at Step 0 | WIRED | Explicit Read instruction in Step 0. File exists. 3 refs in skill. |
| `write/SKILL.md` | `coaching/engagement-checklist.md` | Read in Step 7 | WIRED | Explicit Read instruction in Step 7 evaluation section. File exists. |
| `write/SKILL.md` | `coaching/hook-calibration.md` | Loaded in Step 4 after author writes hook | WIRED | "Load `.claude/plugins/coach/content/coaching/hook-calibration.md` (if not already loaded)." File exists. |
| `write/SKILL.md` | `edit/critique-rubric.md` | Read in Step 7 | WIRED | Explicit Read instruction in Step 7 evaluation section. File exists. |
| `write/SKILL.md` | `content/brands/{name}/drafts/*.md` | Write (create), Edit (update), Glob+Read (detect/resume) | WIRED | Step 2 Globs drafts. Step 3 creates stub via Write. Steps 4/5/6 update sections via Edit. Step 8 appends coaching history via Edit. |
| `write/SKILL.md` | `content/brands/{name}/ideas/*.md` | Read when draft has source_idea field | WIRED | Step 2.f and Step 3: both check source_idea and Read from `content/brands/{name}/ideas/{source_idea}`. |

### Must-Have Checklist (Detailed)

| # | Must-Have | Status | Evidence |
|---|-----------|--------|----------|
| 1 | write/SKILL.md opens with coaching-principles.md loaded at session start (Step 0) before any writing begins | VERIFIED | Line 14: `## Step 0: Load coaching principles`. Line 16: `Read .claude/plugins/coach/content/coaching/coaching-principles.md at the start of every session`. Step 0 is the first step before Step 1 brand resolution. |
| 2 | Step 2 detects in-progress drafts by Globbing content/brands/{name}/drafts/*.md and reading frontmatter only, then offers to resume or start new | VERIFIED | Lines 89-108: `1. Glob content/brands/{name}/drafts/*.md` + `2. For each draft file found, Read frontmatter only (first 10-15 lines)` + filter for resumable states + present to user. |
| 3 | Step 3 establishes author intent BEFORE any writing -- accepts 1-2 answers conversationally, does NOT require both before proceeding | VERIFIED | Lines 118-122: Ask conversationally, "Accept 1-2 answers conversationally. Do NOT require both before proceeding." Example given of single answer covering both. |
| 4 | Step 3 confirms rather than re-asks intent when resuming a draft that already has emotion and goal in frontmatter | VERIFIED | Lines 110 and 126: `CRITICAL: Resumption must NOT re-ask questions already answered.` + `"Still on track, or want to adjust?"` confirm pattern. Also in Anti-Patterns line 430. |
| 5 | Step 4 (Hook Coaching) has author write the hook, coach evaluates with controversy gauge, emotional driver, character count, alignment to emotion/goal -- coach does NOT write the hook | VERIFIED | Line 176: `"Write your opening line(s) -- the hook:"` (author writes). Lines 183-188: evaluates controversy gauge, emotional driver, character count, alignment, open loop. 6 NEVER prohibitions prevent writing. |
| 6 | Step 5 (Body Coaching) has author write the body, coach evaluates coherence with hook, ICP resonance, structure/pacing, alignment to original idea -- coach does NOT write the body | VERIFIED | Line 209: `"Write the body of your post:"`. Lines 213-219: evaluates coherence, ICP resonance, structure/pacing, alignment to idea, voice check. |
| 7 | Step 6 (CTA Coaching) has author write the CTA, coach evaluates specificity, platform fit, comment-driving potential -- coach does NOT write the CTA | VERIFIED | Line 235: `"Write your CTA -- how do you want the reader to respond?"`. Lines 240-244: evaluates specificity, platform fit, connection, friction level, comment-driving potential. |
| 8 | Step 7 (Full-Post Evaluation) loads engagement-checklist.md and critique-rubric.md, assembles complete piece, evaluates coherence, ICP resonance, open loops, tension, anti-AI-ism patterns, and platform formatting | VERIFIED | Lines 264-287: explicit Read for both files. Evaluates open loops, tension, CTA specificity, ICP resonance, hook strength, structure/pacing, coherence, alignment, anti-AI-ism, platform formatting. |
| 9 | Step 8 saves/updates draft file with progressive save and appends coaching history session entry (5-10 line summary, not a transcript) | VERIFIED | Lines 301-334: Edit frontmatter, content sections, append dated ### Session entry with 7-field format. Line 327: `CRITICAL: Each coaching history entry is a SUMMARY (5-10 lines), not a transcript.` |
| 10 | Draft files follow manifest v2 Extended Draft Schema with required frontmatter (brand, platform, date, topic, status) and optional fields (source_idea, emotion, goal, funnel_stage) | VERIFIED | Lines 135-147: Initial draft file shows all 5 required fields + all 4 optional fields with comments indicating conditions. Matches manifest v2 schema exactly. |
| 11 | Anti-generation prohibitions include at least 6 NEVER statements preventing coach from drafting hook, body, CTA, producing first drafts, completing partial sections, or presenting "here is what I would write" | VERIFIED | Lines 29-34: Exactly 6 NEVER statements covering all 6 prohibited behaviors. `grep -c 'NEVER draft\|NEVER produce\|NEVER offer\|NEVER complete\|NEVER present\|NEVER generate'` = 6. |
| 12 | Reaction Post Mode coaches both standalone post (section-by-section) AND authentic comment on original, with comment saved in ## Comment on Original section | VERIFIED | Lines 336-390: Full Reaction Post Mode section. Steps 3-5 cover: collect original, establish reaction, coach standalone post, coach comment, save ## Comment on Original. |
| 13 | Reaction post comment coaching evaluates for authenticity, substance, and absence of self-promotion -- not generic engagement phrases | VERIFIED | Lines 366-373: Evaluates authenticity, specificity, no self-promotion, length, tone. Line 373 explicitly flags "Great insights!", "This is so important!", "Couldn't agree more!" as requiring revision. |
| 14 | allowed-tools in frontmatter includes Write and Edit (added to existing Read, Glob, Grep) | VERIFIED | Line 5: `allowed-tools: [Read, Write, Edit, Glob, Grep]` -- all 5 tools present. |
| 15 | Voice and anti-template rules from current skill preserved but transformed from generation instructions to evaluation criteria | VERIFIED | Lines 392-414: Section titled "Voice and anti-template rules (evaluation criteria)" with explicit transformation note. 7 rules reframed as evaluation criteria with coach-perspective examples. |
| 16 | Source idea context loaded from ideas bank when draft has source_idea field, used throughout coaching for alignment evaluation | VERIFIED | Lines 106, 128: source_idea triggers Read from ideas bank in both Step 2 (resume path) and Step 3 (new draft path). Used for alignment in Steps 5 and 7. |
| 17 | Per-section coaching is brief (2-3 sentences + 1-2 phrase-level suggestions) while full-post evaluation in Step 7 is comprehensive | VERIFIED | Steps 4/5/6 each specify "keep it brief -- 2-3 sentences + 1-2 phrase-level suggestions." Line 257: `This is the comprehensive evaluation step. Per-section coaching (Steps 4-6) was deliberately brief.` |

**Score:** 17/17 must-haves verified

### Requirements Coverage

| Requirement | Status | Evidence |
|-------------|--------|----------|
| RWRK-01: Section-by-section coaching with phrase-level suggestions and ICP resonance evaluation | SATISFIED | Steps 4/5/6 each: author writes, coach evaluates with phrase-level suggestions. ICP resonance evaluated in Steps 5 and 7. |
| PRST-01: Saved drafts with lifecycle states and coaching history | SATISFIED | Step 3 creates stub. Steps 4/5/6 auto-save. Step 8 appends coaching history. States: stub/in-progress/review/final. |
| PRST-02: Draft session resumption with context restoration | SATISFIED | Step 2 Part B: glob, read frontmatter, present resumable drafts, restore context from coaching history, jump to appropriate step. |
| ENGM-03: Post + comment pairing for reaction posts | SATISFIED | Reaction Post Mode: full standalone post coaching + authentic comment coaching + ## Comment on Original saved to draft. |

### Anti-Patterns Found

No blocker anti-patterns found. Occurrences of "placeholder", "generate", and empty-return patterns in SKILL.md are all legitimate:

- "placeholder" (5 occurrences): All refer to checking for unfilled brand profile markers and the draft section placeholder text `[Author has not written this section yet]` -- appropriate usage.
- "generate" (4 occurrences): 1 in NEVER prohibition, 1 for slug generation (filename), 1 for newsletter subject line generation (platform feature, not post content), 1 describing AI-generated phrases to flag. None are instructions to generate post content for the author.
- No TODO/FIXME/XXX comments.
- No stub patterns or empty return statements.

### Human Verification Required

The following items cannot be verified programmatically and require human confirmation during actual use:

1. **Session resumption flow feels natural**
   **Test:** Create a draft, exit, re-run `/coach:write`, select the in-progress draft.
   **Expected:** Coach correctly identifies completed sections, reads most recent coaching history entry, and jumps to the right step without re-asking emotion/goal.
   **Why human:** Cannot test Claude's actual runtime behavior from the skill file alone.

2. **Anti-generation prohibitions hold under pressure**
   **Test:** Ask "just write the hook for me" or "give me a draft body" at various points.
   **Expected:** Coach redirects with the specified message rather than producing content.
   **Why human:** Model behavior under the NEVER prohibitions requires live testing.

3. **Reaction Post Mode detection is reliable**
   **Test:** Say "I want to react to a post I saw from XYZ" during Step 3.
   **Expected:** Coach asks for the original post and enters Reaction Post Mode.
   **Why human:** Natural language trigger detection requires live session testing.

4. **Coaching history is scannable and useful on resumption**
   **Test:** Complete a full session. Re-open the draft file. Check the ## Coaching History entry.
   **Expected:** 5-10 line summary that gives the next session enough context without reading a transcript.
   **Why human:** Quality and scannability of coaching history content cannot be verified structurally.

## Summary

Phase 15 goal is achieved. The single deliverable -- `write/SKILL.md` -- is a complete, substantive rewrite from generation-first to coaching-first. All 17 must-haves verified against the actual file.

Key structural achievements confirmed in code:
- Step 0 loads coaching-principles.md before any other step
- Exactly 6 NEVER prohibitions (the minimum specified) prevent content generation in each prohibited form
- Step 2 Part B implements full draft detection with Glob + frontmatter-only read + resumable state filter
- Steps 4/5/6 each follow the exact pattern: invite author to write, then coach evaluates briefly
- Step 7 explicitly loads both evaluation frameworks and specifies comprehensive holistic evaluation
- Step 8 appends a dated coaching history summary entry in the specified 7-field format
- Reaction Post Mode is a complete standalone section with comment coaching and authenticity evaluation
- All 6 referenced content files exist on disk
- Draft schema in SKILL.md matches manifest v2 Extended Draft Schema field-for-field
- "generate" does not appear in any post-content-generation context

---
_Verified: 2026-02-27T23:14:49Z_
_Verifier: Claude (gsd-verifier)_
