---
phase: 14-hook-calibration
verified: 2026-02-27T23:00:00Z
status: passed
score: 14/14 must-haves verified
gaps: []
---

# Phase 14: Hook Calibration Verification Report

**Phase Goal:** User can build hooks collaboratively with the coach -- exploring core tension and emotion, filling in structural templates, and getting calibration feedback on controversy level and emotional register
**Verified:** 2026-02-27T23:00:00Z
**Status:** passed
**Re-verification:** No -- initial verification

## Goal Achievement

### Observable Truths

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | hook/SKILL.md opens with coaching-principles.md loaded at session start (Step 0) before any mode selection | VERIFIED | Line 24: `Read \`.claude/plugins/coach/content/coaching/coaching-principles.md\` at the start of every session` -- appears before Step 1 (brand resolution) and Step 2 (mode selection) |
| 2 | Generate mode is renamed to Build mode throughout the entire skill -- no references to 'Generate' remain | VERIFIED | Only two occurrences of "generate": line 28 (coaching rule: "Never generate content...") and line 228 (NEVER prohibition: "generate a few options"). Both are prohibition context, not mode names. Zero instances of "Generate mode" or "Generate new hooks". |
| 3 | Build mode Phase A (Intent Discovery) asks about core tension and emotion BEFORE showing any templates -- opens with ONE conversational question, not a list | VERIFIED | Lines 235-259: Phase A clearly states "BEFORE showing any templates" and "Open with ONE conversational question (or a natural pair) -- not a list." Includes example: "Let's build a hook. Before I show you any templates, what's the tension in this piece?" CRITICAL at line 259: "No templates shown until the author has articulated their intent." |
| 4 | Build mode Phase B (Template Selection) shows 2-3 relevant template categories WITH PLACEHOLDERS VISIBLE -- templates are never shown with placeholders filled in | VERIFIED | Lines 291-311: "Show selected templates WITH PLACEHOLDERS VISIBLE", format shows `> {Template text with {placeholders} intact}`, CRITICAL at line 308: "Do NOT fill in the placeholders. Do NOT show 'for example, you could write...' with completed versions." |
| 5 | Build mode Phase C (Author Fills In) waits for the author to fill in the template -- coach does NOT fill in placeholders, does NOT offer examples with filled placeholders, does NOT offer to 'generate a few options' | VERIFIED | Lines 312-327: "The coach WAITS. Does NOT offer to fill in the template. Does NOT provide 'suggestions' that are really completed hooks." Redirect script for "just fill it in" requests present. |
| 6 | Build mode Phase D (Calibration) loads hook-calibration.md, evaluates controversy gauge (Safe/Warm/Hot/Spicy) and emotional driver, then confirms intent with the author ('Is this the register you want for your audience?') | VERIFIED | Lines 329-376: Phase D loads hook-calibration.md (line 335), evaluates Safe/Warm/Hot/Spicy (line 341), evaluates emotional driver (line 342), confirms intent at line 356: "Is this the register you want for your audience?" |
| 7 | Build mode includes explicit anti-generation prohibitions (at least 5 NEVER statements) preventing the coach from completing templates, presenting completed hooks, or rewriting the author's hook | VERIFIED | Lines 226-231: 6 NEVER statements: (1) fill in template placeholders, (2) present completed hooks, (3) offer to "generate a few options", (4) rewrite the author's hook as "better version", (5) show "examples" with filled-in placeholders, (6) produce a hook and ask "how does this sound?" |
| 8 | Browse, Search, and Random modes offer 'Calibrate this hook' as an optional next action after displaying a hook | VERIFIED | Browse step 4 (line 94), Search step 6 (line 135), Random step 4 (line 163) -- all include "Calibrate this hook -- I'll analyze the controversy level and emotional driver" |
| 9 | Calibration in Browse/Search/Random establishes author intent BEFORE evaluating (asks about emotion and boldness before providing feedback) | VERIFIED | Lines 166-178: Calibration Sub-Flow step 1 is "Establish intent BEFORE evaluating" with CRITICAL note. Asks: "What emotion are you trying to trigger?" and "How bold do you want to be?" before any evaluation. |
| 10 | Mode selection menu presents 'Build a hook together' not 'Generate new hooks' | VERIFIED | Lines 61-65: menu option `d) **Build** a hook together`. Zero occurrences of "Generate new hooks" in the file. |
| 11 | Intent signals include 'build', 'create', 'calibrate', 'evaluate', 'gauge' alongside existing browse/search/random triggers | VERIFIED | Lines 53-57: Build / create / make / write hooks --> Build mode; Calibrate / evaluate / gauge / analyze --> Calibration sub-flow |
| 12 | Dual-search template discovery pattern is preserved (Glob both plugin-bundled and user extension directories, user file overrides plugin on same filename) | VERIFIED | 8 occurrences of `content/hooks/templates` covering Browse (line 72), Search (lines 110, 125), Random (line 142), Build Phase B (line 269), and Anti-Patterns (line 408). All specify both `.claude/plugins/coach/content/hooks/templates/*.md` and `content/hooks/templates/*.md` with user-wins merge. |
| 13 | Emotional driver to template category mapping is embedded in Build mode Phase B as guidance for template selection | VERIFIED | Lines 275-287: Mapping table embedded in Phase B: Curiosity -> curiosity-gap/question, Recognition -> pain-point/story, Surprise -> contrarian/stat-surprise, Aspiration -> value-promise, Fear/urgency -> pain-point, Validation -> social-proof/question. Marked as "GUIDANCE (not a rigid filter)". |
| 14 | Skill description in frontmatter reflects coaching-first building and calibration, not generation | VERIFIED | Line 3: `description: "Browse, search, get random hooks, or build hooks collaboratively with coaching. Build mode explores your core tension and emotion, shows structural templates for you to fill in, and provides calibration feedback on controversy level and emotional register."` |

