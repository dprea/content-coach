# Phase 5: Edit and Critique - Research

**Researched:** 2026-02-26
**Domain:** Claude Code plugin skill authoring -- draft critique with structured rubric, concrete rewrite suggestions, guided writing mode (step-by-step hook/body/CTA coaching), and brand voice compliance evaluation
**Confidence:** HIGH

## Summary

Phase 5 replaces the edit skill stub with a fully functional `/draft:edit` workflow that serves two distinct modes: (1) **critique mode** where the user pastes an existing draft and receives structured feedback with specific rewrite suggestions, and (2) **guided writing mode** where the user builds a piece step-by-step with coaching feedback at each stage (hook, body, CTA). Both modes load the active brand profile to evaluate voice consistency. The phase covers three requirements: SKLL-03 (the skill itself), COCH-01 (critique mode), and COCH-02 (guided writing mode).

Unlike Phase 4's write skill (which generates content from scratch), the edit skill primarily EVALUATES and IMPROVES existing or in-progress content. The key architectural finding is that the critique rubric should live as a supporting file (`critique-rubric.md`) in the edit skill directory, following the progressive disclosure pattern established in Phase 4. This keeps SKILL.md focused on the workflow while the rubric provides the detailed evaluation criteria that Claude applies. The architecture research (Phase 0) already identified this pattern: `.claude/skills/edit/SKILL.md` plus `rubric.md` as a supporting file.

A critical design principle for this phase: **every critique must include a concrete rewrite suggestion, not just diagnosis.** The Pitfalls research (Pitfall 4, UX Pitfalls) explicitly warns against coaching that "only critiques, never suggests" -- it states: "Every critique must include a concrete rewrite suggestion. 'This hook is weak' becomes 'This hook is weak because [reason]. Try: [rewritten hook].'" This is not optional polish; it is the core value proposition of the edit skill. Users should see specific alternative sentences alongside every piece of feedback.

**Primary recommendation:** Replace the edit skill stub with a multi-mode SKILL.md (critique mode + guided writing mode) that stays under 300 lines. Create a supporting file `critique-rubric.md` (~60-80 lines) containing the structured evaluation criteria for hook strength, structure/pacing, CTA effectiveness, voice compliance, and overall impact. The skill should load the brand profile and 1-2 writing samples for voice comparison, then apply the rubric to produce actionable feedback with concrete rewrites. Guided writing mode uses the same rubric dimensions but applies them one-at-a-time as the user builds each section.

## Standard Stack

This is a Claude Code plugin skill project with a supporting file. There are no packages to install.

### Core

| Technology | Version | Purpose | Why Standard |
|------------|---------|---------|--------------|
| Claude Code Plugin Skills | Current (2026) | SKILL.md at `.claude/plugins/draft/skills/edit/SKILL.md` | Established in Phases 1-4. Plugin gives `/draft:edit` colon-namespaced command. |
| Claude Built-in Tools (Read, Write, Grep, Glob) | Current | Load brand profiles, read samples/best-posts for voice comparison, read critique rubric | Skills declare `allowed-tools` in frontmatter. Edit skill needs Read and Glob primarily (evaluation workflow, not file creation). |
| Markdown + YAML Frontmatter | N/A | Content formats for brand profiles, writing samples, best-posts | Established in Phase 1. Schemas in `content/manifest.md`. |
| `$ARGUMENTS` substitution | Current | Pass brand name to edit skill | `$ARGUMENTS[0]` for brand. No second argument needed (unlike write which takes platform). |
| Supporting files in skill directory | Current | Critique rubric as `critique-rubric.md` | Official Anthropic best practice: "Skills can include multiple files in their directory." Verified in Phase 4 research. Source: [Anthropic Skill Authoring Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices). |

### Supporting

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| Glob `content/brands/*/profile.md` | Discover available brands when no argument provided | Step 1: brand resolution |
| Read `content/brands/{name}/profile.md` | Load brand voice, golden sentences, ICP, platform preferences | Step 2: before any evaluation |
| Glob `content/brands/{name}/samples/*.md` | Discover writing samples for voice comparison | Step 2: load 1-2 samples as voice reference |
| Glob `content/brands/{name}/best-posts/*.md` | Discover best-performing posts as quality benchmarks | Step 2: load 1 best post as structure/quality reference |
| Read `critique-rubric.md` | Load evaluation criteria for structured critique | Critique mode: before analyzing the draft |
| Grep `\[PLACEHOLDER:` | Detect unfilled brand profile sections | Step 2: warn user if profile has placeholders |
| Glob `content/hooks/templates/*.md` | Discover hook template categories for hook evaluation | Critique mode: when evaluating hook strength (compare against known patterns) |

### Alternatives Considered

