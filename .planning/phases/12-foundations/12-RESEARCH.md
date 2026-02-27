# Phase 12: Foundations - Research

**Researched:** 2026-02-27
**Domain:** Coaching methodology reference files, schema design for ideas/drafts, anti-AI-ism pattern detection, plugin bootstrap updates
**Confidence:** HIGH

## Summary

Phase 12 establishes the infrastructure that all subsequent Milestone 2 phases depend on. It creates three coaching reference files (engagement checklist, hook calibration guide, coaching principles), extends the manifest schema for ideas bank and draft persistence, updates the setup and new-brand skills to bootstrap new directories, and embeds an extensible anti-AI-ism pattern list into the coaching principles file.

The codebase is well-structured from Milestone 1. The plugin lives at `.claude/plugins/coach/` with 11 skills, a content manifest at `.claude/plugins/coach/content/manifest.md`, and bundled hook templates and frameworks. The current plugin.json version is 2.0.0. Skills already reference a flat list of AI-tell phrases (20 items in the write SKILL.md, same list in the critique rubric), but these are duplicated across files rather than loaded from a shared reference. The setup and new-brand skills currently create `samples/`, `best-posts/`, and `proven-hooks/` subdirectories per brand but not `ideas/` or `drafts/`. No coaching reference files exist yet.

The anti-AI-ism research uncovered a well-documented and growing catalog of AI writing tells beyond the current 20-word blocklist: structural patterns (em dash overuse, "It's not X, it's Y" constructions, triplet lists, balanced clause structures), vocabulary tells (60+ overused words), hedging and transitional phrase patterns, and absence of genuine personal voice. These are concrete, actionable patterns that can be organized into an extensible checklist.

**Primary recommendation:** Create three new reference files in `.claude/plugins/coach/content/coaching/`, extend the manifest with ideas bank and draft schemas, update setup and new-brand to create `ideas/` and `drafts/` directories, and centralize the anti-AI-ism pattern list in `coaching-principles.md` so all skills load it instead of maintaining their own copies.

## Standard Stack

This phase involves no external libraries. The "stack" is the existing plugin file structure and markdown/YAML conventions established in Milestone 1.

### Core

| Component | Version | Purpose | Why Standard |
|-----------|---------|---------|--------------|
| Plugin content directory | N/A | `.claude/plugins/coach/content/coaching/` for new reference files | Follows existing pattern: `content/hooks/`, `content/frameworks/` |
| Manifest.md | v1 -> v2 | Schema documentation for all content types including new ideas/drafts | Single source of truth established in Phase 1 |
| YAML frontmatter | N/A | Structured metadata in markdown files | Consistent with all existing schemas (samples, best-posts, proven-hooks) |
| plugin.json | 2.0.0 -> 3.0.0 | Plugin version bump for Milestone 2 | Semantic versioning -- major bump for breaking schema changes |

### Supporting

| Component | Purpose | When to Use |
|-----------|---------|-------------|
| SKILL.md files | Skill instruction documents that reference coaching files by path | Updated to load coaching reference files on demand |
| `.gitkeep` files | Placeholder for empty directories | In new `ideas/` and `drafts/` directories per brand |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Separate coaching reference files | Inline all coaching content in each SKILL.md | DRY violation -- same content duplicated across 4+ skills. Current write SKILL.md and critique rubric already have duplicated AI-tell lists. Separate files enable single-source updates. |
| Plugin-bundled coaching files | User-editable coaching files in `content/` | Plugin-bundled is correct -- coaching methodology is plugin logic, not user content. Users extend via brand profiles. |
| YAML frontmatter for coaching history | Separate JSON log files | YAML frontmatter is consistent with the entire codebase. A coaching history section in the markdown body (append-only) keeps everything in one file. |

## Architecture Patterns

### Recommended File Structure

```
.claude/plugins/coach/
├── content/
│   ├── coaching/                    # NEW -- coaching reference files
│   │   ├── engagement-checklist.md  # NEW -- engagement evaluation criteria
│   │   ├── hook-calibration.md      # NEW -- hook calibration guide
│   │   └── coaching-principles.md   # NEW -- shared principles + anti-AI-ism patterns
│   ├── hooks/templates/             # existing -- 8 hook template files
│   ├── frameworks/                  # existing -- formulas + playbooks
│   └── manifest.md                  # UPDATED -- v2 with ideas/drafts schemas
├── skills/
│   ├── setup/SKILL.md               # UPDATED -- creates ideas/ and drafts/
│   ├── new-brand/SKILL.md           # UPDATED -- creates ideas/ and drafts/
│   └── ... (other skills unchanged in this phase)
└── .claude-plugin/
    └── plugin.json                  # UPDATED -- version 3.0.0
```

