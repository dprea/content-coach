# Phase 15: Write Coaching + Draft Persistence - Research

**Researched:** 2026-02-27
**Domain:** Coaching-first write skill rewrite, section-by-section coaching, draft persistence with lifecycle states, session resumption, reaction post coaching
**Confidence:** HIGH

## Summary

Phase 15 rewrites the existing `/coach:write` SKILL.md from a generation-first workflow ("AI drafts the post") to a coaching-first workflow ("author writes each section, coach evaluates and suggests phrase-level improvements"). The current write skill is a 7-step linear flow: resolve brand, load context, select/generate hook, collect topic, AI drafts content, format for platform, present and iterate. The new skill replaces this with a coaching flow where the author writes the hook, body, and CTA one section at a time, with the coach providing evaluation and phrase-level suggestions at each step.

In addition to the coaching rework, Phase 15 adds three new capabilities: (1) draft persistence -- drafts are saved as markdown files with lifecycle states (stub, in-progress, review, final) and an append-only coaching history log; (2) session resumption -- at session start, the skill detects in-progress drafts and offers to resume with context restored from coaching history; (3) reaction post mode -- when the author is reacting to someone else's content, the coach helps craft both a standalone post and an authentic comment on the original.

All infrastructure is in place. The extended draft schema is already defined in the manifest (version 2) with status lifecycle, source_idea backlink, emotion and goal fields, and coaching history section. The coaching reference files (coaching-principles.md, engagement-checklist.md, hook-calibration.md) are already delivered. The ideas bank already supports idea-to-draft promotion with bidirectional linking. The hook skill already has Build mode with coaching-first patterns and anti-generation prohibitions. The write skill rewrite follows these established patterns.

**Primary recommendation:** Rewrite write/SKILL.md as a coaching-first section-by-section writing flow. The skill has two entry modes: (1) New Draft -- author starts fresh or from a promoted idea stub; (2) Resume Draft -- author continues an in-progress draft. Both modes flow through the same section-by-section coaching: Step 0 (load coaching principles), Step 1 (resolve brand + platform), Step 2 (detect in-progress drafts and offer resume), Step 3 (establish intent -- emotion and post goal), Step 4 (hook coaching), Step 5 (body coaching), Step 6 (CTA coaching), Step 7 (full-post evaluation), Step 8 (save draft with coaching history). A separate Reaction Post Mode handles the post + comment pairing requirement. The `allowed-tools` must include Write and Edit (in addition to Read, Glob, Grep) because this skill creates and updates draft files.

## Standard Stack

This phase involves no external libraries. The "stack" is the existing plugin file structure and markdown/YAML conventions.

### Core

| Component | Version | Purpose | Why Standard |
|-----------|---------|---------|--------------|
| SKILL.md | N/A | Skill instruction document for `/coach:write` | Follows all existing skill patterns |
| coaching-principles.md | N/A | Coaching stance, anti-AI-ism patterns | Delivered by Phase 12, loaded by path |
| engagement-checklist.md | N/A | Open loops, tension, CTA, ICP resonance evaluation | Delivered by Phase 12, loaded during evaluation |
| hook-calibration.md | N/A | Controversy gauge, emotional drivers | Delivered by Phase 12, used for hook coaching |
| critique-rubric.md | N/A | 5-dimension evaluation framework | Delivered by Phase 5, used for full-post evaluation |
| linkedin-guide.md | N/A | LinkedIn formatting rules and character limits | Delivered by Phase 4, loaded for platform formatting |
| newsletter-guide.md | N/A | Newsletter formatting rules and word counts | Delivered by Phase 4, loaded for platform formatting |
| manifest.md | v2 | Extended draft schema definition | Delivered by Phase 12, defines draft frontmatter and coaching history format |

### Supporting

| Component | Purpose | When to Use |
|-----------|---------|-------------|
| Brand profiles | Voice context, ICP, golden sentences | Always loaded for the target brand |
| Writing samples | Voice reference for evaluation | Loaded when available (1-2 most recent) |
| Best-performing posts | Quality benchmark | Loaded when available (1 most recent) |
| Proven hooks | Author's own hook patterns | Referenced during hook coaching for context |
| Ideas bank | Source ideas for stubs | Read when a draft has a source_idea backlink |
| Hook templates | Structural templates for hook coaching | Available via dual-search if author wants template guidance |
| Framework formulas | Copywriting structural guidance | Referenced if author needs body structure suggestions |
| Platform playbooks | Platform-specific strategy | Referenced for platform-appropriate coaching |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Section-by-section coaching (hook, body, CTA) | Full-draft coaching (author writes everything, coach evaluates once) | Section-by-section catches problems early and provides iterative feedback. Full-draft coaching risks the author writing an entire post with a weak hook or wrong tone, requiring major revision. Section-by-section is specified by the requirements and matches the edit skill's guided writing pattern. |
| Inline draft persistence (save during skill) | Post-session save prompt only | Inline persistence means the draft is saved at every step, so partial work is never lost. Post-session save risks losing context if the session ends unexpectedly. The already-defined schema supports progressive saves. |
| Coaching history as append-only markdown sections | Coaching history as structured YAML | Markdown H3 subsections are already defined in the manifest schema. They allow free-text context, coaching decisions, and next steps without a rigid structure. YAML would be harder to write and read for this purpose. |
| Reaction post as a mode within /coach:write | Separate /coach:react skill | Reaction posts are still written posts -- they share 90% of the coaching flow (brand, platform, hook, body, CTA). A separate skill would duplicate most of the logic. A mode within /coach:write keeps the single skill focused while handling the post + comment pairing as a variant. |

## Architecture Patterns

### Recommended File Structure

No new directories or reference files are created by this phase. Changes are confined to the existing write skill file and its supporting guides (which are already in place):