| Recommended | Alternative | Tradeoff |
|-------------|-------------|----------|
| Single edit skill with mode selection (critique vs. guided) | Separate `/draft:critique` and `/draft:guide` skills | A single skill avoids fragmenting the coaching experience. The user invokes `/draft:edit` and chooses their mode based on where they are in their process. Two skills would require the user to know which command to use, adding cognitive load. Both modes share brand loading and rubric dimensions. |
| Critique rubric as supporting file (`critique-rubric.md`) | Rubric inline in SKILL.md | The rubric is ~60-80 lines of evaluation criteria. Inlining it pushes SKILL.md toward 350-400 lines. As a supporting file, it loads only when critique mode is active. Guided writing mode references rubric dimensions selectively (one at a time), not the full rubric at once. |
| Concrete rewrite suggestions embedded in each critique point | Diagnosis-only critique with a separate "rewrite" step at the end | Per-point rewrites are more actionable. A user reading "Hook is weak because X. Try: [alternative]" can immediately improve. Batching all rewrites at the end disconnects the suggestion from its diagnosis. The Pitfalls research explicitly warns against diagnosis-only coaching. |
| Free-form draft input (user pastes text into conversation) | File-based input (user provides path to a draft file) | Pasting is the natural UX for editing. The user has a draft in their clipboard (from LinkedIn editor, newsletter tool, etc.) and wants feedback NOW. File-based input adds friction. However, the skill should also accept a file path if provided, as the user may want to critique a saved draft. |

**Installation:**
```bash
# No packages to install. Create/update SKILL.md and supporting file.
# The edit skill directory already exists:
ls .claude/plugins/draft/skills/edit/
# Supporting file will be created alongside SKILL.md:
# .claude/plugins/draft/skills/edit/critique-rubric.md
```

## Architecture Patterns

### Recommended Skill Directory Structure

```
.claude/plugins/draft/skills/edit/
├── SKILL.md              # Main editing workflow (under 300 lines)
└── critique-rubric.md    # Structured evaluation criteria (NEW, ~60-80 lines)
```

### Pattern 1: Dual-Mode Skill with Mode Selection

**What:** The edit skill offers two modes from a single entry point. The user chooses their mode based on where they are in the writing process. Critique mode is for existing drafts; guided writing mode is for building from scratch with coaching.
**When to use:** Every invocation of `/draft:edit`.
**Confidence:** HIGH -- the Features research identifies "coaching modes (critique vs. guide vs. suggest)" as a differentiator, and the success criteria explicitly require both modes.

**Mode selection flow:**
```
Step 1: Resolve brand (same as all skills)

Step 2: Load brand context
  ├── Read content/brands/{name}/profile.md
  ├── Read 1-2 writing samples for voice comparison
  └── Read 1 best-performing post for quality benchmark

Step 3: Mode selection
  "How would you like to work?"
  1. **Critique a draft** -- paste an existing draft for feedback and rewrite suggestions
  2. **Guided writing** -- build a piece step-by-step with coaching at each stage

Step 4a (Critique mode): Collect and evaluate draft
  ├── User pastes draft (or provides file path)
  ├── Read critique-rubric.md
  ├── Evaluate against each rubric dimension
  ├── Produce structured feedback with rewrites per dimension
  └── Offer to iterate on specific sections

Step 4b (Guided mode): Step-by-step coaching
  ├── Coach through hook (evaluate, suggest improvements)
  ├── Coach through body (evaluate, suggest improvements)
  ├── Coach through CTA (evaluate, suggest improvements)
  └── Final review against full rubric
```

### Pattern 2: Critique Rubric as Structured Evaluation Framework

**What:** A supporting file (`critique-rubric.md`) contains the evaluation dimensions, criteria, and scoring signals that Claude uses to produce structured feedback. Each dimension includes: what to evaluate, signals of strength, signals of weakness, and a template for the rewrite suggestion.
**When to use:** Critique mode loads the full rubric. Guided writing mode loads specific dimensions as the user reaches each section.
**Confidence:** HIGH -- the Architecture research already specified `rubric.md` as a supporting file for the edit skill. The success criteria require critique covering "hook strength, structure, pacing, CTA, and brand voice compliance."

**Rubric dimensions (5):**

1. **Hook strength** -- Does the opening grab attention? Is it within platform constraints (210 chars for LinkedIn)? Does it create curiosity, tension, or recognition? Is the hook type identifiable (contrarian, story, pain-point, etc.)?

2. **Structure and pacing** -- Does the piece flow logically from hook to body to close? Are paragraphs the right length for the platform? Is there variety in sentence length and structure? Are there any dead spots where the reader would lose interest?

3. **CTA effectiveness** -- Is there a clear call-to-action? Is it specific (not generic "thoughts?")? Does it match the platform (comment vs. reply vs. share)? Is it positioned effectively?

4. **Brand voice compliance** -- Does the draft sound like this brand's golden sentences? Does it match the tone descriptors and dos/don'ts? Are there any voice violations (wrong formality level, wrong vocabulary, AI-tell phrases)? Would this pass as authentic content from this brand?

5. **Overall impact** -- Does the piece deliver value to the ICP? Would the target reader stop scrolling? Is there a clear takeaway? Does it serve the brand's positioning goals?

**Source:** Architecture research (editing flow), Pitfalls research (Pitfall 4: template-dependent output), Features research (draft critique as table-stakes feature), UX Pitfalls ("coaching mode that only critiques, never suggests").

### Pattern 3: Concrete Rewrite Suggestions (Diagnosis + Prescription)

