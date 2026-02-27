# Phase 13: Idea Coaching + Ideas Bank - Research

**Researched:** 2026-02-27
**Domain:** Coaching-first ideation skill rewrite, ideas bank persistence (CRUD), proactive idea retrieval, coaching interaction model
**Confidence:** HIGH

## Summary

Phase 13 rewrites the existing `/coach:idea` SKILL.md from an AI-generates-ideas model to a coaching-first discovery model, and adds ideas bank persistence with proactive retrieval. The current skill has 4 modes (generate ideas, mine transcript, check funnel mix, repurpose content) all built around the AI producing output. The rewritten skill must flip this: the coach asks discovery questions, the author generates their own ideas through guided conversation, and ideas persist as markdown files in `content/brands/{name}/ideas/`.

The infrastructure is fully in place from Phase 12. The manifest (v2) defines the idea schema with status lifecycle (raw, shaped, promoted-to-draft), source tagging, and coaching notes. The `ideas/` directory exists per brand (created by setup/new-brand). Three coaching reference files (coaching-principles.md, engagement-checklist.md, hook-calibration.md) are loadable by path. The SKILL.md rewrite is the primary deliverable -- no schema changes, no directory changes, no infrastructure work.

The key design challenge is the coaching interaction model: the skill must start with open-ended discovery questions, respond to author answers with follow-up questions (not idea generation), capture raw ideas as they emerge in conversation, and persist them to disk. This requires careful sequencing of conversational coaching, idea capture, and file operations. The existing edit skill's guided writing mode (Phase A/B/C/D pattern) provides a useful precedent for multi-step coached interaction.

**Primary recommendation:** Rewrite idea/SKILL.md as a coaching-first skill with three modes: (1) Discovery Coaching (the primary mode -- replaces Mode 1), (2) Transcript Mining (kept but reframed as coaching extraction), (3) Ideas Bank Browser (new -- browse/filter/promote existing ideas). Drop Mode 3 (funnel mix) and Mode 4 (repurpose) entirely from the idea skill -- funnel mix is a standalone analytical function and repurposing is a content transformation function, neither of which fit the "idea coaching" scope. These can be surfaced via other skills or a future dedicated skill.

## Standard Stack

This phase involves no external libraries. The "stack" is the existing plugin file structure and markdown/YAML conventions.

### Core

| Component | Version | Purpose | Why Standard |
|-----------|---------|---------|--------------|
| SKILL.md | N/A | Skill instruction document for `/coach:idea` | Follows all 11 existing skill patterns |
| YAML frontmatter | N/A | Structured metadata in idea markdown files | Consistent with all existing schemas |
| Manifest v2 idea schema | N/A | Schema definition for idea files | Already delivered by Phase 12 |
| Coaching reference files | N/A | `.claude/plugins/coach/content/coaching/*.md` | Delivered by Phase 12, loaded by path |

### Supporting

| Component | Purpose | When to Use |
|-----------|---------|-------------|
| funnel-taxonomy.md | TOFU/MOFU/BOFU definitions for tagging ideas | When saving an idea with funnel stage context |
| coaching-principles.md | Coaching stance, anti-AI-ism patterns | Loaded at session start for all coaching interactions |
| engagement-checklist.md | Engagement evaluation criteria | When evaluating whether a shaped idea has engagement potential |
| hook-calibration.md | Controversy/emotion reference | When exploring an idea's hook potential during shaping |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Dropping funnel mix and repurpose modes | Keeping all 4 modes plus adding coaching | Bloated skill with 6+ modes. Funnel mix and repurpose are not ideation -- they are analytical and transformation skills. Keeping them muddies the coaching focus. |
| Single "coaching" mode with no menu | Three explicit modes (discovery, transcript, browser) | Users need different entry points depending on whether they want to explore ideas, process a transcript, or browse existing ideas. Three modes is the minimum that covers the requirement space. |
| Separate `/coach:ideas-bank` skill for browsing | Browser mode inside the idea skill | An extra skill registration adds cognitive overhead. Ideas browsing is naturally part of the ideation workflow -- "what ideas do I already have?" before "let me explore new ones." |