Per-brand directory structure (after setup/new-brand updates):

```
content/brands/{name}/
├── profile.md
├── samples/
├── best-posts/
├── proven-hooks/
├── ideas/                           # NEW
│   └── .gitkeep
└── drafts/                          # NEW
    └── .gitkeep
```

### Pattern 1: Coaching Reference Files as Plugin-Bundled Content

**What:** Three new markdown files in `.claude/plugins/coach/content/coaching/` that skills load on demand by path. No frontmatter needed -- these are reference documents, not user content.

**When to use:** When multiple skills need the same coaching methodology. The engagement checklist is used by write, edit, and hook skills. The coaching principles (including anti-AI-ism patterns) are used by ALL coaching skills.

**File loading pattern (used by skills):**
```markdown
## Load coaching context

Read `.claude/plugins/coach/content/coaching/coaching-principles.md` to load:
- Anti-AI-ism pattern checklist
- Coaching tone rules
- Author-as-writer principles

Read `.claude/plugins/coach/content/coaching/engagement-checklist.md` to load:
- Open loop evaluation criteria
- Tension maintenance guidelines
- CTA specificity rubric
- Comment-driving hook characteristics
```

**Why this pattern:** Follows the same dual-search pattern already used for hooks and frameworks. Skills read reference files by explicit path. Changes to the reference file immediately affect all skills that load it.

### Pattern 2: Ideas Bank Schema with Status Lifecycle

**What:** Per-brand idea files stored in `content/brands/{name}/ideas/` with YAML frontmatter tracking status and source.

**Status lifecycle:** `raw` -> `shaped` -> `promoted-to-draft`

**Schema:**
```yaml
---
brand: string           # Must match directory name
title: string           # Working title for the idea
status: string          # raw | shaped | promoted-to-draft
source: string          # conversation | transcript | brain-dump | reaction | session
source_detail: string   # Optional -- e.g., "coaching session 2026-02-27" or "sales call transcript"
tags: [array]           # Optional -- freeform tags for browsing/filtering
created: YYYY-MM-DD     # Date idea was captured
updated: YYYY-MM-DD     # Date idea was last modified
promoted_to: string     # Optional -- filename of the draft this idea became (backlink)
---

## Core Idea

[The raw idea, question, or insight as captured]

## Coaching Notes

[Append-only log of coaching interactions that shaped this idea]

### Session: YYYY-MM-DD
- [coaching note 1]
- [coaching note 2]
```

**Why this pattern:** Status lifecycle is minimal (3 states) because ideas either need development, are developed, or have graduated to drafts. The `promoted_to` field creates the forward link to drafts; the draft's `source_idea` field creates the backlink. Coaching notes use an append-only pattern in the body (not frontmatter) because they grow unboundedly and markdown body is easier to append to than YAML arrays.

### Pattern 3: Extended Draft Schema with Coaching History

**What:** Per-brand draft files stored in `content/brands/{name}/drafts/` with extended frontmatter for lifecycle status and coaching context.

**Status lifecycle:** `stub` -> `in-progress` -> `review` -> `final`

**Schema:**
```yaml
---
brand: string           # Must match directory name
platform: string        # linkedin | newsletter
date: YYYY-MM-DD        # Date draft was created
topic: string           # Brief topic descriptor
status: string          # stub | in-progress | review | final
source_idea: string     # Optional -- filename of the idea this draft came from (backlink)
emotion: string         # Optional -- emotional intent set by author at session start
goal: string            # Optional -- post goal set by author at session start
funnel_stage: string    # Optional -- tofu | mofu | bofu
---

[Draft content sections -- hook, body, CTA as authored]

## Coaching History

### Session: YYYY-MM-DD

**Context:** [What the author was working on, what stage they reached]
**Decisions:** [Key decisions the author made during this session]
**Next steps:** [What remains to be done]
```

**Why this pattern:** The `emotion` and `goal` fields capture the author's intent from session start (per RWRK-01 requirement). The `source_idea` backlink connects to the ideas bank. Coaching history is in the body (not frontmatter) because it's an append-only log that grows with each session and contains free-text. Each session is a dated H3 section appended below the draft content, making session resumption straightforward -- read the last session's context and next steps.

**Compatibility note:** The current write skill already creates drafts with `status: draft` in frontmatter when users save. The new schema expands this to a 4-state lifecycle. The old `draft` status maps to `in-progress`. Any existing draft files (if any -- no user content directory exists currently) would need the status field updated from `draft` to `in-progress`.