```
.claude/plugins/coach/
├── skills/
│   └── write/
│       ├── SKILL.md              # REWRITTEN -- coaching-first section-by-section flow
│       ├── linkedin-guide.md     # EXISTING -- unchanged
│       └── newsletter-guide.md   # EXISTING -- unchanged
├── content/
│   ├── coaching/
│   │   ├── coaching-principles.md # EXISTING -- loaded at session start
│   │   ├── engagement-checklist.md # EXISTING -- loaded during evaluation
│   │   └── hook-calibration.md   # EXISTING -- loaded during hook coaching
│   └── hooks/templates/          # EXISTING -- available for hook coaching
├── skills/
│   └── edit/
│       └── critique-rubric.md    # EXISTING -- loaded for full-post evaluation

Draft files created by the skill:
content/brands/{name}/drafts/{slug}.md  # Created/updated by the skill
```

### Pattern 1: Coaching-First Section-by-Section Flow

**What:** The author writes each section (hook, body, CTA) one at a time. After each section, the coach evaluates what the author wrote and provides phrase-level suggestions. The coach does NOT write the sections.

**When to use:** This replaces the current generation-first flow entirely. The current Step 5 ("Draft content -- generate the full draft") is removed.

**Interaction model:**

```
Step 3: Establish Intent (BEFORE any writing)
  - Coach asks: "What emotion do you want this post to evoke?"
  - Coach asks: "What's the goal of this post -- what should the reader think, feel, or do?"
  - These answers are stored in the draft frontmatter (emotion, goal fields)
  - Accept 1-2 answers conversationally. Do NOT require both before proceeding.
  - If resuming a draft, these are already set -- confirm or update.

Step 4: Hook Coaching
  - Coach provides brief pre-coaching context (patterns from best posts, template suggestions)
  - Author writes the hook
  - Coach evaluates: controversy gauge, emotional driver, character count (LinkedIn),
    alignment to stated emotion/goal, open loop quality
  - Coach suggests 1-2 phrase-level improvements (NOT a rewrite)
  - Author revises or accepts. Move to Step 5.

Step 5: Body Coaching
  - Coach references what the hook promised and the author's stated goal
  - Author writes the body
  - Coach evaluates: coherence with hook, ICP resonance, structure/pacing,
    tension building, alignment to original idea (if from ideas bank)
  - Coach suggests 1-2 phrase-level improvements for the weakest section
  - Author revises or accepts. Move to Step 6.

Step 6: CTA Coaching
  - Coach provides platform-appropriate CTA guidance
  - Author writes the CTA
  - Coach evaluates: specificity, platform fit, connection to content,
    friction level, comment-driving potential (LinkedIn)
  - Coach suggests one alternative CTA option
  - Author revises or accepts. Move to Step 7.

Step 7: Full-Post Evaluation
  - Assemble hook + body + CTA
  - Load engagement-checklist.md
  - Evaluate the complete piece against:
    * Coherence (does it hang together?)
    * Alignment to original idea and stated emotion/goal
    * ICP resonance (is the reader the hero?)
    * Open loops (hook creates one, body resolves it satisfyingly)
    * Tension (builds before resolving, stakes are clear)
    * Anti-AI-ism patterns (flag any tells)
    * Platform formatting (load the appropriate guide)
  - Present the full piece formatted for platform
  - Present engagement evaluation with brief coaching notes
  - Author iterates or accepts

Step 8: Save Draft
  - Save/update the draft file with coaching history appended
```

**Why this pattern:** It directly satisfies RWRK-01 (section-by-section coaching, phrase-level suggestions, ICP resonance evaluation) and follows the Phase A/B/C/D coaching pattern established by the idea and hook skills, adapted for writing's sequential nature. Each section gets coaching before the next begins, catching misalignment early.

### Pattern 2: Draft Persistence with Progressive Save

**What:** The draft file is created or updated at key points during the session. The coaching history section captures session context as an append-only log.

**Implementation:**

```
Draft creation/update points:
1. After Step 3 (intent established) -- create draft file as 'stub' if new,
   or update emotion/goal if changed
2. After Step 4 (hook written) -- update status to 'in-progress', save hook text
3. After Step 5 (body written) -- update draft with body text
4. After Step 6 (CTA written) -- update draft with CTA text
5. After Step 7 (full evaluation) -- update status to 'review' if author is satisfied
6. After final approval -- update status to 'final'

Draft file format (matching manifest v2 schema):
---
brand: {name}
platform: {platform}
date: {YYYY-MM-DD}
topic: "{topic}"
status: {stub | in-progress | review | final}
source_idea: {idea-filename.md}      # if promoted from idea
emotion: "{author's stated emotion}"  # from Step 3
goal: "{author's stated goal}"        # from Step 3
funnel_stage: {tofu | mofu | bofu}    # if identified
---

## Hook

{Author's hook text}

## Body

{Author's body text}

## CTA

{Author's CTA text}

## Coaching History

### {YYYY-MM-DD} Session

- **Intent:** emotion: {emotion}, goal: {goal}
- **Hook coaching:** {key feedback, what was revised, controversy gauge reading}
- **Body coaching:** {key feedback, structure notes, ICP resonance observations}
- **CTA coaching:** {key feedback, platform-specific notes}
- **Full evaluation:** {overall assessment, engagement checklist highlights}
- **Status at end:** {status}
- **Next steps:** {what remains to be done, if anything}
```

**Why this pattern:** Progressive save means no work is lost if the session ends unexpectedly. The coaching history captures enough context for session resumption (Pattern 3) without requiring the author to re-explain anything. The draft format uses H2 sections for content (Hook, Body, CTA) and the Coaching History section from the manifest schema.

### Pattern 3: Session Resumption

