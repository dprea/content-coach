# Feature Research: Public Distribution Documentation

**Domain:** Claude Code plugin documentation and onboarding for public GitHub distribution
**Researched:** 2026-02-27
**Confidence:** HIGH (Claude Code plugin system is well-documented; README best practices are mature and well-sourced; open-source onboarding patterns are established)

---

## Context

The Coach plugin (v3.1.0) has 11 skills, 1 conversational coaching agent, and a sophisticated coaching-first content creation workflow. It is being prepared for public distribution via a GitHub-hosted plugin marketplace. The current README is 121 lines and has several documented gaps: placeholder URLs, stale skill descriptions, missing skills, no walkthrough of the coaching experience, and no visual elements.

This research answers: what documentation and onboarding features does a public Claude Code plugin need to be credible, installable, and understandable to a first-time user?

---

## Table Stakes (Users Expect These)

Features users assume exist. Missing these means the plugin feels amateur or untrustworthy, and potential users bounce before trying it.

### TS-1: Working Installation Commands

| Aspect | Current State | Required State |
|--------|--------------|----------------|
| Marketplace add command | `[PLACEHOLDER: OWNER/coach-plugin]` | Actual GitHub `owner/repo` path |
| Plugin install command | `coach@content-coach` | Verified working command |
| Version in marketplace.json | `2.0.0` (behind plugin.json `3.1.0`) | Matching current version |
| Prerequisites stated | None listed | Claude Code version requirement (>=1.0.33), no other deps |

**Why Expected:** The official Claude Code plugin docs show installation as a 2-command process. If either command is broken or contains a placeholder, the user's first experience is failure. Every well-regarded plugin README on awesome-claude-code-plugins leads with copy-pasteable install commands.

**Complexity:** LOW -- This is fixing known values, not building anything.

**Confidence:** HIGH -- Official plugin docs at code.claude.com/docs/en/plugins confirm the exact install flow.

---

### TS-2: Accurate Skills Table (Command Reference)

| Aspect | Current State | Required State |
|--------|--------------|----------------|
| Skill count | 10 listed | 11 (missing `/coach:add-proven-hook`) |
| Descriptions | Stale -- use "generate" language | Reflect v2.0+ coaching paradigm |
| Namespace | Shows `/coach:` prefix | Correct -- matches plugin name |
| Arguments | Listed | Correct -- verified against SKILL.md frontmatter |

**Why Expected:** The command reference is the single most-consulted section of any CLI tool's README. Users scan the table to answer "what can this thing do?" If the table is inaccurate, the user either tries a nonexistent command or misunderstands what a command does. The Claude-Command-Suite plugin (148+ commands) succeeded specifically because its README provided a complete indexed reference, even though it lacked walkthroughs.

**Complexity:** LOW -- Read each SKILL.md `description` field and transcribe accurately.

**What descriptions need to change:**
- `/coach:write` -- currently implies generation; should convey section-by-section coaching
- `/coach:hook` -- should mention calibration, browse, and build modes
- `/coach:edit` -- should convey coaching-first critique, not rewriting
- `/coach:idea` -- should mention ideas bank, brain dump, writer's block prompts
- `/coach:add-proven-hook` -- missing entirely, needs to be added

**Confidence:** HIGH -- The SKILL.md files contain canonical descriptions.

---

### TS-3: One-Liner Value Proposition

| Aspect | Current State | Required State |
|--------|--------------|----------------|
| Opening line | 50-word paragraph mixing features and philosophy | Single clear sentence: what this is and who it is for |

**Why Expected:** GitHub renders the first paragraph of a README as the project description in search results and when shared. The Make a README guide emphasizes: "Choose a self-explaining name and open with what the project does." The awesome-claude-code list specifically notes that successful plugins lead with "clear value proposition in opening description (one-line summary)."

**Complexity:** LOW

**Recommendation:** Something like: "A Claude Code plugin that coaches you through content creation -- ideation, writing, editing, and hooks -- across multiple brands. It asks questions and sharpens your thinking instead of generating content for you."

**Confidence:** HIGH