### Pattern 4: Anti-AI-ism as an Extensible Pattern List

**What:** A structured list of AI writing tells organized by category in `coaching-principles.md`. Each pattern has a name, description, examples, and a suggested human alternative.

**Structure:**
```markdown
## Anti-AI-ism Patterns

Extensible list of patterns that make writing sound AI-generated. The coach flags these
in the author's text and avoids them in its own suggestions. Add new patterns as they
are identified.

### Category: Vocabulary Tells

| Pattern | Example | Why It's a Tell | Human Alternative |
|---------|---------|-----------------|-------------------|
| Formal academic words | "delve", "underscore", "illuminate" | Used 50%+ more in AI text than human | Use plain words: "dig into", "highlight", "show" |
| ...more rows... |

### Category: Structural Patterns

| Pattern | Example | Why It's a Tell | Human Alternative |
|---------|---------|-----------------|-------------------|
| "It's not X, it's Y" | "We're not building a product, we're creating an experience" | ~6% of AI messages use this construction | State the positive directly without the negation frame |
| ...more rows... |
```

**Why this pattern:** Tables are scannable, each row is self-contained, and new patterns are added by appending rows. The categories group related patterns for easier reference. The "Human Alternative" column is actionable -- the coach can suggest it directly.

### Anti-Patterns to Avoid

- **Duplicating coaching content across SKILL.md files:** The current write SKILL.md has a 20-item AI-tell phrase list AND the critique rubric has the same list. Phase 12 must centralize these into `coaching-principles.md` and have both skills reference it. Future skill rewrites (Phases 13-17) will load the shared file.
- **Putting user-editable content in plugin-bundled directories:** Coaching reference files are plugin methodology, not user content. They go in `.claude/plugins/coach/content/coaching/`, not in the user's `content/` directory.
- **Overcomplicating the ideas bank status lifecycle:** Three states (raw, shaped, promoted-to-draft) are sufficient. Adding more states (e.g., "reviewed", "archived", "parked") creates cognitive overhead without clear value. The `tags` field provides freeform categorization beyond status.
- **Storing coaching history in YAML frontmatter:** Coaching history is unbounded, free-text, and append-only. YAML arrays would be unwieldy and hard to read. The markdown body with dated H3 sections is the right format.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| AI-tell vocabulary list | Hardcoded word list per skill | Shared coaching-principles.md loaded by all skills | Already duplicated across write SKILL.md and critique-rubric.md. Centralize. |
| Engagement evaluation | Ad-hoc engagement advice inline | Structured engagement-checklist.md with criteria | Downstream skills (Phases 14-16) need consistent evaluation criteria |
| Hook calibration methodology | Inline hook evaluation in each skill | Shared hook-calibration.md reference | Hook calibration is used by hook, write, and edit skills |
| Schema documentation | Comments in SKILL.md files | manifest.md schema sections | Manifest is already the single source of truth for schemas |
| Brand directory upgrade logic | Manual directory creation instructions | Upgrade detection in setup skill | setup already checks existing state; extend it to detect missing ideas/drafts dirs |

**Key insight:** Phase 12's entire purpose is to prevent hand-rolling in Phases 13-17. Every reference file created here is a shared dependency that multiple downstream skills will load. If these aren't created cleanly, each subsequent phase will reinvent the same coaching logic.

## Common Pitfalls

### Pitfall 1: Coaching Files Not Loadable by Path

**What goes wrong:** Skills can't find the coaching reference files because the path is wrong or inconsistent.
**Why it happens:** The plugin content lives at `.claude/plugins/coach/content/` but skills reference relative paths inconsistently.
**How to avoid:** Use explicit full paths in every SKILL.md reference: `.claude/plugins/coach/content/coaching/coaching-principles.md`. Follow the same pattern used for existing hook templates and frameworks.
**Warning signs:** Skills fall back to inline coaching logic instead of loading the reference file.

### Pitfall 2: Setup Skill Breaks Existing Brands During Upgrade

**What goes wrong:** Running setup on an existing project overwrites or damages existing brand content when trying to add new `ideas/` and `drafts/` directories.
**Why it happens:** The setup skill creates directories without checking what exists first.
**How to avoid:** The setup skill already has an "existing state check" pattern (Step 1). Extend it: for each brand directory, check for missing `ideas/` and `drafts/` subdirectories and create only what's missing. Use `mkdir -p` which is safe for existing directories. Never touch existing files.
**Warning signs:** Running setup on a project with brands results in data loss or error messages.