## Architecture Patterns

### Recommended File Structure

No new files or directories are created by this phase. Changes are confined to the existing skill file:

```
.claude/plugins/coach/
├── skills/
│   └── idea/
│       ├── SKILL.md              # REWRITTEN -- coaching-first with 3 modes
│       ├── funnel-taxonomy.md    # KEPT -- still used for idea tagging context
│       └── repurpose-map.md      # KEPT on disk but no longer referenced by idea skill
```

Idea files are written to the already-existing brand directories:

```
content/brands/{name}/ideas/
├── .gitkeep                      # Created by Phase 12 setup/new-brand
├── frustration-with-hiring.md    # Example: idea captured from coaching
├── client-objection-pricing.md   # Example: idea captured from transcript
└── ...
```

### Pattern 1: Coaching-First Discovery Flow

**What:** The skill opens with discovery questions instead of offering to generate ideas. The coach draws out what the author is thinking, feeling, or reacting to -- then helps them shape that raw material into content ideas.

**When to use:** This is the PRIMARY mode of the rewritten skill. It replaces the old Mode 1 (generate content ideas).

**Interaction model:**

```
Phase A: Discovery (open-ended questions)
  - Coach asks 2-3 seed questions (not a menu -- an actual conversation opener)
  - "What frustrated you this week?" / "What did a client say that surprised you?"
  - "What are you seeing in your space that nobody's talking about?"
  - Author responds with raw thoughts

Phase B: Dig Deeper (follow-up questions based on author's response)
  - Coach responds to SPECIFIC things the author said
  - "You mentioned X -- what specifically bothered you about that?"
  - "That's interesting -- who in your audience would relate to this?"
  - "What's the conventional wisdom here, and where do you disagree?"
  - NEVER generate ideas here -- only ask questions that help the author see their own ideas

Phase C: Capture (identify and name emerging ideas)
  - After 2-3 rounds of Q&A, the coach reflects back what it heard:
    "I'm hearing a few potential content ideas in what you said:"
    1. [Idea title] -- based on [specific thing author said]
    2. [Idea title] -- based on [specific thing author said]
  - These are NAMED versions of what the author already said, NOT new ideas
  - Author confirms, modifies, or adds more

Phase D: Save (persist to ideas bank)
  - For each confirmed idea, offer to save to the ideas bank
  - Create the idea file with schema-compliant frontmatter
  - Source: "conversation" | Source detail: summary of the discovery context
  - Status: "raw"
  - Ask if author wants to shape any idea further (enter shaping sub-flow)
```

**Why this pattern:** It directly satisfies the success criteria: "the coach responds to what the author says, never generates ideas on the author's behalf." The Phase C reflection is a naming exercise, not generation -- it mirrors back what the author produced. The multi-phase structure follows the edit skill's guided writing precedent (Phase A/B/C/D).

**Critical coaching rules (from coaching-principles.md):**
1. Default to questions before suggestions
2. Never generate content the author did not ask for
3. The author writes; the coach evaluates, asks, and suggests
4. Respond to SPECIFIC things the author said -- no generic follow-ups

### Pattern 2: Idea Shaping Sub-Flow

**What:** When an author wants to develop a raw idea further, the coach guides them through shaping it into something more concrete -- without writing for them.

**Shaping questions:**
```
- "Who in your ICP would care about this most? Why?"
- "What's the one thing you want someone to take away?"
- "Is this a hot take, a helpful guide, or a personal story?"
- "What would be the hook -- what stops someone from scrolling?"
- "What funnel stage does this serve -- awareness (TOFU), expertise (MOFU), or conversion (BOFU)?"
```

**After shaping:**
- Update the idea file: status changes from `raw` to `shaped`
- Append coaching notes with dated session entry
- Add/update tags based on shaping conversation
- Offer to promote to draft (`/coach:write`) if the idea feels ready