---

### TS-4: plugin.json Metadata Completeness

| Field | Current State | Required State |
|-------|--------------|----------------|
| `name` | "coach" | Correct |
| `version` | "3.1.0" | Correct |
| `description` | Present | Correct |
| `author.name` | "Dustin Rea" | Correct |
| `license` | "MIT" | Correct |
| `keywords` | Present (9 tags) | Correct |
| `homepage` | Missing | Add -- link to README or docs |
| `repository` | Missing | Add -- GitHub repo URL |

**Why Expected:** The official plugin reference at code.claude.com/docs/en/plugins-reference documents `homepage` and `repository` as standard metadata fields. The marketplace UI shows these to users when browsing plugins. Missing them means users cannot find the source or documentation from within Claude Code's plugin manager.

**Complexity:** LOW -- Two fields added to plugin.json.

**Confidence:** HIGH -- Confirmed in official plugin manifest schema.

---

### TS-5: marketplace.json Version Sync

| Aspect | Current State | Required State |
|--------|--------------|----------------|
| Marketplace version | `2.0.0` | Must match plugin.json `3.1.0` or be removed |
| Marketplace name | `content-coach` | Fine as marketplace identifier |
| Plugin source | `./coach` (relative path) | Works for git-based marketplace hosting |

**Why Expected:** The official marketplace docs explicitly warn: "The plugin's plugin.json must declare a different version at each pinned ref or commit. If two refs or commits have the same manifest version, Claude Code treats them as identical and skips the update." A version mismatch between marketplace.json and plugin.json causes confusion about which is authoritative. The official docs also note: "The plugin manifest always wins silently, which can cause the marketplace version to be ignored."

**Complexity:** LOW

**Recommendation:** Remove `version` from marketplace.json plugin entry (let plugin.json be the single source of truth), or keep it synced. The official docs recommend: "For relative-path plugins, set the version in the marketplace entry."

**Confidence:** HIGH -- Directly from official Claude Code marketplace documentation.

---

### TS-6: LICENSE File Present

| Aspect | Current State | Required State |
|--------|--------------|----------------|
| LICENSE file | Referenced in README | Must exist at repo root |
| License type | MIT (stated in plugin.json and README) | Consistent |

**Why Expected:** Every public GitHub repo needs a LICENSE file. The README links to it. If the file doesn't exist, the link is broken on first impression. Make a README lists this as an essential section.

**Complexity:** LOW -- Standard MIT license text file.

**Confidence:** HIGH

---

### TS-7: No Broken Links or Placeholders

| Aspect | Current State | Required State |
|--------|--------------|----------------|
| Placeholder count | 2 (`[PLACEHOLDER: OWNER/coach-plugin]`) | 0 |
| Internal links | LICENSE link untested | All links verified |
| External links | None | N/A |

**Why Expected:** Placeholders signal "this isn't ready for you." They are the documentation equivalent of a 404 page. Even one placeholder in a README tells a prospective user the author didn't finish their work.

**Complexity:** LOW

**Confidence:** HIGH

---

## Differentiators (What Makes Documentation Stand Out)

Features that separate a credible plugin README from a great one. These are not required for launch, but they dramatically improve adoption and reduce support burden.

### DF-1: Example Session Walkthrough

**Value Proposition:** Show, don't tell. The biggest gap in the current README is that a reader cannot understand what the coaching experience FEELS like. The README describes features ("hook-first writing," "voice calibration") but never shows the back-and-forth interaction.

**What it looks like:**

A "What a Session Looks Like" section with a condensed transcript showing 6-8 turns of a typical `/coach:write` session. Not the full session -- an edited highlight reel that shows:
1. The coach asking about intent ("What emotion do you want this post to evoke?")
2. The author writing a hook and getting calibration feedback ("This hook reads as Level 3 controversy, driven by curiosity...")
3. The coach providing a phrase-level suggestion (not a rewrite)
4. The author accepting and moving to the body