**What:** Every critique point includes both a diagnosis (what's wrong and why) and a prescription (a specific rewritten alternative). This is the core differentiator between a useful edit skill and a generic feedback tool.
**When to use:** Every evaluation point in critique mode. Every coaching feedback moment in guided writing mode.
**Confidence:** HIGH -- Pitfalls research UX Pitfall explicitly mandates this pattern. Features research lists it as a table-stakes feature.

**Feedback structure per rubric dimension:**

```markdown
### [Dimension Name]: [Verdict -- Strong / Needs Work / Weak]

**What I see:** [1-2 sentences describing what the current draft does in this dimension]

**Why it matters:** [1 sentence connecting to audience impact or brand goals]

**Suggested rewrite:**
> [Specific rewritten text that addresses the issue]

**Why this works better:** [1 sentence explaining the improvement]
```

**Anti-pattern:** Vague feedback without actionable rewrites:
```markdown
### Hook: Needs Work
Your hook could be stronger. Try making it more attention-grabbing.
```
This gives the user nothing to act on. The diagnosis must be specific, and the rewrite must be a complete, usable alternative.

### Pattern 4: Guided Writing Mode (Step-by-Step Coaching)

**What:** Instead of critiquing a finished draft, the user builds a piece section-by-section with coaching feedback after each section. The flow is: hook -> feedback/revision -> body -> feedback/revision -> CTA -> feedback/revision -> final review.
**When to use:** When user selects "Guided writing" mode in Step 3.
**Confidence:** HIGH -- COCH-02 requirement explicitly defines this: "step-by-step hook, body, CTA with coaching at each step."

**Guided writing flow:**

```
Phase A: Hook
  1. Ask user to write their hook (or offer to generate options)
  2. Evaluate hook against the hook-strength rubric dimension
  3. Provide feedback with specific rewrite suggestion
  4. User revises or accepts
  5. Lock the hook and move to body

Phase B: Body
  1. Ask user to write the body (with the locked hook as context)
  2. Evaluate body against structure/pacing rubric dimension
  3. Evaluate body against brand voice compliance
  4. Provide feedback with specific rewrite suggestions
  5. User revises or accepts
  6. Lock the body and move to CTA

Phase C: CTA
  1. Ask user to write the CTA
  2. Evaluate CTA against CTA-effectiveness rubric dimension
  3. Provide feedback with specific rewrite suggestion
  4. User revises or accepts

Phase D: Final Review
  1. Combine hook + body + CTA
  2. Evaluate the complete piece against ALL 5 rubric dimensions
  3. Provide holistic feedback focusing on flow and overall impact
  4. Offer final suggestions
```

**Key design principle:** Each coaching moment is BRIEF (2-3 sentences of feedback + one rewrite suggestion). The goal is to keep the user's momentum going, not to produce an essay of feedback at each step. Save comprehensive feedback for the final review.

### Pattern 5: Brand Voice Compliance Evaluation

**What:** The edit skill loads the brand profile, golden sentences, and 1-2 writing samples to evaluate whether the draft sounds like this brand. Voice compliance is not a vague "does it feel right?" assessment -- it compares specific attributes: sentence length patterns, vocabulary level, formality, tone adjectives, dos/don'ts adherence.
**When to use:** Both critique mode and guided writing mode.
**Confidence:** HIGH -- voice-guide.md rule: "Before generating any content, read the target brand's content/brands/{name}/profile.md." Phase 4 research established the anti-template rules that also apply to voice evaluation.

**Voice compliance check strategy:**
```
1. Load brand profile (voice section, golden sentences, dos/don'ts)
2. Load 1-2 writing samples (for concrete style reference)
3. Compare draft against:
   a. Tone adjectives from profile -- does the draft match?
   b. Golden sentence patterns -- does the draft echo similar rhythm?
   c. Dos list -- does the draft follow the positive voice rules?
   d. Don'ts list -- does the draft violate any negative voice rules?
   e. AI-tell phrases -- does the draft contain any generic AI language?
   f. Writing sample patterns -- does sentence length distribution match?
4. Report findings with specific examples from the draft and the profile
```

**If brand profile has placeholders:** Warn the user but don't skip voice evaluation entirely. Say: "Your {brand} profile has unfilled voice/golden sentences sections. I can still check for general quality and AI-tell phrases, but voice-specific feedback will be limited. Run `/draft:edit-brand {brand}` to strengthen your profile."

### Anti-Patterns to Avoid

- **Loading all 8 hook template files for hook evaluation.** The critique only needs to identify the hook TYPE (contrarian, story, pain-point, etc.) and evaluate its strength. Reading one or two relevant template files for comparison is sufficient. Glob the template directory to list categories, but don't read all files.

- **Generating a complete rewrite of the entire draft.** The edit skill provides TARGETED rewrites per section/dimension, not a full rewrite. A complete rewrite undermines the user's voice and ownership. Rewrite suggestions should be alternatives for specific sentences or paragraphs, not the whole piece.

- **Critique that sounds like a writing teacher grading a paper.** The tone should be "coaching peer" not "evaluating professor." Use phrases like "This hook opens strong because..." and "Try this instead..." rather than "Your hook fails to..." or "This section receives a score of..."

- **Guided writing mode that generates content FOR the user.** Guided mode coaches the user's writing, not replaces it. When the user writes a weak hook, the skill provides a rewrite SUGGESTION -- the user decides whether to use it, adapt it, or try something different. The skill never writes the body or CTA without the user's input.

- **Skipping voice evaluation when the profile has placeholders.** Even with an unfilled profile, the skill can check for AI-tell phrases, evaluate structure and pacing, and assess CTA effectiveness. Only the brand-specific voice comparison is degraded. The skill should still provide valuable feedback on all other dimensions.

- **Over-long critique output.** Each rubric dimension should produce 3-5 sentences of feedback plus the rewrite suggestion. Total critique output should be ~300-500 words. Longer critiques overwhelm the user and dilute the actionable suggestions. If there are many issues, prioritize the 3 most impactful ones and note remaining items briefly.

- **Guided mode that feels like a test.** Don't ask "Now write your hook" with no context or help. Provide coaching BEFORE and AFTER each section. Before: "For this brand, hooks that work well tend to [pattern from best-posts]. Here are a couple structures to consider: [examples]." After: evaluation and rewrite suggestion.

## Don't Hand-Roll

Problems that look simple but have existing solutions:

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Hook type classification | Custom taxonomy of hook types | Compare against `content/hooks/templates/*.md` category names and descriptions | The hook template library already defines the taxonomy. Glob to list categories, read the intro paragraph of each for descriptions. If the draft's hook matches a pattern, name it. |
| Voice matching evaluation | Embedding-based similarity scoring | Claude's pattern matching on golden sentences + writing samples | Claude excels at style comparison when given examples. Golden sentences + 1-2 samples provide enough voice signal. No custom tooling needed. |
| Sentence length analysis | Word-counting script | Claude's native text analysis | Claude can evaluate sentence length variety, paragraph structure, and pacing without external tools. The rubric provides the criteria; Claude applies judgment. |
| Draft section identification | Regex-based section parser | Claude's reading comprehension | Claude can identify the hook (opening line(s)), body, and CTA in any draft without a parser. The draft is free-form text that may not have clear section markers -- Claude's comprehension handles this natively. |
| Feedback formatting | Template engine for critique output | Markdown formatting in Claude's response | The critique output is conversational markdown (headings, blockquotes for rewrites, bold for emphasis). Claude formats this natively. No template engine needed. |

**Key insight:** Phase 5's complexity is in the EVALUATION CRITERIA (what makes content good or bad for a specific brand), not the tooling. The critique rubric and the rewrite-suggestion mandate are the hard parts. Every operation uses Claude's built-in tools: Read, Glob, Grep. The challenge is crafting rubric criteria and SKILL.md instructions that produce consistent, actionable, brand-aware feedback.

## Common Pitfalls

### Pitfall 1: Generic Feedback That Doesn't Reference the Brand

**What goes wrong:** The edit skill produces feedback like "Your hook could be more attention-grabbing" or "Consider adding more detail to the body" -- generic writing advice that any AI could give without knowing the brand. The brand profile was loaded but its specifics were not applied in the evaluation.
**Why it happens:** Claude defaults to general writing feedback unless explicitly instructed to compare against specific brand artifacts. Loading the profile is necessary but not sufficient -- the rubric must instruct Claude to QUOTE from the profile when evaluating.
**How to avoid:** The voice compliance dimension in the rubric must include explicit instructions: "Quote the brand's golden sentences. Compare the draft's sentence length and vocabulary to those sentences. Name specific dos/don'ts from the profile that the draft follows or violates. If the draft uses a word or phrase that appears in the Don'ts list, call it out by name."
**Warning signs:** Feedback for agency brand and personal brand would be interchangeable. No golden sentences or voice rules are referenced in the critique. Feedback uses phrases like "more engaging" without brand-specific context.

### Pitfall 2: Critique Without Actionable Rewrites

**What goes wrong:** The skill identifies problems ("hook is weak," "CTA is vague," "pacing is uneven") but doesn't provide specific alternative text. The user knows what's wrong but not how to fix it. They end up rewriting from scratch, which defeats the purpose of the skill.
**Why it happens:** Diagnosis is easier than prescription. Identifying a weak hook requires evaluation; writing a better hook requires generation. If the skill instructions emphasize "analyze" and "evaluate" without equally emphasizing "rewrite" and "suggest," Claude will default to analysis-only output.
**How to avoid:** The rubric's feedback template MUST include a "Suggested rewrite" section for every dimension. The SKILL.md workflow must explicitly state: "CRITICAL: Every critique point MUST include a specific rewrite suggestion. Diagnosis without a rewrite is incomplete feedback. The user should be able to copy your suggested rewrite directly into their draft."
**Warning signs:** Feedback uses words like "consider," "try to," "think about" without showing what the result would look like. No blockquoted alternative text appears in the output.

### Pitfall 3: SKILL.md Exceeds 500 Lines

**What goes wrong:** The edit skill tries to include the full rubric, both mode workflows, voice evaluation rules, anti-template checks, and output formatting templates all in SKILL.md. The file balloons past 500 lines.
**Why it happens:** The edit skill has two distinct modes (critique and guided), each with multiple steps, plus a 5-dimension rubric. The temptation is to document everything inline.
**How to avoid:** Move the critique rubric to a supporting file (`critique-rubric.md`). Keep SKILL.md focused on the workflow (mode selection, brand loading, user interaction flow). Target SKILL.md at 200-300 lines. The rubric adds detail only when loaded.
**Warning signs:** SKILL.md line count exceeds 400. Claude starts producing inconsistent feedback (some dimensions missing, rubric criteria ignored).

### Pitfall 4: Guided Writing Mode Becomes a Bottleneck

**What goes wrong:** Each coaching step in guided mode produces 500+ words of feedback. The user writes a hook, gets a 3-paragraph critique, writes a body, gets another 3-paragraph critique, writes a CTA, gets another critique, then gets a "final review" that repeats everything. The session takes 30+ minutes and the user feels lectured, not coached.
**Why it happens:** Without explicit length constraints, Claude defaults to thorough analysis. Thoroughness at each step creates cumulative overwhelm.
**How to avoid:** Guided mode feedback must be BRIEF at each step (2-3 sentences + one rewrite suggestion). Save comprehensive feedback for the final review only. The SKILL.md instructions should say: "In guided mode, keep coaching feedback for each section to 3 sentences maximum plus one specific rewrite suggestion. The goal is to keep the user's momentum, not to produce a writing critique at each step. Reserve detailed analysis for the final review."
**Warning signs:** More than 2 back-and-forth exchanges per section. User says "just tell me if it's good" or "skip to the end." User stops engaging with feedback.

### Pitfall 5: Placeholder Profiles Cause Useless Voice Feedback

**What goes wrong:** The brand profile still has `[PLACEHOLDER: ...]` markers in the golden sentences and voice sections. The edit skill attempts voice evaluation anyway, producing absurd feedback like "Your draft doesn't match the brand's golden sentence: [PLACEHOLDER: A sentence that captures your typical opening]."
**Why it happens:** Phase 1 created profiles with placeholder markers by design. The user hasn't filled them in yet.
**How to avoid:** After loading the profile, Grep for `\[PLACEHOLDER:` in the voice and golden sentences sections specifically. If found: (1) warn the user, (2) skip the brand-specific voice comparison, (3) still evaluate all other rubric dimensions (hook strength, structure, pacing, CTA, AI-tell phrases), (4) suggest `/draft:edit-brand {brand}` to fill in the profile. Do NOT skip the entire critique -- 4 of 5 dimensions are still valuable without voice data.
**Warning signs:** Feedback references placeholder text. Voice evaluation section produces generic advice instead of brand-specific comparison.

### Pitfall 6: Guided Mode Generates Content Instead of Coaching

**What goes wrong:** When the user writes a weak hook in guided mode, the skill generates a complete replacement instead of coaching the user to improve their own version. The user becomes a passive reviewer of AI-generated content rather than an active writer being coached.
**Why it happens:** Claude's default behavior is to be maximally helpful, which it interprets as "write it for them." Without explicit constraints, Claude will generate complete sections when it sees the user struggling.
**How to avoid:** The SKILL.md must explicitly state: "In guided mode, you are a COACH, not a ghostwriter. When the user's writing needs improvement, provide a rewrite SUGGESTION as one option, but also explain WHY it needs improvement so the user can write their own revision. Never replace the user's content without their explicit request. The goal is to develop the user's writing ability, not to write for them."
**Warning signs:** User stops writing and starts saying "just write it for me." All sections of the final piece are AI-generated rather than user-written with coaching.

## Code Examples

### Edit Skill SKILL.md Structure

```markdown
---
name: edit
description: "Critique and improve a draft. Use when the user pastes existing content and wants feedback, specific rewrite suggestions, or guided step-by-step improvement. Also triggers on: edit, critique, review, feedback, improve, rewrite, fix, polish, strengthen."
argument-hint: "[brand]"
allowed-tools: [Read, Write, Grep, Glob]
---

# Draft Critique and Edit

Two modes: critique an existing draft or build a new piece with step-by-step coaching.

## Step 1: Resolve brand

If `$ARGUMENTS[0]` is provided, use it as the brand name.

If no argument provided:
- Use Glob: `content/brands/*/profile.md` to discover available brands
- List them and ask: "Which brand is this for?"

Verify the brand exists:
- Check that `content/brands/{name}/profile.md` exists via Glob
- If not found, tell the user and suggest `/draft:new-brand` or `/draft:list-brands`

## Step 2: Load brand context

Read `content/brands/{name}/profile.md` in full.

Check for placeholders:
- Use Grep for `\[PLACEHOLDER:` in the profile content
- If found, warn: "Your {brand} profile has N unfilled sections. Voice-specific
  feedback will be limited. Run `/draft:edit-brand {brand}` to fill in your
  profile for stronger feedback. I can still evaluate hook, structure, pacing,
  CTA, and general quality."

Load voice reference material (if available):
- Glob `content/brands/{name}/samples/*.md` -- read 1-2 most recent
- Glob `content/brands/{name}/best-posts/*.md` -- read 1 most recent

## Step 3: Select mode

Ask the user:
"How would you like to work?"
1. **Critique a draft** -- paste your draft and I'll give structured feedback with
   specific rewrite suggestions
2. **Guided writing** -- build a piece step-by-step (hook, body, CTA) with coaching
   at each stage

## Step 4a: Critique mode

[...collect draft, load rubric, evaluate, produce structured feedback with rewrites...]
See [critique-rubric.md](critique-rubric.md) for evaluation criteria.

## Step 4b: Guided writing mode

[...step-by-step coaching through hook, body, CTA with brief feedback at each step...]
Uses rubric dimensions from [critique-rubric.md](critique-rubric.md) selectively.

## Voice and rewrite rules

CRITICAL: Every critique point MUST include a specific rewrite suggestion.
Diagnosis without a rewrite is incomplete feedback.

[...anti-template rules, voice anchoring, AI-tell phrase list...]
```

### Critique Rubric Supporting File Structure

```markdown
# Critique Rubric

Evaluation criteria for draft critique. Each dimension includes what to evaluate,
signals of quality, signals of weakness, and a feedback template.

## How to use this rubric

Evaluate the draft against each dimension. For each dimension, produce feedback
using the template:

### [Dimension]: [Strong / Needs Work / Weak]

**What I see:** [1-2 sentences describing what the draft does]
**Why it matters:** [1 sentence connecting to audience/brand impact]

**Suggested rewrite:**
> [Specific rewritten text]

**Why this works better:** [1 sentence explaining the improvement]

---

## Dimension 1: Hook Strength

Evaluate the opening line(s) of the draft.

**Signals of strength:**
- Creates curiosity, tension, or immediate recognition
- Fits within platform constraints (LinkedIn: under 210 characters before fold)
- Uses an identifiable hook pattern (contrarian, story, pain-point, etc.)
- Would make the target ICP stop scrolling

**Signals of weakness:**
- Starts with generic preamble ("In today's fast-paced world...")
- Hook is buried after the first paragraph
- Too long for the platform's fold point
- Does not create an open loop or reason to keep reading

**When rewriting:** Match the brand's proven hook patterns. Check
content/brands/{name}/proven-hooks/ for the brand's successful hooks.
Reference content/hooks/templates/ to identify the hook framework.

## Dimension 2: Structure and Pacing

[...paragraph length, flow, variety, dead spots...]

## Dimension 3: CTA Effectiveness

[...clarity, specificity, platform-appropriateness, positioning...]

## Dimension 4: Brand Voice Compliance

[...golden sentence comparison, tone matching, dos/don'ts adherence, AI-tell check...]

## Dimension 5: Overall Impact

[...ICP value, scroll-stopping power, takeaway clarity, positioning alignment...]
```

### Guided Writing Mode Step Example

```markdown
## Step 4b: Guided writing mode

Walk the user through building a piece section by section.

### Phase A: Hook coaching

Say: "Let's start with the hook. This is the first thing your audience sees --
it needs to stop the scroll."

Provide brief pre-coaching (2-3 sentences):
- Reference the brand's best-performing hooks if available
- Mention 1-2 hook patterns that work well for this brand
- If hook templates are available, suggest a structure

Say: "Write your hook -- the opening line or lines:"

After the user provides their hook:
- Evaluate against Hook Strength criteria from the rubric
- Keep feedback to 3 sentences maximum plus one rewrite suggestion
- Example: "Your hook names a real pain point -- that's strong. But at 280
  characters, it'll get cut off on LinkedIn before 'See more.' Try tightening:
  [rewritten hook under 210 chars]. Want to revise or move to the body?"

If user revises, evaluate again (briefly). If user accepts, move to Phase B.

### Phase B: Body coaching

Say: "Now the body. Your hook promised [hook's implicit promise]. The body needs
to deliver on that promise."

[...similar structure: pre-coaching, collect, brief evaluate, suggest rewrite...]

### Phase C: CTA coaching

[...similar structure...]

### Phase D: Final review

Combine all sections. Evaluate the COMPLETE piece against all 5 rubric dimensions.
This is the one place for comprehensive feedback (not at each step).
Present the full piece with any final polish suggestions.

Offer next steps:
- "Want to revise any section?"
- "Save this draft: `/draft:add-sample {brand}`"
- "Write something new: `/draft:write {brand}`"
```

### Critique Output Example

```markdown
## Critique: Agency LinkedIn Draft

### Hook Strength: Needs Work

**What I see:** Your opening line is "We've been helping companies build better
software for 10 years. Here's what we've learned." It's a credentials-based
opening that relies on tenure rather than creating curiosity or tension.

**Why it matters:** On LinkedIn, the hook must earn the "See more" click. Your
ICP (VP of Marketing, Head of Digital) sees hundreds of authority claims daily.
Tenure alone doesn't stop the scroll.

**Suggested rewrite:**
> 10 years of building software taught us one uncomfortable truth:
> Most companies don't have a development problem. They have a decision problem.

**Why this works better:** It uses the contrarian hook pattern -- the reader
expects "what we've learned" to be positive, but "uncomfortable truth" creates
tension. It also names a specific reframe (development vs. decision problem)
that the ICP will want to explore.

### Structure and Pacing: Strong

**What I see:** Short paragraphs (1-2 sentences each), good variety between
statements and questions, natural breathing points. The numbered list in
the middle section is scannable.

**Why it matters:** LinkedIn readers scan on mobile. Your structure respects
their attention and makes value extraction easy.

No rewrite needed for structure.

### CTA Effectiveness: Weak

[...continues for each dimension...]
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Skills as flat commands | Skills as directories with SKILL.md + supporting files | 2025-2026 (Claude Code skills architecture) | The edit skill can have a critique rubric as a supporting file without bloating SKILL.md. |
| Generic "provide feedback" instructions | Structured rubric with dimension-specific evaluation criteria | Established in content coaching research (this project) | Structured evaluation produces consistent, comprehensive feedback instead of ad-hoc observations. |
| Diagnosis-only critique ("hook is weak") | Diagnosis + concrete rewrite ("hook is weak because X. Try: Y") | UX pitfall prevention (Pitfalls research) | Users get actionable output they can use immediately, not just a list of problems. |
| Single coaching mode | Multiple modes (critique existing vs. guide step-by-step) | Feature research differentiator identification | The tool adapts to where the user is in their process rather than forcing one workflow. |
| Voice evaluation as vague "brand alignment" | Specific comparison against golden sentences, dos/don'ts, and writing samples | Phase 1 brand profile design + Phase 2 voice reference material | Voice evaluation becomes concrete pattern-matching instead of subjective assessment. |

**Deprecated/outdated:**
- Architecture research referenced `.claude/skills/edit/` path. The correct location since the plugin conversion is `.claude/plugins/draft/skills/edit/`. Do NOT use the old path.
- Architecture research included a separate `/coach` skill. This project distributes coaching across `/draft:edit` (guided mode) and `/draft:write` (voice guidance). There is no standalone `/draft:coach` skill.
- Architecture research referenced `content/hooks/proven/{brand}.md` for proven hooks. Decision [01-03] moved proven hooks to `content/brands/{name}/proven-hooks/`. Use the per-brand path.

## Open Questions

1. **Should guided writing mode support platform-specific coaching?**
   - What we know: The write skill (Phase 4) has platform-specific formatting guides (linkedin-guide.md, newsletter-guide.md). Guided writing mode could reference these to coach platform-appropriate structure.
   - What's unclear: Whether guided writing mode should load the write skill's platform guides, or whether it should remain platform-agnostic. Adding platform awareness increases the skill's complexity and creates a dependency on Phase 4's supporting files.
   - Recommendation: Keep guided writing mode PLATFORM-AGNOSTIC in Phase 5. The coaching focuses on universal writing quality (hook, body, CTA). Platform-specific formatting is the write skill's responsibility. If the user needs platform-formatted output, they should use `/draft:write` with their coached content. This keeps the edit skill focused and avoids cross-skill dependencies.

2. **Should the edit skill offer to save improved drafts?**
   - What we know: Phase 4 research recommends presenting drafts in conversation rather than auto-saving. The add-sample and add-best-post skills handle content storage.
   - What's unclear: Whether users will want to save their improved drafts after a critique session.
   - Recommendation: Do NOT auto-save. At the end of a critique or guided session, offer: "Want to save this as a writing sample? Run `/draft:add-sample {brand}`." This keeps the edit skill focused on evaluation and coaching, while leveraging existing storage skills.

3. **How should the edit skill handle drafts that are not for any existing brand?**
   - What we know: The skill requires a brand argument for voice evaluation. But a user might paste a draft from a brand they haven't set up yet.
   - What's unclear: Whether to force brand selection or allow brand-free critique.
   - Recommendation: Brand selection should be OPTIONAL but strongly recommended. If no brand is provided and the user declines to select one, proceed with non-voice dimensions only (hook strength, structure/pacing, CTA, overall impact). Say: "Without a brand profile, I can evaluate structure, hook, and CTA but can't check voice consistency. Want to select a brand or continue without voice feedback?"

4. **Should the rubric use numeric scores or verbal verdicts?**
   - What we know: The success criteria don't mention scoring. They emphasize "actionable critique" and "specific rewrite suggestions."
   - What's unclear: Whether users would find scores (1-5) or verdicts (Strong/Needs Work/Weak) more useful.
   - Recommendation: Use VERBAL VERDICTS (Strong / Needs Work / Weak), not numeric scores. Numeric scores feel like grading and create a "teaching" dynamic rather than a "coaching" dynamic. Verdicts feel like peer feedback. A user hearing "Hook: Needs Work" followed by a specific rewrite is more likely to engage than a user hearing "Hook: 2/5."

5. **What is the relationship between the edit skill and the write skill's revision loop?**
   - What we know: Phase 4's write skill includes Step 6 "Present and iterate" where the user can request revisions. The edit skill provides structured critique.
   - What's unclear: Whether the edit skill should be invokable from within a write session, or whether they are always separate workflows.
   - Recommendation: Keep them as SEPARATE workflows. The write skill's revision loop is informal ("Can you make the hook punchier?"). The edit skill's critique is structured (rubric-based evaluation with scored dimensions). A user can run `/draft:write` to create, then `/draft:edit` to critique -- but they are sequential skills, not nested. Nesting skills creates complexity and is not well-supported in the plugin architecture.

## Sources

### Primary (HIGH confidence)

- [Anthropic Skill Authoring Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) -- WebFetch 2026-02-26. Verified: supporting files pattern, SKILL.md under 500 lines, progressive disclosure, one-level-deep references, conditional workflow pattern, feedback loop pattern, conciseness principles. The authoritative source for skill design decisions.
- Existing codebase (`.claude/plugins/draft/skills/`) -- Direct filesystem inspection 2026-02-26. Verified: 10 existing skills (including edit stub), established patterns for brand resolution, content ingestion, Glob-based discovery, SKILL.md frontmatter conventions. The edit stub exists at `.claude/plugins/draft/skills/edit/SKILL.md`.
- `content/manifest.md` -- Direct file read 2026-02-26. Schema source of truth for brand profiles, writing samples, best-posts, hook templates, proven hooks.
- Phase 4 Research (`.planning/phases/04-core-writing-skill/04-RESEARCH.md`) -- Direct file read 2026-02-26. Establishes anti-template rules, voice anchoring strategy, brand context loading patterns, and supporting file conventions. Phase 5 reuses these patterns for evaluation rather than generation.
- Architecture Research (`.planning/research/ARCHITECTURE.md`) -- Direct file read 2026-02-26. Editing flow diagram: "Read rubric.md -> Identify brand -> Read profile -> Critique against rubric + brand voice -> Output: annotated feedback + revised draft." Confirms supporting file pattern for rubric.
- Pitfalls Research (`.planning/research/PITFALLS.md`) -- Direct file read 2026-02-26. UX Pitfalls: "Coaching mode that only critiques, never suggests" -- mandates concrete rewrite suggestions. Pitfall 4 (Template-Dependent Output) -- informs voice compliance evaluation.
- Features Research (`.planning/research/FEATURES.md`) -- Direct file read 2026-02-26. "Draft critique / editing" as table-stakes feature. "Coaching modes (critique vs. guide vs. suggest)" as differentiator. Identifies the three-mode coaching model.

### Secondary (MEDIUM confidence)

- [HyperWrite Writing Critique AI](https://www.hyperwriteai.com/aitools/writing-critique-ai) -- WebFetch 2026-02-26. Competitor analysis: analyzes grammar, style, and content. Provides "feedback and suggestions" but unclear if it generates specific rewrite text. Confirms market expectation for structured critique dimensions.
- [LinkedIn Post Structure Guide - PostNitro](https://postnitro.ai/blog/post/linkedin-post-structure-complete-guide-from-headers-to-ctas) -- WebFetch 2026-02-26. Hook, body, CTA structural expectations for LinkedIn. Measurable criteria: expansion rate for hook, reader retention for body, CTR for CTA. Confirms the rubric dimensions align with platform-specific evaluation criteria.
- [Sudowrite Rewrite Tool](https://sudowrite.com/blog/best-ai-for-creative-writing-in-2026-tested-compared/) -- WebSearch 2026-02-26. Generates multiple alternative versions trying different emotional tones and pacing. Confirms the "rewrite suggestion" pattern is industry standard for AI writing tools.
- [LinkedIn Post Formatting - MagicPost](https://magicpost.in/blog/linkedin-post-formatting) -- WebSearch 2026-02-26. Short paragraphs, line breaks, character constraints. Corroborates structural evaluation criteria.

### Tertiary (LOW confidence)

- [Buffer Social Media Hooks](https://buffer.com/resources/social-media-hooks/) -- WebSearch 2026-02-26. Psychological techniques for hook writing. General guidance on hook types and effectiveness signals.
- [Hook-Body-CTA Framework - WinAds](https://winads.app/blog/ugc-script-structure-the-hook-body-cta-framework-that-prints-money/) -- WebSearch 2026-02-26. Confirms hook-body-CTA as universal content structure. Primarily video-focused but the tripartite structure applies to all platforms.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- Identical technology to Phases 1-4 (SKILL.md files, built-in tools, YAML frontmatter). New element is the critique rubric as a supporting file, which follows the same pattern as Phase 4's platform guides. Verified against official Anthropic documentation.
- Architecture: HIGH -- Dual-mode skill with supporting file follows established patterns. Rubric structure is a synthesis of the project's own architecture research, pitfalls research, and features research. No external dependencies.
- Critique rubric dimensions: HIGH -- The 5 dimensions (hook, structure/pacing, CTA, voice compliance, overall impact) are directly specified in the success criteria. Evaluation criteria within each dimension are informed by LinkedIn post structure research and the project's own anti-template rules.
- Guided writing mode: HIGH -- The step-by-step flow (hook, body, CTA) is directly specified in COCH-02. The coaching-not-ghostwriting distinction is informed by Pitfalls research and Features research.
- Rewrite suggestion mandate: HIGH -- Explicitly required by Pitfalls research UX Pitfalls and the Phase 5 success criteria ("Critique includes concrete rewrite suggestions -- the user sees specific alternative sentences").

**Research date:** 2026-02-26
**Valid until:** 2026-03-26 (30 days -- skill patterns and critique criteria are stable)
