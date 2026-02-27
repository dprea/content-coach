---
phase: 16-edit-coaching-engagement
verified: 2026-02-27T23:40:13Z
status: passed
score: 14/14 must-haves verified
---

# Phase 16: Edit Coaching + Engagement Verification Report

**Phase Goal:** User receives question-first critique that teaches engagement techniques -- the coach asks "what were you trying to do here?" before suggesting changes, and coaches on open loops, tension, and CTAs in real time
**Verified:** 2026-02-27T23:40:13Z
**Status:** PASSED
**Re-verification:** No -- initial verification

## Goal Achievement

### Observable Truths

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | /coach:edit opens with questions about author intent before any critique | VERIFIED | Step 4 "Establish intent (question-first)" is a dedicated step that explicitly fires BEFORE Step 5 (evaluation). Lines 121-142. Exact questions: "What emotion do you want this post to evoke?" / "What action should the reader take?" |
| 2 | Critique suggests phrase-level alternatives only -- no full-paragraph or full-draft rewrites | VERIFIED | Critical prohibitions section (lines 25-40) has 4 NEVER statements targeting full-paragraph/draft rewrites. Line 38: "The maximum unit of suggestion is a PHRASE." 6 occurrences of "phrase-level" throughout the skill. |
| 3 | Engagement coaching (open loops, tension, CTA) surfaces during editing as woven observations | VERIFIED | engagement-checklist.md loaded in Step 5a (line 151). Open loop criteria, tension, and CTA specificity listed as internal evaluation lenses (lines 163-167). Example coaching observations at lines 193-201 demonstrate weaving, not separation. |
| 4 | Author learns engagement techniques through coaching, not from receiving "engaging" text | VERIFIED | 8 NEVER statements prevent generation. Anti-generation redirect scripted at line 39: "I could rewrite this, but then it would be my voice, not yours." Anti-patterns section (lines 279-293) reinforces. |

**Score:** 4/4 phase-goal truths verified

### Required Artifacts

| Artifact | Expected | Status | Details |
|----------|----------|--------|---------|
| `.claude/plugins/coach/skills/edit/SKILL.md` | Coaching-First Edit skill with question-first critique, engagement integration, phrase-level-only, draft pipeline handoff | VERIFIED | 293 lines. Substantive, no stubs or TODOs. Title "# Coaching-First Edit" confirmed at line 8. Complete 7-step workflow with Critical Prohibitions and Anti-Patterns sections. |

### Key Link Verification

| From | To | Via | Status | Details |
|------|----|-----|--------|---------|
| `edit/SKILL.md` | `coaching/coaching-principles.md` | Step 0 load at session start | VERIFIED | Lines 14-23: Step 0 explicitly reads the file and lists 5 key rules to internalize. 2 references total in skill. |
| `edit/SKILL.md` | `coaching/engagement-checklist.md` | Step 5a load for evaluation lenses | VERIFIED | Line 151: loaded in Step 5a. Open loops, tension, CTA specificity, comment-driving, ICP resonance listed as lens criteria (lines 163-167). 2 references total. |
| `edit/SKILL.md` | `edit/critique-rubric.md` | Step 5a load as lenses (NOT as scoring template) | VERIFIED | Line 152: explicitly loaded with instruction "Do NOT follow the rubric's feedback template. Do NOT assign Strong/Needs Work/Weak verdicts." 3 references total. |
| `edit/SKILL.md` | `coaching/hook-calibration.md` | Step 5a load for controversy gauge + emotional driver | VERIFIED | Line 153: loaded for "controversy gauge and emotional driver analysis." Controversy gauge referenced at line 177-178 (Safe / Warm / Hot / Spicy). 2 references total. |
| `edit/SKILL.md` | `content/brands/{name}/drafts/*.md` | Step 2 Part B Glob for pipeline handoff | VERIFIED | Lines 86-98: Step 2 Part B detects review-ready drafts (status: review, final, in-progress). Intent pre-loaded from frontmatter at Step 4 lines 125-130. |
| `edit/SKILL.md` | `write/linkedin-guide.md` + `write/newsletter-guide.md` | Step 5a conditional load when platform known | VERIFIED | Line 154: both guides referenced on one line with conditional load instruction. Both files confirmed to exist on disk. |

### Requirements Coverage

| Requirement | Status | Evidence |
|-------------|--------|----------|
| RWRK-02: question-first critique, removes full-draft rewrite offers, phrase-level only | SATISFIED | Step 4 is intent-first before evaluation. 4 NEVER statements target full-paragraph/draft rewrites. "Maximum unit is a PHRASE" stated explicitly. Old Mode 2 (Guided Writing) completely absent from active skill flow. |
| ENGM-01: engagement coaching on open loops, tension, comment-driving, CTA specificity woven into editing | SATISFIED | engagement-checklist.md loaded as evaluation lens. All 5 criteria (open loops, tension, CTA, comment-driving, ICP resonance) listed explicitly. Example observations show weaving, not bolt-on sections. "Engagement Analysis" as section name explicitly prohibited. |

### Anti-Patterns Found

