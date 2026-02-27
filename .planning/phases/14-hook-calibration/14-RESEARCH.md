# Phase 14: Hook Calibration - Research

**Researched:** 2026-02-27
**Domain:** Coaching-first hook skill rewrite, collaborative hook building, controversy gauge, emotional driver analysis, author intent calibration
**Confidence:** HIGH

## Summary

Phase 14 rewrites the existing `/coach:hook` SKILL.md to transform Generate mode from "AI fills in templates and presents completed hooks" to "coach and author build a hook together." The three non-generate modes (Browse, Search, Random) remain largely intact. The key changes are: (1) Generate mode becomes a collaborative building flow where the coach asks about core tension and emotion before showing templates, the author fills in templates themselves, and the coach evaluates the result with calibration feedback; (2) a new calibration step is added that provides qualitative controversy gauge and emotional driver analysis with author intent confirmation.

All infrastructure is in place from Phase 12. The `hook-calibration.md` reference file already defines the 4-level controversy gauge (Safe/Warm/Hot/Spicy), 6 emotional drivers (Curiosity/Recognition/Surprise/Aspiration/Fear-urgency/Validation), coaching flows for both, and calibration questions to ask before evaluating. The `coaching-principles.md` reference file defines the coaching stance and anti-AI-ism patterns. No new reference files, schemas, or directory structures are needed. The only deliverable is the rewritten `hook/SKILL.md`.

The design challenge is specific to Generate mode: the current flow is "user gives topic, AI auto-selects templates, AI fills placeholders, AI presents completed hooks." The new flow must be "coach asks about core tension and emotion, shows relevant templates with placeholders visible, author fills them in, coach evaluates with calibration feedback." This requires the skill to resist the model's strongest impulse -- completing templates on the author's behalf -- and instead hold space for the author to do the creative work.

**Primary recommendation:** Rewrite hook/SKILL.md with four modes preserved (Browse, Search, Random, Build). Rename "Generate" to "Build" to signal the shift from AI generation to collaborative construction. The Build mode follows a 4-phase coaching flow: Phase A (Intent Discovery -- core tension and emotion), Phase B (Template Selection -- show relevant templates with placeholders), Phase C (Author Fills In -- author completes the template, coach does NOT), Phase D (Calibration -- controversy gauge + emotional driver analysis + author intent confirmation). Browse, Search, and Random modes get a minor enhancement: when the author selects or views a hook, offer calibration feedback as an optional next action.

## Standard Stack

This phase involves no external libraries. The "stack" is the existing plugin file structure and markdown/YAML conventions.

### Core

| Component | Version | Purpose | Why Standard |
|-----------|---------|---------|--------------|
| SKILL.md | N/A | Skill instruction document for `/coach:hook` | Follows all existing skill patterns |
| hook-calibration.md | N/A | Controversy gauge, emotional drivers, calibration questions | Delivered by Phase 12, loaded by path |
| coaching-principles.md | N/A | Coaching stance, anti-AI-ism patterns | Delivered by Phase 12, loaded by path |
| Hook templates | N/A | 8 category files with fill-in-the-blank formulas | Existing from Phase 3, dual-search pattern |

### Supporting

| Component | Purpose | When to Use |
|-----------|---------|-------------|
| engagement-checklist.md | Open loop and tension evaluation for hooks | When evaluating whether a hook creates effective tension |
| Brand profiles | Voice context for evaluating hook voice-fit | When brand is provided, during calibration |
| Proven hooks | Author's own high-performing hooks | During Browse/Search/Random modes and as calibration examples in Build mode |
| Framework formulas | Copywriting formula reference cards | When the author needs structural guidance beyond hook templates |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Renaming "Generate" to "Build" | Keeping "Generate" label with new behavior | "Generate" implies the AI does the work. "Build" implies collaboration. The label change reinforces the behavioral shift and sets correct author expectations. |
| Adding calibration to all 4 modes | Calibration only in Build mode | Calibration is most natural in Build mode where the author just created something. But Browse/Search/Random should offer it as an optional next action -- "Want me to calibrate this hook?" -- because an author browsing may want feedback on a template they're considering. |
| Separate `/coach:calibrate` skill | Calibration embedded in hook skill | Calibration is tightly coupled to hook building. A separate skill adds navigation overhead. The author flow is: build hook -> calibrate hook, not: build hook -> exit -> invoke different skill -> calibrate. |