**Status update pattern (frontmatter):**
```yaml
# Before shaping:
status: raw

# After shaping:
status: shaped
updated: 2026-02-27
tags: [hiring, frustration, contrarian]
```

**Coaching notes append pattern (body):**
```markdown
## Coaching Notes

### 2026-02-27
- Explored angle: frustration with candidates who interview well but can't execute
- Author sees this as a contrarian take: "The resume is the least useful part of hiring"
- Hook potential: recognition + surprise pattern
- ICP resonance: hiring managers who've been burned
- Next: consider pairing with a personal story from a recent bad hire
```

### Pattern 3: Transcript Mining as Coached Extraction

**What:** The existing Mode 2 (mine a transcript) is kept but reframed. Instead of the AI extracting themes and generating ideas from the transcript, the coach reads the transcript and asks the author what stood out to THEM, then helps them pull out ideas.

**Interaction model:**
```
1. Author pastes transcript
2. Coach reads and identifies 3-5 notable moments (quotes, themes, tensions)
3. Coach presents these as observations, not ideas:
   "I noticed a few moments that could be content-rich:"
   - "Your client said [exact quote] -- that seems like a strong reaction"
   - "You repeated [theme] three times -- seems like this matters to you"
   - "There's a tension between [X] and [Y] in this conversation"
4. Coach asks: "Which of these resonated with you? Which would your audience care about?"
5. Author selects and discusses
6. Coach follows the discovery flow (Pattern 1, Phases B-D) from there
7. Ideas saved with source: "transcript" and source_detail from the conversation
```

**Why this pattern:** Transcript mining is a legitimate input channel -- authors have real conversations that contain content gold. But the old mode had the AI generating 5-10 fully formed ideas with hooks and funnel stages. The reframed version has the coach SURFACING moments and the author DECIDING which ones matter.

### Pattern 4: Ideas Bank Browser

**What:** A new mode that lets authors browse, filter, and manage their existing ideas bank. This satisfies PRST-03 (browsable by recency/source/tag) and PRST-04 (proactive surfacing).

**Browsing operations:**
```
1. List all ideas for a brand (default: sorted by most recent)
2. Filter by status (raw | shaped | promoted-to-draft)
3. Filter by source (conversation | transcript | brain-dump | reaction | session)
4. Filter by tag
5. View a specific idea (show full content + coaching notes)
6. Shape an existing idea (enter shaping sub-flow from Pattern 2)
7. Promote an idea to draft (create stub draft, link both files)
```

**Presentation format (list view):**
```
## Ideas Bank: {brand} (N ideas)

| # | Title | Status | Source | Tags | Last Updated |
|---|-------|--------|--------|------|--------------|
| 1 | Frustration with hiring | raw | conversation | hiring, contrarian | 2026-02-27 |
| 2 | Client objection on pricing | shaped | transcript | pricing, objection-handling | 2026-02-26 |
| 3 | Why process beats talent | promoted | session | process, hiring | 2026-02-25 |

Filter: [status] [source] [tag] or pick a number to view/shape
```

**Implementation via Glob + Read:**
- Glob `content/brands/{name}/ideas/*.md` (excluding .gitkeep)
- For each file, Read frontmatter to extract title, status, source, tags, updated
- Sort by `updated` field descending (most recent first)
- Present in table format
- User can filter by typing a status, source, or tag name

### Pattern 5: Proactive Idea Surfacing at Session Start

**What:** When the idea skill starts (any mode), it proactively checks the ideas bank and surfaces relevant context before proceeding. This satisfies PRST-04 and success criteria #3.

**Implementation:**
```
Step 0 (before mode selection): Check ideas bank
1. Glob content/brands/{name}/ideas/*.md
2. If ideas exist:
   a. Count by status: N raw, N shaped, N promoted
   b. Surface the 2-3 most recently updated ideas (read frontmatter only)
   c. Present: "You have N ideas in your bank for {brand}. Here are the most recent:"
      - [title] (status: raw, last updated: date)
      - [title] (status: shaped, last updated: date)
   d. "Want to work on an existing idea, or explore something new?"
3. If no ideas exist:
   a. Skip surfacing, proceed directly to mode selection
   b. After first idea is captured, mention: "This is your first idea in the bank for {brand}!"
```