**Why this matters:** The mchowning/claude-code-plugins README succeeded specifically because it included a practical "Workflow Example" section showing step-by-step usage. The CLI Interface Guidelines (clig.dev) emphasize: "Lead with examples. Users tend to use examples over other forms of documentation, so show them first." For a coaching plugin, the example IS the product -- users need to see the conversational dynamic to understand why this is different from "just use ChatGPT."

**Complexity:** MEDIUM -- Requires running an actual session, editing it down to ~30-40 lines that tell a clear story, and formatting it as a code block or collapsible section.

**Confidence:** HIGH -- Pattern validated across multiple sources: awesome-readme examples, CLI guidelines, and successful Claude Code plugin READMEs.

---

### DF-2: "What Makes This Different" Section

**Value Proposition:** Explicitly address the question every user asks: "Why wouldn't I just use ChatGPT / Jasper / copy.ai?" The coaching-first philosophy is the plugin's core differentiator, but the current README never articulates it directly.

**What it looks like:**

A brief section (5-8 lines) that states the philosophy:
- This plugin asks questions; it does not generate drafts
- The author writes every word; the coach evaluates and suggests
- Hook calibration tells you WHAT your hook does, not what it should be
- Voice calibration improves over time as you add samples and best posts
- Anti-AI-ism guardrails flag phrases that read as AI-generated

**Why this matters:** The best plugin READMEs in the awesome-claude-code list include "clear value proposition." For a tool in a crowded category (AI writing), the value proposition IS the differentiation. Without this section, the README reads like another AI content generator with a CLI interface.

**Complexity:** LOW -- This is copywriting, not engineering.

**Confidence:** HIGH

---

### DF-3: Getting Started Walkthrough (Beyond Quick Start)

**Value Proposition:** Bridge the gap between "I installed it" and "I'm getting value from it." The current Quick Start ends at `/coach:write my-brand linkedin` -- which drops the user into a multi-step coaching flow with no preparation.

**What it looks like:**

A "Getting Started" guide that walks through the first 15 minutes:

1. **Set up your content directory** (`/coach:setup`) -- what gets created and why
2. **Create your first brand** (`/coach:new-brand`) -- what to put in the brand profile, why golden sentences matter
3. **Add a writing sample** (`/coach:add-sample`) -- why the coach needs your real writing to calibrate voice
4. **Start a coaching session** (`/coach:write`) -- what to expect (questions, not a draft)
5. **Explore ideas** (`/coach:idea`) -- how the ideas bank works

This is the "tutorial" layer that Make a README describes: the README as "a combo of a tutorial, a sales pitch, and onboarding guide -- all in one."

**Complexity:** MEDIUM -- Requires walking through the actual flow and writing clear, concise instructions at each step.

**Recommendation:** This could be in the README (as an expandable/collapsible section) or as a separate GETTING_STARTED.md linked from the README. Given README length concerns, a linked guide is cleaner.

**Confidence:** HIGH -- Every well-documented CLI tool (Heroku CLI, AWS CLI, oclif) includes a getting-started guide beyond basic installation.

---

### DF-4: Visual Elements (Screenshot or GIF)

**Value Proposition:** A single screenshot or GIF of the coaching interaction in a terminal shows more than 500 words of description. GitHub renders images inline in READMEs. The awesome-readme curation specifically calls out "visuals help users quickly understand what your project looks like and how it works."

**What it looks like:**

Option A: A terminal screenshot showing 3-4 turns of a coaching session (hook calibration feedback is visually distinctive)
Option B: A short GIF (~5-10 seconds) showing the flow from command invocation to first coaching response
Option C: An ASCII/text-based "session preview" in a code block (least effort, still effective)

**Why this matters:** The Rebilly/redoc README (cited as a top example in awesome-readme) includes GIF animations of key features. The Claude Code Plugins README on the awesome list notes that the best-regarded plugins have "polished UI." For a terminal-based tool, a terminal screenshot IS the UI.

**Complexity:** LOW (screenshot) to MEDIUM (GIF). GitHub caps GIFs at 10MB.

**Recommendation:** Start with a static screenshot of the most visually impressive moment (hook calibration feedback with controversy gauge). Add a GIF later if adoption warrants it.