## Architecture Patterns

### Recommended File Structure

No new files or directories are created by this phase. Changes are confined to the existing skill file:

```
.claude/plugins/coach/
├── skills/
│   └── hook/
│       └── SKILL.md              # REWRITTEN -- Build mode replaces Generate mode, calibration added
├── content/
│   ├── coaching/
│   │   ├── hook-calibration.md   # EXISTING -- loaded during Build mode calibration
│   │   ├── coaching-principles.md # EXISTING -- loaded at session start
│   │   └── engagement-checklist.md # EXISTING -- referenced during calibration
│   └── hooks/templates/          # EXISTING -- 8 template files, shown to author in Build mode
```

### Pattern 1: Coaching-First Build Flow (Replaces Generate Mode)

**What:** A 4-phase collaborative hook building flow where the coach draws out the author's intent, shows templates, the author fills them in, and the coach evaluates with calibration feedback.

**When to use:** This replaces the current Generate mode entirely. It is the primary behavioral change in Phase 14.

**Interaction model:**

```
Phase A: Intent Discovery (BEFORE showing any templates)
  - Coach asks about the core tension: "What's the tension in this piece? What are you pushing against?"
  - Coach asks about the desired emotion: "What emotion do you want this hook to trigger in your reader?"
  - Coach asks about controversy intent: "How bold do you want to be -- safe for new followers, or spicy for your engaged community?"
  - These are drawn from hook-calibration.md "Calibration Questions for the Coach"
  - CRITICAL: No templates shown until the author has articulated their intent
  - Accept 1-3 answers before proceeding (do not require all questions answered)

Phase B: Template Selection
  - Based on the author's stated tension and emotion, select 2-3 relevant template categories
  - Show the selected templates WITH PLACEHOLDERS VISIBLE
  - Do NOT fill in the placeholders
  - Present the templates as structural options: "Here are some structures that match your intent:"
  - Let the author choose which template to work with
  - If no template fits, ask if they want to see more categories or write freeform

Phase C: Author Fills In
  - The author writes their hook, using the template as scaffolding (or not)
  - The coach waits. Does NOT offer to fill in the template.
  - If the author asks the coach to "just fill it in" or "write it for me":
    - Redirect: "I could fill this in, but it would sound like me, not you.
      Try starting with the specific situation or observation that sparked this idea.
      What's the first thing that comes to mind?"
  - If the author provides a very rough attempt, acknowledge it and move to Phase D
  - The author's hook does not need to match the template exactly

Phase D: Calibration
  - Load hook-calibration.md (if not already loaded)
  - Evaluate the author's hook on two dimensions:
    1. Controversy gauge: identify the level (Safe/Warm/Hot/Spicy)
    2. Emotional driver: identify the primary driver (Curiosity/Recognition/Surprise/Aspiration/Fear-urgency/Validation)
  - Present the calibration as an observation, then confirm intent:
    "This reads as [level] on the controversy gauge -- [description].
     The primary emotional driver is [driver] -- [what it does].
     Is this the register you want for your audience?"
  - If mismatch with author's stated intent from Phase A:
    "You said you wanted [intent]. This hook reads as [actual]. Here are some ways to dial it [up/down]:"
    - Suggest SPECIFIC word-level or phrase-level changes (not a full rewrite)
    - Example: "Changing 'I think' to 'Stop' would push this from Warm to Hot"
  - If the author is satisfied: offer to iterate ("Want to try another template?")
    or proceed to next steps
```

**Why this pattern:** It directly satisfies all three success criteria: (1) asking about tension and emotion BEFORE templates, (2) author fills in templates themselves, (3) calibration with controversy gauge and emotional driver analysis plus intent confirmation. The 4-phase flow follows the established Phase A/B/C/D pattern from the idea skill but adapted for hook-specific coaching.

### Pattern 2: Calibration as Optional Enhancement for Browse/Search/Random

