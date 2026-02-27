# Phase 16: Edit Coaching + Engagement - Research

**Researched:** 2026-02-27
**Domain:** Coaching-first edit skill rewrite, question-first critique, engagement coaching integration, phrase-level-only suggestions
**Confidence:** HIGH

## Summary

Phase 16 rewrites the existing `/coach:edit` SKILL.md from an evaluation-first workflow ("paste draft, receive rubric scores") to a coaching-first workflow ("coach asks about intent before evaluating, then provides coaching observations with phrase-level suggestions only"). The current edit skill has two modes: Critique (immediate 5-dimension rubric evaluation with full-rewrite offers) and Guided Writing (section-by-section building that now overlaps with `/coach:write`). Phase 16 replaces both modes with a single coaching-first critique flow that opens with intent questions, integrates engagement coaching from engagement-checklist.md, and restricts all suggestions to phrase-level alternatives.

The core transformation is threefold: (1) question-first critique -- the coach asks about the author's intent before providing any evaluation, so critique is calibrated against what the author was TRYING to do, not generic "best practices"; (2) engagement coaching integration -- the coach surfaces engagement observations (open loops, tension pacing, CTA specificity) during editing using engagement-checklist.md; (3) phrase-level-only suggestions -- the skill explicitly prohibits full-paragraph and full-draft rewrites, offering only specific word/sentence-level alternatives.

**Primary recommendation:** Complete rewrite of edit/SKILL.md following the established coaching-first patterns from Phase 14 (hook) and Phase 15 (write), removing Mode 2 (Guided Writing) entirely since `/coach:write` now covers that use case, and transforming Mode 1 (Critique) into a question-first coaching flow with engagement checklist integration.

## Standard Stack

This phase modifies only SKILL.md instruction files. No libraries, packages, or external tools are involved. The "stack" is the set of content files the edit skill loads.

### Core

| File | Purpose | Why Standard |
|------|---------|--------------|
| `edit/SKILL.md` | Primary skill definition -- the file being rewritten | This IS the deliverable |
| `edit/critique-rubric.md` | 5-dimension evaluation framework | Already exists, Phase 16 transforms how it is USED (coaching observations instead of rubric scores) |
| `coaching/coaching-principles.md` | Coaching stance, anti-AI-ism patterns | Loaded at Step 0 in all coaching skills since Phase 12 |
| `coaching/engagement-checklist.md` | Open loops, tension, CTA specificity, comment-driving, ICP resonance | Core to ENGM-01 requirement -- must be loaded and applied during editing |
| `coaching/hook-calibration.md` | Controversy gauge, emotional drivers | Used for hook evaluation within edit coaching |

### Supporting

| File | Purpose | When to Use |
|------|---------|-------------|
| `write/linkedin-guide.md` | LinkedIn formatting rules | When the draft targets LinkedIn (platform-specific evaluation) |
| `write/newsletter-guide.md` | Newsletter formatting rules | When the draft targets newsletter |
| Brand `profile.md` | Voice rules, golden sentences, ICP | Always loaded (optional with skip) |
| Brand `samples/*.md` | Voice reference | When available |
| Brand `best-posts/*.md` | Quality benchmark | When available |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Rewriting critique-rubric.md | Keeping rubric as-is, transforming usage in SKILL.md only | Rubric content is fine as evaluation criteria; the problem is the SKILL.md's use of verdicts (Strong/Needs Work/Weak) and the offer of full rewrites. Transform usage in SKILL.md, leave rubric as reference. |
| Removing critique-rubric.md entirely | Replacing with engagement-checklist.md as sole framework | Rubric dimensions (Hook, Structure, CTA, Voice, Impact) remain valuable as evaluation lenses. They complement the engagement checklist. Keep both. |
| Creating a new combined evaluation file | Merging rubric + engagement checklist | Unnecessary coupling. Each file has a distinct purpose. The SKILL.md orchestrates when each is loaded. |

## Architecture Patterns

### Recommended Skill Structure

The rewritten edit/SKILL.md should follow this structure, mirroring the patterns established in Phase 14 (hook) and Phase 15 (write):

```
edit/
├── SKILL.md             # Rewritten coaching-first edit skill
└── critique-rubric.md   # Preserved as evaluation reference (NOT as a scoring template)
```

### Pattern 1: Step 0 -- Load coaching principles (established in Phase 13)