**Critical rule:** Surfacing is a brief summary (3-5 lines max), not a full dump of the ideas bank. It should not overwhelm the session start. If the author has 50 ideas, show the 3 most recent and note the total count.

### Pattern 6: Idea Promotion to Draft (Bidirectional Linking)

**What:** When an idea is ready to become a draft, the skill creates a stub draft file and links both files bidirectionally.

**Promotion flow:**
```
1. Author selects a shaped idea and says "I want to write this"
2. Coach asks: "Which platform -- LinkedIn or newsletter?"
3. Create draft file at content/brands/{name}/drafts/{slug}.md:
   ---
   brand: {name}
   platform: {platform}
   date: {today}
   topic: {idea title}
   status: stub
   source_idea: {idea-filename}.md
   ---

   [Draft content will be written here via /coach:write]

4. Update idea file frontmatter:
   status: promoted-to-draft
   promoted_to: {draft-filename}.md
   updated: {today}

5. Suggest: "Your idea is now a draft stub. Run /coach:write {brand} to start writing it."
```

**Why bidirectional:** The manifest schema defines `promoted_to` on ideas (forward link) and `source_idea` on drafts (backlink). Both must be set during promotion. This allows the write skill (Phase 15) to trace a draft back to its source idea and display the coaching notes context.

### Pattern 7: Slug Generation for Idea Files

**What:** Idea files need filesystem-friendly slugs derived from the working title.

**Rules:**
```
1. Take the idea's working title
2. Convert to lowercase
3. Replace spaces with hyphens
4. Strip characters that are not lowercase letters, numbers, or hyphens
5. Truncate to 50 characters (at a word boundary if possible)
6. If slug already exists in the ideas directory, append -2, -3, etc.
```

**Source:** This follows the exact pattern already used by new-brand/SKILL.md Step 1 for brand name normalization, and matches the implicit slug pattern used by write/SKILL.md when saving drafts.

### Anti-Patterns to Avoid

- **AI-generated idea lists.** The entire point of this rewrite is to eliminate the AI generating ideas on the author's behalf. The old Mode 1 generates 5-7 fully formed ideas with titles, pillars, hooks, funnel stages, and platforms. The new skill must NEVER produce this kind of output. The coach reflects back what the author said, helps them name it, and helps them develop it.

- **Discovery questions as a menu.** The discovery phase should feel like a conversation, not a form. "Pick a question: (1) What frustrated you? (2) What surprised a client?" is wrong. Instead: "What's been on your mind this week? Any conversations, frustrations, or moments where you thought 'someone needs to hear this'?"

- **Over-structuring the shaping process.** Shaping should be responsive to the specific idea. Not every idea needs ICP analysis, funnel tagging, and hook exploration. The coach should follow the author's energy and only introduce structure when it serves the idea.

- **Loading all idea files into context.** For browsing, read frontmatter only (first few lines of each file) for the list view. Only read full file content when the author selects a specific idea. This prevents context bloat when a brand has many ideas.

- **Requiring coaching-principles.md before any interaction.** Load coaching-principles.md once at session start (Step 0), not repeatedly. The file is ~85 lines -- load it once and apply throughout.

- **Generating ideas during transcript mining.** The reframed transcript mode surfaces moments from the transcript and asks the author which ones resonate. It does not produce "5-10 content ideas" with hooks and funnel stages like the old version.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Idea file schema | Custom frontmatter format | Manifest v2 idea schema (already defined) | Schema is the single source of truth, already validated in Phase 12 |
| Coaching stance/tone | Inline coaching rules in SKILL.md | Load coaching-principles.md at session start | Centralized reference file, shared across all coaching skills |
| Idea status validation | Custom status checking logic | Use the three-value enum from manifest: raw, shaped, promoted-to-draft | Simple, well-defined lifecycle |
| Slug generation | New slug algorithm | Follow existing pattern from new-brand (lowercase, hyphens, strip specials, truncate to 50) | Consistency across all slug-generating skills |
| Directory creation | Logic to create ideas/ directory | Already handled by setup/new-brand (Phase 12) | Skill should assume the directory exists; if it does not, suggest /coach:setup |
| Anti-AI-ism checking | Inline word lists | coaching-principles.md Anti-AI-ism Patterns section | Already centralized, extensible, loaded by path |
| Engagement evaluation | Ad-hoc engagement advice | engagement-checklist.md criteria | Structured, consistent evaluation criteria |