**Confidence:** HIGH -- Well-established pattern.

---

### DF-5: Architecture Quick Reference

**Value Proposition:** Help users understand the storage model at a glance. The current README has a "Content Directory" section, but it mixes plugin-bundled content with user content. A clear visual separation helps users understand what they own vs. what the plugin provides.

**What it looks like:**

A concise diagram or table:

```
Plugin code (auto-updated):
  .claude/plugins/coach/
  +-- skills/          # 11 coaching skills
  +-- agents/          # conversational coach
  +-- content/         # hook templates, frameworks, playbooks, coaching guides

Your content (yours forever):
  content/
  +-- brands/          # brand profiles, samples, best posts, hooks, drafts, ideas
  +-- hooks/templates/ # your custom hook templates (override plugin defaults)
  +-- frameworks/      # your custom frameworks (override plugin defaults)
```

**Why this matters:** The separation of "plugin code" from "user data" is a genuine architectural strength of this plugin. Making it visually obvious reassures users that their content is safe from plugin updates. This is a trust-building documentation pattern.

**Complexity:** LOW -- The information already exists in the README; this is restructuring it for clarity.

**Confidence:** HIGH

---

### DF-6: Skill Reference Cards (Expandable)

**Value Proposition:** For users who want to understand what a skill does before running it, provide a brief (3-5 line) description of each skill's coaching flow. Not a full manual -- a reference card that answers "what will happen when I run this?"

**What it looks like:**

For each of the 11 skills, a brief expandable section or a linked reference:

```
/coach:write [brand] [platform]
  Section-by-section writing coach. You write the hook, body, and CTA.
  The coach evaluates each section with calibration feedback and
  phrase-level suggestions. Drafts auto-save and resume across sessions.
```

**Why this matters:** The Claude-Command-Suite README's primary strength was its comprehensive command index. Its primary weakness was that each command was only a one-liner with no indication of what happens after invocation. A 3-5 line reference card bridges "what is this?" and "the full SKILL.md documentation."

**Complexity:** MEDIUM -- 11 skills, each needing a carefully written 3-5 line summary.

**Recommendation:** Could be implemented as expandable `<details>` blocks in the README, or as a separate COMMANDS.md reference linked from the main README.

**Confidence:** HIGH

---

### DF-7: Coaching Agent Documentation

**Value Proposition:** The conversational coaching agent (`/agents coach`) is arguably the plugin's most distinctive feature -- a purpose-built agent that defaults to asking questions, never generates unsolicited content, and bridges to structured skills when the author is ready. The current README does not mention it at all.

**What it looks like:**

A brief section explaining:
- The coach agent is available alongside skills for unstructured creative conversations
- It asks questions to draw out ideas, never generates content
- It recognizes when an idea is forming and offers to save it to the ideas bank
- It suggests the right skill when the author is ready to act

**Complexity:** LOW -- 4-6 lines of description.

**Confidence:** HIGH

---

## Anti-Features (Documentation Patterns to Avoid)

Patterns that seem helpful but actively hurt the README's effectiveness.

### AF-1: Exhaustive Skill Documentation in the README

**What to avoid:** Embedding the full SKILL.md content for all 11 skills in the README.

**Why it seems good:** "Comprehensive documentation!" Users can see everything without navigating files.

**Why it hurts:** The README becomes 2,000+ lines. Users bounce. The CLI Guidelines warn: "Signal-to-noise ratio is crucial. The more irrelevant output you produce, the longer it'll take the user to figure out what they did wrong." GitHub README rendering degrades with very long files. And the SKILL.md files are the canonical source -- duplicating them in the README creates a maintenance burden where changes must be made in two places.

**What to do instead:** Skills table with 1-line descriptions (TS-2), optional reference cards (DF-6), and link to the `skills/` directory for full documentation. Let users who want depth navigate to the source.

---

### AF-2: Marketing Language and Buzzwords

**What to avoid:** "Revolutionize your content workflow!" "Unlock your authentic voice!" "Game-changing AI coaching!"