**What:** When the author views a hook in Browse, Search, or Random modes, the coach can offer calibration as a next action.

**Implementation:**

```
After any hook is displayed (browsed, found via search, or randomly selected):

Add to the existing next-action suggestions:
- "Calibrate this hook -- I'll analyze the controversy level and emotional driver"

If the author requests calibration:
1. Load hook-calibration.md
2. Ask: "What emotion are you trying to trigger? How bold do you want to be?"
   (Establish intent BEFORE evaluating)
3. Evaluate the hook against controversy gauge and emotional drivers
4. Present calibration with intent confirmation (same as Build mode Phase D)
```

**Why this pattern:** Calibration is most valuable in Build mode (where the author just wrote something), but it is also useful when an author is evaluating existing hooks. Making it optional in Browse/Search/Random means it does not slow down casual browsing but is available when the author wants deeper evaluation.

### Pattern 3: Template Presentation (Placeholders Visible)

**What:** When showing templates in Build mode Phase B, the templates are displayed with their `{placeholders}` intact -- NOT filled in by the coach.

**Current behavior (WRONG -- to be replaced):**
```
Current Generate mode:
1. User says topic: "hiring"
2. AI selects contrarian + pain-point categories
3. AI fills in placeholders itself:
   - "Most hiring managers think resumes matter. Here's why they're wrong."
   - "You're spending 40 hours on interviews and getting bad hires."
4. AI presents 3-5 completed hooks
```

**New behavior (CORRECT):**
```
Build mode:
1. Author articulates intent: "I want to challenge the way people hire, make them uncomfortable"
2. Coach selects contrarian + pain-point categories based on stated intent
3. Coach shows templates WITH PLACEHOLDERS:
   - Contrarian: "Most {professionals} think {common belief}. Here's why they're wrong:"
   - Pain-point: "You're spending {time/money} on {activity} and getting {disappointing result}."
4. Author picks a template and fills it in themselves:
   - "Most agency owners think portfolios predict performance. Here's why they're wrong."
5. Coach calibrates the completed hook
```

**Why this pattern:** This is the fundamental behavioral shift. The old model had the AI doing the creative work. The new model has the author doing the creative work with structural guidance. Showing placeholders gives the author a framework without robbing them of the creative act of filling in their own words.

### Pattern 4: Anti-Generation Prohibitions

**What:** Explicit prohibitions in the SKILL.md that override the model's default tendency to complete templates on the author's behalf.

**Prohibitions for Build mode:**

```
- NEVER fill in template placeholders for the author
- NEVER present completed hooks (hooks with all placeholders filled)
- NEVER offer to "generate a few options" or "here are some hooks based on your topic"
- NEVER rewrite the author's hook as a "better version" during the build phase
- Your outputs in the Build phase are: questions, template structures with visible placeholders,
  and calibration evaluations of what the AUTHOR wrote
- If the author asks you to "just write it" or "fill this in for me":
  redirect to their own words: "Start with the specific thing that bothered you about this.
  What would you say to a colleague over coffee?"
```

**Why this pattern:** Phase 13 research identified that LLMs strongly default to generating content when given any opening. The idea skill needed explicit prohibitions (6 separate NEVER statements) to prevent the model from generating idea lists. The hook skill has an even stronger pull because templates have literal blanks to fill -- the model will fill them if not explicitly told not to. These prohibitions must be prominent in the SKILL.md.

### Pattern 5: Coaching-Principles Integration

**What:** Load coaching-principles.md at session start, following the pattern established in Phase 13.

**Implementation:**

```
## Step 0: Load coaching principles

Read `.claude/plugins/coach/content/coaching/coaching-principles.md` at the start of every session.

Key rules to internalize:
- Default to questions before suggestions
- Never generate content the author did not ask for
- The author writes; the coach evaluates, asks, and suggests
- Respond to SPECIFIC things the author said -- no generic follow-ups
```

**Why this pattern:** Consistent with the idea skill rewrite. All coaching-first skills in Milestone 2 load coaching-principles.md at session start. This ensures the coaching stance and anti-AI-ism patterns are active before any interaction.