**What:** Every coaching skill begins by reading coaching-principles.md and internalizing the coaching stance.
**When to use:** Always, as the first step of any coaching session.
**Example from write/SKILL.md:**
```markdown
## Step 0: Load coaching principles

Read `.claude/plugins/coach/content/coaching/coaching-principles.md` at the start
of every session. This file defines the coaching stance and anti-AI-ism patterns
that govern ALL interactions in this skill.

Key rules to internalize:
- Default to questions before suggestions
- Never generate content the author did not ask for
- The author writes; the coach evaluates, asks, and suggests
```

### Pattern 2: Question-first intent establishment (established in Phase 15)

**What:** Before evaluating ANY content, the coach asks about the author's intent. This calibrates all subsequent feedback against what the author was TRYING to achieve.
**When to use:** After receiving a draft but BEFORE providing any critique.
**How it applies to edit:** The coach asks 2-3 questions about intent:
- "What is this post supposed to make the reader feel?"
- "What action do you want them to take?"
- "Who specifically is this for?"

This mirrors the write skill's Step 3 (Establish intent) but adapted for an existing draft rather than a blank page. The author already has written text, so intent questions are targeted at clarifying the gap between what they wanted and what the draft achieves.

### Pattern 3: Coaching observations instead of rubric scores (established in Phase 15)

**What:** Present evaluations as coaching observations ("I notice...", "The strongest part is...", "This could land harder if...") rather than rubric verdicts (Strong/Needs Work/Weak).
**When to use:** All evaluation output in the edit skill.
**Why:** Rubric scores feel like grading. Coaching observations feel like a peer conversation. This was explicitly established in write/SKILL.md Step 7: "Present engagement evaluation as coaching observations -- NOT rubric scores."

### Pattern 4: Anti-generation prohibitions (established in Phase 14)

**What:** Explicit NEVER statements that override the model's default tendency to generate content. These are critical because the model will strongly want to offer full rewrites when it sees weak text.
**When to use:** As a top-level section in SKILL.md, before any step that involves evaluation.
**Adaptation for edit:** The edit skill's specific temptation is offering full-paragraph or full-draft rewrites. The prohibitions must specifically target this:
- NEVER offer to rewrite a full paragraph
- NEVER offer to "show a revised version of the full draft"
- NEVER produce a rewritten draft and ask "how does this look?"
- All suggestions must be phrase-level: specific word changes, sentence restructuring, or 1-2 sentence alternatives

### Pattern 5: Engagement coaching integration (new for Phase 16)

**What:** Load engagement-checklist.md and apply its criteria during editing, surfacing engagement observations as coaching questions and suggestions.
**When to use:** After intent is established, as part of the core evaluation flow.
**How it works:** The engagement checklist has 5 sections (Open Loops, Tension/Conflict, CTA Specificity, Comment-Driving, ICP Resonance). Each has both "Check for" items and "Coaching questions." The edit skill should:
1. Evaluate the draft against the checklist criteria
2. Surface findings as coaching questions from the checklist (e.g., "What question does your hook plant in the reader's mind?")
3. Where deficiencies are found, suggest specific phrase-level improvements

### Pattern 6: Draft detection and integration with /coach:write (new consideration for Phase 16)

