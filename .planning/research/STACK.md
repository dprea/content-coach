# Stack Additions: Milestone 2 -- Coaching Experience

**Project:** Redhook Content Coach
**Milestone:** 2 (Coaching Experience)
**Researched:** 2026-02-27
**Confidence:** HIGH

## Context

Milestone 1 established the complete plugin foundation: brand profiles, content library, hook database, framework cards, platform playbooks, and 11 working skills. The "stack" is file organization + Claude Code's skill system. There is no code to compile, no server, no packages.

Milestone 2 reworks the core experience from generation to coaching and adds new persistent data types (ideas bank, saved drafts) and new interaction patterns (brain dump parsing, engagement coaching, conversational coaching). This document covers ONLY the structural additions needed -- not re-documenting what already exists.

## What Already Works (Do Not Change)

These Milestone 1 patterns are validated and should remain untouched:

| Pattern | Location | Status |
|---------|----------|--------|
| Brand profiles as markdown + YAML frontmatter | `content/brands/{name}/profile.md` | Validated |
| Skill directories with SKILL.md + supporting files | `.claude/plugins/coach/skills/{name}/` | Validated |
| Dual-search (plugin-bundled + user extensions) | `.claude/plugins/coach/content/` + `content/` | Validated |
| Manifest as schema documentation | `.claude/plugins/coach/content/manifest.md` | Validated |
| Critique rubric as supporting file | `.claude/plugins/coach/skills/edit/critique-rubric.md` | Validated |
| Funnel taxonomy as supporting file | `.claude/plugins/coach/skills/idea/funnel-taxonomy.md` | Validated |
| Content management skills (add-sample, add-best-post, etc.) | Unchanged | Validated |

---

## New File Structure Additions

### 1. Ideas Bank: `content/brands/{name}/ideas/`

**What:** A persistent scratch pad for half-formed ideas, stubs, and brain dumps that the author can return to later.

**Path pattern:** `content/brands/{name}/ideas/{slug}.md`

**Why per-brand, not global:** Ideas are anchored to a specific brand's voice, audience, and content pillars. A cross-brand ideas dump would lose this context and force the skill to ask "which brand?" every time the user revisits an idea. Keeping ideas inside the brand directory means the coaching skill auto-loads the brand context when working on an idea.

**Schema:**

```yaml
---
brand: {name}
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: seed | developing | ready
source: brain-dump | reaction | transcript | session | manual
tags: [content-pillar, funnel-stage, or free-form]
---

## Idea

{The raw idea -- can be a single sentence, a paragraph, or a multi-paragraph brain dump}

## Coach Notes

{Added by the coaching skill during sessions -- observations, suggestions, related hooks.
Empty on creation. Grows over time as the author revisits the idea.}
```

**Key design decisions:**

- **`status` field uses three stages, not two.** `seed` = raw capture, untouched. `developing` = coach has worked on it at least once. `ready` = author considers it ready to become a draft. This avoids a binary done/not-done that does not reflect the creative process.
- **`source` field tracks where the idea came from.** This enables the coaching skill to handle different idea types differently: a `brain-dump` source triggers the splitting workflow; a `reaction` source triggers the post + comment pairing workflow.
- **`updated` field tracks recency.** When listing ideas, sort by `updated` (most recently touched first) so active work surfaces above stale seeds.
- **No `platform` field in ideas.** Platform choice happens later when the idea becomes a draft. Ideas are platform-agnostic.
- **Coach Notes section is append-friendly.** Each coaching session appends observations rather than replacing them. This builds a history of how the idea evolved.

**Why NOT a single monolithic ideas file:** Individual files per idea mean the coaching skill can load one idea at a time without pulling the entire bank into context. With a monolithic file, revising idea #47 forces loading all 100+ ideas. Individual files also make status filtering trivial via Glob + Grep on frontmatter.

### 2. Saved Drafts: `content/brands/{name}/drafts/`

**What:** Work-in-progress posts saved and resumable across sessions.

**Path pattern:** `content/brands/{name}/drafts/{slug}.md`

**This path already exists conceptually.** The write skill (Milestone 1) already saves drafts to `content/brands/{name}/drafts/{slug}.md` with basic frontmatter. Milestone 2 extends this schema to support coaching-mode resumption.