### Pitfall 3: Draft Schema Conflicts with Existing Draft Files

**What goes wrong:** The write skill currently creates drafts with `status: draft` in frontmatter. The new schema uses `status: stub | in-progress | review | final`. Any existing drafts have an invalid status.
**Why it happens:** Schema evolution without backward compatibility consideration.
**How to avoid:** Document the mapping: old `status: draft` = new `status: in-progress`. The Phase 15 write skill rewrite will handle migration. Phase 12 only needs to document the schema -- it does NOT need to migrate any files (no user content directory exists currently, and even if one did, the write skill rewrite in Phase 15 handles it).
**Warning signs:** Skills fail to parse draft files because the status value doesn't match expected states.

### Pitfall 4: Anti-AI-ism List Becomes a Blunt Instrument

**What goes wrong:** The pattern list becomes so aggressive that it flags legitimate human writing style choices (e.g., authors who genuinely use em dashes, or who use "moreover" intentionally).
**Why it happens:** Treating every pattern as a hard ban rather than a contextual flag.
**How to avoid:** The coaching-principles.md should frame patterns as "flags to check" not "rules to enforce." The coaching approach is: "I noticed you used 3 em dashes in this paragraph. That's a common AI-tell pattern. Was this intentional?" This respects author agency. The engagement checklist should include severity levels (high-confidence tells like "delve" vs. lower-confidence tells like em dashes).
**Warning signs:** Authors feel the coach is overly prescriptive about word choice rather than coaching.

### Pitfall 5: Manifest Schema Version Not Bumped

**What goes wrong:** The manifest version stays at 1, but new schemas are added. Other documentation or tooling expects version 1 format.
**Why it happens:** Forgetting to bump the version frontmatter when adding new schema sections.
**How to avoid:** Bump manifest.md frontmatter from `version: 1` to `version: 2` when adding ideas bank and extended draft schemas. Document the change in the manifest itself.
**Warning signs:** Schema documentation is out of sync with actual file formats.

## Code Examples

### Coaching Principles File Structure

```markdown
# Coaching Principles

Shared principles loaded by all coaching skills. Read this file at the start of any
coaching interaction.

## Coaching Stance

- You are a peer coach, not a writing teacher grading a paper
- Default to questions before suggestions: "What were you trying to do here?"
- Never generate content the author didn't ask for
- The author writes; the coach evaluates, asks, and suggests
- When suggesting, offer phrase-level alternatives -- never rewrite full paragraphs unsolicited
- The ICP is the hero; the author is the guide

## Anti-AI-ism Patterns

Extensible checklist of patterns that make writing sound AI-generated. The coach:
1. Flags these in the AUTHOR's text as gentle observations (not rules)
2. Avoids these in its OWN suggestions, templates, and coaching output
3. Explains WHY a pattern is a tell, so the author learns to self-detect

### Vocabulary Tells (HIGH confidence)

Words that appear 50%+ more frequently in AI text than human text. Flag on sight.

| Word/Phrase | Category | Human Alternative |
|-------------|----------|-------------------|
| delve | Formal verb | dig into, explore, look at |
| tapestry | Abstract noun | mix, combination, blend |
| landscape | Abstract noun | field, space, world, area |
| realm | Abstract noun | area, field, domain |
| embark | Formal verb | start, begin, kick off |
| crucial | Intensifier | important, key, critical |
| pivotal | Intensifier | key, important, turning-point |
| moreover | Transition | also, plus, and |
| furthermore | Transition | also, and, on top of that |
| underscore | Formal verb | highlight, show, point out |
| illuminate | Formal verb | show, reveal, clarify |
| harness | Formal verb | use, tap into, put to work |
| leverage | Business jargon | use, build on, take advantage of |
| navigate | Metaphor | deal with, handle, work through |
| unlock | Metaphor | enable, open up, make possible |
| revolutionize | Hyperbole | change, improve, rethink |
| game-changer | Cliche | significant, major shift |
| vibrant | Adjective | lively, active, energetic |
| intricate | Adjective | complex, detailed, layered |
| meticulous | Adjective | careful, thorough, precise |
| robust | Adjective | strong, solid, reliable |
| comprehensive | Adjective | complete, thorough, full |
| testament | Construction | proof, sign, evidence |

### Phrase Tells (HIGH confidence)

Stock phrases that are AI signatures.

| Phrase | Why It's a Tell | Human Alternative |
|-------|-----------------|-------------------|
| "In today's [fast-paced/competitive/digital] [world/landscape]" | Generic AI opening | Start with a specific observation or claim |
| "It's important to note that" | Hedging filler | Cut entirely, or state the point directly |
| "Let's dive in" | Generic transition | Cut entirely -- just start the next section |
| "Here's the thing" | False intimacy | State the point directly |
| "At the end of the day" | Cliche conclusion | Cut, or use "ultimately" if needed |
| "In conclusion" | Academic closure | Cut -- let the final paragraph be the conclusion |

### Structural Patterns (MEDIUM confidence)

These are contextual -- sometimes legitimate, but disproportionately used by AI.

| Pattern | Example | Detection | Coaching Response |
|---------|---------|-----------|-------------------|
| "It's not X, it's Y" negation reframe | "We're not building a product, we're creating an experience" | ~6% of AI messages use this. 1-2 per piece is fine; 3+ is a red flag. | "You used the 'not X, it's Y' pattern 3 times. That's a common AI construction. Could you state some of these positively instead?" |
| Em dash overuse | "The result — which surprised everyone — was clear" | 3+ em dashes in a short piece, especially used where commas/parentheses work better | "You have 5 em dashes in this piece. Em dashes are fine, but heavy use reads as AI-generated. Could some be commas or periods instead?" |
| Triplet lists | "judgment, experience, and original thinking" | Three-item lists in every paragraph or section | "Most of your lists have exactly 3 items. Humans vary -- sometimes 2, sometimes 4. Mix it up." |
| Balanced clause structures | "From X to Y, from A to B" | Parallel constructions that feel too neat | "This section has very symmetrical phrasing. Human writing tends to be more uneven. Could you break the pattern somewhere?" |
| Hedging everywhere | "generally speaking", "it tends to", "in many cases" | Excessive qualification where the author could commit to a position | "You're hedging a lot. Your audience wants your opinion, not a balanced take. Where can you commit?" |
| Present participial phrases | "Leveraging AI, companies can..." | Used 2-5x more by AI than human writers | "This participial opening is a common AI pattern. Try leading with the subject directly." |

### What to ADD as New Patterns Emerge

When a new AI-ism pattern is identified:
1. Add a new row to the appropriate category table
2. Include: the pattern, a concrete example, why it's a tell, and a coaching response
3. If it doesn't fit existing categories, create a new ### Category section

This list is designed to grow. New models will develop new tics.
```