**Key insight:** Phase 12 delivered ALL the infrastructure this phase needs. The only deliverable is the rewritten SKILL.md itself. No schemas, no directories, no reference files need to change.

## Common Pitfalls

### Pitfall 1: Coach Accidentally Generates Ideas

**What goes wrong:** Despite the coaching intent, the AI defaults to its strongest behavior -- generating content. The SKILL.md instructions need to be explicit enough to override the model's default completion tendencies.

**Why it happens:** Language models are trained to be helpful by producing content. "Help the user brainstorm ideas" naturally leads to "here are some ideas." The coaching model requires the AI to resist this impulse.

**How to avoid:** Use explicit prohibitions in the SKILL.md:
- "NEVER generate a list of content ideas"
- "NEVER produce titles, hooks, or angles the author did not say first"
- "Your only outputs in the discovery phase are: questions, reflections of what the author said, and named versions of ideas the author articulated"
- Frame the Phase C capture as "I'm hearing these potential ideas IN WHAT YOU SAID" not "Here are some ideas BASED ON what you said"

**Warning signs:** The skill produces numbered lists of ideas with titles and descriptions before the author has articulated anything specific.

### Pitfall 2: Discovery Questions Feel Like a Survey

**What goes wrong:** The discovery phase degenerates into a list of questions presented all at once, making the author feel interrogated rather than coached.

**Why it happens:** Presenting all seed questions simultaneously is easier to specify in a SKILL.md than specifying a conversational flow.

**How to avoid:** Specify that discovery opens with ONE conversational question (or a natural pair), not a list. Follow-up questions must be RESPONSIVE to the author's answer, not pre-scripted. The skill should provide example questions as a POOL the coach can draw from, not a sequence to follow.

**Warning signs:** The coach presents 5+ questions as a numbered list and waits for the author to answer each one.

### Pitfall 3: Ideas Bank Browsing Loads Too Much Context

**What goes wrong:** When browsing ideas, the skill reads full file contents for every idea, filling the context window with content that is not needed for the list view.

**Why it happens:** Using Read without specifying a line limit, or reading the full body when only frontmatter is needed.

**How to avoid:** For list/browse views, read only the frontmatter of each idea file (first 10-15 lines). Only read the full file when the author selects a specific idea to view or shape. The SKILL.md should specify this explicitly.

**Warning signs:** Browsing a brand with 20+ ideas causes slow responses or context overflow.

### Pitfall 4: Proactive Surfacing Overwhelms the Session Start

**What goes wrong:** The session starts with a long dump of all existing ideas, burying the coaching conversation under a wall of prior context.

**Why it happens:** Eagerness to surface everything the author has previously captured.

**How to avoid:** Limit proactive surfacing to:
- Total count by status (one line: "You have 12 ideas: 8 raw, 3 shaped, 1 promoted")
- The 2-3 most recently updated ideas (title + status + date only)
- A single prompt: "Want to work on one of these, or explore something new?"

**Warning signs:** Session start takes more than 10 lines before the author gets to do anything.

### Pitfall 5: Losing the Transcript Mining Value

**What goes wrong:** By reframing transcript mining as coached extraction, the actual extraction quality drops -- the coach surfaces vague observations instead of specific, usable moments.

**Why it happens:** Overcorrecting from "AI generates ideas" to "AI asks questions about everything."