**What:** At session start (before asking what to write), the skill checks for in-progress drafts and offers to resume.

**Implementation:**

```
Step 2: Detect in-progress drafts

1. Glob content/brands/{name}/drafts/*.md
2. For each draft file, read frontmatter (first 10-15 lines) to extract:
   - status, topic, date, emotion, goal
3. Filter for status: stub | in-progress | review
   (These are "resumable" states -- 'final' drafts are done)
4. If resumable drafts found, present them:

   "You have {N} drafts in progress for {brand}:"
   - "{topic}" ({status}, last updated: {date}) -- emotion: {emotion}, goal: {goal}

   "Want to continue one of these, or start something new?"

5. If author selects a draft to resume:
   a. Read the FULL draft file
   b. Load the Coaching History section -- read the most recent session entry
   c. Restore context: emotion, goal, what sections are complete, last coaching notes
   d. Tell the author where they left off:
      "Last time we worked on '{topic}'. You had written the {hook/hook+body/etc.}.
       {Summary of last session's coaching notes}.
       {Next steps from last session}.
       Ready to pick up where you left off?"
   e. Jump to the appropriate section step (if hook done, go to body coaching)

6. If author starts a new draft, proceed to Step 3 (establish intent)
```

**Why this pattern:** Session resumption is the key differentiator of PRST-02. The coaching history log provides all the context the coach needs to resume without the author re-explaining. The skill reads the most recent session entry's "Next steps" to know exactly where to pick up. This follows the same proactive surfacing pattern established by the idea skill (Phase 13, Step 3).

### Pattern 4: Reaction Post Mode (Post + Comment Pairing)

**What:** When the author is reacting to someone else's content, the coach helps craft both a standalone post AND an authentic comment on the original.

**Implementation:**

```
Detecting reaction post intent:
- During Step 3 (establish intent), if the author mentions reacting to,
  responding to, or commenting on someone else's content -- enter Reaction Post Mode
- OR detect from the source idea: if the idea has source: "reaction" in frontmatter
- Ask: "Are you reacting to someone else's content? If so, paste the original
  post or share what it said."

Reaction Post Mode flow:
1. Collect the original post (author pastes it or describes it)
2. Establish the author's reaction: "What's your take on this? Where do you
   agree or disagree?"
3. Coach through the standalone post using the normal section-by-section flow
   (hook, body, CTA) -- but with the added lens of:
   - Does the post stand alone? (Someone who hasn't seen the original should
     understand it)
   - Does it add the author's unique perspective? (Not just "I agree with this")
   - Does it credit the original without being a summary?
4. After the standalone post is complete, coach the comment:
   - "Now let's write your comment on the original post. This should be
     authentic and add to the conversation -- not just promote your own post."
   - Coach the comment for:
     * Authenticity (not "Great post! I wrote about this too...")
     * Substance (adds a specific thought, question, or experience)
     * Connection without promotion (references the author's perspective
       without a link to their own post)
   - The comment is saved alongside the draft in a ## Comment section

Comment section in draft file:
## Comment on Original

**Original post by:** {author/source}
**Original post summary:** {1-2 sentence summary}

{Author's comment text}
```

**Why this pattern:** ENGM-03 requires coaching both the standalone post AND the comment. The standalone post follows the normal section-by-section flow -- the only difference is the additional evaluation lens (stands alone, adds unique perspective, credits original). The comment is a separate coaching step after the post is complete. The comment coaching applies coaching principles: the author writes the comment, the coach evaluates for authenticity and substance.

### Pattern 5: Integration with Existing Coaching Reference Files

**What:** The write skill loads and uses coaching-principles.md, engagement-checklist.md, and hook-calibration.md at specific points in the flow.

**Loading strategy:**

```
Step 0: Load coaching-principles.md (ALWAYS, at session start)
  - Coaching stance, anti-AI-ism patterns
  - Applied throughout all interactions
  - Same pattern as idea and hook skills

Step 4 (Hook coaching): Reference hook-calibration.md
  - Controversy gauge and emotional driver analysis for the author's hook
  - Same calibration flow as hook skill Build mode Phase D
  - Keep it brief (this is one section, not a dedicated hook session)

Step 7 (Full evaluation): Load engagement-checklist.md
  - Open loops, tension, CTA specificity, ICP resonance
  - Applied to the assembled complete piece
  - This is the comprehensive evaluation step

Step 7 (Full evaluation): Load critique-rubric.md
  - 5-dimension evaluation (hook strength, structure/pacing, CTA, voice, impact)
  - Applied alongside engagement-checklist for thorough feedback
  - Adapts the edit skill's rubric for coaching context

Step 6 (Platform formatting): Load linkedin-guide.md OR newsletter-guide.md
  - Same as current write skill -- load only the relevant guide
  - Apply formatting rules and verify constraints
```

**Why this pattern:** Each reference file is loaded at the specific point where it is needed, not all upfront. This prevents context bloat and follows the pattern established by the hook skill (load hook-calibration.md only when calibrating). The engagement-checklist.md is loaded at Step 7 because that is when the full piece can be evaluated holistically.

### Pattern 6: Anti-Generation Prohibitions for Write Skill

**What:** Explicit prohibitions that prevent the coach from generating draft text on the author's behalf.

**Prohibitions:**

```
Critical prohibitions for coaching mode:

- NEVER draft the hook, body, or CTA for the author
- NEVER produce a "first draft" or "rough draft" that the author can then edit
- NEVER offer to "write a quick version" or "get you started with something"
- NEVER complete a partial section the author started (if they write 2 sentences,
  do NOT add 3 more)
- NEVER present "here's what I would write" as a suggestion -- phrase-level
  alternatives only
- NEVER generate a full post and then ask "how does this look?"
- Your outputs are: questions, evaluations of what the AUTHOR wrote, and
  phrase-level suggestions (1-2 specific word or sentence changes)
- If the author asks "just write it for me" or "give me a draft":
  redirect: "I could write this, but it would sound like me, not you. Start
  with the core point you want to make. What would you say to one person from
  your audience if you met them in person?"
```

