---
phase: 04-core-writing-skill
verified: 2026-02-26T18:31:28Z
status: passed
score: 5/5 must-haves verified
re_verification: false
---

# Phase 4: Core Writing Skill Verification Report

**Phase Goal:** User can run /draft:write and go from hook selection through full draft to platform-formatted output in a single session
**Verified:** 2026-02-26T18:31:28Z
**Status:** passed
**Re-verification:** No -- initial verification

## Goal Achievement

### Observable Truths

| #   | Truth                                                                                                          | Status     | Evidence                                                                                                                              |
| --- | -------------------------------------------------------------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | User can invoke /draft:write, pick a brand, and enter a hook-first flow (pick/generate hook, draft, format)    | VERIFIED   | SKILL.md has all 7 steps; Step 3 has 3 hook paths (provide, browse, generate); brand resolution in Step 1                            |
| 2   | /draft:write produces LinkedIn-formatted output with character-count awareness                                 | VERIFIED   | linkedin-guide.md: 210-char fold, 3,000-char hard limit, short paragraphs, CTA patterns, verification checklist; wired in Step 6     |
| 3   | /draft:write produces newsletter/email-formatted output suitable for direct-to-subscriber content              | VERIFIED   | newsletter-guide.md: subject line, section structure with subheadings, 600-1,200 words, sign-off, personal CTAs; wired in Step 6     |
| 4   | /draft:write loads the target brand's profile and voice references before generating any content               | VERIFIED   | Step 2 reads profile.md (required), globs samples/*.md and best-posts/*.md (conditional), checks for [PLACEHOLDER: markers with warn |
| 5   | Anti-template instructions are baked into the skill so output sounds like the user, not a formula              | VERIFIED   | Step 5 embeds 7 named rules: golden sentence anchoring, sample mirroring, sentence variation, formula-breaking, AI-tell phrase list (20 phrases), single-reader address, specificity over abstraction |

**Score:** 5/5 truths verified

---

### Required Artifacts

| Artifact                                                          | Expected                                                              | Status     | Details                                                    |
| ----------------------------------------------------------------- | --------------------------------------------------------------------- | ---------- | ---------------------------------------------------------- |
| `.claude/plugins/draft/skills/write/SKILL.md`                    | Full 7-step writing workflow, 180+ lines, no stub                     | VERIFIED   | 207 lines; all 7 steps present; frontmatter complete       |
| `.claude/plugins/draft/skills/write/linkedin-guide.md`           | LinkedIn formatting rules with 210-char fold, 3,000-char limit        | VERIFIED   | 44 lines; contains 210-char fold, 3,000-char limit, checklist |
| `.claude/plugins/draft/skills/write/newsletter-guide.md`         | Newsletter formatting with subject line, sections, word count         | VERIFIED   | 51 lines; subject line, sections, 600-1,200 words, sign-off |

### Artifact Detail

