# Architecture Research: Milestone 2 -- Coaching Experience

**Domain:** Claude Code content coaching plugin -- coaching-mode feature integration
**Researched:** 2026-02-27
**Confidence:** HIGH
**Builds on:** Milestone 1 architecture research (2026-02-26)

## Executive Summary

Milestone 2 adds coaching-mode behavior and persistent data structures to an existing 11-skill Claude Code plugin. The core architectural challenge is not building new skills from scratch -- it is reworking four existing SKILL.md files (write, edit, hook, idea) from generation-first to coaching-first, while adding three new data stores (ideas bank, saved drafts, brain dumps) and two new skill capabilities (engagement coaching, hook calibration) that must integrate seamlessly with the existing filesystem layout and skill-to-skill flow.

The architecture strategy is: **extend, don't replace**. New coaching behaviors modify existing SKILL.md workflows. New persistent data gets new directories under `content/brands/{name}/`. New standalone capabilities (brain dump parsing, engagement coaching) become supporting files or inline workflow additions rather than new top-level skills where possible.

## Current Architecture Snapshot

```
.claude/plugins/coach/
  .claude-plugin/plugin.json
  content/                            <-- plugin-bundled read-only content
    hooks/templates/*.md              <-- 8 hook template categories
    frameworks/formulas/*.md          <-- 10 copywriting framework cards
    frameworks/playbooks/*.md         <-- 2 platform playbooks
  skills/                             <-- 11 skill directories
    write/   SKILL.md + 2 guides     <-- REWRITE target
    edit/    SKILL.md + 1 rubric     <-- REWRITE target
    hook/    SKILL.md                <-- MODIFY target
    idea/    SKILL.md + 2 refs      <-- REWRITE target
    new-brand/    SKILL.md           <-- no change
    edit-brand/   SKILL.md           <-- no change
    list-brands/  SKILL.md           <-- no change
    add-sample/   SKILL.md           <-- no change
    add-best-post/ SKILL.md          <-- no change
    add-proven-hook/ SKILL.md        <-- no change
    setup/   SKILL.md                <-- MODIFY (add new dirs to bootstrap)

content/                              <-- user data (project-local)
  brands/{name}/
    profile.md
    samples/*.md
    best-posts/*.md
    proven-hooks/*.md
  hooks/templates/*.md                <-- user extensions
  frameworks/**/*.md                  <-- user extensions
```

## Milestone 2 Architecture Changes

### New Directory Structure

Three new directories per brand, plus one shared directory:

```
content/
  brands/{name}/
    profile.md                        <-- existing, no change
    samples/*.md                      <-- existing, no change
    best-posts/*.md                   <-- existing, no change
    proven-hooks/*.md                 <-- existing, no change
    ideas/                            <-- NEW: ideas bank
      {slug}.md                       <-- one file per idea stub
    drafts/                           <-- FORMALIZE: saved drafts
      {slug}.md                       <-- one file per WIP draft
    brain-dumps/                      <-- NEW: brain dump raw input + splits
      {slug}.md                       <-- one file per brain dump session
```

**Rationale for per-brand placement:** Ideas, drafts, and brain dumps are brand-specific artifacts. An idea for the agency brand should never bleed into personal brand ideation. Placing them under `content/brands/{name}/` follows the established pattern where all brand-specific data lives in the brand directory. Skills already use `content/brands/{name}/` path construction, so no new path patterns are needed.

**Note on drafts/:** The current write skill already has a "save draft" step at the end (Step 7) that writes to `content/brands/{name}/drafts/{slug}.md`. Milestone 2 formalizes this directory as a first-class data store with resume capability, but the path is already established.

### New Plugin-Bundled Content

```
.claude/plugins/coach/
  content/
    coaching/                          <-- NEW: coaching reference material
      engagement-checklist.md          <-- engagement coaching rubric
      hook-calibration-guide.md        <-- controversy gauge + emotional drivers
      writers-block-prompts.md         <-- actionable prompts for when stuck
      brain-dump-guide.md              <-- how to parse and split brain dumps
```

**Rationale:** These are reference materials that coaching skills load on demand, exactly like the existing `critique-rubric.md` pattern in the edit skill. They are plugin-bundled (not user-created) because they encode coaching methodology, not user data.

## Component-Level Integration Map

### 1. Write Skill (REWRITE)

**Current state:** 7-step generation workflow. Steps 1-4 gather context, Step 5 generates a full draft, Steps 6-7 format and present. The skill writes content for the user.