**How to avoid:** The transcript mode should still do substantive analysis. The coach should identify SPECIFIC moments: exact quotes, recurring themes with evidence, tensions between stated positions. What changes is that the coach presents these as observations for the author to react to, not as finished ideas. The extraction quality must remain high -- what changes is the author's role in deciding what to do with the extracted material.

**Warning signs:** Transcript mode outputs generic observations like "there were some interesting moments" instead of specific quotes and themes.

### Pitfall 6: Promotion Creates Orphaned Links

**What goes wrong:** An idea is promoted to draft, but the draft file or the idea file link is wrong, creating broken bidirectional links.

**Why it happens:** The slug used for the draft filename does not match the value written to the idea's `promoted_to` field, or vice versa.

**How to avoid:** Generate the draft slug once, then use the EXACT same value for both: (1) the draft filename, and (2) the `promoted_to` field in the idea file. Similarly, use the EXACT idea filename (not slug, but filename including .md) for the draft's `source_idea` field. Include explicit instructions in the SKILL.md to verify both links are written correctly.

**Warning signs:** An idea shows `promoted_to: my-draft.md` but the actual draft file is `my-draft-2.md` due to deduplication.

## Code Examples

### Example Idea File (raw)

```yaml
---
brand: agency
title: The resume is the least useful part of hiring
status: raw
source: conversation
source_detail: "coaching session 2026-02-27"
created: 2026-02-27
updated: 2026-02-27
tags: [hiring, contrarian]
---

## Core Idea

Most agencies hire based on resumes and portfolios. But the best hires I've made
came from people whose resumes were unremarkable. The skill that matters -- the ability
to figure things out under pressure -- doesn't show up on paper. Hiring is broken
because we're optimizing for the wrong signal.
```

### Example Idea File (shaped)

```yaml
---
brand: agency
title: The resume is the least useful part of hiring
status: shaped
source: conversation
source_detail: "coaching session 2026-02-27"
created: 2026-02-27
updated: 2026-02-27
tags: [hiring, contrarian, hot-take]
---

## Core Idea

Most agencies hire based on resumes and portfolios. But the best hires I've made
came from people whose resumes were unremarkable. The skill that matters -- the ability
to figure things out under pressure -- doesn't show up on paper. Hiring is broken
because we're optimizing for the wrong signal.

## Coaching Notes

### 2026-02-27
- Angle: contrarian take challenging resume-first hiring
- ICP resonance: agency owners who've hired wrong and know the pain
- Hook potential: recognition + surprise ("You've read 50 resumes this month. None of them told you what you actually needed to know.")
- Controversy gauge: Hot -- directly challenges standard hiring practice
- Funnel stage: TOFU -- broad appeal, relatable frustration
- Platform: LinkedIn -- drives comments from people with hiring stories
- Next: promote to draft, consider pairing with a specific bad-hire story
```

### Example Idea File (promoted-to-draft)

```yaml
---
brand: agency
title: The resume is the least useful part of hiring
status: promoted-to-draft
source: conversation
source_detail: "coaching session 2026-02-27"
created: 2026-02-27
updated: 2026-02-27
tags: [hiring, contrarian, hot-take]
promoted_to: resume-least-useful-hiring.md
---

## Core Idea

[same content]

## Coaching Notes

[same content]
```

### Example Stub Draft (created during promotion)

```yaml
---
brand: agency
platform: linkedin
date: 2026-02-27
topic: The resume is the least useful part of hiring
status: stub
source_idea: the-resume-is-the-least-useful-part-of-hiring.md
---

[Draft content will be written here via /coach:write]
```

### Discovery Coaching Flow Example