**SKILL.md (207 lines)**
- Frontmatter: `name: write`, trigger-word description, `argument-hint: "[brand] [platform]"`, `allowed-tools: [Read, Write, Grep, Glob]`
- Step 1: Brand/platform resolution with Glob discovery, brand verification, unsupported platform handling
- Step 2: Required profile.md load + [PLACEHOLDER: check + conditional samples and best-posts
- Step 3: Three hook paths -- provide own, browse proven hooks + template categories, generate
- Step 4: Topic collection (skipped if collected in Step 3)
- Step 5: Full draft with 7 anti-template rules embedded
- Step 6: Platform formatting delegates to linkedin-guide.md or newsletter-guide.md (one at a time)
- Step 7: Present draft with metrics, iterate, suggest next steps, offer file save

**linkedin-guide.md (44 lines)**
- Sections: Structure, Character and Length Rules, Formatting Conventions, Line Break Strategy, After Generating
- Contains: 210-char "See more" fold constraint; 3,000-char hard limit; 800-char minimum; short 1-3 sentence paragraphs; 4 CTA patterns; no markdown bold/italic rule; hashtag placement; 6-item verification checklist
- Does NOT contain newsletter-specific content (no subject line, no sections with subheadings, no sign-off, no word count)

**newsletter-guide.md (51 lines)**
- Sections: Structure, Length Rules, Formatting Conventions, Tone Differences from LinkedIn, After Generating
- Contains: Subject line (under 60 chars); 7-part structure (subject, hook, intro, body sections, takeaway, CTA, sign-off); 600-1,200 word optimal range; markdown headings and bold supported; personal CTAs ("hit reply"); 6-item verification checklist
- References to LinkedIn are comparison-only (contrast language), no platform cross-contamination

---

### Key Link Verification

| From                        | To                               | Via                                      | Status  | Details                                                                 |
| --------------------------- | -------------------------------- | ---------------------------------------- | ------- | ----------------------------------------------------------------------- |
| SKILL.md                    | `content/brands/{name}/profile.md` | Read in Step 2 (required)              | WIRED   | Line 40: `Read content/brands/{name}/profile.md`                        |
| SKILL.md                    | `content/brands/{name}/samples/*.md` | Glob + Read in Step 2 (conditional)  | WIRED   | Lines 50-52: Glob samples, Read 2-3 if found, degrade gracefully        |
| SKILL.md                    | `content/brands/{name}/best-posts/*.md` | Glob + Read in Step 2 (conditional) | WIRED  | Lines 55-57: Glob best-posts, Read 1-2 if found, continue if not       |
| SKILL.md                    | `content/brands/{name}/proven-hooks/*.md` | Glob + Read in Step 3 Path 2     | WIRED   | Lines 79-81: Glob proven-hooks, show up to 5, degrade gracefully        |
| SKILL.md                    | `content/hooks/templates/*.md`   | Glob in Step 3 Path 2                    | WIRED   | Lines 84-86: Glob templates, read first 10 lines each, degrade gracefully |
| SKILL.md                    | `linkedin-guide.md`              | Read in Step 6 for LinkedIn platform     | WIRED   | Line 166: `Read [linkedin-guide.md](linkedin-guide.md)`                 |
| SKILL.md                    | `newsletter-guide.md`            | Read in Step 6 for newsletter platform   | WIRED   | Line 167: `Read [newsletter-guide.md](newsletter-guide.md)`             |

**Hook skill non-delegation confirmed:** SKILL.md contains zero references to `/draft:hook` as a delegation target. Hook selection is fully inline with three paths.

---

### Requirements Coverage

| Requirement | Description                                          | Status     | Supporting Truths          |
| ----------- | ---------------------------------------------------- | ---------- | -------------------------- |
| SKLL-01     | /draft:write with hook-first flow                    | SATISFIED  | Truths 1, 4, 5             |
| PLAT-01     | LinkedIn post output with proper formatting          | SATISFIED  | Truth 2                    |
| PLAT-02     | Newsletter/email output for direct-to-subscriber     | SATISFIED  | Truth 3                    |

---

### Anti-Patterns Found

| File     | Line | Pattern | Severity | Impact |
| -------- | ---- | ------- | -------- | ------ |
| (none)   | -    | -       | -        | -      |

No stub patterns (TODO, FIXME, placeholder, return null, empty handlers) found in SKILL.md, linkedin-guide.md, or newsletter-guide.md.

The word "placeholder" appears three times in SKILL.md (lines 42-43, 90, 92) but all are functional references: checking brand profiles for `[PLACEHOLDER:` markers and describing template placeholders in hook browsing. These are not stub indicators.

---

### Human Verification Required

None. All success criteria can be verified structurally:

- File existence, line counts, and section presence are confirmed programmatically.
- Key links (profile load, guide delegation, hook paths) are traced to specific lines.
- Anti-template rules are textually present and substantive.
- Platform guide cross-contamination is confirmed absent.

The behavioral quality of the generated output (does it actually sound like the user?) cannot be verified programmatically, but this is not a gap -- it depends on runtime brand profile content, which is out of scope for this phase's structural verification.

---

## Summary

Phase 4 goal is achieved. All five success criteria are satisfied by substantive, wired artifacts:

- SKILL.md (207 lines) is a complete, non-stub 7-step writing workflow that ties together brand profiles, writing samples, best-posts, hook templates, and proven hooks.
- The three hook paths are fully specified with graceful degradation for missing data.
- Seven anti-template rules are embedded at the drafting step, not as a post-hoc pass.
- Platform formatting delegates to supporting files that are loaded selectively (one at a time), never both.
- Both platform guides are substantive, distinctly different in style, and free of cross-contamination.

The /draft:write skill is ready to use. No gaps found.

---

_Verified: 2026-02-26T18:31:28Z_
_Verifier: Claude (gsd-verifier)_