**Extended schema:**

```yaml
---
brand: {name}
platform: linkedin | newsletter
created: YYYY-MM-DD
updated: YYYY-MM-DD
topic: {brief topic descriptor}
status: in-progress | review | done
source_idea: ideas/{slug}.md   # optional -- links back to the idea that spawned this draft
hook_framework: contrarian | curiosity-gap | pain-point | etc.  # optional
funnel_stage: tofu | mofu | bofu  # optional
---

## Current Draft

{The latest version of the post text}

## Coaching History

### Session: YYYY-MM-DD
{What was worked on, what feedback was given, what the author decided}
```

**Key additions over Milestone 1:**

- **`updated` field.** Required for resume-ability. When listing drafts, sort by `updated` to surface active work.
- **`status` field with three states.** `in-progress` = actively being coached. `review` = author thinks it is done, wants final coaching pass. `done` = approved, ready to publish or archive.
- **`source_idea` field.** Optional backlink to the idea that spawned this draft. Enables the coaching skill to trace lineage and avoids duplicate work.
- **`hook_framework` field.** Records which hook framework was used so the coaching skill can reference it during revision.
- **Coaching History section.** Append-only log of what happened in each coaching session. This is the key to cross-session resumption: when the author returns to a draft, the coaching skill reads this section to understand where they left off and what was already discussed.

**Why NOT store drafts outside the brand directory:** Same rationale as ideas -- drafts need brand context for voice coaching. Keeping them inside the brand directory means the coaching skill auto-resolves the brand from the file path.

### 3. Engagement Coaching Reference: Supporting File

**What:** A reference file for engagement coaching principles -- open loops, tension, hooks, CTAs, comment drivers.

**Path:** `.claude/plugins/coach/skills/edit/engagement-rubric.md` (new supporting file alongside the existing `critique-rubric.md`)

**Why a separate file, not merged into critique-rubric.md:** The critique rubric evaluates drafts across 5 dimensions. Engagement coaching is a different concern: it pushes for specific engagement techniques during the writing process, not just in post-hoc critique. Keeping it separate means:
- The edit skill loads it only when engagement coaching is requested
- The write skill can also reference it during coaching mode
- It can grow independently without bloating the critique rubric

**Contents should cover:**

| Engagement Technique | What It Is | How to Coach It |
|---------------------|-----------|-----------------|
| Open loops | Unanswered questions that create curiosity | Identify where to plant them, how to delay resolution |
| Unresolved tension | Conflict or disagreement left hanging | How to introduce it without being clickbait |
| Comment-driving hooks | Opening lines that provoke responses | Patterns: contrarian take, personal confession, specific question |
| CTAs that convert | Closing asks matched to platform and funnel stage | Platform-specific CTA patterns and anti-patterns |
| Emotional drivers | The feeling that makes someone engage | Fear, aspiration, belonging, outrage, curiosity |

### 4. Hook Calibration Reference: Supporting File

**What:** A reference file for gauging controversy level and emotional driver of a hook.

**Path:** `.claude/plugins/coach/skills/hook/calibration-guide.md` (new supporting file in the hook skill directory)

**Contents should cover:**

- **Controversy gauge:** A 1-5 scale from "universally agreed" to "will get you canceled." Helps the author calibrate whether their hook matches their intent. A coach asks: "This is about a 3 on the controversy scale -- you'll get disagreement but not backlash. Is that what you want?"
- **Emotional driver identification:** Map hooks to their primary emotional driver (curiosity, fear, aspiration, belonging, outrage, recognition). Help the author understand WHY a hook works, not just that it does.
- **Intent confirmation pattern:** The coaching flow for calibration: (1) identify the controversy level, (2) identify the emotional driver, (3) ask the author if that matches their intent, (4) if mismatch, suggest adjustments.

### 5. Writer's Block Prompts: Supporting File

**What:** A collection of actionable prompts to help authors generate ideas when stuck.

**Path:** `.claude/plugins/coach/skills/idea/writers-block-prompts.md` (new supporting file in the idea skill directory)