### Pattern 6: Connecting Emotional Drivers to Template Categories

**What:** A mapping between the 6 emotional drivers (from hook-calibration.md) and the 8 template categories (from hooks/templates/) to help the coach select relevant templates based on the author's stated emotional intent.

**Mapping:**

```
Emotional Driver     -> Relevant Template Categories
Curiosity            -> curiosity-gap, question
Recognition          -> pain-point, story
Surprise             -> contrarian, stat-surprise
Aspiration           -> value-promise
Fear/urgency         -> pain-point
Validation           -> social-proof, question
```

This mapping does NOT need to be a separate file -- it should be embedded in the Build mode instructions as guidance for template selection. It is approximate, not rigid. A contrarian hook can trigger curiosity. A story hook can trigger aspiration. The mapping helps the coach make a reasonable first suggestion, but the author may choose any template.

**Why this pattern:** Without this mapping, the coach has to guess which templates are relevant to the author's stated emotion. With it, the coach can make informed suggestions: "You want to trigger surprise -- contrarian and stat-surprise templates are strong for that."

### Anti-Patterns to Avoid

- **AI-completed hooks.** The entire point of this rewrite is to eliminate the AI filling in templates. The current Generate mode produces 3-5 completed hooks with all placeholders filled by the AI. The new Build mode must NEVER produce completed hooks. The coach shows templates, the author fills them in.

- **Calibration without intent.** The hook-calibration.md file specifies "Ask these BEFORE evaluating a hook" -- the coach must establish the author's intended controversy level and emotion BEFORE providing calibration feedback. Without intent, calibration becomes a generic evaluation against "best practices" rather than calibration against the AUTHOR's goals.

- **Forcing all calibration questions.** Phase A should feel conversational, not like a form. The author does not need to answer all three calibration questions. One or two answers about their intent are enough to proceed. If the author says "I want to challenge people," that is sufficient intent to skip the emotion question and select templates.

- **Overloading Browse/Search/Random with coaching.** These modes should remain lightweight exploration tools. Calibration is an OPTIONAL next action, not a mandatory step after every hook display. The author browses freely; coaching enters when they ask for it.

- **Losing the dual-search template discovery.** The current skill discovers templates via dual-search Glob (plugin-bundled + user extensions). The rewrite must preserve this pattern exactly. Templates are never hardcoded.

- **Changing the Browse/Search/Random mode structure.** These modes work well as designed. The changes are: (1) add Step 0 coaching-principles load, (2) add calibration as an optional next action. Do not restructure these modes.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Controversy evaluation framework | Custom controversy scale | hook-calibration.md Controversy Gauge (Safe/Warm/Hot/Spicy) | Already defined and tested in Phase 12 |
| Emotional driver analysis | Custom emotion categories | hook-calibration.md Emotional Drivers (6 drivers with hook patterns) | Already defined with examples and coaching flows |
| Calibration questions | Ad-hoc questions per session | hook-calibration.md "Calibration Questions for the Coach" section | Pre-defined, tested, aligned with author-intent-first methodology |
| Coaching stance | Inline coaching rules | coaching-principles.md loaded at session start | Centralized, shared across all coaching skills |
| Template discovery | Hardcoded template list | Dual-search Glob pattern (plugin + user extensions) | Already working in current hook skill, auto-discovers new templates |
| Anti-AI-ism checking | Inline word list | coaching-principles.md Anti-AI-ism Patterns section | Centralized, extensible |

**Key insight:** Phase 12 delivered both the hook-calibration.md reference file AND the coaching-principles.md file. The Build mode flow is essentially: load these two reference files, follow the calibration questions from hook-calibration.md to establish intent, show templates using the existing dual-search pattern, have the author fill them in, then evaluate using the controversy gauge and emotional drivers from hook-calibration.md. No new reference content needs to be created.

## Common Pitfalls

### Pitfall 1: Coach Fills In Templates Despite Prohibitions

**What goes wrong:** Despite explicit instructions not to fill in templates, the AI completes the placeholders when showing "examples" or "options" to the author.