### Engagement Checklist Structure

```markdown
# Engagement Checklist

Evaluation criteria for coaching engagement in written content. Load this file
during write, edit, and hook coaching sessions.

## Open Loops

An open loop creates curiosity or tension that compels the reader to continue.

**Check for:**
- [ ] Does the hook create an open loop? (Promises information the reader doesn't yet have)
- [ ] Is the loop resolved satisfyingly? (Not too early, not forgotten)
- [ ] Are there mid-content micro-loops? (Each section should create a reason to read the next)
- [ ] Is there only 1-2 primary loops? (Too many creates confusion, not curiosity)

**Coaching questions:**
- "What question does your hook plant in the reader's mind?"
- "Where does the reader get the payoff for that question?"
- "What makes someone keep reading after paragraph 2?"

## Tension and Conflict

Tension keeps readers engaged. It comes from disagreement, stakes, or unresolved problems.

**Check for:**
- [ ] Is there a core tension? (Conflict between status quo and the author's position)
- [ ] Does tension build before resolving? (Not front-loaded with the answer)
- [ ] Is the stakes clear? (What happens if the reader ignores this?)
- [ ] Does the post avoid resolving tension too early? (Common mistake: answering in paragraph 2)

**Coaching questions:**
- "What's the conflict in this piece? What are you pushing against?"
- "Your answer comes in paragraph 2 -- the reader has no reason to keep going. Can you hold the tension longer?"
- "What's at stake for your reader if they ignore this?"

## CTA Specificity

A strong CTA drives a specific action connected to the post's content.

**Check for:**
- [ ] Is a CTA present? (Missing entirely is common)
- [ ] Is it specific? ("What's your experience with X?" not "Thoughts?")
- [ ] Is it platform-appropriate? (LinkedIn: comment-driving question. Newsletter: reply/forward.)
- [ ] Does it flow from the content? (Connected to the post's core message, not bolted on)
- [ ] Is it low-friction? (Doesn't ask too much from the reader)

**Coaching questions:**
- "What do you want the reader to DO after reading this?"
- "Your CTA says 'Thoughts?' -- can you make it specific to the topic?"
- "This CTA asks for a lot. What's the smallest ask that would still drive engagement?"

## Comment-Driving Characteristics

Content that generates comments shares specific traits.

**Check for:**
- [ ] Does the hook invite disagreement or personal experience sharing?
- [ ] Is there a specific, answerable question?
- [ ] Does the post take a clear position? (Wishy-washy posts don't generate debate)
- [ ] Is the topic something readers have personal experience with?
- [ ] Does the post avoid being so complete that there's nothing to add?

## ICP Resonance

The content should make the ICP (Ideal Customer Profile) feel seen and addressed.

**Check for:**
- [ ] Is the reader addressed as "you" (singular), not "readers" or "professionals"?
- [ ] Does the content reference the ICP's specific pain points or goals?
- [ ] Is the ICP the hero of the story? (Not the author)
- [ ] Would the ICP recognize their own situation in this content?

**Coaching question:**
- "Who exactly is reading this, and what would make them stop scrolling?"
- "Is this about YOU or about THEM? The best content makes the reader the hero."
```