**Why this pattern:** The write skill has the STRONGEST pull toward generation because the old behavior was literally "generate the full draft." The model will default to generating unless aggressively prevented. These prohibitions follow the same pattern as Phase 14 (hook skill, 6 NEVER statements) and Phase 13 (idea skill, 5 NEVER statements) but adapted for writing-specific generation temptations. The redirect when the author asks for generation is crucial -- it re-anchors to the coaching stance.

### Pattern 7: Connecting to Ideas Bank (Stub Drafts)

**What:** When a draft was promoted from an idea (has a `source_idea` field), the write skill loads the source idea for context.

**Implementation:**

```
During Step 2 (resume) or Step 3 (new draft from stub):

1. Check if the draft has source_idea in frontmatter
2. If yes: Read content/brands/{name}/ideas/{source_idea}
3. Extract: Core Idea section, Coaching Notes (if any), tags
4. Use this context throughout coaching:
   - In Step 3: Pre-populate emotion/goal if they can be inferred from coaching notes
   - In Step 4: Reference the idea's core tension for hook coaching
   - In Step 5: Evaluate body for alignment to original idea
   - In Step 7: Check full post against original idea for coherence

This creates a natural pipeline:
/coach:idea (capture idea) -> promote to draft stub -> /coach:write (write the post)
```

**Why this pattern:** Bidirectional linking between ideas and drafts was a prior decision. The write skill completes the pipeline by reading the source idea and using it as context throughout coaching. This means coaching evaluations can reference the original insight: "Your body section drifted from the core idea you captured -- '{original insight}'. Consider bringing it back to that specific point."

### Pattern 8: What Stays from the Current Write Skill

**What:** Several components from the current write skill are preserved and adapted.

**Preserved components:**

```
From current SKILL.md -- KEEP these:
1. Step 1 brand resolution logic (resolve brand, verify exists, prompt if missing)
2. Step 2 brand context loading (profile, samples, best-posts, placeholder checks)
3. Voice and anti-template rules (golden sentences anchoring, sample mirroring,
   sentence variety, formula-breaking, AI-tell avoidance, write for one reader,
   specificity over abstraction) -- these become EVALUATION criteria for the
   coach rather than GENERATION instructions
4. Platform formatting (Step 6 with linkedin-guide.md and newsletter-guide.md)
5. Voice isolation rules (never mix voices, re-read profile if generic, /clear
   on brand switch)
6. Platform guide references (linkedin-guide.md, newsletter-guide.md) -- unchanged

From current SKILL.md -- REMOVE these:
1. Step 3 hook selection (3 paths: user provides, browse, generate) -- replaced
   by hook coaching where the author WRITES the hook
2. Step 4 topic collection -- replaced by intent establishment (emotion + goal)
3. Step 5 full draft generation -- the entire step is removed; the author writes
4. Step 7 "present and iterate" as a post-generation flow -- replaced by section-
   by-section coaching with full-post evaluation

From current SKILL.md -- TRANSFORM these:
1. Voice and anti-template rules become evaluation criteria (coach checks the
   author's writing against them, rather than using them to generate)
2. Body structure guidance becomes coaching prompts ("Your hook promised X. The
   body should deliver on that promise.") rather than generation instructions
3. The save-draft flow at the end becomes integrated progressive saving throughout
```

**Why this pattern:** Maximizing reuse reduces the risk of losing valuable instructions (like the AI-tell word list and voice matching rules). The transformation from generation instructions to evaluation criteria is the core conceptual shift -- the same knowledge applies, but it is used to evaluate the author's work rather than generate the coach's work.

### Anti-Patterns to Avoid

- **Coach generates any section text.** The entire point of RWRK-01 is that the author writes each section. The coach evaluates and suggests phrase-level improvements. If the coach produces a full hook, body paragraph, or CTA, it has failed the core requirement. This is the most critical anti-pattern.

- **Too much coaching per section.** Each section coaching step should be 3-5 sentences of evaluation plus 1-2 phrase-level suggestions. Not a full rubric evaluation with 5 dimensions. The full rubric evaluation happens once in Step 7 after the complete piece is assembled. Over-coaching per section will fatigue the author and slow the flow.

- **Draft not saved until the end.** If the session ends unexpectedly after the author has written their hook and body, that work should be persisted. Progressive saving (after each section) means partial drafts are never lost. The status field tracks how complete the draft is.

- **Coaching history that is too verbose.** The coaching history is a session summary, not a transcript. Each session entry should be 5-10 lines capturing key decisions, feedback given, and next steps. It is consumed by the session resumption flow -- it needs enough context to restore the coaching state, but not a full replay.

- **Session resumption that ignores coaching history.** The value of coaching history is that the coach can say "Last time we discussed X and decided Y" without the author re-explaining. If the coach reads a draft with coaching history and then asks "What emotion are you going for?" when that is already recorded, it breaks the promise of contextual resumption.

- **Reaction post comment that is promotional.** The comment on the original post should be authentic and add to the conversation. A comment like "Great insights! I wrote about this too -- check it out" is promotional spam, not engagement. The coach should evaluate the comment for authenticity and substance.

- **Losing the engagement-checklist integration.** The engagement-checklist.md provides structured evaluation criteria (open loops, tension, CTA specificity, ICP resonance). Step 7 must load and apply it. Without it, the full-post evaluation becomes generic.