**Why it happens:** Template completion is an extremely natural LLM behavior. When the model sees `Most {professionals} think {common belief}` and knows the topic is "hiring," it will complete the template unless aggressively prevented. The pull is even stronger than with idea generation because templates have literal blanks.

**How to avoid:** Multiple layers of defense:
1. Explicit NEVER statements in Build mode (Pattern 4)
2. Present templates in a blockquote or code block to visually signal "this is a structure, not content to complete"
3. After showing templates, the ONLY next action is "Pick a template and fill it in yourself" -- no "here's how I'd fill it in" or "for example, you could write..."
4. If the model catches itself starting to fill in a template, it should stop and show the placeholder version instead

**Warning signs:** The skill shows "examples" like "Most hiring managers think resumes matter" alongside the template. Examples with filled placeholders are completed hooks -- exactly what we're trying to prevent.

### Pitfall 2: Intent Discovery Feels Like an Interrogation

**What goes wrong:** Phase A (Intent Discovery) asks 3+ questions in a list format before proceeding, making the author feel surveyed rather than coached.

**Why it happens:** The SKILL.md specifies calibration questions, and the model presents them all at once for completeness.

**How to avoid:** Specify that Phase A opens with ONE conversational question (or a natural pair). The coach should adapt based on what the author says. If the author says "I want something bold and challenging," that covers both tension and controversy -- the coach can skip to emotions or proceed to templates. The calibration questions are a POOL to draw from, not a checklist.

**Warning signs:** The coach outputs: "Before we start, I need to know: (1) What's the core tension? (2) What emotion do you want? (3) How controversial?"

### Pitfall 3: Calibration Becomes Prescriptive Rather Than Reflective

**What goes wrong:** The coach tells the author their hook is "wrong" or "should be" a different level, rather than reflecting what it observes and asking if that matches their intent.

**Why it happens:** The controversy gauge has levels that look like a hierarchy (Safe < Warm < Hot < Spicy). The model interprets higher as better.

**How to avoid:** The calibration flow in hook-calibration.md is explicitly intent-based: "Is that the register you want for this audience?" Safe is not worse than Spicy. A TOFU awareness post SHOULD be Safe. The coach reflects the level it observes and asks whether it matches the author's goal. If the author says "yes, I want this Safe for new followers," the calibration is complete. No pushing toward "bolder" hooks.

**Warning signs:** The coach says "This is only a Safe hook. To make it more engaging, consider making it Hot or Spicy." This is prescriptive and undermines the author's intentional choice.

### Pitfall 4: Losing Template Discovery and Dual-Search

**What goes wrong:** The rewrite hardcodes template categories or loses the user-extension override pattern during the Build mode flow.

**Why it happens:** Build mode needs to select templates based on emotion/tension intent. It is tempting to create a static mapping and bypass the Glob discovery.

**How to avoid:** The emotion-to-template mapping (Pattern 6) is guidance, not a filter. The coach still discovers templates via dual-search Glob, reads their intro paragraphs to understand what each category does, and then selects based on relevance to the author's intent. If the user has added a custom template category (e.g., `content/hooks/templates/challenge.md`), it must be discoverable and selectable.

**Warning signs:** A user-added template file in `content/hooks/templates/` never appears in Build mode suggestions.

### Pitfall 5: Calibration Skipped When Author is Satisfied

**What goes wrong:** The author writes a hook and seems happy with it. The coach skips calibration to avoid seeming critical.

**Why it happens:** The model's instinct to be agreeable conflicts with the calibration requirement.

**How to avoid:** Calibration is not optional in Build mode. It is the core value proposition of ENGM-02. Even if the author seems satisfied, the coach provides calibration as information: "This reads as Warm/Curiosity. Is that what you were going for?" The author can say "yes, perfect" and move on. But they should always see the calibration assessment.

**Warning signs:** Build mode ends after the author writes their hook without any controversy or emotion analysis.

### Pitfall 6: Mode Name Confusion Between Old and New

**What goes wrong:** The SKILL.md uses "Generate" in some places and "Build" in others, creating confusion about whether the old or new behavior applies.

**Why it happens:** Incomplete renaming during the rewrite.