```
COACH: What's been on your mind lately? Any conversations, frustrations, or moments
where you thought "someone needs to hear this"?

AUTHOR: I've been frustrated with hiring lately. We've done 3 rounds of interviews
for a senior dev role and every candidate looks great on paper but bombs the
take-home project.

COACH: That's a common pain point. What specifically falls apart in the take-home?
Is it the technical quality, or something else?

AUTHOR: It's not the code quality -- it's the problem-solving approach. They write
clean code but can't figure out what to build. Like they need someone to tell them
exactly what to do.

COACH: So the gap is between "can execute instructions" and "can figure out what
needs doing." That's a really specific observation. Do you think your ICP --
agency owners -- are seeing the same thing?

AUTHOR: 100%. Every agency owner I talk to has this exact complaint. We're all
hiring for the wrong thing.

COACH: I'm hearing a potential content idea in what you're saying:

1. **"The resume is the least useful part of hiring"** -- based on your observation
   that the skill that matters (figuring out what to build) doesn't show up on paper
   or in interviews

Does that capture what you're thinking? Want to name it differently, or does that
work as a starting point?

AUTHOR: That's exactly it. Save it.

COACH: Saved to your ideas bank. Here's what I captured:
[shows idea file summary]

Want to develop this further right now, or explore another idea?
```

### Proactive Surfacing Example

```
COACH: Loading your agency brand context...

You have 5 ideas in your bank:
- "The resume is the least useful part of hiring" (shaped, 2026-02-27)
- "Why fixed-price projects fail" (raw, 2026-02-26)
- "Client onboarding as a competitive advantage" (raw, 2026-02-25)

Want to work on an existing idea, explore something new, or browse your full ideas bank?
```

### SKILL.md Allowed-Tools Update

```yaml
allowed-tools: [Read, Write, Edit, Glob, Grep]
```

The current idea skill uses `[Read, Glob, Grep]`. The rewrite needs `Write` for creating idea files and `Edit` for updating frontmatter (status changes, adding promoted_to links, appending coaching notes). This matches the write skill's tool set.

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| AI generates 5-7 ideas with hooks/pillars/stages | Coach asks discovery questions, author articulates ideas | Phase 13 (this phase) | Author owns ideation; AI coaches |
| No idea persistence | Ideas saved as markdown per brand with status lifecycle | Phase 13 (this phase) | Ideas survive across sessions |
| No proactive context | Ideas bank surfaced at session start | Phase 13 (this phase) | Author starts with full awareness of existing ideas |
| Transcript mining generates finished ideas | Coach surfaces moments, author decides what matters | Phase 13 (this phase) | Preserves extraction quality while giving author agency |
| 4 modes (generate, transcript, funnel, repurpose) | 3 modes (discovery, transcript, browser) | Phase 13 (this phase) | Focused skill -- funnel/repurpose do not belong in idea coaching |

## Scope Decisions

### What Stays in This Skill

1. **Discovery coaching** -- the primary mode, replacing AI-generated idea lists
2. **Transcript mining** -- reframed as coached extraction, not AI generation
3. **Ideas bank browsing** -- new mode for reviewing, filtering, and managing existing ideas
4. **Idea shaping** -- sub-flow for developing raw ideas through coaching
5. **Idea promotion** -- creating stub drafts with bidirectional links
6. **Proactive surfacing** -- showing relevant existing ideas at session start

### What Leaves This Skill

1. **Funnel mix check (old Mode 3)** -- This is an analytical function, not ideation. It reads content files, counts funnel stages, and presents a balance chart. It does not involve coaching or ideas. Recommendation: defer to a future `/coach:analyze` or `/coach:funnel` skill, or keep it as a standalone mode in a future Phase 16-17 pass. The funnel-taxonomy.md supporting file remains in the skill directory for reference when tagging ideas.

2. **Content repurposing (old Mode 4)** -- This is a content transformation function. It takes existing content and reshapes it for another platform. It does not involve ideation or coaching. Recommendation: defer to a future `/coach:repurpose` skill. The repurpose-map.md supporting file remains in the skill directory.

**Rationale for removing these:** The Phase 13 success criteria focus entirely on coaching-first ideation, ideas persistence, and proactive retrieval. Neither funnel analysis nor content repurposing are mentioned in the requirements (RWRK-04, PRST-03, PRST-04). Keeping them would dilute the coaching focus and add modes that do not fit the "idea coaching" framing. Users who relied on these modes can still access the underlying content (funnel-taxonomy.md, repurpose-map.md) and these functions can be resurfaced in dedicated skills later.