**Why it seems good:** Marketing copy in other contexts drives engagement.

**Why it hurts:** Developer README audiences are allergic to marketing language. The awesome-claude-code analysis specifically noted that the best-regarded plugins use "practical functionality with transparent documentation rather than elaborate marketing language." Furthermore, the plugin itself has anti-AI-ism guardrails that flag words like "game-changer," "unlock," "leverage," and "revolutionize" -- using them in the README would be ironic.

**What to do instead:** State what the plugin does in plain language. Let the example session (DF-1) sell the experience.

---

### AF-3: Badges Without Substance

**What to avoid:** Loading the README header with badges (build status, code coverage, etc.) that are not meaningful for a Claude Code plugin.

**Why it seems good:** Badges signal project quality on GitHub.

**Why it hurts:** Claude Code plugins are markdown-based -- there is no build pipeline, no test coverage, no CI/CD. Fake or meaningless badges (like a static "build passing" badge) signal cargo-culting rather than quality. The awesome-readme guide notes badges should "convey project metadata" -- if there is no metadata to convey, skip them.

**What to do instead:** If badges are used, limit to meaningful ones: license badge, Claude Code version compatibility, and version number. Skip build/test/coverage badges unless there is actual CI.

---

### AF-4: Separate Wiki or Docs Site for a v1 Launch

**What to avoid:** Building a full documentation website (Mintlify, GitBook, Docusaurus) before the plugin has any users.

**Why it seems good:** "Professional documentation!"

**Why it hurts:** Documentation sites need maintenance. For a plugin with 0-100 users, a well-written README + optional GETTING_STARTED.md is sufficient. The Make a README guide notes: "too long is better than too short" for a README, and separate docs sites are warranted only when the README becomes unmanageable. At 11 skills, the README is not unmanageable.

**What to do instead:** Invest in README quality. Add a docs site when user questions reveal that the README is insufficient (a signal, not a guess).

---

### AF-5: Auto-Generated Documentation

**What to avoid:** Using a README generator tool to produce the documentation.

**Why it seems good:** Fast, covers all sections, consistent formatting.

**Why it hurts:** The plugin's entire philosophy is anti-AI-slop. Auto-generated documentation reads as generic and contradicts the brand. The README for a coaching plugin that fights AI-generated content should itself be carefully authored, opinionated, and voice-consistent.

**What to do instead:** Write the README by hand. Use the plugin's own voice principles: specific over abstract, no AI-tell phrases, write for one reader.

---

## Feature Dependencies

```
[TS-7: No Placeholders]
    +--requires--> [GitHub repo URL decided]
    +--blocks--> [TS-1: Working Install Commands]
    +--blocks--> [TS-4: plugin.json Completeness]

[TS-1: Working Install Commands]
    +--requires--> [TS-5: marketplace.json Version Sync]
    +--requires--> [TS-7: No Placeholders]

[TS-2: Accurate Skills Table]
    +--independent (can be done first)

[TS-3: One-Liner Value Prop]
    +--independent (can be done first)

[DF-1: Example Session]
    +--requires--> [TS-2: Accurate Skills Table] (skills must be correctly described before demonstrating)
    +--enhanced-by--> [DF-2: What Makes This Different] (philosophy context helps reader interpret the example)

[DF-3: Getting Started Guide]
    +--requires--> [TS-1: Working Install Commands] (guide starts with installation)
    +--requires--> [TS-2: Accurate Skills Table] (guide references specific skills)

[DF-4: Visual Elements]
    +--requires--> [TS-2: Accurate Skills Table] (screenshot should show current behavior)
    +--enhanced-by--> [DF-1: Example Session] (screenshot could illustrate the example)

[DF-6: Skill Reference Cards]
    +--requires--> [TS-2: Accurate Skills Table]
    +--enhanced-by--> [DF-7: Coaching Agent Docs]

[TS-6: LICENSE File]
    +--independent (can be done first)
```

### Dependency Notes