**Target state:** Coaching workflow where the user writes and the coach guides. The skill never generates body text unprompted.

**Integration points:**

| Step | Current | After Coaching Rework | Notes |
|------|---------|----------------------|-------|
| 1 | Resolve brand/platform | Same + check for resumable drafts | Glob `drafts/*.md` with `status: draft` |
| 2 | Load brand context | Same | No change |
| 3 | Hook selection | Hook coaching: user writes hook, coach evaluates + calibrates | Load `hook-calibration-guide.md` |
| 4 | Collect topic | Brain dump intake: accept messy input, propose structure | Load `brain-dump-guide.md` if input is long/messy |
| 5 | Draft content (AI generates) | Coach through body: user writes sections, coach gives feedback | This is the fundamental behavior change |
| 6 | Format for platform | Same | No change |
| 7 | Present + iterate | Present + engagement coaching + save draft | Load `engagement-checklist.md` for final review |
| NEW | -- | Resume draft flow | Read existing draft from `drafts/`, restore context |
| NEW | -- | Post + comment pairing | After main post, coach comment on original |

**File changes:**
- `skills/write/SKILL.md` -- full rewrite (coaching workflow replaces generation workflow)
- No new supporting files in skill directory (coaching references are in `content/coaching/`)

**Key design decision -- resume flow:** When the user invokes `/coach:write {brand}` and drafts exist, present a choice: "Resume an existing draft or start fresh?" If resuming, read the draft file, load its frontmatter context (topic, platform, status), and continue coaching from where the user left off. The draft file's body IS the user's current work.

**Key design decision -- post + comment pairing:** When the user indicates they are writing in response to another post, add a coaching phase after the main post is finalized: "Now let's write a comment on the original post that drives traffic to your content." This is a natural extension of the write flow, not a separate skill.

### 2. Edit Skill (REWRITE)

**Current state:** Dual-mode skill (critique + guided writing). Critique mode evaluates a pasted draft. Guided mode walks through hook/body/CTA sections.

**Target state:** Coaching-first edit where the coach asks questions, surfaces tensions, and pushes the author to improve rather than providing rewrites.

**Integration points:**

| Aspect | Current | After Coaching Rework | Notes |
|--------|---------|----------------------|-------|
| Critique mode | Structured feedback + rewrite suggestions | Structured feedback + questions that guide the author to their own rewrites | Rewrites become "here's one option" not the default |
| Guided mode | Hook/body/CTA with brief coaching | Same structure but deeper coaching at each step | Add engagement coaching at CTA phase |
| Engagement coaching | Not present | Explicit check for open loops, tension, comment drivers | Load `engagement-checklist.md` |
| Draft source | Paste or file path only | Also load from `drafts/` directory | Glob `content/brands/{name}/drafts/*.md` |

**File changes:**
- `skills/edit/SKILL.md` -- full rewrite (coaching tone and question-first approach)
- `skills/edit/critique-rubric.md` -- modify to add coaching question prompts alongside rewrite suggestions

### 3. Hook Skill (MODIFY)

**Current state:** Four-mode browser/generator (browse, search, random, generate). Read-only exploration skill.

**Target state:** Same four modes plus hook calibration. When a hook is selected or generated, the coach gauges controversy level and emotional driver, then confirms alignment with author intent.

**Integration points:**

| Aspect | Current | After Modification | Notes |
|--------|---------|-------------------|-------|
| Browse/search/random | No change | No change | These modes stay read-only |
| Generate mode | Generate 3-5 hooks | Generate + calibrate each hook | Add calibration step |
| Hook calibration | Not present | Controversy gauge (1-5) + emotional driver identification | Load `hook-calibration-guide.md` |
| Cross-skill flow | Suggests `/coach:write` | Same, but passes calibration context | Calibration info in hook text or user memory |

**File changes:**
- `skills/hook/SKILL.md` -- modify generate mode to add calibration step
- No structural changes to browse/search/random modes

**Hook calibration design:** After presenting generated hooks, the coach adds a calibration note for each:

```
1. **Contrarian:** "Stop measuring developer productivity by lines of code."
   Controversy: 3/5 (challenges common practice but not deeply offensive)
   Emotional driver: Frustration (resonates with devs who feel mismeasured)

   "This is a moderate take -- it'll get head nods from ICs and pushback from
   engineering managers. Is that the reaction you want?"
```

