---
phase: 08-ideation-and-strategy
verified: 2026-02-26T18:50:29Z
status: passed
score: 11/11 must-haves verified
re_verification: false
human_verification:
  - test: "Invoke /draft:idea agency and type '1' for Generate Ideas"
    expected: "Claude loads agency profile, checks for best-posts and proven hooks via Glob, asks about focus area, then generates 5-7 ideas each with title, content pillar, hook suggestion, funnel stage, platform, and why"
    why_human: "Runtime skill execution and multi-step mode behavior cannot be verified by filesystem checks alone"
  - test: "Invoke /draft:idea agency, select Mode 2, paste a short transcript paragraph"
    expected: "Claude extracts pain points, quotes, and themes from the transcript, produces 5-10 ideas with source quotes preserved and funnel stage tags"
    why_human: "Transcript processing is runtime AI behavior; cannot verify extraction quality programmatically"
  - test: "Invoke /draft:idea agency, select Mode 3 (Check funnel mix)"
    expected: "Claude uses Glob to scan samples/ and best-posts/ directories, reads funnel-taxonomy.md, and presents the TOFU/MOFU/BOFU distribution table with gap analysis (even if all files are untagged)"
    why_human: "Glob + frontmatter scanning behavior is runtime-dependent"
  - test: "Invoke /draft:idea agency, select Mode 4 (Repurpose), paste a short LinkedIn post"
    expected: "Claude reads repurpose-map.md, asks for target platform, and produces a full adapted draft -- not just reformatted text"
    why_human: "Content quality and 'native feel' of repurposed content requires human judgment"
---

# Phase 8: Ideation and Strategy Verification Report

**Phase Goal:** User can generate content ideas from multiple sources, mine transcripts for themes, tag content by funnel stage, and repurpose across platforms
**Verified:** 2026-02-26T18:50:29Z
**Status:** passed
**Re-verification:** No -- initial verification

## Goal Achievement

### Observable Truths

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | content/manifest.md Brand Profile Schema includes a required Content Pillars section | VERIFIED | Line 42: `- **Content Pillars** -- 3-5 core themes that anchor all content for this brand (used by ideation skill)` in Required Sections list |
| 2 | content/manifest.md Writing Sample and Best-Post schemas include optional funnel_stage field | VERIFIED | Line 56: `funnel_stage: string  # tofu | mofu | bofu (optional -- added in Phase 8)` in Writing Sample schema; Line 75: same in Best-Post schema; backward compatibility note present |
| 3 | All 3 brand profiles have a Content Pillars section with placeholders between ICP and Platform Preferences | VERIFIED | agency: lines 58-64, personal: lines 60-66, freelance-dev: lines 58-64; all show ICP -> Content Pillars -> Platform Preferences ordering |
| 4 | funnel-taxonomy.md exists with TOFU/MOFU/BOFU definitions, tagging criteria, and 40/40/20 mix | VERIFIED | 30-line file with Stages table (TOFU/MOFU/BOFU), Tagging Criteria section, and Recommended Mix table with 40%/40%/20% targets |
| 5 | repurpose-map.md exists with at least 4 platform transformation rules | VERIFIED | 30-line file with 4 source-to-target combinations: LinkedIn to Newsletter, Newsletter to LinkedIn, LinkedIn to Twitter thread, Best-post to New angle |
| 6 | /draft:idea SKILL.md presents 4 ideation modes and routes to full implementations | VERIFIED | 247-line SKILL.md with Steps 1-3 (brand resolution, profile load, mode selection) and Modes 1-4 each with complete sub-sections |
| 7 | Mode 1 draws on best-posts, proven hooks, hook templates, and knowledge base frameworks | VERIFIED | Lines 58-64 in SKILL.md: conditional Glob checks for best-posts, proven-hooks, hook templates, and frameworks directories with graceful degradation |
| 8 | Mode 2 extracts 6 content theme categories from pasted transcripts with source quotes | VERIFIED | Lines 114-130: pain points, quotable moments, recurring themes, stories/anecdotes, questions asked, counterintuitive insights; source quote field in idea output (line 138) |
| 9 | Mode 3 scans funnel_stage frontmatter and presents TOFU/MOFU/BOFU distribution table | VERIFIED | Lines 153-198: reads funnel-taxonomy.md, Globs samples and best-posts, aggregates by stage, presents table with Count/Percentage/Target/Status columns |
| 10 | Mode 4 reads repurpose-map.md and produces full adapted drafts | VERIFIED | Lines 202-247: reads repurpose-map.md, identifies source platform, applies transformation rules, explicit "CRITICAL: This is not reformatting" instruction |
| 11 | /draft:idea handles graceful degradation for missing pillars, empty library, and no frameworks | VERIFIED | Lines 34-36 (missing pillars), lines 64 (no frameworks), lines 169-171 (empty content library) -- each has specific fallback message and alternate path |

**Score:** 11/11 truths verified