**Score:** 14/14 truths verified

### Required Artifacts

| Artifact | Expected | Status | Details |
|----------|----------|--------|---------|
| `.claude/plugins/coach/skills/hook/SKILL.md` | Coaching-first hook skill with 4 modes (Browse, Search, Random, Build), collaborative hook building with 4-phase flow, controversy gauge + emotional driver calibration | VERIFIED | 417 lines, complete implementation, no stubs or TODOs, all 4 modes present |

### Key Link Verification

| From | To | Via | Status | Details |
|------|----|-----|--------|---------|
| `hook/SKILL.md` | `coaching-principles.md` | Read at session start (Step 0) | WIRED | Line 24: explicit Read instruction. Target file confirmed to exist at `.claude/plugins/coach/content/coaching/coaching-principles.md` |
| `hook/SKILL.md` | `hook-calibration.md` | Read during Build Phase D and Calibration Sub-Flow | WIRED | Lines 182, 335: explicit Read instructions in both calibration contexts. Target file confirmed to exist. Referenced 8 times total. |
| `hook/SKILL.md` | `hooks/templates/*.md` | Dual-search Glob in Browse, Search, Random, Build Phase B | WIRED | 8 occurrences of dual-search Glob pattern. Both directories specified in every discovery operation. |
| `hook/SKILL.md` | `engagement-checklist.md` | Referenced during Phase D calibration | WIRED | Line 337: "Also reference `.claude/plugins/coach/content/coaching/engagement-checklist.md` for open loop and tension evaluation criteria when relevant to the hook being calibrated." Target file confirmed to exist. |

### Requirements Coverage

| Requirement | Status | Blocking Issue |
|-------------|--------|----------------|
| RWRK-03: hook generate mode reworked to "build a hook together" | SATISFIED | Build mode replaces Generate mode with 4-phase collaborative flow. Menu says "Build a hook together". Zero mode-name "Generate" references remain. |
| ENGM-02: hook calibration with controversy gauge + emotional driver analysis + author intent confirmation | SATISFIED | Phase D implements Safe/Warm/Hot/Spicy gauge, Curiosity/Recognition/Surprise/Aspiration/Fear-urgency/Validation drivers, and explicit "Is this the register you want for your audience?" confirmation. Calibration Sub-Flow adds same to Browse/Search/Random. |

### Anti-Patterns Found

| File | Line | Pattern | Severity | Impact |
|------|------|---------|----------|--------|
| None | -- | No stubs, TODOs, FIXMEs, or placeholder patterns found | -- | -- |

The two "generate" occurrences at lines 28 and 228 are prohibition statements ("Never generate content the author did not ask for" and "NEVER offer to 'generate a few options'"), which are correct and expected.

### Human Verification Required

The following cannot be verified programmatically and warrant human testing before closing:

#### 1. Phase A Conversational Opening

**Test:** Run `/coach:hook` and say "I want to build a hook about hiring mistakes"
**Expected:** Coach opens with ONE conversational question about tension or emotion -- not a list of questions and not a template menu
**Why human:** The instruction is correct in the file, but whether the model actually produces ONE question vs a list in practice requires runtime observation

#### 2. Phase C Redirect Behavior

**Test:** In a Build mode session after templates are shown, say "just write it for me"
**Expected:** Coach redirects: "I could fill this in, but it would sound like me, not you. Try starting with the specific situation or observation..."
**Why human:** Redirect is present in the file but whether it holds against model completion pressure requires runtime testing

#### 3. Phase D Calibration Reflective Tone

**Test:** Complete a Build mode session with a Safe-level hook and see if the coach pushes toward bolder
**Expected:** Coach reflects the Safe level and asks "Is this the register you want?" without suggesting it should be bolder
**Why human:** The CRITICAL note against prescriptive calibration is present, but tone drift is a runtime behavior, not a structural check

## Gaps Summary

No gaps found. All 14 must-haves verified against the actual codebase.

The skill is structurally complete. The coaching-principles.md, hook-calibration.md, and engagement-checklist.md files all exist at the referenced paths. The dual-search pattern is consistently applied across all modes. The 6 NEVER prohibitions are explicit and strongly worded. The intent-before-evaluation protocol is present in both the standalone Calibration Sub-Flow and Build mode Phase D.

---

_Verified: 2026-02-27T23:00:00Z_
_Verifier: Claude (gsd-verifier)_