### Hook Calibration Guide Structure

```markdown
# Hook Calibration Guide

Reference for evaluating hook controversy level and emotional register. Load this
file during hook generation, write coaching, and edit coaching sessions.

## Controversy Gauge

Not all hooks need to be controversial, but the author should be intentional about
the controversy level they're choosing.

| Level | Description | When to Use | Risk |
|-------|-------------|-------------|------|
| **Safe** | Widely agreed-upon observation | TOFU awareness content, building trust with new audience | Low engagement -- nothing to react to |
| **Warm** | Mild challenge to a common practice | MOFU expertise content, showing your perspective | Slight pushback from traditional thinkers |
| **Hot** | Direct challenge to industry orthodoxy | Thought leadership, contrarian positioning | Strong reactions -- some negative |
| **Spicy** | Provocative claim that may alienate some readers | Maximum engagement, brand differentiation | Audience polarization -- intentional |

**Coaching flow:**
1. Author writes or selects a hook
2. Coach identifies the controversy level
3. Coach asks: "This reads as [level]. Is that the register you want for this audience?"
4. If mismatch: coach suggests calibration (dial up or down with specific wording changes)

## Emotional Drivers

Every effective hook triggers at least one emotional driver.

| Driver | What It Does | Hook Pattern | Example |
|--------|-------------|--------------|---------|
| **Curiosity** | Creates need-to-know tension | Curiosity gap, open loop | "I asked 100 founders the same question. Only 3 got it right." |
| **Recognition** | Reader sees themselves | Pain point, relatable situation | "You've rewritten this email 4 times and it still sounds wrong." |
| **Surprise** | Contradicts expectation | Contrarian, stat-surprise | "The highest-performing posts on LinkedIn are under 500 characters." |
| **Aspiration** | Shows desirable future state | Value promise, transformation | "The framework that turned my 2-hour writing sessions into 30 minutes." |
| **Fear/urgency** | Highlights risk of inaction | Pain-point, loss aversion | "Your competitors are already doing this. You're not." |
| **Validation** | Confirms reader's belief | Social proof, agreement | "If you've ever felt this way about hiring, you're not alone." |

**Coaching flow:**
1. Author writes or selects a hook
2. Coach identifies the primary emotional driver
3. Coach asks: "This hook leans on [driver]. Is that the emotion you want your reader to feel?"
4. If mismatch: coach suggests reframing to the intended emotion

## Calibration Questions for the Coach

Ask these BEFORE evaluating a hook:
- "What emotion do you want this hook to trigger?"
- "How controversial do you want to be with this audience?"
- "Is this for new followers (safe/warm) or your engaged community (hot/spicy)?"

These questions establish author intent so the coach can calibrate against the AUTHOR's goals, not generic "best practices."
```

### Manifest Schema Updates

The existing manifest.md needs two new schema sections added:

```markdown
## Idea Schema

**File:** `content/brands/{name}/ideas/{slug}.md`

**Required frontmatter:**

\`\`\`yaml
brand: string           # Must match directory name
title: string           # Working title for the idea
status: string          # raw | shaped | promoted-to-draft
source: string          # conversation | transcript | brain-dump | reaction | session
created: YYYY-MM-DD     # Date idea was captured
updated: YYYY-MM-DD     # Date idea was last modified
\`\`\`

**Optional frontmatter:**

\`\`\`yaml
source_detail: string   # Context for the source (e.g., "sales call 2026-02-27")
tags: [array]           # Freeform tags for browsing/filtering
promoted_to: string     # Filename of the draft this idea became (forward link)
\`\`\`

**Required sections:**

- **Core Idea** -- The raw idea, question, or insight as captured

**Optional sections:**

- **Coaching Notes** -- Append-only log of coaching interactions, with dated H3 subsections

## Extended Draft Schema

**File:** `content/brands/{name}/drafts/{slug}.md`

**Required frontmatter:**

\`\`\`yaml
brand: string           # Must match directory name
platform: string        # linkedin | newsletter
date: YYYY-MM-DD        # Date draft was created
topic: string           # Brief topic descriptor
status: string          # stub | in-progress | review | final
\`\`\`

**Optional frontmatter:**

\`\`\`yaml
source_idea: string     # Filename of the source idea (backlink to ideas bank)
emotion: string         # Emotional intent set by author at session start
goal: string            # Post goal set by author at session start
funnel_stage: string    # tofu | mofu | bofu
\`\`\`

**Body:** Draft content sections (hook, body, CTA as authored by the user).

**Optional sections:**

- **Coaching History** -- Append-only log of coaching session context, decisions, and next steps. Each session is a dated H3 subsection.

**Status lifecycle:**
- `stub` -- idea promoted to draft but no content yet
- `in-progress` -- author is actively writing
- `review` -- author considers this complete, requesting final coaching evaluation
- `final` -- coaching complete, author is satisfied

**Backward compatibility:** Old drafts with `status: draft` are treated as `status: in-progress`.
```

### Setup Skill Update Pattern

```markdown
## Updated Step 2: Create directory structure

Use Bash to create all required directories:

\`\`\`bash
mkdir -p content/brands content/hooks/templates content/frameworks
\`\`\`

## NEW Step 2.5: Upgrade existing brands

If brands already exist (detected in Step 1), check each brand for missing directories:

\`\`\`bash
# For each existing brand directory
for brand_dir in content/brands/*/; do
  mkdir -p "${brand_dir}ideas"
  mkdir -p "${brand_dir}drafts"
  # Create .gitkeep only if directory is empty
  [ -z "$(ls -A ${brand_dir}ideas 2>/dev/null)" ] && touch "${brand_dir}ideas/.gitkeep"
  [ -z "$(ls -A ${brand_dir}drafts 2>/dev/null)" ] && touch "${brand_dir}drafts/.gitkeep"
done
\`\`\`

This is safe for existing brands: mkdir -p does nothing if the directory exists, and
.gitkeep is only created in empty directories. No existing files are touched.
```

### New-Brand Skill Update Pattern