This is a lightweight addition to the existing generate output format.

### 4. Idea Skill (REWRITE)

**Current state:** Four-mode ideation (generate ideas, mine transcript, check funnel, repurpose). Generates ideas for the user.

**Target state:** Coaching-first ideation where the coach helps the user discover and develop their own ideas. New modes for brain dump organization and ideas bank management.

**Integration points:**

| Mode | Current | After Coaching Rework | Notes |
|------|---------|----------------------|-------|
| Generate ideas | AI generates 5-7 ideas | Coach asks probing questions, then helps structure user's ideas | Fundamental behavior change |
| Mine transcript | Extract themes + generate ideas | Same extraction, but coach + user develop ideas together | Extraction stays AI-driven, development becomes coaching |
| Check funnel mix | Analysis + gap-targeted ideas | Same analysis, coaching for gap-filling | Minor change |
| Repurpose | Generate adapted content | Coach guides the user through adaptation | Moderate change |
| Brain dump (NEW) | Not present | User pastes messy thoughts, coach identifies topics + proposes splits | New mode |
| Ideas bank (NEW) | Not present | Save/browse/develop idea stubs | New mode |
| Writer's block (NEW) | Not present | Actionable prompts to spark ideas | New mode |

**File changes:**
- `skills/idea/SKILL.md` -- full rewrite (coaching approach + 3 new modes)
- Load `writers-block-prompts.md` for writer's block mode
- Load `brain-dump-guide.md` for brain dump mode

### 5. Setup Skill (MODIFY)

**Current state:** Creates `content/brands`, `content/hooks/templates`, `content/frameworks`.

**Target state:** Also creates the ideas/drafts/brain-dumps directories for each existing brand.

**File changes:**
- `skills/setup/SKILL.md` -- add new directories to the creation step
- No new supporting files

### 6. New Brand Skill (MODIFY)

**Current state:** Creates brand directory with `samples/`, `best-posts/`, `proven-hooks/`.

**Target state:** Also creates `ideas/`, `drafts/`, `brain-dumps/` subdirectories.

**File changes:**
- `skills/new-brand/SKILL.md` -- add three mkdir commands and .gitkeep files

### 7. No Changes Required

These skills need no modification for Milestone 2:

| Skill | Why No Change |
|-------|---------------|
| edit-brand | Edits profile.md, which is unchanged |
| list-brands | Could optionally show idea/draft counts, but not required |
| add-sample | Ingests samples, which is unchanged |
| add-best-post | Ingests best posts, which is unchanged |
| add-proven-hook | Ingests proven hooks, which is unchanged |

**Optional enhancement for list-brands:** Add draft count and idea count columns to the brand table. This is low-effort and useful but not a coaching-mode requirement. Defer if time is tight.

## New Data Schemas

### Ideas Bank Schema

**File:** `content/brands/{name}/ideas/{slug}.md`

```yaml
---
brand: string        # Must match directory name
date: YYYY-MM-DD     # Date idea was captured
status: string       # seed | developing | ready | used
topic: string        # Brief topic descriptor
source: string       # Where the idea came from (brain-dump, conversation, reaction, transcript)
platform: string     # Target platform if known (optional)
funnel_stage: string # tofu | mofu | bofu (optional)
---

## Idea

{The core idea -- could be one sentence or several paragraphs}

## Notes

{Any additional context, related ideas, reference material}

## Hook Candidates

{Optional: hook attempts the user has brainstormed}
```

**Status lifecycle:**
- `seed` -- just captured, minimal detail
- `developing` -- user has added notes, hook candidates, or structure
- `ready` -- enough detail to start a writing session
- `used` -- turned into a draft (link to draft file in notes)

**Rationale for status field:** Enables the ideas bank to serve as a pipeline. The coach can suggest "You have 3 ready ideas -- want to pick one to write?" This creates a natural flow from ideation to writing.

### Saved Draft Schema

**File:** `content/brands/{name}/drafts/{slug}.md`

This schema already exists from Milestone 1's write skill (Step 7). Milestone 2 formalizes it with additional fields:

```yaml
---
brand: string        # Must match directory name
platform: string     # linkedin | newsletter
date: YYYY-MM-DD     # Date draft was started
topic: string        # Brief topic descriptor
status: string       # draft | review | final
source_idea: string  # Path to idea file if originated from ideas bank (optional)
last_coached: YYYY-MM-DD  # Date of last coaching session on this draft
hook_calibration:    # Optional: from hook calibration
  controversy: int   # 1-5
  emotional_driver: string
---

{The draft content -- the user's actual writing}
```