- **TS-7 blocks TS-1 and TS-4:** The GitHub repo URL must be decided before install commands and metadata can be finalized.
- **TS-2 is a foundation:** Almost everything else references the skills table for accuracy.
- **DF-1 is the highest-value differentiator** but depends on accurate skill descriptions to avoid showing outdated behavior.
- **DF-3 depends on TS-1:** A getting-started guide that starts with broken install commands is worse than no guide.

---

## MVP Definition

### Launch With (v1 -- Minimum for Public Distribution)

These are required before making the repo public.

- [ ] **TS-1: Working installation commands** -- Without this, nobody can install the plugin
- [ ] **TS-2: Accurate skills table** -- Without this, nobody knows what the plugin does
- [ ] **TS-3: One-liner value proposition** -- Without this, nobody knows what the plugin IS
- [ ] **TS-4: plugin.json completeness** -- `homepage` and `repository` fields for discoverability
- [ ] **TS-5: marketplace.json version sync** -- Prevents update confusion
- [ ] **TS-6: LICENSE file** -- Legal requirement for open source
- [ ] **TS-7: No placeholders** -- Professionalism baseline
- [ ] **DF-2: "What Makes This Different" section** -- Without this, the plugin is indistinguishable from AI content generators
- [ ] **DF-7: Coaching agent documentation** -- The agent is a primary feature; omitting it hides the plugin's most distinctive capability

### Add After Validation (v1.x)

Features to add once the plugin is public and getting initial users.

- [ ] **DF-1: Example session walkthrough** -- Highest-value differentiator, but requires editorial effort to do well
- [ ] **DF-3: Getting started guide** -- Important for reducing "installed but confused" drop-off
- [ ] **DF-5: Architecture quick reference** -- Restructure existing content for clarity
- [ ] **DF-6: Skill reference cards** -- Add as users ask "what does X do?"

### Future Consideration (v2+)

Features to add when user base and feedback warrant them.

- [ ] **DF-4: Visual elements (screenshot/GIF)** -- High impact but requires the coaching flow to be stable
- [ ] **Separate GETTING_STARTED.md** -- When README length becomes unwieldy
- [ ] **Video walkthrough** -- When the user base is large enough to justify production effort
- [ ] **Submission to official Anthropic marketplace** -- When quality standards are met

---

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| TS-1: Working install commands | CRITICAL | LOW | P0 |
| TS-2: Accurate skills table | CRITICAL | LOW | P0 |
| TS-3: One-liner value proposition | HIGH | LOW | P0 |
| TS-4: plugin.json completeness | MEDIUM | LOW | P0 |
| TS-5: marketplace.json version sync | MEDIUM | LOW | P0 |
| TS-6: LICENSE file | HIGH | LOW | P0 |
| TS-7: No placeholders | CRITICAL | LOW | P0 |
| DF-2: What Makes This Different | HIGH | LOW | P1 |
| DF-7: Coaching agent docs | HIGH | LOW | P1 |
| DF-1: Example session walkthrough | HIGH | MEDIUM | P2 |
| DF-3: Getting started guide | HIGH | MEDIUM | P2 |
| DF-5: Architecture quick reference | MEDIUM | LOW | P2 |
| DF-6: Skill reference cards | MEDIUM | MEDIUM | P2 |
| DF-4: Visual elements | MEDIUM | MEDIUM | P3 |

**Priority key:**
- P0: Must fix before making repo public (all are LOW cost -- just do them)
- P1: Should include in the launch README (coaching philosophy is the product)
- P2: Add in the first week after launch
- P3: Add when feedback indicates need

---

## Competitor Feature Analysis (Documentation Patterns)