**How to avoid:** Complete search-and-replace of "Generate" to "Build" throughout the SKILL.md. Update the mode selection menu, all cross-references, and the skill description/frontmatter. The mode menu should present "Build a hook together" not "Generate new hooks."

**Warning signs:** The menu says "Generate new hooks for a topic" but the behavior is coaching-first.

## Code Examples

### Build Mode Interaction Example

```
COACH: What would you like to do?
  a) Browse hooks by category
  b) Search hooks by keyword or topic
  c) Random hook for inspiration
  d) Build a hook together

AUTHOR: d

COACH: Let's build a hook. Before I show you any templates, I want to understand
what you're going for.

What's the core tension in this piece -- what are you pushing against or
challenging?

AUTHOR: I want to push back on the idea that you need to post every day
on LinkedIn to grow.

COACH: That's a strong contrarian angle. What emotion do you want your reader
to feel when they read this hook -- curiosity? relief? surprise?

AUTHOR: Relief. Like "finally someone said it."

COACH: Relief maps to validation and recognition -- your reader sees themselves
in the frustration. Here are some template structures that work well for that:

**Contrarian:**
> Unpopular opinion: {bold claim that contradicts mainstream thinking}.

**Pain Point:**
> You're spending {time/money} on {activity} and getting {disappointing result}.

**Social Proof:**
> If you've ever felt {feeling} about {situation}, you're not alone.

Pick one that resonates, or write something freeform. Fill in the blanks with
YOUR words.

AUTHOR: I'll try the contrarian one. "Unpopular opinion: posting every day
on LinkedIn is a waste of your time."

COACH: Here's how this reads:

**Controversy gauge:** Hot -- you're directly challenging a widely-held
best practice. People who post daily will feel called out.

**Emotional driver:** Validation -- readers who've been struggling with daily
posting will feel seen and relieved. There's also a Surprise element for those
who haven't questioned the advice.

You said you wanted relief/validation. This delivers that. The Hot controversy
level means you'll get strong reactions -- some agreement, some pushback.
Is this the register you want for your audience?

AUTHOR: Yes, that's exactly what I want.

COACH: Your hook is ready. Want to:
- Try a different template for comparison?
- Save this as a proven hook? `/coach:add-proven-hook {brand}`
- Start writing with this hook? `/coach:write {brand}`
```

### Calibration-Only Example (from Browse/Search/Random)

```
COACH: [Shows a random hook template]

**Curiosity Gap:**
> I asked {number} {experts/practitioners} the same question about {topic}.
> The answer surprised me.

Want to:
- Another random hook?
- Browse the Curiosity Gap category
- Build a hook based on this template
- Calibrate a hook -- I'll analyze the controversy level and emotional driver

AUTHOR: I already wrote a hook based on this. Can you calibrate it?
"I asked 50 founders what they'd change about their hiring process.
Only 3 mentioned skills."

COACH: Before I evaluate, what were you going for? What emotion do you want
this to trigger, and how bold are you trying to be?

AUTHOR: Curiosity, and I want it fairly provocative.

COACH: Here's the calibration:

**Controversy gauge:** Warm -- "only 3 mentioned skills" challenges convention
but doesn't directly attack anyone. It raises a question rather than making
a claim.

**Emotional driver:** Curiosity -- the gap between 50 and 3 creates strong
need-to-know tension. "What did the other 47 say?" is the implicit question.

You said you wanted curiosity (matched) and fairly provocative (slightly under).
To dial up the controversy from Warm to Hot, you could make the implication
more explicit: "I asked 50 founders what they'd change about hiring. Skills
didn't make the top 10." That turns the observation into a stronger claim.

Want to adjust, or is this working for you?
```

### Updated Mode Selection Menu

```markdown
## Step 2: Detect mode or present options

Parse the user's message for intent signals. If intent is already clear,
skip the menu and go directly to the matching mode.

**Intent signals:**
- Browse / category / list / show / explore + optional category name --> Browse mode
- Search / find / look for / keyword + search term --> Search mode
- Random / surprise / inspire / pick one --> Random mode
- Build / create / make / write hooks + topic --> Build mode
- Calibrate / evaluate / gauge / analyze + hook text --> Calibration sub-flow

**If no clear intent detected, present options:**

"What would you like to do?"
- a) **Browse** hooks by category
- b) **Search** hooks by keyword or topic
- c) **Random** hook for inspiration
- d) **Build** a hook together
```