### What Gets Updated in This Skill

1. **allowed-tools** -- Add `Write` and `Edit` (needed for idea file CRUD)
2. **description** -- Updated to reflect coaching-first ideation and ideas bank management
3. **Brand context loading** -- Now also loads coaching-principles.md at session start
4. **Voice isolation rules** -- Carried forward unchanged from current skill

## Open Questions

1. **Whether funnel-taxonomy.md should still be read during idea tagging**
   - What we know: The old skill used funnel-taxonomy.md for Mode 3 (funnel mix check). The new skill drops Mode 3 but still tags ideas with funnel stage during shaping.
   - What's unclear: Should the shaping sub-flow load funnel-taxonomy.md to help with tagging, or is the coach's built-in knowledge of TOFU/MOFU/BOFU sufficient?
   - Recommendation: Do not load funnel-taxonomy.md during shaping. The coach can reference TOFU/MOFU/BOFU concepts from coaching-principles.md context and general knowledge. Loading an additional file for a single optional frontmatter field is overhead. If the author needs detailed funnel guidance, they can ask.

2. **How many discovery seed questions to provide in the SKILL.md**
   - What we know: The skill needs a pool of discovery questions the coach can draw from.
   - What's unclear: How many questions to include, and whether they should be categorized (by source type: frustration, observation, reaction, conversation).
   - Recommendation: Provide 8-12 seed questions organized by category. The coach selects 1-2 from relevant categories based on context, not the full list. Categories: Frustration/pain, Observation/insight, Conversation/reaction, Contrarian take.

3. **Whether the repurpose-map.md file should be moved or deleted**
   - What we know: The new skill no longer references repurpose-map.md. It sits in the skill directory unused.
   - What's unclear: Whether to leave it for a future repurpose skill or clean it up now.
   - Recommendation: Leave it in place. Moving or deleting it is out of scope for Phase 13. A future skill can reference it by its current path.

## Sources

### Primary (HIGH confidence)
- **Codebase analysis** -- Direct examination of idea/SKILL.md (current 4-mode implementation), all supporting files, manifest v2 schema, coaching reference files, and all 11 existing skill patterns
- **Phase 12 research and verification** -- `.planning/phases/12-foundations/12-RESEARCH.md` and `12-VERIFICATION.md` confirm all infrastructure is in place
- **Milestone 2 requirements** -- `.planning/REQUIREMENTS.md` for RWRK-04, PRST-03, PRST-04 definitions
- **Milestone 2 roadmap** -- `.planning/ROADMAP.md` for Phase 13 success criteria and dependency chain
- **coaching-principles.md** -- Coaching stance rules that govern the interaction model
- **manifest.md v2** -- Idea schema definition (frontmatter, sections, status lifecycle)

### Secondary (MEDIUM confidence)
- **Edit skill guided writing pattern** -- Phase A/B/C/D multi-step coached interaction as a structural precedent for the discovery flow
- **New-brand slug generation** -- Slug normalization pattern (lowercase, hyphens, strip specials, 50-char limit) as precedent for idea file naming

### Tertiary (LOW confidence)
- **Funnel mix / repurpose scope decision** -- The recommendation to remove these modes is based on requirements analysis and scope discipline, not on user feedback or testing. If the author actively uses these modes, removing them is a regression. This should be confirmed during planning.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- No new infrastructure; all components delivered by Phase 12
- Architecture: HIGH -- Patterns follow established skill conventions with coaching-first reframing
- Coaching interaction model: HIGH -- Directly specified by requirements and coaching-principles.md
- Ideas bank persistence: HIGH -- Schema defined in manifest v2, directory structure in place
- Scope decisions (mode removal): MEDIUM -- Requirements-based reasoning, but user impact is not validated
- Pitfalls: HIGH -- Based on direct analysis of common LLM coaching failure modes and codebase patterns

**Research date:** 2026-02-27
**Valid until:** 2026-03-29 (30 days -- stable domain, no external dependencies)