**Resume protocol:** When a skill reads a draft for resumption:
1. Read frontmatter to restore context (brand, platform, topic)
2. Read body to see current state of the writing
3. Load brand profile (same as starting fresh)
4. Continue coaching from the draft's current state -- do not re-ask setup questions

### Brain Dump Schema

**File:** `content/brands/{name}/brain-dumps/{slug}.md`

```yaml
---
brand: string        # Must match directory name
date: YYYY-MM-DD     # Date brain dump was captured
status: string       # raw | organized | split
topic_count: int     # Number of distinct topics identified (after organization)
---

## Raw Input

{The user's unstructured brain dump, preserved exactly as provided}

## Topics Identified

{Added by the coach during organization -- numbered list of distinct topics}

### Topic 1: {Title}

{Extracted content related to this topic}
**Suggested idea:** {One-line idea that could go to the ideas bank}

### Topic 2: {Title}

{Extracted content related to this topic}
**Suggested idea:** {One-line idea that could go to the ideas bank}
```

**Flow:** Brain dump -> coach identifies topics -> user confirms splits -> each split becomes an idea in the ideas bank (status: seed, source: brain-dump). The brain dump file persists as an archive of the raw input.

## New Plugin-Bundled Content Specifications

### engagement-checklist.md

**Location:** `.claude/plugins/coach/content/coaching/engagement-checklist.md`
**Loaded by:** write skill (final review), edit skill (critique + guided mode)
**Purpose:** Checklist the coach applies to evaluate engagement potential of a draft

Contents should cover:
- Open loop detection (does the post create questions the reader wants answered?)
- Tension check (does the post present a conflict or challenge?)
- Comment driver evaluation (does the CTA invite specific, easy responses?)
- Shareability assessment (would the reader share this? Why?)
- Scroll-stopping assessment (would this stop someone mid-scroll? What makes it compelling?)

**Format:** Same pattern as `critique-rubric.md` -- structured dimensions with evaluation criteria and coaching question prompts.

### hook-calibration-guide.md

**Location:** `.claude/plugins/coach/content/coaching/hook-calibration-guide.md`
**Loaded by:** hook skill (generate mode), write skill (hook coaching step)
**Purpose:** Framework for gauging hook controversy and emotional drivers

Contents should cover:
- Controversy scale (1-5) with examples at each level
- Emotional driver taxonomy (curiosity, frustration, aspiration, fear, validation, contrarian pride)
- Audience-reaction prediction (who agrees, who pushes back, what conversation does this start?)
- Intent confirmation prompts ("Is this the reaction you want from your audience?")

### writers-block-prompts.md