**Why a supporting file, not inline in SKILL.md:** The prompt collection will grow over time as new prompts are added. Keeping it in a separate file means the idea skill loads it only when the user reports being stuck, and the collection can be extended without touching the skill logic.

**Structure:**

```markdown
# Writer's Block Prompts

## Friction Starters
Prompts that generate ideas from disagreement or reaction.
- Scroll social media until you find a post you disagree with...
- Think of the last piece of advice you received that was wrong...

## Experience Mining
Prompts that pull ideas from the author's lived experience.
- What mistake did you make this week that others could learn from?
- What question did a client/colleague ask you recently?

## Constraint Challenges
Prompts that use creative constraints to spark ideas.
- Write a post using only questions...
- Explain your expertise to a 12-year-old...
```

### 6. Post + Comment Pairing: No New Files Needed

**What:** When writing from a reaction to another post, the coach helps write both the author's post AND a comment on the original.

**Why no new file structure:** The comment is part of the coaching session output, not a persisted artifact. The post itself saves as a normal draft. The comment is ephemeral -- the author copies it to the platform. If the author wants to save the comment, they can include it in the draft file's Coaching History section.

The only structural requirement is that the idea's `source: reaction` field signals to the coaching skill that it should offer the post + comment pairing workflow.

---

## SKILL.md Structural Changes

### The Core Shift: Generation to Coaching

Every existing skill (write, edit, hook, idea) needs its SKILL.md rewritten. The structural change is not about file format -- it is about the instruction pattern inside the SKILL.md.

**Generation pattern (Milestone 1 -- being replaced):**

```markdown
## Step N: Draft content

Generate the full draft using the hook as the opening...

### Voice and anti-template rules
The draft must sound like the user, not like a template...
```

The skill tells Claude to write content on behalf of the author.

**Coaching pattern (Milestone 2 -- new):**

```markdown
## Step N: Coach the author's draft

The author writes. You coach. NEVER generate a full draft unprompted.

### Coaching behavior
1. Ask the author to write their opening line
2. Read what they wrote
3. Respond with: what works, what to consider changing, and ONE specific suggestion
4. Ask if they want to revise or move on
5. Repeat for each section (body, CTA)

### When the author asks you to "just write it"
Say: "I can suggest a version, but you'll get better results writing it yourself.
Here's a starting point: [one sentence]. Now make it yours."
Never hand over a complete draft without the author's input first.
```

The skill tells Claude to coach the author through writing their own content.

**Key structural differences:**

| Aspect | Generation Mode | Coaching Mode |
|--------|----------------|---------------|
| Who writes the content | Claude generates | Author writes, Claude coaches |
| Step structure | Linear: collect input, generate output | Iterative: prompt, evaluate, suggest, repeat |
| Output format | Final draft | Author's draft with coaching annotations |
| Anti-template rules | Applied during generation | Taught to the author as coaching feedback |
| Session length | Short (generate and done) | Long (back-and-forth across multiple sections) |

### New Frontmatter Consideration: `allowed-tools` Expansion

Current skills use `allowed-tools: [Read, Write, Grep, Glob]`. Coaching-mode skills need the same tools, no additions. The coaching interaction happens through conversation, not through new tools. Write tool access is needed for saving ideas and drafts.

### No New Frontmatter Fields Needed

The official SKILL.md frontmatter fields are: `name`, `description`, `argument-hint`, `disable-model-invocation`, `user-invocable`, `allowed-tools`, `model`, `context`, `agent`, `hooks`. None of the coaching features require new frontmatter. The coaching behavior is entirely encoded in the markdown instructions within the SKILL.md.

**Do NOT use `context: fork` for coaching skills.** Coaching requires conversational back-and-forth with the author. Forked subagent context loses the conversation history, which defeats the purpose. All coaching skills must run inline (the default).

---

## New Skills to Add

### `/coach:braindump` -- Brain Dump Organization

**Path:** `.claude/plugins/coach/skills/braindump/SKILL.md`

**Why a new skill, not a mode in `/coach:idea`:** Brain dump processing is a distinct workflow from ideation. The idea skill generates ideas from prompts, pillars, and transcripts. Brain dump processing takes an existing block of raw text and organizes it. The cognitive task is different (organize vs. generate) and the coaching interaction is different (splitting and refining vs. brainstorming). A separate skill keeps each SKILL.md under the 500-line guidance.