- **Skipping intent establishment.** Step 3 (emotion + goal) must happen before any writing. These answers inform all subsequent coaching: hook calibration, body coherence evaluation, CTA alignment. Skipping them makes coaching generic rather than intent-aligned.

- **Over-questioning before writing starts.** The intent establishment should be conversational (1-2 questions), not an interrogation. If the author says "I want people to feel challenged" -- that is enough for emotion. Do not force a separate goal question if the answer implies a goal. Follow the hook skill's Build mode Phase A pattern of adapting to what the author says.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Hook evaluation criteria | Custom hook scoring | hook-calibration.md controversy gauge + engagement-checklist.md open loops | Already defined with levels, drivers, and coaching flows |
| Full-post evaluation framework | Custom rubric | critique-rubric.md (5 dimensions) + engagement-checklist.md (engagement criteria) | Already defined, tested, and used by edit skill |
| AI-tell detection | Inline word list | coaching-principles.md Anti-AI-ism Patterns section | Centralized, extensible, shared across all skills |
| Draft file format | Custom schema | manifest.md Extended Draft Schema (v2) | Already defined with all required fields |
| Coaching history format | Custom log format | manifest.md coaching history specification (append-only, dated H3 subsections) | Already defined, consistent with ideas bank coaching notes |
| Platform formatting rules | Inline formatting instructions | linkedin-guide.md and newsletter-guide.md | Already defined, detailed, and verified |
| Slug generation | Custom slug logic | Follow new-brand/idea skill pattern (lowercase, hyphens, strip, truncate 50, dedup -2/-3) | Already established pattern used by idea skill |
| Hook template discovery | Hardcoded template list | Dual-search Glob pattern (plugin + user extensions) | Already working in hook skill |
| Coaching stance | Inline coaching rules | coaching-principles.md loaded at session start | Centralized, shared across all coaching skills |

**Key insight:** Phase 12 and Phase 14 delivered all the reference files and schemas. The write skill rewrite is primarily about restructuring the SKILL.md flow -- changing from "AI generates, author reviews" to "author writes, coach evaluates." No new reference content needs to be created.

## Common Pitfalls

### Pitfall 1: Coach Generates Draft Text Despite Prohibitions

**What goes wrong:** Despite explicit instructions not to write content, the coach produces a "suggested version" that is really a complete draft section.

**Why it happens:** The current write skill's Step 5 is literally "Generate the full draft." The model's training on the old skill behavior, plus the general LLM tendency to generate helpful content, creates an extremely strong pull toward producing text for the author.

**How to avoid:** Multiple layers of defense:
1. Explicit NEVER statements (Pattern 6) -- at least 6 prohibitions
2. Reframe voice and structure rules as EVALUATION criteria, not generation instructions
3. Redirect phrase when author asks for generation ("What would you say to one person from your audience?")
4. Coach outputs are always framed as evaluations: "Your hook does X well. To strengthen it, try changing '{phrase}' to '{alternative}'."
5. Remove all generation-oriented language from the skill ("generate," "draft," "create content")

**Warning signs:** The coach outputs more than 2 sentences of suggested text for any section. Phrase-level suggestions are 1-2 specific word or sentence changes, not paragraphs.

### Pitfall 2: Session Resumption Asks Questions Already Answered

**What goes wrong:** The coach reads a draft with coaching history that includes emotion: "challenged" and goal: "shift perspective on hiring" -- then asks "What emotion are you going for?" and "What's the goal of this post?"

**Why it happens:** The skill follows its step-by-step flow mechanically without checking whether prior context makes steps unnecessary.

**How to avoid:** Step 3 (intent establishment) must check draft frontmatter first:
- If emotion and goal are already set in frontmatter: confirm rather than re-ask. "Last time you set the emotion as '{emotion}' and the goal as '{goal}'. Still on track, or want to adjust?"
- If coaching history has relevant context: summarize it. "Based on our last session, you were working on X and we discussed Y."
- Only ask intent questions if starting truly fresh (no existing draft context).

**Warning signs:** The coach asks questions whose answers are already in the draft frontmatter or coaching history.

### Pitfall 3: Coaching History Becomes a Full Transcript

**What goes wrong:** The coaching history section captures every coaching exchange verbatim, growing to hundreds of lines after a few sessions.

**Why it happens:** The skill interprets "append-only log" as "record everything." Without size guidance, the model defaults to thoroughness.

**How to avoid:** Specify that each session entry is a SUMMARY (5-10 lines), not a transcript. The session entry captures:
- Intent (emotion, goal) -- if new or changed
- Key coaching feedback for each completed section (1 sentence each)
- What was revised and why (if anything)
- Status at session end
- Next steps (what remains, specific items the author should address)

The coaching history is consumed by future sessions for context restoration. It needs to be scannable, not comprehensive.

**Warning signs:** A coaching history entry exceeds 15 lines. Each session should be a concise summary.

### Pitfall 4: Over-Coaching Fatigues the Author

**What goes wrong:** Each section receives a detailed 5-dimension rubric evaluation with multiple rewrite suggestions, making the writing process feel like a grading exercise.

**Why it happens:** The critique-rubric.md has 5 dimensions with detailed evaluation templates. The model applies the full rubric at every section.

**How to avoid:** Separate per-section coaching from full-post evaluation:
- Steps 4/5/6 (per-section): Brief coaching (2-3 sentences + 1-2 phrase-level suggestions). Focus on the MOST IMPORTANT issue for that section. Do NOT apply the full rubric.
- Step 7 (full-post evaluation): This is where the full rubric and engagement checklist are applied. The author has finished writing and is ready for comprehensive feedback.

The edit skill's guided writing mode already implements this pattern: "Keep feedback to 2-3 sentences + one rewrite suggestion for the weakest paragraph. Do NOT critique every paragraph."