```markdown
## Updated Step 4: Create brand directory structure

Use Bash to create all directories:
\`\`\`bash
mkdir -p content/brands/{name}/samples
mkdir -p content/brands/{name}/best-posts
mkdir -p content/brands/{name}/proven-hooks
mkdir -p content/brands/{name}/ideas
mkdir -p content/brands/{name}/drafts
\`\`\`

Create .gitkeep files in empty subdirectories:
\`\`\`bash
touch content/brands/{name}/samples/.gitkeep
touch content/brands/{name}/best-posts/.gitkeep
touch content/brands/{name}/proven-hooks/.gitkeep
touch content/brands/{name}/ideas/.gitkeep
touch content/brands/{name}/drafts/.gitkeep
\`\`\`
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| AI-tell phrase list hardcoded per skill | Shared coaching-principles.md loaded on demand | Phase 12 (this phase) | DRY -- single source for all skills |
| No engagement evaluation criteria | Structured engagement-checklist.md | Phase 12 (this phase) | Consistent coaching across write/edit/hook |
| No hook calibration methodology | hook-calibration.md with controversy gauge + emotional drivers | Phase 12 (this phase) | Enables Phase 14 hook calibration rework |
| Draft status: single "draft" value | 4-state lifecycle: stub, in-progress, review, final | Phase 12 (this phase) | Enables Phase 15 draft persistence |
| No ideas persistence | Ideas bank with status tracking | Phase 12 (this phase) | Enables Phase 13 ideas bank |
| Brands have 3 subdirectories | Brands have 5 subdirectories (+ ideas/, drafts/) | Phase 12 (this phase) | Enables Phases 13/15 persistence |

## Open Questions

1. **Whether to update existing SKILL.md files to reference coaching-principles.md in this phase**
   - What we know: The write SKILL.md and critique-rubric.md both contain duplicated AI-tell lists. Phase 12 creates the shared file.
   - What's unclear: Should Phase 12 also update write/SKILL.md and edit/critique-rubric.md to point to the shared file? Or should that wait for the individual skill rewrites in Phases 15-16?
   - Recommendation: Phase 12 should NOT rewrite the existing skills. It should create the reference files and update the manifest. The skill rewrites in Phases 13-17 will adopt the shared files. However, if the planner wants to do a minimal update (replacing the inline list with a "Read coaching-principles.md" instruction), that is low-risk and prevents further drift.

2. **Whether coaching-principles.md should include coaching TONE rules currently in edit/SKILL.md**
   - What we know: The edit SKILL.md already has coaching tone rules ("You are a peer coach, not a writing teacher grading a paper"). These are good but only in one skill.
   - What's unclear: Whether to centralize coaching tone into the shared principles file now, or wait for the skill rewrites.
   - Recommendation: Include coaching tone/stance rules in coaching-principles.md now. They're universally applicable and downstream skills will load them. This is a small addition with high leverage.

3. **Whether the manifest version should go from 1 to 2 (schema changes) or stay aligned with plugin.json 3.0.0**
   - What we know: The manifest currently has `version: 1`. The plugin.json goes from 2.0.0 to 3.0.0.
   - What's unclear: Whether manifest version should track the plugin version or have its own versioning.
   - Recommendation: Bump manifest to `version: 2`. The manifest version tracks schema changes, not plugin releases. These are separate concerns.

## Sources

### Primary (HIGH confidence)
- **Codebase analysis** -- Direct examination of all 11 SKILL.md files, manifest.md, plugin.json, and all supporting files in the plugin
- **Phase 10 research** (`.planning/phases/10-coach-command-registration/10-RESEARCH.md`) -- Plugin registration patterns, settings.json format
- **Milestone 2 requirements** (`.planning/REQUIREMENTS.md`) -- FNDS-01, FNDS-02, FNDS-03, RWRK-05 requirement definitions
- **Milestone 2 roadmap** (`.planning/ROADMAP.md`) -- Phase dependency chain, success criteria

### Secondary (MEDIUM confidence)
- [The Ten Telltale Signs of AI-Generated Text](https://www.theaugmentededucator.com/p/the-ten-telltale-signs-of-ai-generated) -- Comprehensive AI writing pattern catalog
- [Don't Write Like AI: "It's Not X, it's Y"](https://www.blakestockton.com/dont-write-like-ai-1-101-negation/) -- Detailed analysis of negation/contrastive AI patterns
- [Wikipedia: Signs of AI Writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) -- Community-maintained AI writing tell catalog
- [The Em Dash Dilemma](https://medium.com/@brentcsutoras/the-em-dash-dilemma-how-a-punctuation-mark-became-ais-stubborn-signature-684fbcc9f559) -- Em dash overuse as AI signature
- [Most Common ChatGPT Words to Avoid](https://walterwrites.ai/most-common-chatgpt-words-to-avoid/) -- Comprehensive overused AI word list
- [A list of words that AI over-uses](https://embryo.com/blog/list-words-ai-overuses/) -- Empirical AI word frequency analysis
- [Buffer: Social Media Hooks](https://buffer.com/resources/social-media-hooks/) -- Psychological techniques for hook writing
- [Buffer: Good Hooks](https://buffer.com/resources/good-hooks/) -- Hook patterns and engagement data
- [LinkedIn Content Optimization 2026](https://redactai.io/blog/content-optimization-strategies) -- Current LinkedIn engagement patterns

### Tertiary (LOW confidence)
- Append-only coaching history log pattern -- Based on domain analysis and existing YAML/markdown patterns in this codebase, not from a specific external source. The pattern is a natural extension of the codebase's conventions.
- Hook calibration controversy gauge -- Synthesized from multiple content marketing sources; no single authoritative framework exists for this specific calibration approach. The four-level gauge (safe/warm/hot/spicy) is original to this project.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- Based entirely on existing codebase patterns and conventions
- Architecture: HIGH -- File structure, schema design, and reference file patterns are direct extensions of Milestone 1 conventions
- Anti-AI-ism patterns: MEDIUM -- Based on multiple credible web sources with empirical data, but the specific coaching framing is original
- Engagement/coaching methodology: MEDIUM -- Synthesized from multiple content marketing sources, adapted to coaching context
- Schema lifecycle design: HIGH -- Status lifecycles follow established patterns (e.g., MDTM task management)
- Pitfalls: HIGH -- Based on direct analysis of current codebase gaps and schema compatibility

**Research date:** 2026-02-27
**Valid until:** 2026-03-29 (30 days -- stable domain, no external dependencies that could change)