**Workflow:**
1. Author pastes a brain dump (unstructured thoughts, multiple topics mixed together)
2. Skill identifies distinct topics within the dump
3. Skill proposes splitting into individual ideas
4. Author confirms or adjusts the splits
5. Each confirmed split becomes an individual idea file in `content/brands/{name}/ideas/`

**Supporting files:** None needed. The brain dump skill reads the manifest for the idea schema and writes to the ideas directory.

### `/coach:engage` -- Engagement Coaching

**Path:** `.claude/plugins/coach/skills/engage/SKILL.md`

**Why a new skill, not embedded in edit:** Engagement coaching is proactive (applied during writing) while critique is reactive (applied to finished drafts). The edit skill already has two modes (critique + guided writing) and is near the 500-line limit. Adding engagement coaching as a third mode would exceed the limit and blur the skill's purpose.

**Supporting files:** `engagement-rubric.md` (referenced from the engage skill's directory or from the edit skill's directory via relative path -- prefer collocating it with engage since it is the primary consumer).

**Workflow:**
1. Author provides a draft (or is in the middle of writing)
2. Skill evaluates the draft against engagement techniques
3. Skill coaches: where to add open loops, how to increase tension, whether the CTA drives comments
4. Author revises, skill re-evaluates

### `/coach:ideas` -- Ideas Bank Management

**Path:** `.claude/plugins/coach/skills/ideas/SKILL.md`

**Why a new skill:** Ideas bank management (list, browse, revisit, develop, clean up) is a distinct workflow from ideation (generate new ideas). The existing `/coach:idea` generates ideas; `/coach:ideas` manages the persistent bank. The name difference is intentional: `idea` = generate, `ideas` = manage the bank.

**Workflow modes:**
1. **List** -- Show all ideas for a brand, sorted by updated date, filterable by status
2. **Develop** -- Pick an idea and coach the author to flesh it out
3. **Promote** -- Move a `ready` idea into a draft file
4. **Clean up** -- Archive or delete stale seeds

### Conversational Coaching: No New Skill

**Why:** Conversational coaching is not a separate workflow -- it is a behavior that all coaching skills should exhibit. When the author starts talking naturally instead of following a structured flow, the skill should flow with them. This is achieved by adding a "Conversational Mode" section to each coaching skill's SKILL.md that instructs Claude to:
- Detect when the author is exploring rather than executing a step
- Follow the author's lead instead of enforcing the step sequence
- Return to the structured flow when the author is ready

This is an instruction-level change, not a structural change. It does not need its own skill or supporting files.

---

## Manifest Schema Updates

The manifest (`content/manifest.md`) needs two additions:

### Ideas Schema

```markdown
## Idea Schema

**File:** `content/brands/{name}/ideas/{slug}.md`

**Required frontmatter:**

\`\`\`yaml
brand: string        # Must match directory name
created: YYYY-MM-DD  # Date idea was captured
updated: YYYY-MM-DD  # Date idea was last touched
status: string       # seed | developing | ready
source: string       # brain-dump | reaction | transcript | session | manual
\`\`\`

**Optional frontmatter:**

\`\`\`yaml
tags: [array]        # Content pillars, funnel stages, or free-form tags
\`\`\`

**Required sections:**

- **Idea** -- The raw idea text
- **Coach Notes** -- Coaching observations appended over time (empty on creation)

**Body:** The idea text, as raw or polished as the author provides.
```

### Draft Schema Update

The existing draft save pattern in the write skill uses basic frontmatter. The manifest should document the extended schema:

```markdown
## Draft Schema (Extended)

**File:** `content/brands/{name}/drafts/{slug}.md`

**Required frontmatter:**

\`\`\`yaml
brand: string        # Must match directory name
platform: string     # linkedin | newsletter
created: YYYY-MM-DD  # Date draft was started
updated: YYYY-MM-DD  # Date draft was last edited
topic: string        # Brief topic descriptor
status: string       # in-progress | review | done
\`\`\`

**Optional frontmatter:**

\`\`\`yaml
source_idea: string    # Relative path to source idea file
hook_framework: string # Which hook template category was used
funnel_stage: string   # tofu | mofu | bofu
\`\`\`

**Required sections:**

- **Current Draft** -- The latest version of the post text
- **Coaching History** -- Append-only log of coaching sessions (empty on creation)
```