| Documentation Feature | Claude-Command-Suite | mchowning/claude-code-plugins | Trail of Bits Security Skills | Coach Plugin (Current) | Coach Plugin (Target) |
|----------------------|---------------------|------------------------------|-------------------------------|----------------------|---------------------|
| Install commands | Copy-pasteable | Copy-pasteable | Copy-pasteable | Broken (placeholder) | Copy-pasteable |
| Command reference | Exhaustive (148+ commands) | Comprehensive | Comprehensive | Incomplete (10/11) | Complete (11/11) |
| Example walkthrough | None | Yes (workflow example) | None | None | Yes (session transcript) |
| Value proposition | Implicit | Clear opening | Clear opening | Buried | One-liner + philosophy section |
| Visual elements | None | None | None | None | Screenshot (planned) |
| Architecture docs | File structure shown | Design philosophy section | None | Content directory tree | Restructured with plugin/user separation |
| Getting started guide | Quick start only | Step-by-step | Quick start only | Quick start only | Separate guide (planned) |
| Philosophy/approach | None | Usage philosophy section | None | Partial (How It Works) | Dedicated section |

**Key insight from competitor analysis:** The mchowning/claude-code-plugins README is the closest model -- it includes a philosophy section, workflow examples, and graduated complexity from quick start to detailed usage. The Claude-Command-Suite is the anti-model -- exhaustive indexing but no practical guidance. The Coach plugin should follow the mchowning pattern: philosophy + examples + reference, not just reference.

---

## Specific README Structure Recommendation

Based on all research, the recommended README structure for launch:

```
1. Title + One-liner (TS-3)
2. What Makes This Different (DF-2) -- 5-8 lines, coaching philosophy
3. Quick Start (TS-1) -- install + first commands, 5 steps
4. Skills (TS-2) -- complete table, 11 commands with accurate descriptions
5. Coaching Agent (DF-7) -- brief description of conversational mode
6. How It Works (existing, refined)
   - Storage Model (DF-5 restructured)
   - Voice Calibration (existing, verified accurate)
   - Dual-Search (existing)
7. Content Directory (existing)
8. Supported Platforms (existing)
9. License (TS-6)
```

Target length: 150-200 lines. Current is 121 lines with gaps. Adding DF-2, DF-7, and fixing TS-1/TS-2 will expand it modestly. The goal is a README that can be read in 3 minutes and leaves the user confident enough to install.

---

## Sources

### Claude Code Plugin System
- [Create plugins -- Claude Code Docs](https://code.claude.com/docs/en/plugins) -- Official plugin creation guide, plugin.json schema, directory structure [HIGH confidence]
- [Create and distribute a plugin marketplace -- Claude Code Docs](https://code.claude.com/docs/en/plugin-marketplaces) -- Marketplace requirements, version resolution, distribution patterns [HIGH confidence]
- [Discover and install plugins -- Claude Code Docs](https://code.claude.com/docs/en/discover-plugins) -- User-facing install experience, plugin manager UI [HIGH confidence]
- [anthropics/claude-code plugins README](https://github.com/anthropics/claude-code/blob/main/plugins/README.md) -- Official example plugins and conventions [HIGH confidence]

### Claude Code Plugin Ecosystem
- [awesome-claude-code-plugins](https://github.com/ccplugins/awesome-claude-code-plugins) -- Curated plugin list, category taxonomy, documentation patterns [MEDIUM confidence]
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) -- Plugin categories, quality signals, documentation conventions [MEDIUM confidence]
- [Claude-Command-Suite](https://github.com/qdhenry/Claude-Command-Suite) -- Example of exhaustive command indexing (148+ commands) [MEDIUM confidence]
- [mchowning/claude-code-plugins](https://github.com/mchowning/claude-code-plugins) -- Example of philosophy + workflow + reference documentation pattern [MEDIUM confidence]

### README Best Practices
- [Make a README](https://www.makeareadme.com/) -- Essential sections, patterns, anti-patterns [HIGH confidence]
- [awesome-readme](https://github.com/matiassingers/awesome-readme) -- Curated README examples, visual element patterns [MEDIUM confidence]
- [Command Line Interface Guidelines](https://clig.dev/) -- Help text, progressive disclosure, first-run experience, "lead with examples" [HIGH confidence]
- [GitHub community discussion on README best practices](https://github.com/orgs/community/discussions/164366) -- GIF usage, screenshot patterns, onboarding as README function [MEDIUM confidence]

---
*Feature research for: Public Distribution Documentation*
*Researched: 2026-02-27*