### Required Artifacts

| Artifact | Expected | Status | Details |
|----------|----------|--------|---------|
| `content/manifest.md` | Schema with Content Pillars + funnel_stage | VERIFIED | 152 lines; Content Pillars in required sections at line 42; funnel_stage in Writing Sample schema at line 56; funnel_stage in Best-Post schema at line 75 |
| `content/brands/agency/profile.md` | Content Pillars section between ICP and Platform Preferences | VERIFIED | 84 lines; ICP at line 43, Content Pillars at line 58, Platform Preferences at line 66 -- correct ordering |
| `content/brands/personal/profile.md` | Content Pillars section between ICP and Platform Preferences | VERIFIED | 86 lines; ICP at line 45, Content Pillars at line 60, Platform Preferences at line 68 -- correct ordering |
| `content/brands/freelance-dev/profile.md` | Content Pillars section between ICP and Platform Preferences | VERIFIED | 84 lines; ICP at line 43, Content Pillars at line 58, Platform Preferences at line 66 -- correct ordering |
| `.claude/plugins/draft/skills/idea/SKILL.md` | Full 4-mode ideation workflow, not a stub | VERIFIED | 247 lines; valid frontmatter (name: idea, allowed-tools: Read/Glob/Grep); brand resolution in Step 1; profile loading in Step 2; 4-mode menu in Step 3; full Mode 1-4 implementations |
| `.claude/plugins/draft/skills/idea/funnel-taxonomy.md` | TOFU/MOFU/BOFU reference file, no frontmatter | VERIFIED | 30 lines; starts with `# Funnel Stage Taxonomy` (no YAML frontmatter); Stages table, Tagging Criteria, Recommended Mix table all present |
| `.claude/plugins/draft/skills/idea/repurpose-map.md` | Platform transformation reference file, no frontmatter | VERIFIED | 30 lines; starts with `# Content Repurposing Map` (no YAML frontmatter); Transformation Rules table with 4 entries, Repurposing Principles, Quick Reference section |

### Key Link Verification

| From | To | Via | Status | Details |
|------|-----|-----|--------|---------|
| `SKILL.md` | `content/brands/{name}/profile.md` | Step 2 Read instruction | WIRED | Line 26: `Read the brand profile: \`content/brands/{name}/profile.md\``; Lines 29-32: explicit extraction of Content Pillars, ICP, Platform Preferences, Voice |
| `SKILL.md` | `funnel-taxonomy.md` | Mode 3 read instruction | WIRED | Line 157: `Read the funnel taxonomy supporting file: \`.claude/plugins/draft/skills/idea/funnel-taxonomy.md\``; Line 195: references guidance from the file in gap analysis |
| `SKILL.md` | `repurpose-map.md` | Mode 4 read instruction | WIRED | Line 226: `Read the repurpose map: \`.claude/plugins/draft/skills/idea/repurpose-map.md\``; transformation rules applied in generate adapted content step |
| `SKILL.md` | `content/brands/{name}/best-posts/*.md` | Mode 1 conditional Glob | WIRED | Line 58: `Glob \`content/brands/{name}/best-posts/*.md\`` with read and extraction instructions |
| `SKILL.md` | `content/brands/{name}/proven-hooks/*.md` | Mode 1 conditional Glob | WIRED | Line 60: `Glob \`content/brands/{name}/proven-hooks/*.md\`` with read and extraction instructions |
| `SKILL.md` | `content/hooks/templates/*.md` | Mode 1 conditional Glob | WIRED | Line 62: `Glob \`content/hooks/templates/*.md\`` with read instruction for hook frameworks |
| `SKILL.md` | `content/frameworks/**/*.md` | Mode 1 conditional Glob | WIRED | Line 64: `Glob \`content/frameworks/**/*.md\`` with graceful degradation if empty |
| `content/manifest.md` | `content/brands/*/profile.md` | Content Pillars as required section | WIRED | Line 42 in manifest defines Content Pillars as required; all 3 profiles have the section |
| `content/manifest.md` | `content/brands/*/samples/*.md` | funnel_stage optional field | WIRED | Line 56-59 in manifest defines optional funnel_stage; files are valid with or without it |
| `CLAUDE.md` | `SKILL.md` | /draft:idea command routes to idea skill | WIRED | CLAUDE.md line 24: `/draft:idea [brand]`; SKILL.md frontmatter `name: idea`; skill lives at `.claude/plugins/draft/skills/idea/SKILL.md` matching plugin directory convention |

### Requirements Coverage