**Warning signs:** The coach gives 5+ feedback points for a single section before the author has written the rest of the post.

### Pitfall 5: Platform Formatting Applied Too Early

**What goes wrong:** The coach enforces LinkedIn's 210-character hook limit or newsletter word counts during section coaching, before the author has finished writing the full piece.

**Why it happens:** Platform constraints are loaded early and applied throughout.

**How to avoid:** During Steps 4-6, mention platform constraints as context ("LinkedIn hooks work best under 210 characters -- just something to keep in mind") but do NOT reject or rewrite based on constraints. Platform formatting is formally applied in Step 7 during full-post evaluation, when the piece is assembled and can be evaluated holistically. A hook that is 230 characters might be perfect -- the author may choose to revise later.

**Warning signs:** The coach refuses to proceed past hook coaching because the hook exceeds 210 characters.

### Pitfall 6: Reaction Post Mode Produces Generic Comments

**What goes wrong:** The comment on the original post sounds like a LinkedIn engagement-farming comment: "Great post! This resonates so much. I wrote about something similar recently..."

**Why it happens:** The model generates "polite engagement" comments by default. Without specific coaching on what makes a comment authentic, it produces generic praise.

**How to avoid:** The coach evaluates the comment against specific criteria:
- Does it add a specific thought, question, or experience? (Not just agreement)
- Does it reference something specific from the original post? (Not generic)
- Does it avoid self-promotion? (No "I wrote about this too" or links)
- Is it the length of a genuine comment? (2-4 sentences, not a mini-essay)
- Would it feel authentic if someone saw it in the comments? (Not formulaic)

The coach should provide examples of bad vs. good comment patterns (in coaching, not as templates).

**Warning signs:** The comment includes phrases like "Great insights!", "This is so important!", "Couldn't agree more!" without adding substance.

## Code Examples

### Section-by-Section Coaching Interaction Example

```
COACH: Let's start with the hook. Before you write, here's some context:
Your best-performing posts for {brand} tend to open with contrarian claims.
Your ICP responds to content that challenges common practices.

Write your opening line(s) -- the hook:

AUTHOR: Most agency owners think they need a portfolio to win clients.

COACH: Strong contrarian opening. Here's how it reads:

**Controversy gauge:** Warm -- you're challenging a common practice, but
with an observation tone ("most think") rather than a direct attack.

Your stated emotion was "challenged." To push this toward Hot and make the
reader feel more challenged, try replacing "think they need" with "are
obsessed with" -- that intensifies the claim.

Also: at 62 characters, this is well under the LinkedIn 210-char fold.
Good.

Want to revise, or move to the body?

AUTHOR: "Most agency owners are obsessed with their portfolio. It's the
wrong thing to obsess over."

COACH: That second sentence creates an open loop -- the reader needs to know
what they SHOULD obsess over. Stronger hook now. Let me calibrate:

**Controversy gauge:** Hot -- "wrong thing to obsess over" directly challenges.
**Emotional driver:** Curiosity -- open loop demands resolution.

This matches your intent (challenged + curiosity). 97 characters -- excellent
for LinkedIn. Ready for the body?
```

### Draft File Example

```markdown
---
brand: agency
platform: linkedin
date: 2026-02-27
topic: "Portfolio obsession in agencies"
status: in-progress
source_idea: frustration-with-portfolios.md
emotion: "challenged"
goal: "shift perspective on what wins clients"
funnel_stage: mofu
---

## Hook

Most agency owners are obsessed with their portfolio. It's the wrong thing
to obsess over.

## Body

[Author has not written this section yet]

## CTA

[Author has not written this section yet]

## Coaching History

### 2026-02-27 Session

- **Intent:** emotion: challenged, goal: shift perspective on what wins clients
- **Hook coaching:** Revised from Warm to Hot by changing "think they need"
  to "are obsessed with." Added second sentence for open loop. Final reading:
  Hot/Curiosity. 97 chars (LinkedIn-safe).
- **Status at end:** in-progress (hook complete, body and CTA remain)
- **Next steps:** Write body -- deliver on the open loop. What should agencies
  obsess over instead? Bring a specific example or story.
```

### Session Resumption Example

```
COACH: You have 2 drafts in progress for agency:
- "Portfolio obsession in agencies" (in-progress, last updated: 2026-02-27)
  -- emotion: challenged, goal: shift perspective on what wins clients
- "Pricing transparency" (stub, last updated: 2026-02-25)
  -- emotion: trust, goal: position as honest alternative

Want to continue one of these, or start something new?

AUTHOR: Let's continue the portfolio one.

COACH: Good. Last time we worked on "Portfolio obsession in agencies."
You wrote a strong hook: "Most agency owners are obsessed with their
portfolio. It's the wrong thing to obsess over." -- it reads as Hot/Curiosity.

Your next step was to write the body. The open loop in your hook promises
the reader will learn what agencies should focus on instead. Your goal was
to shift their perspective on what wins clients.

Ready to write the body?
```

### Reaction Post Mode Example

```
COACH: You mentioned this is a reaction to someone else's content. Paste
the original post or tell me what it said.

AUTHOR: [pastes a LinkedIn post about "always be closing" in sales]

COACH: Got it. What's your take on this? Where do you agree or disagree?

AUTHOR: I think the "always be closing" mentality is toxic and pushes
clients away. The author is right that persistence matters but wrong
about the approach.

COACH: Good tension -- partial agreement with a strong counter. Let's
write your standalone post first (someone who hasn't seen the original
should understand your point), then we'll craft your comment.

Write your hook:

[... normal section-by-section flow ...]

[After the standalone post is complete:]

COACH: Now let's write your comment on the original post. This should
add to the conversation authentically -- not promote your own post.

What specific point from their post do you want to respond to?

AUTHOR: I want to acknowledge the persistence point but push back on
the closing mentality.

COACH: Good approach. Write your comment (aim for 2-4 sentences):

AUTHOR: The persistence piece resonates -- I've lost deals by giving up
too early. But the "closing" framing is where it breaks down for me. My
best client relationships started when I stopped trying to close and started
trying to understand what they actually needed. Closing happens naturally
when the fit is right.

COACH: Strong comment. It's authentic (uses personal experience), references
the original post specifically ("persistence piece"), and adds a genuine
counter-perspective without being argumentative. No self-promotion.

One suggestion: "Closing happens naturally when the fit is right" is a clean
closer. Consider moving it to its own sentence for emphasis if the platform
supports line breaks in comments. Otherwise, as-is.
```