**What:** The edit skill should be able to work with drafts from the write skill's persistence system.
**When to use:** When the author has drafts in `content/brands/{name}/drafts/` with status `review` or `final`.
**How it works:** The edit skill could offer to load existing drafts (similar to the write skill's Step 2 Part B), or the author can paste any text. This creates a natural flow: write with `/coach:write` -> review with `/coach:edit`.

### Anti-Patterns to Avoid

- **Scoring/grading language:** "Strong", "Needs Work", "Weak" verdicts feel like grading. Use coaching observations instead.
- **Full-rewrite offers:** "Want to see a revised version?" is the single biggest anti-pattern to eliminate. This is explicitly called out in the success criteria.
- **Evaluating before understanding intent:** The current skill immediately evaluates. Phase 16 must ask about intent first.
- **Mode overlap with /coach:write:** The current Mode 2 (Guided Writing) duplicates `/coach:write`. Remove it entirely.
- **Rubric-first presentation:** The critique-rubric.md dimensions are evaluation LENSES, not a presentation template. Don't present feedback as "Dimension 1: Hook Strength" -- weave observations naturally.

## Don't Hand-Roll

Problems that look simple but have existing solutions:

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Engagement evaluation criteria | Creating new engagement rules in SKILL.md | `coaching/engagement-checklist.md` (already exists) | Already authored with coaching questions, check items, and 5 dimensions. Load it, don't duplicate it. |
| Hook evaluation | Building hook evaluation from scratch | `coaching/hook-calibration.md` (controversy gauge + emotional drivers) | Already has the calibration framework with coaching flow. |
| Voice evaluation | Building voice checks from scratch | Brand `profile.md` golden sentences + `coaching-principles.md` anti-AI-ism patterns | Already established in prior phases. |
| Platform-specific evaluation | Embedding platform rules in edit SKILL.md | `write/linkedin-guide.md` and `write/newsletter-guide.md` | Already authored with verification checklists. |
| Coaching tone rules | Writing new coaching tone guidance | `coaching/coaching-principles.md` | The single source of coaching stance. |
| Anti-AI-ism detection | Building a new AI-tell list | `coaching-principles.md` vocabulary tells, phrase tells, structural patterns | Comprehensive and extensible list already exists. |

**Key insight:** Phase 16 does not need to CREATE any new content files. All evaluation frameworks exist. The work is rewriting SKILL.md to orchestrate these files in a coaching-first flow instead of a rubric-scoring flow.

## Common Pitfalls

### Pitfall 1: Keeping Mode 2 (Guided Writing) alongside the rewrite

**What goes wrong:** The current edit skill has Mode 2 (Guided Writing) that walks through hook, body, CTA step-by-step. This is now EXACTLY what `/coach:write` does. Keeping both creates confusion about when to use which.
**Why it happens:** Temptation to preserve existing functionality rather than recognizing it has been superseded.
**How to avoid:** Remove Mode 2 entirely. The edit skill does ONE thing: coaching-first critique of an existing draft. For building content section-by-section, the author uses `/coach:write`.
**Warning signs:** If the new SKILL.md has a "select mode" step offering two paths, Mode 2 was not removed.

### Pitfall 2: Rubric scores sneaking back in

**What goes wrong:** The critique-rubric.md file uses Strong/Needs Work/Weak verdicts and a structured feedback template. It is easy to load this file and follow its template, producing rubric-style output.
**Why it happens:** The rubric file is well-structured and the model will naturally follow its template format.
**How to avoid:** The SKILL.md must explicitly instruct: use the rubric DIMENSIONS as evaluation lenses, but present findings as coaching observations. Do not follow the rubric's feedback template. Do not assign verdicts.
**Warning signs:** Output that says "### Hook Strength: Needs Work" is rubric-style, not coaching-style.

### Pitfall 3: Full-rewrite offers returning under new language

**What goes wrong:** Instead of "Want to see a revised version?" the skill says "Here's how I'd restructure this paragraph" and produces a full paragraph rewrite. The prohibition is circumvented by rebranding.
**Why it happens:** The model's instinct is to demonstrate improvement by showing the improved text. A full paragraph rewrite "feels helpful."
**How to avoid:** The prohibition must be specific: phrase-level means 1-2 specific word changes or one sentence alternative. Not a rewritten paragraph. Not a rewritten section. The unit of suggestion is a PHRASE (a few words to one sentence).
**Warning signs:** Any suggestion that is longer than 2 sentences is likely a disguised rewrite.

### Pitfall 4: Engagement coaching as a bolt-on checklist

**What goes wrong:** The engagement-checklist.md gets loaded and its criteria are evaluated as a separate section ("## Engagement Analysis: 3/5 checks passed"), making it feel like an add-on rather than integrated coaching.
**Why it happens:** The checklist file has a natural checkbox format that invites completion-style evaluation.
**How to avoid:** Engagement observations should be woven into the main coaching flow, not presented as a separate checklist. "Your hook creates a loop about X, but the answer comes in paragraph 2 -- the reader has no reason to keep scrolling. What if you held the answer until paragraph 4?" is engagement coaching. "Open Loops: check. Tension: needs work." is a bolt-on checklist.
**Warning signs:** A section titled "Engagement Checklist" or "Engagement Analysis" in the output.

### Pitfall 5: Asking too many intent questions before providing value

**What goes wrong:** The coach asks 5+ questions about intent before giving any feedback. The author came to get their draft critiqued and feels interrogated.
**Why it happens:** Over-interpreting "question-first" to mean "many questions first."
**How to avoid:** Intent establishment should be 2-3 targeted questions, asked conversationally. The success criteria specifies two example questions: "What is this post supposed to make the reader feel?" and "What action do you want them to take?" Two is enough to calibrate.
**Warning signs:** The author has to answer 4+ questions before receiving any coaching observation.

### Pitfall 6: Not handling the /coach:write draft handoff

**What goes wrong:** The author writes a post with `/coach:write`, the draft reaches `review` status, they run `/coach:edit` and have to re-paste the text or re-explain the context.
**Why it happens:** The edit skill doesn't know about the draft persistence system.
**How to avoid:** The edit skill should offer to load drafts from `content/brands/{name}/drafts/` (especially those with status `review`), similar to how the write skill detects in-progress drafts. The draft's frontmatter already contains emotion and goal, which can pre-seed the intent establishment step.
**Warning signs:** An author who just finished `/coach:write` has to copy-paste their draft into `/coach:edit`.

## Code Examples

### Example 1: Question-first opening (what the coach says after receiving a draft)

```markdown
## After receiving the draft (NOT before):

"Before I share observations, I want to understand what you're going for.

What emotion do you want this post to evoke in the reader?
What action should the reader take after reading this?"

[Wait for author response]

Then proceed with coaching observations calibrated against stated intent.
```

### Example 2: Coaching observation (replacing rubric verdict)

**Before (current rubric-style):**
```markdown
### Hook Strength: Needs Work
**What I see:** The opening line makes a general claim about the industry without
a specific hook pattern.
**Why it matters:** LinkedIn readers decide in 2 seconds whether to click "See more."
**Suggested rewrite:**
> "Nobody talks about the real reason agencies lose clients."
**Why this works better:** Creates an open loop with "real reason" and uses a
contrarian frame.
```

**After (coaching observation style):**
```markdown
"Your hook makes a claim about agencies losing clients. You said you want
readers to feel challenged -- does this hook challenge them, or does it
describe a situation they already know?

The open loop is soft here -- 'many agencies struggle with retention'
doesn't create urgency to keep reading. What if you named the specific
thing nobody talks about? Something like replacing 'Many agencies struggle
with client retention' with 'Nobody talks about the real reason agencies
lose clients' -- that plants a question the reader has to keep scrolling
to answer."
```

### Example 3: Engagement coaching woven into critique

```markdown
"I notice the tension resolves early -- you make your core argument in
paragraph 2, and the remaining 4 paragraphs are supporting evidence.
The reader who agrees can stop after paragraph 2; the reader who disagrees
has already bounced. What if you held your position until paragraph 4 and
built the evidence first? That creates a 'where is this going?' loop
that keeps people scrolling.

Also, your CTA says 'What do you think?' -- you told me you want comments
about hiring mistakes. What's a question that invites someone to share a
specific hiring story?"
```

### Example 4: Phrase-level suggestion (the maximum unit)

```markdown
ALLOWED (phrase-level):
"Try replacing 'We've seen great results' with a specific number --
'We reduced churn by 23% in 6 months' is harder to scroll past."

ALLOWED (sentence-level):
"Your closing sentence 'Let me know your thoughts' could be more specific.
Try: 'What's the worst hiring advice you've ever followed?'"

NOT ALLOWED (paragraph-level):
"Here's how I'd rewrite this paragraph: [full paragraph]"

NOT ALLOWED (draft-level):
"Here's a revised version of the full post: [full draft]"
```

### Example 5: Draft detection and context restoration

```markdown
## Step 2 Part B: Detect review-ready drafts

1. Glob `content/brands/{name}/drafts/*.md`
2. For each draft, read frontmatter only -- extract status, topic, emotion, goal
3. Filter for status `review` or `final` (these are the ones ready for edit coaching)
4. Also accept status `in-progress` (author may want edit coaching mid-draft)
5. If review-ready drafts found, present:

   "You have drafts ready for coaching:
   - '{topic}' (review, emotion: {emotion}, goal: {goal})

   Want to work on one of these, or paste a different draft?"

6. If author selects a draft: pre-populate intent from frontmatter (emotion + goal)
   - Skip or abbreviate intent questions: "This draft aims for '{emotion}' with the
     goal of '{goal}'. Still the direction, or has it changed?"
```

## State of the Art

| Old Approach (Current edit skill) | New Approach (Phase 16) | Why Changed |
|-----------------------------------|-------------------------|-------------|
| Immediate rubric evaluation | Question-first intent establishment | Coach can't give useful feedback without knowing what the author was trying to do |
| Strong/Needs Work/Weak verdicts | Coaching observations ("I notice...") | Verdicts feel like grading; observations feel like peer conversation |
| Full-draft rewrite offers | Phrase-level suggestions only | The author must learn and own the revision, not accept a replacement |
| Dual-mode (Critique + Guided Writing) | Single mode (coaching critique) | Guided Writing now lives in `/coach:write` with full persistence |
| No engagement coaching | Engagement checklist integration | engagement-checklist.md exists but was never loaded during editing |
| Rubric-first presentation | Coaching-first with rubric as internal lens | The rubric dimensions inform observation but don't structure output |
| No draft awareness | Draft detection from `/coach:write` pipeline | Natural handoff from write -> edit coaching flow |

**Deprecated/outdated in current edit SKILL.md:**
- Mode 2 (Guided Writing): superseded by `/coach:write` (Phase 15)
- "Want to see a revised version of the full draft?" next step offer: violates coaching principles
- Rubric verdict template ("Strong / Needs Work / Weak"): replaced by coaching observations
- Step 3 mode selection: no longer needed (single mode)

## Scope and Boundary Decisions

### What IS in scope for Phase 16

1. **Rewrite edit/SKILL.md** -- complete replacement, same approach as Phase 14 (hook) and Phase 15 (write)
2. **Question-first intent establishment** -- new Step 3 (after brand resolution and context loading)
3. **Coaching observation output** -- replace rubric verdicts with peer-coach observations
4. **Engagement coaching integration** -- load engagement-checklist.md, weave findings into coaching
5. **Phrase-level-only suggestions** -- explicit prohibitions against full rewrites
6. **Draft detection** -- load drafts from `/coach:write` pipeline for seamless handoff
7. **Anti-generation prohibitions** -- explicit NEVER statements for rewrite temptations
8. **Remove Mode 2 (Guided Writing)** -- superseded by `/coach:write`

### What is NOT in scope

1. **Changes to critique-rubric.md** -- the rubric content is fine; only SKILL.md's usage of it changes
2. **Changes to engagement-checklist.md** -- already well-structured with coaching questions
3. **Changes to coaching-principles.md** -- already has question-first, phrase-level rules
4. **Changes to /coach:write SKILL.md** -- the write skill is complete from Phase 15
5. **Draft persistence or coaching history IN the edit skill** -- the edit skill evaluates existing text; it does not manage a multi-session draft lifecycle (that is `/coach:write`'s job). However, the edit skill may append coaching notes to an existing draft's coaching history if editing a draft file.
6. **Real-time engagement coaching during writing** -- the success criteria mention "during writing and editing" but the writing portion is handled by `/coach:write`. Phase 16's edit skill handles the editing portion.

### Boundary: Edit skill vs. Write skill

| Concern | Edit Skill (Phase 16) | Write Skill (Phase 15) |
|---------|----------------------|----------------------|
| Input | Existing draft or pasted text | Author writes from scratch |
| Coaching flow | Evaluate whole piece, then coach | Coach section-by-section as author writes |
| Persistence | Reads existing drafts; may update coaching history | Creates and manages draft lifecycle |
| Session model | Single pass: receive draft -> ask intent -> evaluate -> iterate | Multi-session: stub -> in-progress -> review -> final |
| Engagement coaching | Full engagement analysis on complete text | Per-section engagement hints (lighter) |
| Platform awareness | Evaluates platform compliance | Enforces platform constraints during writing |

## Recommended Skill Flow (Step-by-Step)

Based on analysis of the current edit skill, the established coaching patterns, and the Phase 16 requirements, the recommended flow is:

```
Step 0: Load coaching principles (coaching-principles.md)
Step 1: Resolve brand (optional with skip -- preserved from current skill)
Step 2: Load brand context + detect review-ready drafts
  Part A: Load brand profile, samples, best-posts (preserved from current)
  Part B: Detect drafts with status review/in-progress, offer to load
Step 3: Collect the draft
  - Author pastes text, provides file path, or selects a detected draft
  - If from draft system: pre-load emotion + goal from frontmatter
Step 4: Establish intent (NEW -- question-first)
  - Ask 2-3 questions about what the author wanted this piece to achieve
  - If from draft system: confirm pre-loaded intent rather than re-asking
Step 5: Coaching evaluation (REWRITTEN)
  - Load engagement-checklist.md + critique-rubric.md as evaluation lenses
  - Load hook-calibration.md for hook evaluation
  - Load platform guide if platform known
  - Evaluate the draft against all frameworks simultaneously
  - Present as coaching observations (NOT rubric scores)
  - Engagement observations woven into coaching (not a separate section)
  - All suggestions phrase-level only
  - 3-5 most important observations, not exhaustive dimension-by-dimension
Step 6: Iterate
  - Author revises specific sections based on coaching
  - Coach re-evaluates revised sections (brief, targeted)
  - Repeat until author is satisfied
Step 7: Close
  - If editing a draft file: offer to update coaching history
  - If pasted text: suggest saving as sample or draft
  - Offer next steps
```

## Open Questions

1. **Should the edit skill update draft status?**
   - What we know: The draft lifecycle is stub -> in-progress -> review -> final. The write skill manages transitions. If the edit skill loads a `review` draft and the author is satisfied after editing, should it offer to mark it as `final`?
   - What's unclear: Whether status management should be exclusive to `/coach:write` or shared.
   - Recommendation: The edit skill should offer to update status to `final` if the author is satisfied, since this is a natural end-state. This avoids forcing the author back to `/coach:write` just to change a status field.

2. **Should the edit skill append to coaching history?**
   - What we know: Drafts have an append-only coaching history section. The write skill appends session summaries.
   - What's unclear: Whether edit coaching sessions should also be logged there.
   - Recommendation: Yes. If editing a draft file, append a coaching history entry summarizing the edit session. This preserves the full coaching timeline for the draft. The entry format should match the write skill's format but note it was an edit session.

3. **Platform detection for pasted text**
   - What we know: For drafts from the pipeline, platform is in frontmatter. For pasted text, platform is unknown.
   - What's unclear: Whether to ask for platform or infer it.
   - Recommendation: Ask briefly: "Is this for LinkedIn or newsletter? (Or skip for general feedback.)" This enables platform-specific evaluation without being an obstacle.

## Sources

### Primary (HIGH confidence)

All findings are based on direct codebase analysis of existing files:

- `edit/SKILL.md` (current) -- 200 lines, dual-mode with rubric-score critique and guided writing
- `edit/critique-rubric.md` -- 5-dimension evaluation framework with Strong/Needs Work/Weak verdicts
- `write/SKILL.md` (Phase 15) -- 438 lines, coaching-first section-by-section flow with draft persistence
- `idea/SKILL.md` (Phase 13) -- established Step 0 pattern, anti-generation prohibitions, coaching-first discovery
- `hook/SKILL.md` (Phase 14) -- established Build mode pattern, calibration sub-flow, 6 NEVER statements
- `coaching/coaching-principles.md` (Phase 12) -- coaching stance, anti-AI-ism patterns, question-first
- `coaching/engagement-checklist.md` (Phase 12) -- open loops, tension, CTA, comment-driving, ICP
- `coaching/hook-calibration.md` (Phase 12) -- controversy gauge, emotional drivers
- Phase 15 research (15-RESEARCH.md) -- established the transformation pattern from generation-first to coaching-first
- Phase 15 summary (15-01-SUMMARY.md) -- confirmed patterns: complete rewrite over patch, voice rules as evaluation criteria
- Phase 14 summary (14-01-SUMMARY.md) -- confirmed patterns: anti-generation prohibitions, reflective calibration

### Secondary (MEDIUM confidence)

- Phase 5 summary (05-02-SUMMARY.md) -- original edit skill design decisions, understanding of what was built and why

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- all files are in the codebase and have been read
- Architecture: HIGH -- patterns are established by Phase 14 and 15, well documented in summaries
- Pitfalls: HIGH -- derived from direct analysis of the current skill's problems and the coaching principles that govern the solution
- Recommended flow: HIGH -- follows the exact same transformation pattern used in Phase 14 (hook) and Phase 15 (write), adapted for the edit use case

**Research date:** 2026-02-27
**Valid until:** 2026-03-27 (stable -- no external dependencies, all internal codebase)