### SKILL.md Frontmatter Update

```yaml
---
name: hook
description: "Browse, search, get random hooks, or build hooks collaboratively
  with coaching. Build mode explores your core tension and emotion, shows
  structural templates for you to fill in, and provides calibration feedback
  on controversy level and emotional register."
argument-hint: "[brand]"
allowed-tools: [Read, Glob, Grep]
---
```

Note: `allowed-tools` stays the same as the current skill. Build mode does not create or edit files -- it is a coaching interaction only. Saving hooks is handled by `/coach:add-proven-hook`. Writing with a hook is handled by `/coach:write`.

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| AI fills in templates and presents completed hooks | Author fills in templates themselves; coach evaluates | Phase 14 (this phase) | Author owns the creative act of hook writing |
| Generate mode starts with topic | Build mode starts with intent discovery (tension + emotion) | Phase 14 (this phase) | Hooks are calibrated to author's intent, not generic "good" hooks |
| No calibration feedback | Controversy gauge + emotional driver analysis with intent confirmation | Phase 14 (this phase) | Author understands the register of their hook and can intentionally calibrate |
| "Generate" mode label | "Build" mode label | Phase 14 (this phase) | Signals collaboration, not AI generation |

## Scope Decisions

### What Changes

1. **Generate mode renamed to Build mode** -- complete behavioral rewrite with 4-phase coaching flow (Intent Discovery, Template Selection, Author Fills In, Calibration)
2. **Step 0 added** -- load coaching-principles.md at session start (same as idea skill)
3. **Calibration as optional next action** -- added to Browse, Search, and Random mode next-action suggestions
4. **Skill description updated** -- frontmatter description reflects coaching-first building and calibration
5. **Mode selection menu updated** -- "Generate" becomes "Build a hook together"
6. **Intent signal list updated** -- "build" and "calibrate" added as intent triggers

### What Stays the Same

1. **Browse mode** -- unchanged except: Step 0 coaching-principles load, calibration in next actions
2. **Search mode** -- unchanged except: Step 0 coaching-principles load, calibration in next actions
3. **Random mode** -- unchanged except: Step 0 coaching-principles load, calibration in next actions
4. **Step 1 brand resolution** -- unchanged (brand remains optional, same logic)
5. **Dual-search template discovery** -- unchanged (Glob both plugin and user directories)
6. **Voice isolation rules** -- unchanged
7. **Graceful degradation** -- unchanged (handles missing brand, missing proven hooks)
8. **Anti-patterns section** -- preserved and extended with Build mode prohibitions
9. **allowed-tools** -- stays as [Read, Glob, Grep] (no file writes in this skill)
10. **Shared next-action suggestions** -- preserved, extended with calibration option

### What Does NOT Change Elsewhere

1. **hook-calibration.md** -- no changes needed; it already has the complete calibration framework
2. **coaching-principles.md** -- no changes needed; loaded as-is
3. **Hook template files** -- no changes needed; shown with visible placeholders
4. **add-proven-hook skill** -- no changes needed; remains the save mechanism
5. **plugin.json** -- no version bump needed for this phase (no schema changes)
6. **manifest.md** -- no changes needed (no new schemas)

## Open Questions

1. **Whether Build mode should show proven hooks as inspiration before templates**
   - What we know: The current Generate mode does not reference proven hooks. Build mode could show the author's own proven hooks as inspiration ("Here's what worked for you before") before showing templates.
   - What's unclear: Whether this adds value or adds noise to the Build flow. The author already has Browse mode for proven hooks.
   - Recommendation: Do NOT show proven hooks in Build mode Phase B. The flow is: intent -> templates -> author fills in -> calibration. Introducing proven hooks adds a step and could tempt the model to use them as "examples" (i.e., completed hooks). Proven hooks are accessible via Browse mode. Build mode stays focused on building from scratch with templates.