### Updated SKILL.md Frontmatter

```yaml
---
name: write
description: "Write content section-by-section with coaching. The coach evaluates
  your hook, body, and CTA with phrase-level suggestions, engagement analysis, and
  ICP resonance checks. Drafts persist across sessions -- write the hook today and
  the body tomorrow."
argument-hint: "[brand] [platform]"
allowed-tools: [Read, Write, Edit, Glob, Grep]
---
```

Note: `allowed-tools` adds Write and Edit (not in current skill). The write skill now creates and updates draft files during the session, writes coaching history entries, and updates draft status. Write is for creating new draft files; Edit is for updating existing drafts (appending coaching history, updating frontmatter).

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| AI generates full draft (Step 5) | Author writes each section; coach evaluates | Phase 15 (this phase) | Author owns the writing; coach provides evaluation and phrase-level suggestions |
| Hook selection from templates/generation | Author writes hook with coaching evaluation | Phase 15 (this phase) | Hook is authored, not selected from AI-generated options |
| No draft persistence | Progressive draft save with lifecycle states | Phase 15 (this phase) | Partial work persists; author can write across sessions |
| No session context | Coaching history with session resumption | Phase 15 (this phase) | Coach restores context without author re-explaining |
| No reaction post support | Post + comment pairing with authenticity coaching | Phase 15 (this phase) | Author creates both standalone content and authentic engagement |
| Draft status: single "draft" state | 4-state lifecycle: stub, in-progress, review, final | Phase 15 (this phase) | Finer-grained tracking of draft completeness |
| No emotion/goal tracking | Upfront intent establishment with emotion + goal fields | Phase 15 (this phase) | All coaching is aligned to author's stated intent |

## Scope Decisions

### What Changes

1. **Step 5 (Draft Content) removed entirely** -- no AI-generated drafts. Replaced by section-by-section coaching where the author writes.
2. **Step 3 (Hook Selection) transformed** -- the 3-path hook selection (user provides, browse, generate) is replaced by hook coaching where the author writes the hook and the coach evaluates.
3. **Step 4 (Topic Collection) transformed** -- replaced by intent establishment (emotion + goal) which happens before any writing.
4. **Step 7 (Present and Iterate) transformed** -- replaced by full-post evaluation with engagement-checklist and critique-rubric, plus platform formatting.
5. **Draft saving integrated throughout** -- progressive save at each section, not just at the end if the user asks.
6. **Session resumption added** -- Step 2 checks for in-progress drafts before proceeding.
7. **Reaction post mode added** -- variant flow for reacting to existing content (post + comment).
8. **Step 0 added** -- load coaching-principles.md at session start (same as idea and hook skills).
9. **allowed-tools expanded** -- adds Write and Edit for draft file creation and updating.
10. **Frontmatter description rewritten** -- reflects coaching-first flow and draft persistence.
11. **Voice and anti-template rules transformed** -- from generation instructions to evaluation criteria.

### What Stays the Same

1. **Step 1 brand resolution** -- same logic (resolve brand, verify, prompt if missing; resolve platform)
2. **Step 2 brand context loading** -- same logic (profile, samples, best-posts, placeholder checks)
3. **Voice isolation rules** -- unchanged
4. **Platform formatting guides** -- linkedin-guide.md and newsletter-guide.md loaded and applied
5. **AI-tell phrase list** -- preserved but used for evaluation rather than generation
6. **Platform support** -- still linkedin and newsletter only
7. **Slug generation pattern** -- same as idea skill

### What Does NOT Change Elsewhere

1. **coaching-principles.md** -- no changes; loaded as-is
2. **engagement-checklist.md** -- no changes; loaded for evaluation
3. **hook-calibration.md** -- no changes; used for hook evaluation
4. **critique-rubric.md** -- no changes; loaded for full-post evaluation
5. **manifest.md** -- no changes; draft schema already defined in v2
6. **linkedin-guide.md** -- no changes; formatting rules unchanged
7. **newsletter-guide.md** -- no changes; formatting rules unchanged
8. **idea/SKILL.md** -- no changes; promotion flow already creates stub drafts
9. **hook/SKILL.md** -- no changes; already suggests `/coach:write` as next action
10. **plugin.json** -- no version bump needed (no schema changes)

### Plan Count Estimate

This phase should be implemented as a single plan:
- **Plan 01:** Rewrite write/SKILL.md with coaching-first section-by-section flow, draft persistence, session resumption, and reaction post mode

Rationale: All changes are contained in a single file (write/SKILL.md). The supporting files (platform guides) are already in the same skill directory and remain unchanged. Unlike Phase 12 (which needed 3 plans for reference files, schemas, and setup skills), this phase's scope is one skill rewrite. The Phase 13 (idea skill) and Phase 14 (hook skill) rewrites were each implemented as single plans successfully.

## Open Questions