| Requirement | Status | Supporting Evidence |
|-------------|--------|---------------------|
| SKLL-04: /draft:idea generates content ideas based on brand, content pillars, and funnel stage | SATISFIED | SKILL.md Mode 1 loads brand profile + Content Pillars, generates 5-7 ideas each tagged with funnel stage; diversity requirements enforce 2+ stages represented |
| SKLL-05: /draft:idea transcript mining -- process call transcripts to extract content ideas and themes | SATISFIED | SKILL.md Mode 2 accepts pasted transcripts, extracts 6 structured categories, generates 5-10 ideas with source quotes and funnel tags |
| COCH-03: TOFU/MOFU/BOFU tagging -- tag posts by funnel stage, track content mix balance, optimize | SATISFIED | funnel_stage field added to manifest schemas; Mode 3 scans frontmatter, presents distribution table, identifies gaps vs 40/40/20 target, offers stage-targeted idea generation |
| COCH-04: Content repurposing -- take one piece and reshape for other platforms/formats | SATISFIED | SKILL.md Mode 4 accepts source content, reads repurpose-map.md for transformation rules, produces full adapted draft (not outline) with explicit anti-reformatting instruction |

### Anti-Patterns Found

| File | Line | Pattern | Severity | Impact |
|------|------|---------|----------|--------|
| None | -- | No stubs, TODOs, empty returns, or placeholder content found in any phase 8 files | -- | -- |

**Note on brand profile Content Pillars:** All three profiles contain `[PLACEHOLDER: Pillar name]` entries. This is intentional design -- the section structure is created correctly, and the user is expected to fill in their actual content pillars. The SKILL.md explicitly handles this state (lines 34-36) by detecting placeholder content and offering to proceed with ICP-based ideation while suggesting `/draft:edit-brand`. This is not an anti-pattern; it is correct behavior.

### Human Verification Required

#### 1. Mode 1 End-to-End Idea Generation

**Test:** Invoke `/draft:idea agency` and select option 1 (Generate content ideas)
**Expected:** Claude loads the agency profile, discovers enrichment sources via Glob, asks about focus area, then outputs 5-7 ideas each with: idea title, content pillar (or ICP pain point since pillars are placeholder), hook suggestion with named framework, funnel stage (TOFU/MOFU/BOFU), platform, and "why this idea" rationale
**Why human:** Multi-step runtime behavior including Glob discovery and contextual idea generation quality cannot be verified by static analysis

#### 2. Mode 2 Transcript Mining

**Test:** Invoke `/draft:idea agency`, select option 2 (Mine a transcript), paste 3-5 sentences of simulated call transcript content
**Expected:** Claude identifies pain points, quotable moments, or recurring themes from the pasted text; produces 3+ content ideas with source quotes from the transcript; tags each with funnel stage and platform
**Why human:** Extraction accuracy and source quote tracing require runtime AI behavior

#### 3. Mode 3 Funnel Mix Analysis

**Test:** Invoke `/draft:idea agency` and select option 3 (Check funnel mix)
**Expected:** Claude reads funnel-taxonomy.md, Globs samples/ and best-posts/ directories, reports "no tagged files found" or shows actual distribution, presents the Count/Percentage/Target/Status table, identifies the biggest gap, and offers to generate stage-targeted ideas
**Why human:** Glob scanning and table rendering are runtime behaviors; graceful degradation path needs human confirmation

#### 4. Mode 4 Content Repurposing

**Test:** Invoke `/draft:idea agency`, select option 4 (Repurpose content), paste a short LinkedIn-style post (3-4 short paragraphs)
**Expected:** Claude identifies the source as LinkedIn, asks for target platform, reads repurpose-map.md, then produces a substantively different adapted draft for the chosen target (e.g., newsletter with added depth and subject line -- not just the same text with headings)
**Why human:** "Native feel" and transformation quality require human judgment; cannot assert content quality via grep

## Summary

Phase 8 goal is fully achieved at the structural level. All 11 must-have truths are verified:

**Plan 01 (Schema Extensions):** The manifest schema correctly documents Content Pillars as a required brand profile section and funnel_stage as an optional field in both Writing Sample and Best-Post schemas. All three brand profiles have the Content Pillars placeholder section in the correct position (after ICP, before Platform Preferences). The funnel-taxonomy.md and repurpose-map.md reference files exist as clean plain-markdown knowledge documents with no frontmatter, ready for the skill to consume.

**Plan 02 (Idea Skill):** The SKILL.md was fully rewritten from an 18-line stub to a 247-line complete 4-mode workflow. Every mode is substantively implemented -- not outlined or stubbed. Mode 1 has conditional enrichment loading from best-posts, proven hooks, hook templates, and frameworks. Mode 2 has the 6-category extraction framework with source quote preservation. Mode 3 scans actual content files via Glob and reads the taxonomy file. Mode 4 reads the repurpose map and produces full adapted drafts. All key links between the SKILL.md and its supporting files are present and explicit.

The four ROADMAP success criteria (generate ideas, mine transcripts, track funnel mix, repurpose content) all have complete infrastructure supporting them. The 4 human verification items listed above are for runtime confirmation, not structural gaps.

---

_Verified: 2026-02-26T18:50:29Z_
_Verifier: Claude (gsd-verifier)_