2. **Whether the coach should suggest specific word changes during calibration dial-up/dial-down**
   - What we know: The calibration flow says "coach suggests calibration (dial up or down with specific wording changes)." This means phrase-level suggestions, not full rewrites.
   - What's unclear: How detailed these suggestions should be. "Change 'I think' to 'Stop'" is a specific word-level suggestion. "Rewrite the hook to be more provocative" is too vague. "Here's how I'd rewrite it: [full rewrite]" crosses into generating.
   - Recommendation: Suggest 1-2 specific word or phrase changes. Example: "To push from Warm to Hot, try replacing 'I noticed' with 'Nobody talks about' -- that turns an observation into a challenge." Do NOT rewrite the full hook. The author applies the suggestion themselves.

3. **Whether to track calibration results anywhere persistent**
   - What we know: The hook skill does not create or edit files (allowed-tools: Read, Glob, Grep). Calibration results live only in the conversation context.
   - What's unclear: Should calibration results (controversy level, emotional driver) be captured somewhere for the write skill to reference later?
   - Recommendation: Do NOT add persistence in this phase. Calibration is a coaching interaction. When the author proceeds to `/coach:write`, they carry their calibrated intent with them conversationally. If persistence is needed, it belongs in the draft frontmatter (Phase 15 already defines `emotion` as an optional field). Adding Write to hook skill's allowed-tools would expand its scope beyond coaching.

## Sources

### Primary (HIGH confidence)
- **Codebase analysis** -- Direct examination of hook/SKILL.md (current 4-mode implementation), all 8 hook template files, hook-calibration.md, coaching-principles.md, engagement-checklist.md, and the Phase 13 idea skill rewrite as pattern precedent
- **Phase 12 research and deliverables** -- `.planning/phases/12-foundations/12-RESEARCH.md` and the three coaching reference files it produced
- **Phase 13 research** -- `.planning/phases/13-idea-coaching-ideas-bank/13-RESEARCH.md` for coaching-first skill rewrite patterns, anti-generation prohibitions, and Phase A/B/C/D interaction model
- **Phase 13 skill implementation** -- `.claude/plugins/coach/skills/idea/SKILL.md` as the established pattern for coaching-first skills
- **Milestone 2 requirements** -- `.planning/REQUIREMENTS.md` for RWRK-03 and ENGM-02 definitions
- **Milestone 2 roadmap** -- `.planning/ROADMAP.md` for Phase 14 success criteria and dependency chain
- **hook-calibration.md** -- Controversy gauge (Safe/Warm/Hot/Spicy), emotional drivers (6), calibration questions, coaching flows
- **coaching-principles.md** -- Coaching stance, anti-AI-ism patterns

### Secondary (MEDIUM confidence)
- **Emotional driver to template category mapping** -- Inferred from comparing hook-calibration.md emotional driver definitions with the 8 template file descriptions. The mapping is approximate and was constructed by analyzing which hook patterns each emotional driver uses.

### Tertiary (LOW confidence)
- **"Build" vs "Generate" naming** -- The recommendation to rename Generate to Build is a UX judgment based on the coaching philosophy. There is no external source validating this specific label choice. The user may prefer a different name.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- No new infrastructure; all components delivered by Phase 12
- Architecture: HIGH -- Build mode flow follows established Phase A/B/C/D coaching pattern from Phase 13; calibration uses existing hook-calibration.md framework
- Build mode interaction model: HIGH -- Directly specified by RWRK-03 requirement and hook-calibration.md coaching flows
- Calibration framework: HIGH -- hook-calibration.md already defines the complete calibration methodology (controversy gauge, emotional drivers, coaching flow, calibration questions)
- Mode scope decisions: HIGH -- Browse/Search/Random remain unchanged; only Generate becomes Build
- Anti-generation prohibitions: HIGH -- Validated by Phase 13 precedent; same pattern applied to a different creative task
- Pitfalls: HIGH -- Based on Phase 13 pitfall analysis (coach generating content despite prohibitions) and direct analysis of template completion as a model tendency

**Research date:** 2026-02-27
**Valid until:** 2026-03-29 (30 days -- stable domain, no external dependencies)