1. **Whether the hook skill's Build mode should be offered as an option during hook coaching**
   - What we know: The current write skill's Step 3 offers "browse hooks" and "generate hooks for my topic" -- these were generation-oriented. The new hook coaching is author-writes-first. But the hook skill's Build mode provides a deeper coaching experience (template selection, intent-emotion mapping, calibration).
   - What's unclear: Should the write skill offer "Want to build your hook in the hook skill first?" or keep hook coaching self-contained?
   - Recommendation: Keep hook coaching SELF-CONTAINED within the write skill. Offering to switch skills mid-flow breaks the session. The write skill's hook coaching should be lighter than the hook skill's Build mode -- brief calibration feedback, not a full 4-phase flow. If the author wants deep hook work, they can use `/coach:hook` before starting `/coach:write`. Reference hook templates as optional structural guidance, but do not duplicate the full Build mode.

2. **How much of the full-post evaluation to show**
   - What we know: The critique-rubric.md has 5 dimensions. The engagement-checklist.md has 5 sections. Applying both fully yields a long evaluation.
   - What's unclear: Should Step 7 apply the full critique rubric, or a subset?
   - Recommendation: Apply the engagement-checklist.md fully (it is engagement-focused and directly aligned with the coaching goals). Apply the critique rubric SELECTIVELY -- focus on Dimension 1 (Hook Strength), Dimension 2 (Structure/Pacing), Dimension 3 (CTA Effectiveness), and Dimension 5 (Overall Impact). Skip Dimension 4 (Brand Voice Compliance) as a separate section -- voice should already be evaluated throughout coaching. Present the evaluation as coaching observations, not rubric scores.

3. **Whether to save drafts automatically or ask the author**
   - What we know: Progressive save means the draft is updated after each section. The current write skill only saves if the author asks at the end.
   - What's unclear: Should the draft be auto-saved at each step, or should the skill ask "Save progress?" after each section?
   - Recommendation: AUTO-SAVE without asking. The draft file is created after intent establishment (Step 3) as a stub, and updated progressively. The author should never have to worry about losing work. This is analogous to how Google Docs auto-saves. The coach can mention "I've saved your progress" after the first section is written, but does not need to ask permission each time.

4. **How to handle platform formatting during section coaching vs. full evaluation**
   - What we know: LinkedIn has a 210-character hook limit and 3,000-character post limit. Newsletter has 600-1,200 word length.
   - What's unclear: Should platform constraints be mentioned during section coaching or only at full evaluation?
   - Recommendation: MENTION constraints as context during section coaching (e.g., "LinkedIn hooks work best under 210 characters") but do NOT block progress based on them. Formal platform verification happens at Step 7 when the full piece is assembled. This avoids the pitfall of rejecting a hook for being 215 characters when the rest of the post might be short.

## Sources

### Primary (HIGH confidence)
- **Codebase analysis** -- Direct examination of write/SKILL.md (current 7-step generation flow), linkedin-guide.md, newsletter-guide.md, critique-rubric.md, coaching-principles.md, engagement-checklist.md, hook-calibration.md, manifest.md (v2 extended draft schema), idea/SKILL.md (coaching-first pattern, ideas bank, promotion flow), hook/SKILL.md (Build mode, calibration, anti-generation prohibitions), edit/SKILL.md (guided writing mode pattern)
- **Phase 14 research and implementation** -- `.planning/phases/14-hook-calibration/14-RESEARCH.md` and `14-01-PLAN.md` for coaching-first rewrite patterns, anti-generation prohibitions (6 NEVER statements), calibration flow, and Phase A/B/C/D interaction model
- **Phase 13 implementation** -- `.claude/plugins/coach/skills/idea/SKILL.md` for coaching-first skill patterns, proactive surfacing, coaching notes format, and promotion flow
- **Phase 12 deliverables** -- coaching reference files and extended draft schema in manifest.md v2
- **Milestone 2 requirements** -- `.planning/REQUIREMENTS.md` for RWRK-01, PRST-01, PRST-02, ENGM-03 definitions
- **Milestone 2 roadmap** -- `.planning/ROADMAP.md` for Phase 15 success criteria and dependency chain

### Secondary (MEDIUM confidence)
- **Edit skill guided writing mode** -- `.claude/plugins/coach/skills/edit/SKILL.md` Step 4b provides a precedent for section-by-section coaching (Phase A hook, Phase B body, Phase C CTA, Phase D final review). The write skill's coaching flow follows this structure but with coaching-first anti-generation prohibitions added.

### Tertiary (LOW confidence)
- **Reaction post mode design** -- No prior implementation or external source for the post + comment pairing pattern. The ENGM-03 requirement defines WHAT is needed but not HOW. The design in Pattern 4 is original, based on the coaching principles and the author's content workflow. May need adjustment based on actual usage.
- **Progressive auto-save recommendation** -- The recommendation to auto-save without asking is a UX judgment. Some authors may prefer explicit save points. This could be adjusted during implementation or UAT.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- No new infrastructure; all components delivered by Phase 12/14
- Architecture: HIGH -- Section-by-section coaching flow follows established patterns (edit skill guided mode, idea skill coaching, hook skill Build mode)
- Draft persistence: HIGH -- Schema already defined in manifest v2; implementation follows idea skill's file I/O patterns
- Session resumption: HIGH -- Follows idea skill's proactive surfacing pattern; coaching history provides resumption context
- Anti-generation prohibitions: HIGH -- Validated by Phase 13 and Phase 14 precedent; same pattern adapted for writing
- Reaction post mode: MEDIUM -- Original design based on requirements; no prior implementation to validate against
- Coaching evaluation integration: HIGH -- All reference files exist and have established loading patterns
- Pitfalls: HIGH -- Based on Phase 13/14 pitfall analysis and direct analysis of generation-to-coaching transformation

**Research date:** 2026-02-27
**Valid until:** 2026-03-29 (30 days -- stable domain, no external dependencies)