**Location:** `.claude/plugins/coach/content/coaching/writers-block-prompts.md`
**Loaded by:** idea skill (writer's block mode)
**Purpose:** Actionable prompts that help the user find ideas through friction and observation

Contents should cover:
- Reaction prompts ("Scroll social media until you find a post you disagree with")
- Experience prompts ("What's a conversation from this week that surprised you?")
- Pattern prompts ("What question do your clients keep asking?")
- Contrarian prompts ("What does everyone in your industry believe that you think is wrong?")
- Observation prompts ("What did you see someone do this week that was either brilliant or frustrating?")

**Key design:** These are prompts for the AUTHOR, not for the AI. The coach presents the prompt, the author goes and does the activity, then comes back with raw material for the coach to help develop.

### brain-dump-guide.md

**Location:** `.claude/plugins/coach/content/coaching/brain-dump-guide.md`
**Loaded by:** idea skill (brain dump mode)
**Purpose:** Instructions for how the coach processes unstructured brain dumps

Contents should cover:
- How to identify topic boundaries in messy text
- How to propose splits without losing the author's voice
- How to extract the seed of an idea from noise
- When to suggest splitting vs. when to suggest focusing
- How to route each split to the ideas bank

## Data Flow Changes

### Current Flow (Milestone 1)

```
User invokes skill
  |
  v
Load brand context (profile.md, samples, best-posts)
  |
  v
AI generates content with user's voice
  |
  v
User reviews, iterates, optionally saves
```

### New Flow (Milestone 2)

```
User invokes skill
  |
  v
Check for resumable state (drafts/, ideas/)
  |               |
  |               v (if resuming)
  |         Load draft/idea, restore context
  |               |
  v               v
Load brand context (same as before)
  |
  v
Coach guides user through creating content
  |
  +---> User writes hook --> Coach calibrates + evaluates
  |
  +---> User writes body --> Coach gives engagement feedback
  |
  +---> User writes CTA --> Coach checks engagement drivers
  |
  v
Final engagement coaching review
  |
  v
Save draft (auto or on request) to drafts/
  |
  v (optional)
Post + comment pairing
```

**Key differences:**
1. **Resume check at start** -- skills check for existing WIP before asking setup questions
2. **User writes, coach evaluates** -- the direction of content flow reverses
3. **Engagement coaching layer** -- added at hook, body, and final review stages
4. **Auto-save** -- drafts save automatically during coaching, not just at the end
5. **Cross-artifact flow** -- ideas can become drafts, brain dumps can become ideas

### Cross-Skill Data Flow

```
Brain dump (idea skill)
  |
  v
Ideas bank (idea skill)           <-- ideas/{slug}.md (status: seed)
  |
  v (user picks idea to develop)
Ideas bank (idea skill)           <-- ideas/{slug}.md (status: ready)
  |
  v (user starts writing)
Write skill                       <-- drafts/{slug}.md (status: draft)
  |
  v (user finishes)
Edit skill (optional)             <-- drafts/{slug}.md (status: review)
  |
  v (user approves)
Add-sample skill (optional)       <-- samples/{slug}.md
```

This pipeline is not enforced (users can start at any point) but the data structures support it. The `source_idea` field in drafts links back to the originating idea for traceability.

## Coaching Behavior Architecture

### The Fundamental Shift

The coaching rework is primarily a SKILL.md content change, not a structural change. The same skill directory structure, the same filesystem paths, the same progressive disclosure patterns all remain. What changes is the behavioral instructions inside SKILL.md files.

**Before (generation mode):**
```markdown
## Step 5: Draft content

Generate the full draft using the hook as the opening, the topic as the
core message, and the brand's voice as the style guide.
```

**After (coaching mode):**
```markdown
## Step 5: Coach through body writing

Ask the user to write the body of their post. Provide scaffolding:

"Your hook promised {hook's implicit promise}. Now write the body that
delivers on that promise. Aim for {platform-appropriate length}.
I'll give you feedback after each section."

After each section the user provides:
1. Acknowledge what's working (specific line or phrase)
2. Ask one question that pushes for depth or specificity
3. If needed, suggest ONE alternative phrasing (presented as "here's
   one option" not "here's what you should write")

Do NOT write the body for the user. If they ask you to generate it,
redirect: "I'm here to help you write this, not write it for you.
Tell me what you want to say and I'll help you say it better."
```

**This means:** The majority of Milestone 2 work is rewriting SKILL.md behavioral instructions. The architectural changes (new directories, new schemas, new supporting files) are real but secondary in effort to the coaching content authoring.

### Anti-Ghostwriting Enforcement

Every coaching skill needs a consistent anti-ghostwriting boundary. This should be defined once and referenced, not duplicated across skills.

**Recommendation:** Add a coaching principles section to each rewritten SKILL.md (or create a shared `coaching-principles.md` supporting file that multiple skills reference). The principles:

1. Never generate body text unless the user explicitly asks for "an example to react to"
2. When generating example text, label it clearly: "Here's one way to say this. Take what works, change what doesn't."
3. Ask questions before offering suggestions
4. Suggest ONE alternative, not multiple options (decision fatigue is the enemy of writing)
5. Celebrate specific good writing ("This line works because...")
6. If the user is stuck, offer a writer's block prompt rather than writing for them

**Design decision -- shared file vs inline:** I recommend a shared `coaching-principles.md` file in `content/coaching/` that all four rewritten skills reference. This prevents drift and ensures the coaching philosophy is consistent. It is loaded once per skill invocation (one level deep from SKILL.md, following the established pattern).

## Manifest Updates

The `content/manifest.md` needs updates to document the new schemas:

**Additions needed:**
- Ideas Bank Schema (path pattern, frontmatter, status lifecycle)
- Saved Draft Schema (formalized from Milestone 1's ad-hoc pattern, new fields)
- Brain Dump Schema (path pattern, frontmatter, organization structure)
- Coaching Content directory description
- Updated "Adding a New Brand" checklist (3 new directories)

## Build Order Recommendations

The build order must respect these dependencies:

1. **Coaching reference files must exist before skills can reference them.** Create `engagement-checklist.md`, `hook-calibration-guide.md`, `writers-block-prompts.md`, `brain-dump-guide.md`, and `coaching-principles.md` first.

2. **New directory schemas must be defined before skills that read/write them.** Update the manifest and define ideas/drafts/brain-dumps schemas before rewriting skills.

3. **Setup and new-brand must create new directories before skills populate them.** Modify setup and new-brand first so the directory structure exists.

4. **Write skill depends on hook calibration and engagement coaching.** Rewrite hook skill's generate mode (adding calibration) before rewriting write skill.

5. **Idea skill is the most independent.** Its new modes (brain dump, ideas bank, writer's block) have no upstream skill dependencies.

6. **Edit skill benefits from engagement coaching content.** Rewrite after engagement checklist exists.

**Suggested phase structure:**

```
Phase A: Foundations
  - New data schemas (manifest update)
  - New plugin-bundled coaching content (5 reference files)
  - Setup + new-brand modifications (create new directories)

Phase B: Idea Skill Rework
  - Brain dump mode
  - Ideas bank mode
  - Writer's block mode
  - Coaching rework of existing generate/transcript/funnel/repurpose modes

Phase C: Hook Calibration
  - Hook skill modification (add calibration to generate mode)

Phase D: Write Skill Rework
  - Resume draft flow
  - Coaching workflow (hook coaching, body coaching, CTA coaching)
  - Engagement coaching final review
  - Post + comment pairing
  - Auto-save to drafts

Phase E: Edit Skill Rework
  - Coaching-first critique mode
  - Enhanced guided writing with engagement coaching
  - Load from drafts directory
```

**Rationale:** Phase A must be first (foundations). Phase B can start immediately after A because the idea skill is self-contained. Phase C is small and fast but must precede D. Phase D is the largest single rework. Phase E can happen in parallel with D if needed, or after.

## Context Window Budget Analysis

Coaching mode potentially increases context consumption because:
1. Longer conversations (coaching is iterative, not one-shot)
2. More reference files loaded (engagement checklist, hook calibration, coaching principles)
3. Resume flow loads existing draft content

**Estimated token costs per coaching session (write skill):**

| Load | Tokens | When |
|------|--------|------|
| SKILL.md | ~400 | Always |
| Brand profile | ~300 | Always |
| Writing samples (2) | ~400 | Always |
| Best posts (1-2) | ~300 | Always |
| Hook templates (2-3) | ~300 | If browsing hooks |
| Engagement checklist | ~200 | Final review step |
| Hook calibration guide | ~150 | Hook coaching step |
| Coaching principles | ~100 | Always (loaded with SKILL.md) |
| Existing draft (resume) | ~200-500 | If resuming |
| **Total baseline** | **~1,400** | |
| **Total with all optional** | **~2,650** | |

This is within comfortable Claude Code context budgets. The main concern is not individual file loads but conversation length -- coaching sessions will be longer than generation sessions because the user is writing in the conversation. Recommend suggesting `/compact` for long coaching sessions.

## Risk: SKILL.md Size

The coaching rework adds behavioral complexity to each SKILL.md:
- Write SKILL.md: currently ~215 lines, will grow with coaching workflow, resume flow, post+comment pairing
- Edit SKILL.md: currently ~200 lines, will grow with coaching questions
- Idea SKILL.md: currently ~256 lines, will grow significantly with 3 new modes

**Mitigation:** Follow the existing progressive disclosure pattern. The write skill already uses this (linkedin-guide.md, newsletter-guide.md are separate files). For Milestone 2:

- Move detailed engagement coaching instructions to `engagement-checklist.md` (already planned)
- Move hook calibration details to `hook-calibration-guide.md` (already planned)
- Move brain dump processing to `brain-dump-guide.md` (already planned)
- Move writer's block prompts to `writers-block-prompts.md` (already planned)
- Keep SKILL.md as the workflow orchestrator that references these files

Target: keep each SKILL.md under 500 lines (the official best practice recommendation).

## Patterns to Follow

### Pattern: State Resumption via Filesystem

**What:** Skills check for existing WIP files at invocation and offer to resume.
**How:** Glob `content/brands/{name}/drafts/*.md` at skill start. If files with `status: draft` exist, present them as resume options.
**Why it works:** This is pure filesystem state -- no memory, no database, no session tracking. The draft file IS the state. Claude reads it, understands the context, and continues coaching.
**Trade-off:** No session transcript is preserved (the conversation history of how the draft got to its current state is lost between sessions). This is acceptable because the draft content itself is the output that matters.

### Pattern: Cross-Artifact Linking

**What:** Data files reference each other via path.
**How:** The `source_idea` field in a draft links to the originating idea file. The brain dump's `## Topics Identified` section notes which ideas were created from it.
**Why it works:** Claude can follow these links to load context when needed. A coaching session on a draft can pull in the original idea for reference.
**Trade-off:** Links can break if files are moved or renamed. Mitigation: use Glob to verify links exist before following them.

### Pattern: Coaching Reference as Supporting File

**What:** Coaching methodology lives in dedicated reference files, not inline in SKILL.md.
**How:** `engagement-checklist.md`, `hook-calibration-guide.md`, etc. are loaded on demand from `content/coaching/`.
**Why it works:** Same progressive disclosure pattern as `critique-rubric.md` and platform guides. The coaching methodology is stable (changes rarely) while SKILL.md workflows may evolve.
**Trade-off:** One additional file read per coaching session. Acceptable given the ~200 token cost per file.

## Anti-Patterns to Avoid

### Anti-Pattern: Separate Coach Skill for Everything

**Temptation:** Create a new `/coach:coach` or `/coach:engage` skill for engagement coaching, a `/coach:calibrate` for hook calibration, a `/coach:braindump` for brain dumps.
**Why wrong:** Proliferating skills fragments the user experience. The user should not need to invoke 3 skills to write one post. Engagement coaching is part of writing and editing. Hook calibration is part of hook selection. Brain dumps are a form of ideation.
**Do instead:** Add coaching capabilities to existing skills. New modes within existing skills (like brain dump mode in the idea skill) are preferable to new top-level skills.

### Anti-Pattern: Storing Coaching State in Memory

**Temptation:** Use Claude's auto-memory to track "where the user left off" in a coaching session.
**Why wrong:** Auto-memory is for preferences and patterns, not for session state. A half-written draft is not a memory -- it is an artifact. Drafts on the filesystem are inspectable, versionable, and persistent without depending on Claude's memory system.
**Do instead:** Write WIP to `drafts/` with meaningful frontmatter. The file is the state.

### Anti-Pattern: Overly Structured Coaching Flow

**Temptation:** Define a rigid step-by-step coaching script that must be followed in order.
**Why wrong:** Coaching is conversational. A user might jump from body to hook, change their mind about the platform, or abandon the current approach entirely. The coaching flow should be a guide, not a script.
**Do instead:** Define phases (hook, body, CTA, final review) as sections the coach moves through, but allow the user to navigate freely. "We were working on the body, but you want to revisit the hook? Sure, let's go back."

### Anti-Pattern: Generating Content "To React To"

**Temptation:** When the user is stuck, generate a full draft for them to "react to" and edit.
**Why wrong:** This is ghostwriting with extra steps. The user ends up editing AI prose rather than writing their own. The resulting content sounds like edited AI, not authentic authorial voice.
**Do instead:** When stuck, offer a writer's block prompt or ask a specific question: "What's the one thing you want the reader to take away from this?" Then coach from their response.

## Sources

- [Claude Code Plugin Documentation](https://code.claude.com/docs/en/plugins) -- Official plugin structure, skill placement, plugin.json manifest (HIGH confidence)
- [Skill Authoring Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) -- Progressive disclosure, SKILL.md sizing, workflow patterns, anti-patterns (HIGH confidence)
- [Existing plugin codebase](../../../.claude/plugins/coach/) -- Direct analysis of all 11 SKILL.md files, manifest, supporting files (HIGH confidence)
- [What I Learned Building Claude Code Plugins](https://pierce-lamb.medium.com/what-i-learned-while-building-a-trilogy-of-claude-code-plugins-72121823172b) -- Filesystem as persistent state, context window as RAM metaphor (MEDIUM confidence)
- [Planning with Files](https://github.com/OthmanAdi/planning-with-files) -- Persistent markdown planning pattern for Claude Code (MEDIUM confidence)

---
*Architecture research for: Milestone 2 -- Coaching Experience*
*Researched: 2026-02-27*
*Builds on existing plugin with 11 skills, 3 brands, established filesystem patterns*