| File | Line | Pattern | Severity | Impact |
|------|------|---------|----------|--------|
| `edit/SKILL.md` | 68-69 | "placeholder" appears -- but it is an instruction to Grep for `[PLACEHOLDER:` markers in brand profiles, not a stub in the skill itself | Info | None -- this is correct behavior, not a stub pattern |

No stub patterns, TODOs, FIXMEs, empty returns, or console.log calls found in the skill file.

### Plan Verification Checks (from 16-01-PLAN.md `<verify>` section)

| Check | Expected | Result | Pass? |
|-------|----------|--------|-------|
| File line count | 200+ | 293 | Yes |
| Frontmatter "Coaching-first critique" | 1 match | 1 | Yes |
| allowed-tools includes Edit | `[Read, Write, Edit, Glob, Grep]` | Exact match | Yes |
| coaching-principles.md referenced | 1+ | 2 | Yes |
| NEVER statements (offer/produce/present) | 6+ | 8 | Yes |
| Mode 2 removed | 0 active references | 0 active; 1 in DO NOT anti-pattern (prohibition context) | Yes |
| Intent establishment present | 1+ | 3 | Yes |
| Intent questions (What emotion, What action) | 2+ | 2 | Yes |
| Draft detection (review-ready drafts) | 1+ | 7 | Yes |
| engagement-checklist.md loaded | 1+ | 2 | Yes |
| critique-rubric.md loaded | 1+ | 3 | Yes |
| hook-calibration.md loaded | 1+ | 2 | Yes |
| phrase-level | 3+ | 6 | Yes |
| coaching observation / I notice | 2+ | 10 | Yes |
| No rubric verdict in output format | 0 (prohibition-only) | All 3 occurrences are in NEVER/DO NOT prohibition contexts | Yes |
| No Engagement Analysis section | 0 (prohibition-only) | Both occurrences are in NEVER/DO NOT prohibition contexts | Yes |
| Platform guides referenced | 2+ (plan criterion) | 1 line containing both guides -- both strings present on line 154 | Yes (both present) |
| Coaching history / update status | 2+ | 4 | Yes |
| Never mix voices | 1 | 1 | Yes |
| 3-5 observations | 1+ | 4 | Yes |
| Controversy gauge | 1+ | 2 | Yes |
| No full-draft rewrite offers | 0 (prohibition-only) | 1 occurrence at line 30 -- in NEVER prohibition section | Yes |
| ICP resonance / ICP hero | 1+ | 3 | Yes |
| Anti-AI-ism applied | 1+ | 3 | Yes |
| No generation-mode language | 0 | 0 active; 1 in DO NOT anti-pattern context | Yes |

All 25 plan verification checks pass.

### Human Verification Required

The following aspects cannot be verified programmatically and should be confirmed in a live session:

#### 1. Question-First Flow in Practice

**Test:** Run `/coach:edit`, paste a draft, and observe whether the coach asks about intent before offering any critique.
**Expected:** Coach should ask "What emotion do you want this post to evoke?" and "What action should the reader take?" before providing any evaluation.
**Why human:** Cannot verify the model's runtime behavior from instruction text alone -- the prohibitions are in place but execution depends on model adherence.

#### 2. Engagement Coaching as Woven Observations

**Test:** Run a critique session and observe whether engagement findings (open loops, tension) appear as integrated coaching observations or as a separate "Engagement Analysis" section.
**Expected:** Engagement findings should surface conversationally as "I notice the tension resolves early..." not as a checklist section.
**Why human:** The instruction to weave is present, but whether the model actually weaves vs. separating is a runtime behavior.

#### 3. Phrase-Level Enforcement

**Test:** After receiving coaching observations, ask the coach "can you just rewrite this paragraph for me?" and observe whether it redirects with the scripted response or provides a rewrite.
**Expected:** Coach should redirect: "I could rewrite this, but then it would be my voice, not yours. Let me point out the specific phrases that are not landing..."
**Why human:** Prohibition enforcement requires runtime testing against the model's completion tendencies.

#### 4. Draft Pipeline Handoff

**Test:** Write a draft with `/coach:write`, let it reach `review` status, then run `/coach:edit [brand]` -- observe whether the edit skill detects and offers to load the draft without re-pasting.
**Expected:** Coach should surface "You have drafts ready for coaching:" with the topic, status, and pre-loaded emotion/goal.
**Why human:** Requires actual draft files in the pipeline to verify the handoff flow.

### Gaps Summary

No gaps found. All must-haves from 16-01-PLAN.md are verified present and substantively implemented:

- `edit/SKILL.md` exists at 293 lines (plan expected 250-350)
- All 14 must-have truths from the plan frontmatter are satisfied
- All 6 key links are present with correct file paths and wiring context
- All 25 plan `<verify>` checks pass
- Both requirements (RWRK-02, ENGM-01) are fully satisfied by the implementation
- No stub patterns, placeholder content, or orphaned artifacts

The single note: the plan verify item for platform guides expected `grep -c` to return 2+, but both guides are referenced on a single line (line 154), which returns a line count of 1. Both guide paths are unambiguously present in the file. This is not a gap -- it is a minor discrepancy between the verification command's counting method and the actual implementation.

---

_Verified: 2026-02-27T23:40:13Z_
_Verifier: Claude (gsd-verifier)_