---

## What NOT to Add

### Do NOT add a database or structured storage layer

**Why proposed:** "Ideas and drafts need querying -- filter by status, sort by date, search by tag."

**Why wrong:** Claude's Grep and Glob tools ARE the query engine. `Grep "status: seed" content/brands/agency/ideas/` filters by status. `Glob "content/brands/*/ideas/*.md"` finds all ideas. YAML frontmatter on markdown files is a perfectly adequate "schema" for the volume this plugin handles (tens to low hundreds of files per brand). Adding SQLite or any database introduces complexity, a dependency, and a second source of truth for zero benefit.

### Do NOT add session state files

**Why proposed:** "Coaching sessions are multi-turn. We need to track where in the workflow the user is."

**Why wrong:** Claude Code already maintains conversation context within a session. The skill does not need external state tracking for in-session flow. For cross-session resumption, the Coaching History section in draft files serves this purpose. Writing a separate `session-state.json` would create stale state that conflicts with actual conversation context.

### Do NOT add an MCP server

**Why proposed:** "An MCP server could provide structured API access to the ideas bank and drafts."

**Why wrong:** The plugin's data is local markdown files. Claude's built-in Read/Write/Glob/Grep tools already provide full access. An MCP server would add a process to manage, a protocol to debug, and a dependency to maintain -- all to do what filesystem tools already do. MCP servers make sense for external services (Notion, databases, APIs). They are unnecessary for local file access.

### Do NOT add hooks for auto-saving

**Why proposed:** "Plugin hooks could auto-save drafts after each coaching turn."

**Why wrong:** Auto-saving after every turn would create noisy git diffs and potentially save half-formed content the author has not approved. Explicit save points (the author says "save this" or the skill offers to save at natural checkpoints) are better for a coaching workflow where the author is in control.

### Do NOT create a `/coach:converse` skill

**Why proposed:** "Conversational coaching needs its own entry point."

**Why wrong:** A standalone conversational skill would have no structured workflow to fall back on. It would be a blank canvas skill that says "talk to me about content" -- which is just using Claude Code normally. Instead, conversational behavior is a mode that existing skills enter when the author goes off-script. Each skill's SKILL.md includes instructions for handling natural conversation within its domain.

### Do NOT add `context: fork` to any coaching skill

**Why proposed:** "Forked context keeps coaching isolated."

**Why wrong:** `context: fork` creates a subagent that loses conversation history. Coaching IS the conversation. Forking would mean every coaching turn starts fresh with no memory of what was just discussed. All coaching skills must run inline (the default) to maintain the back-and-forth conversational context that coaching requires.

### Do NOT add a `model` override to coaching skills

**Why proposed:** "Use a stronger model for coaching tasks."

**Why wrong:** The user controls the model at the Claude Code session level. The plugin should not override this. If the user wants a different model, they set it in their Claude Code configuration. A skill-level model override would create surprising behavior where switching between skills changes the model mid-session.

---

## Directory Structure After Milestone 2

New additions marked with `(NEW)`:

```
.claude/plugins/coach/
  .claude-plugin/plugin.json
  content/                          # Plugin-bundled content (unchanged)
    manifest.md                     # Updated with ideas + draft schemas (UPDATED)
    hooks/templates/*.md
    frameworks/formulas/*.md
    frameworks/playbooks/*.md
  skills/
    write/
      SKILL.md                      # Rewritten: generation -> coaching (REWRITTEN)
      linkedin-guide.md
      newsletter-guide.md
    edit/
      SKILL.md                      # Rewritten: add coaching mode (REWRITTEN)
      critique-rubric.md
    hook/
      SKILL.md                      # Rewritten: add calibration coaching (REWRITTEN)
      calibration-guide.md          # (NEW) Controversy gauge + emotional drivers
    idea/
      SKILL.md                      # Rewritten: add writer's block + ideas bank integration (REWRITTEN)
      funnel-taxonomy.md
      repurpose-map.md
      writers-block-prompts.md      # (NEW) Actionable prompts for stuck authors
    braindump/                      # (NEW) Brain dump organization skill
      SKILL.md
    engage/                         # (NEW) Engagement coaching skill
      SKILL.md
      engagement-rubric.md          # (NEW) Open loops, tension, CTAs reference
    ideas/                          # (NEW) Ideas bank management skill
      SKILL.md
    add-best-post/SKILL.md          # Unchanged
    add-proven-hook/SKILL.md        # Unchanged
    add-sample/SKILL.md             # Unchanged
    edit-brand/SKILL.md             # Unchanged
    list-brands/SKILL.md            # Unchanged
    new-brand/SKILL.md              # Unchanged
    setup/SKILL.md                  # Updated to create ideas/ directory (UPDATED)

content/brands/{name}/             # User content (per brand)
  profile.md
  samples/*.md
  best-posts/*.md
  proven-hooks/*.md
  drafts/*.md                       # Schema extended (UPDATED)
  ideas/*.md                        # (NEW) Ideas bank
```

**Total new skill directories:** 3 (braindump, engage, ideas)
**Total new supporting files:** 3 (calibration-guide.md, writers-block-prompts.md, engagement-rubric.md)
**Total rewritten skills:** 4 (write, edit, hook, idea)
**Total updated files:** 2 (manifest.md, setup SKILL.md)

---

## Setup Skill Impact

The `/coach:setup` skill needs to create the `ideas/` directory for each brand during bootstrap. Update the setup workflow to:

1. Create `content/brands/{name}/ideas/` alongside existing `samples/`, `best-posts/`, `proven-hooks/`
2. Create `content/brands/{name}/drafts/` explicitly (currently created on-demand by write skill; should be pre-created for discoverability)

The `new-brand` skill also needs the same update: when creating a new brand, add `ideas/` and `drafts/` subdirectories.

---

## Context Budget Impact

Milestone 1 has 11 skills. Milestone 2 adds 3 new skills (braindump, engage, ideas) for 14 total. Each skill's description loads into the 2% context budget.

**Current budget usage (estimated):** 11 skills x ~150 chars average = ~1,650 chars
**After Milestone 2:** 14 skills x ~150 chars average = ~2,100 chars
**Budget limit:** 2% of context window (fallback 16,000 chars)

This is well within budget. No risk of skill exclusion.

**Mitigation if budget becomes tight:** Set `disable-model-invocation: true` on content management skills (add-sample, add-best-post, add-proven-hook) since those are always user-invoked and do not need auto-detection. This removes their descriptions from the context budget entirely.

---

## Version Bump

Update `.claude/plugins/coach/.claude-plugin/plugin.json`:

```json
{
  "version": "3.0.0"
}
```

**Why major version:** Milestone 2 rewrites all 4 core skill workflows from generation to coaching. This is a breaking behavioral change -- users who relied on the generation behavior will experience fundamentally different interactions. Major version bump communicates this.

---

## Sources

- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills) -- HIGH confidence. Verified all frontmatter fields, supporting file patterns, context budget behavior, and `context: fork` behavior against official docs on 2026-02-27.
- [Claude Code Plugins Reference](https://code.claude.com/docs/en/plugins-reference) -- HIGH confidence. Verified plugin directory structure, component locations, and path resolution rules on 2026-02-27.
- [What I Learned Building Claude Code Plugins](https://pierce-lamb.medium.com/what-i-learned-while-building-a-trilogy-of-claude-code-plugins-72121823172b) -- MEDIUM confidence. Community patterns for plugin state management via filesystem.
- [Total Recall Plugin](https://github.com/davegoldblatt/total-recall) -- LOW confidence. Reference for persistent note/scratch pad patterns in Claude Code plugins. Not directly applicable (different architecture) but confirms filesystem-based persistence is the standard approach.
- Existing Milestone 1 codebase (`.claude/plugins/coach/`) -- HIGH confidence. Direct inspection of all 11 existing skills, manifest, and content structure.

---
*Stack research for: Milestone 2 coaching experience additions*
*Researched: 2026-02-27*
