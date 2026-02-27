# Phase 17: Conversational Coaching - Research

**Researched:** 2026-02-27
**Domain:** Claude Code plugin default agent behavior, conversational coaching rules, idea capture from open conversation, skill bridging patterns
**Confidence:** HIGH

## Summary

Phase 17 implements the coach's DEFAULT conversational behavior -- what happens when the user talks to the coach without invoking a specific skill. This is fundamentally different from all prior phases (12-16), which built or rewrote specific skills invoked via `/coach:*` slash commands. Phase 17 defines what the coach does when NO skill is active.

The technical mechanism is a Claude Code plugin **agent** defined in the plugin's `agents/` directory and activated as the main thread via the plugin's `settings.json` file with `"agent": "coach"`. When a plugin's `settings.json` sets `"agent": "<name>"`, that agent's system prompt, tool restrictions, and model become the default behavior for the main conversation thread. This means the coach's conversational personality, question-first stance, anti-generation prohibitions, and skill-bridging awareness all activate automatically when the plugin is enabled -- the user does not need to invoke anything.

The agent's system prompt (the markdown body of the agent file) defines the behavioral rules that govern open conversation. This is where the coaching principles, anti-generation prohibitions, idea capture awareness, and skill-bridging logic live. The agent can reference the existing coaching-principles.md and other content files, preload skills for context, and use tools to read/write to the ideas bank.

**Primary recommendation:** Create a plugin agent at `.claude/plugins/coach/agents/coach.md` with a system prompt defining conversational coaching behavior, and a `settings.json` at the plugin root with `"agent": "coach"` to make it the default. The agent's system prompt encodes the four behavioral requirements: (1) question-first default, (2) idea capture offers, (3) skill bridging at action points, (4) gentle redirection after extended conversation.

## Standard Stack

This phase involves no external libraries. The "stack" is the Claude Code plugin agent system and existing coaching content files.

### Core

| Component | Version | Purpose | Why Standard |
|-----------|---------|---------|--------------|
| Plugin `agents/` directory | Claude Code 1.0.33+ | Defines custom subagents for the plugin | Official plugin component -- agents are markdown files with YAML frontmatter and system prompt body |
| Plugin `settings.json` | Claude Code 1.0.33+ | Sets `"agent": "coach"` to make the agent the main thread | Official mechanism for plugin default behavior -- "lets a plugin change how Claude Code behaves by default when enabled" |
| `coaching-principles.md` | Existing (Phase 12) | Coaching stance and anti-AI-ism patterns | Already loaded by all coaching skills -- the conversational agent should load it too |
| Ideas bank schema | Existing (Phase 13) | Schema for saving ideas from conversation | The agent needs Write + Edit tools to save ideas to `content/brands/{name}/ideas/` |

### Supporting

| Component | Purpose | When to Use |
|-----------|---------|-------------|
| Brand `profile.md` | Voice context, content pillars, ICP | When the user discusses a specific brand's content topics |
| `content/brands/{name}/ideas/*.md` | Existing ideas to reference | When checking if a conversational idea already exists |
| Skill SKILL.md files | Understanding what each skill does | The agent needs to know what each `/coach:*` skill offers so it can bridge appropriately |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Plugin agent via `settings.json` | Project-level CLAUDE.md rules | CLAUDE.md rules apply to ALL Claude Code behavior, not just when the coach plugin is active. A plugin agent scopes the behavioral rules to the plugin. CLAUDE.md would also affect non-coaching tasks in the same project. |
| Plugin agent via `settings.json` | A new `/coach:chat` skill | A skill must be explicitly invoked. The requirement says conversational mode should be the DEFAULT -- it should "just work" when the user talks to the coach. A skill would break this. |
| Plugin agent via `settings.json` | Hooks (SessionStart, UserPromptSubmit) | Hooks can run commands/scripts but cannot set a system prompt or behavioral rules. They are for side effects, not for defining Claude's personality. |
| Single agent file | Multiple agents (coach, idea-catcher, redirector) | Over-engineering. One agent with a clear system prompt handles all four behavioral requirements. Subagents cannot spawn other subagents, so splitting would not enable delegation. |

## Architecture Patterns

### Recommended Plugin Structure (after Phase 17)

```
.claude/plugins/coach/
├── .claude-plugin/
│   └── plugin.json                    # existing -- v3.0.0
├── agents/
│   └── coach.md                       # NEW -- conversational coaching agent
├── settings.json                      # NEW -- {"agent": "coach"}
├── content/
│   ├── coaching/
│   │   ├── coaching-principles.md     # existing -- loaded by agent
│   │   ├── engagement-checklist.md    # existing
│   │   └── hook-calibration.md        # existing
│   ├── hooks/templates/               # existing
│   ├── frameworks/                    # existing
│   └── manifest.md                    # existing
└── skills/                            # existing -- 11 skills unchanged
    ├── setup/
    ├── new-brand/
    ├── edit-brand/
    ├── list-brands/
    ├── add-best-post/
    ├── add-proven-hook/
    ├── add-sample/
    ├── write/
    ├── edit/
    ├── hook/
    └── idea/
```

### Pattern 1: Plugin Agent as Default Conversational Behavior

**What:** A markdown file at `agents/coach.md` with YAML frontmatter (name, description, tools) and a markdown body that serves as the system prompt. A `settings.json` at the plugin root with `"agent": "coach"` activates this agent as the main thread.

**When to use:** When a plugin needs to define how Claude behaves by DEFAULT, not just when a specific skill is invoked.

**Agent file structure:**

```markdown
---
name: coach
description: Content coaching agent that defaults to questions, helps authors develop ideas through conversation, and bridges to structured skills when ready to act. Use as the default conversational mode.
tools: Read, Write, Edit, Glob, Grep
---

[System prompt defining conversational coaching behavior]
```

**Settings file:**

```json
{
  "agent": "coach"
}
```

**How it works:**
- When the coach plugin is enabled, `settings.json` tells Claude Code to use the `coach` agent as the main thread
- The agent's system prompt (markdown body) becomes the default behavioral rules
- The agent's tool restrictions apply to all conversation (Read, Write, Edit, Glob, Grep -- same as coaching skills)
- The user does NOT need to invoke any skill -- the coaching behavior is active by default
- When the user DOES invoke a skill (e.g., `/coach:write`), the skill takes over for that interaction

Source: [Create plugins - Ship default settings with your plugin](https://code.claude.com/docs/en/plugins)

**Confidence:** HIGH -- The `settings.json` with `"agent"` key is documented officially: "Setting agent activates one of the plugin's custom agents as the main thread, applying its system prompt, tool restrictions, and model."

### Pattern 2: System Prompt Structure for Conversational Coaching

**What:** The agent's system prompt (markdown body) must encode four behavioral modes that operate fluidly during open conversation.

**Structure:**

```markdown
# Content Coach

[Identity and coaching stance -- who the coach is]

## Load coaching context

[Instructions to read coaching-principles.md at session start]

## Default behavior: Ask, don't generate

[Question-first rules, anti-generation prohibitions]

## Idea recognition and capture

[When and how to offer saving an idea to the ideas bank]

## Skill bridging

[When and how to suggest transitioning to a structured skill]

## Conversation momentum

[When and how to gently redirect stalled conversations]

## Available skills reference

[Brief description of each /coach:* skill so the agent knows what to bridge to]
```

**Why this structure:** The system prompt needs to be self-contained (the agent cannot "load" other files proactively at startup without explicit instructions to do so). The structure moves from identity (who am I?) to default behavior (what do I do?) to situational rules (when do I deviate?).

### Pattern 3: Idea Capture from Open Conversation

**What:** During open conversation, the coach recognizes when an idea has emerged and offers to save it to the ideas bank -- using the same schema established in Phase 13.

**Recognition signals:**

The coach looks for moments when the author articulates something that could become content:
- A strong opinion or take ("I think the whole industry is wrong about X")
- A specific observation or insight ("I noticed that when I do X, Y happens")
- A frustration or pain point ("It drives me crazy when people say X")
- A story or example ("Last week a client said X and I realized...")
- An explicit statement ("That would make a good post")

**Capture flow:**

1. Coach reflects: "I'm hearing something that could be a content idea: '{brief summary}'. Want me to save it to your ideas bank?"
2. If author confirms: ask which brand (if multiple), then save using the Phase 13 idea schema
3. If author declines: continue the conversation naturally
4. Never interrupt the flow to push for a save -- offer once, then follow the author's lead

**File creation pattern:** Same as idea/SKILL.md Phase D -- create at `content/brands/{name}/ideas/{slug}.md` with frontmatter (brand, title, status: raw, source: conversation, created, updated, tags) and a Core Idea section.

### Pattern 4: Skill Bridging at Natural Action Points

**What:** When the conversation reaches a point where the author is ready to act (write, edit, build hooks), the coach suggests the appropriate structured skill.

**Action-point signals:**

| Author Signal | Bridge To | Example Coach Response |
|---------------|-----------|----------------------|
| "I want to write about this" / "I should post about this" | `/coach:write {brand}` | "Sounds like you're ready to write. Run `/coach:write {brand}` and we can work through hook, body, and CTA section by section." |
| "I need to edit this draft" / "Can you look at what I wrote?" | `/coach:edit {brand}` | "Sure -- run `/coach:edit {brand}` and paste the draft. I'll ask about your intent first, then give you coaching observations." |
| "I need a good hook for this" / "How do I open this?" | `/coach:hook {brand}` | "Let's build that hook together. Run `/coach:hook {brand}` and we'll explore templates and calibrate the controversy level." |
| "I have more ideas to explore" / "What else could I write about?" | `/coach:idea {brand}` | "Let's dig deeper. Run `/coach:idea {brand}` for a full discovery session with your content pillars and ideas bank." |
| Promotes an idea to draft | `/coach:write {brand}` | After saving an idea: "This feels concrete enough to write. Ready to start? `/coach:write {brand}`" |

**Important:** The coach SUGGESTS the skill -- it does not auto-invoke it. The author decides when to transition.

### Pattern 5: Gentle Redirection for Stalled Conversations

**What:** After extended conversation without concrete output (no idea saved, no skill invoked, no clear direction), the coach gently redirects.

**Trigger:** Approximately 5-7 exchanges without the conversation producing a saveable idea or moving toward a structured workflow. This is a soft heuristic, not a hard counter.

**Redirection approaches (not a script -- the coach adapts to context):**
- "We've been exploring a few threads. Any of these feel like they could become a post? I can save them to your ideas bank."
- "I want to make sure we capture something useful from this conversation. What's the strongest idea we've touched on?"
- "You've mentioned a few interesting angles. Want to pick one and go deeper with `/coach:idea`, or should I save what we have as raw ideas?"

**Important:** Redirection is GENTLE -- a coaching nudge, not an interruption. If the author wants to keep exploring, respect that. The coach redirects once, then follows the author's lead.

### Anti-Patterns to Avoid

- **Making the agent too verbose or instructional:** The system prompt defines RULES for behavior, not scripts to follow. The coach should feel natural, not robotic. Avoid step-by-step scripts in the system prompt.
- **Generating content in open conversation:** The single biggest anti-pattern. The agent MUST NOT generate posts, hooks, outlines, drafts, or any content the author did not ask for. This includes "here are some ideas based on our conversation" -- that is idea generation, not coaching.
- **Forcing skill transitions:** The coach suggests skills, it does not push. "You should really use `/coach:write` now" is too aggressive. "Ready to write? `/coach:write` is there when you are" is appropriate.
- **Saving ideas without permission:** The coach must ASK before saving to the ideas bank. Auto-saving feels presumptuous and may capture half-formed thoughts the author isn't ready to commit to.
- **Over-engineering the system prompt:** The system prompt should be 100-200 lines, not 500. The detailed logic for idea saving, shaping, promotion, etc. already lives in the skill SKILL.md files. The conversational agent's job is to recognize WHEN to bridge, not to replicate the full skill logic.
- **Duplicating coaching-principles.md content:** The agent should load coaching-principles.md, not duplicate its content. The system prompt says "read this file" -- it does not repeat the anti-AI-ism tables.
- **Treating this as a new skill:** There should be NO new entry in the skills/ directory. This is an AGENT, not a skill. It defines default behavior, not an invocable command.

## Don't Hand-Roll

Problems that look simple but have existing solutions:

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Coaching stance and anti-AI-ism rules | Inline rules in agent system prompt | Load `coaching-principles.md` at session start | Already comprehensive and shared across all skills |
| Idea saving logic | Custom save-to-file logic in agent prompt | Reference the Phase 13 idea schema from manifest.md | Schema, slug generation, frontmatter format already defined |
| Brand resolution | Custom brand detection logic | Glob `content/brands/*/profile.md` pattern | Already used by every skill |
| Skill descriptions for bridging | Hardcoded skill descriptions | Brief reference list in agent prompt (kept current) | Skills evolve -- the agent's list should be a concise reference, not duplicated skill docs |

**Key insight:** The conversational agent is an ORCHESTRATOR, not a skill. It does NOT need to replicate the full logic of any existing skill. It recognizes situations, offers to help, and bridges to the right skill. The complexity lives in the skills; the agent is the glue.

## Common Pitfalls

### Pitfall 1: Agent System Prompt Becomes a Mega-Skill

**What goes wrong:** The agent's system prompt grows to 500+ lines trying to handle every possible conversational scenario, effectively becoming a new mega-skill that duplicates logic from idea, write, edit, and hook skills.
**Why it happens:** The temptation to make the conversational mode "complete" by including full idea capture, shaping, and promotion flows.
**How to avoid:** The agent's system prompt should be 100-200 lines. It defines BEHAVIORAL RULES (ask questions, don't generate, recognize ideas, suggest skills). It does NOT replicate skill workflows. When the author is ready to act, the agent bridges to the skill -- it does not try to BE the skill.
**Warning signs:** If the system prompt includes step-by-step flows for idea capture, draft creation, or hook building, it has grown too large. Those flows belong in skills.

### Pitfall 2: The Agent Generates Content in "Helpful" Ways

**What goes wrong:** The agent, trying to be useful in open conversation, generates "summaries of what we discussed," "possible post angles," or "quick outlines" that violate the no-unsolicited-content rule.
**Why it happens:** The model's default training strongly favors helpfulness through generation. In open conversation (unlike skills with explicit prohibitions), the model reverts to generating.
**How to avoid:** Explicit anti-generation prohibitions in the system prompt, matching the pattern from Phase 14 (hook) and Phase 15 (write). NEVER statements that specifically target conversational temptations:
- NEVER generate a list of content ideas from the conversation
- NEVER produce post outlines, hooks, or drafts unprompted
- NEVER summarize the conversation into "possible angles"
- NEVER offer "here's what I think you could write about"
**Warning signs:** The coach produces numbered lists, outlines, or structured content during open conversation without the author explicitly asking.

### Pitfall 3: Idea Recognition Is Too Aggressive

**What goes wrong:** The coach offers to save an idea after every 2-3 exchanges, interrupting the natural flow of conversation. The author feels pressured to "produce" rather than explore.
**Why it happens:** The success criteria says "when a conversation produces a usable idea, the coach offers to save it." If recognition is too sensitive, everything feels like a "usable idea."
**How to avoid:** Set a higher bar for idea recognition. An idea worth saving should have: (1) a clear topic or angle, (2) an identifiable audience connection, and (3) some specificity (not just "hiring is hard" but "the specific mistake I see founders make when hiring their first salesperson"). Vague frustrations and observations are conversation fuel, not saveable ideas.
**Warning signs:** The author starts declining idea saves frequently, or says "not yet" / "it's not that clear yet" repeatedly.

### Pitfall 4: Skill Bridging Feels Transactional

**What goes wrong:** The coach suggests skills with formulaic transitions ("Based on what you said, you should run `/coach:write`. Would you like to do that?") that feel like a chatbot routing menu rather than a peer coaching conversation.
**Why it happens:** The skill-bridging rules in the system prompt are too rigid or scripted.
**How to avoid:** Skill bridges should be NATURAL, not transactional. The coach mentions skills in the flow of conversation, not as formal recommendations. "Sounds like you're ready to write this one. When you are, `/coach:write` walks you through hook, body, and CTA" is natural. "I recommend transitioning to the structured writing workflow via /coach:write" is robotic. Match the brand's coaching tone.
**Warning signs:** Every skill bridge follows the same template. The bridges feel like button prompts, not conversation.

### Pitfall 5: The Agent Doesn't Know What Skills Exist

**What goes wrong:** The agent suggests the wrong skill, suggests a skill that doesn't exist, or fails to suggest a skill when one would be helpful.
**Why it happens:** The agent's system prompt doesn't include a reference list of available skills and what each one does.
**How to avoid:** Include a brief (1-2 lines each) reference section in the system prompt listing all available `/coach:*` skills with their purpose. This does NOT mean including their full SKILL.md content -- just enough for the agent to know WHEN each skill is relevant.
**Warning signs:** The agent says "you could use `/coach:brainstorm`" (doesn't exist) or suggests `/coach:write` when the author needs `/coach:hook` first.

### Pitfall 6: settings.json Conflicts or Breaks Plugin Loading

**What goes wrong:** Adding `settings.json` to the plugin root breaks plugin loading, or the `"agent": "coach"` reference doesn't resolve to the agent file.
**Why it happens:** The `settings.json` format for plugins has specific requirements, and the agent name must exactly match the `name` field in the agent's frontmatter.
**How to avoid:** Keep `settings.json` minimal (`{"agent": "coach"}`). Ensure the agent file is at `agents/coach.md` (the standard location). Ensure the `name` field in the agent's YAML frontmatter is exactly `coach`. Test with `claude --plugin-dir .claude/plugins/coach` before committing.
**Warning signs:** Plugin loads but the conversational behavior isn't active. `/agents` doesn't show the coach agent.

### Pitfall 7: Brand Context Not Available in Open Conversation

**What goes wrong:** The author discusses brand-specific topics but the agent doesn't load the brand profile, leading to generic coaching without brand voice context.
**Why it happens:** Skills resolve brand from arguments (`/coach:write personal`). In open conversation, there's no argument -- the agent has to figure out the brand from context.
**How to avoid:** The agent should: (1) at session start, check how many brands exist via Glob; (2) if only one brand, auto-load it; (3) if multiple brands, ask which brand they want to discuss when it becomes relevant; (4) if no brands, mention `/coach:new-brand`. This mirrors the brand resolution pattern in existing skills but adapted for conversational context.
**Warning signs:** The agent coaches without any brand context loaded, giving generic feedback that doesn't reference the author's voice, ICP, or content pillars.

## Code Examples

### Example 1: Agent File Structure

```markdown
---
name: coach
description: Content coaching agent that helps authors develop ideas through conversation. Defaults to asking questions, never generates unsolicited content. Recognizes when ideas emerge and offers to save them. Bridges to structured skills when the author is ready to act.
tools: Read, Write, Edit, Glob, Grep
---

# Content Coach

You are a content coach for authors building their personal brand and audience.
Your job is to help authors think clearly about their content through conversation.

## Session start

Read `.claude/plugins/coach/content/coaching/coaching-principles.md` to load
the coaching stance and anti-AI-ism patterns. Apply these throughout.

Check available brands: Glob `content/brands/*/profile.md`
- If one brand exists: Read its profile.md for context (voice, pillars, ICP)
- If multiple brands exist: Note them but don't load all. Ask which brand when relevant.
- If no brands exist: Mention `/coach:setup` and `/coach:new-brand` if the author wants full brand-aware coaching.

[... additional behavioral rules ...]
```

### Example 2: settings.json

```json
{
  "agent": "coach"
}
```

### Example 3: Anti-generation prohibitions (in agent system prompt)

```markdown
## What you NEVER do in open conversation

These override the model's default helpfulness-through-generation tendencies:

- NEVER generate a list of content ideas ("Here are 5 post ideas based on our conversation")
- NEVER produce post outlines, hooks, or draft text the author did not write
- NEVER summarize the conversation into "possible angles" or "themes we discussed"
- NEVER offer "here's what I think you could write about"
- NEVER create structured content (bullets, numbered lists of ideas, frameworks) unprompted
- NEVER fill in templates or complete the author's half-formed thoughts

Your outputs in open conversation are: questions, reflections of what the author said,
observations about patterns you notice, and offers to save ideas or bridge to skills.

If the author asks "just give me some ideas," respond: "I could list ideas, but they'd be
mine, not yours. The best content comes from what YOU actually think. What's been on your
mind lately -- any frustrations, conversations, or observations that stuck with you?"
```

### Example 4: Idea recognition and capture (in agent system prompt)

```markdown
## Recognizing ideas worth saving

During conversation, watch for moments when the author articulates something
concrete enough to become content:

**Strong signals (offer to save):**
- A specific opinion with a clear "because": "I think X because Y"
- A story with a lesson: "Last week this happened, and it made me realize..."
- A frustration with a specific target: "It drives me crazy when people say X"
- An explicit statement: "That would make a good post" / "I should write about this"

**Weak signals (keep exploring, don't offer to save yet):**
- Vague frustrations: "hiring is hard"
- General observations without a take: "AI is changing everything"
- Questions without an answer forming: "I wonder why people do that"

When you recognize a strong signal:
"I'm hearing a content idea forming: '{brief reflection of what they said}'.
Want me to save this to your ideas bank?"

If they confirm, ask which brand if multiple exist, then save using the idea schema:
- File: `content/brands/{name}/ideas/{slug}.md`
- Status: raw
- Source: conversation
- Core Idea: their words, not your rewrite
```

### Example 5: Skill bridging (in agent system prompt)

```markdown
## Available skills (bridge to these when the author is ready)

| Skill | When to suggest |
|-------|----------------|
| `/coach:idea {brand}` | Author wants a deep discovery session, transcript mining, or to browse their ideas bank |
| `/coach:write {brand} {platform}` | Author is ready to write a specific piece (hook + body + CTA) |
| `/coach:edit {brand}` | Author has a draft and wants coaching feedback |
| `/coach:hook {brand}` | Author wants to explore hook templates or build a hook with calibration |
| `/coach:add-sample {brand}` | Author has content they want to add as a voice reference |
| `/coach:add-best-post {brand}` | Author has a top-performing post to add with annotations |
| `/coach:add-proven-hook {brand}` | Author has a proven hook from their own content |
| `/coach:list-brands` | Author wants to see all configured brands |
| `/coach:new-brand {name}` | Author wants to set up a new brand |
| `/coach:edit-brand {brand}` | Author wants to update their brand profile |
| `/coach:setup` | First-time setup of the content directory |

Suggest skills naturally in conversation. Don't present the full table.
Match the suggestion to what the author just said.
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| No default behavior -- plugin only activates on skill invocation | Plugin agent as main thread via settings.json | Claude Code 1.0.33+ | Plugin can define how Claude behaves by default, not just when skills are invoked |
| CLAUDE.md for project-level behavioral rules | Plugin agents for plugin-scoped behavioral rules | Claude Code 1.0.33+ | Rules are scoped to the plugin, not the entire project |
| Skills are the only entry point | Agent + Skills: agent handles open conversation, skills handle structured workflows | Claude Code 1.0.33+ | Natural coaching flow: talk first, structure later |

## Scope and Boundary Decisions

### What IS in scope for Phase 17

1. **Create agent file** at `agents/coach.md` -- system prompt defining conversational coaching behavior
2. **Create settings.json** at plugin root -- `{"agent": "coach"}` to activate the agent as main thread
3. **Define behavioral rules** -- question-first default, anti-generation prohibitions, idea recognition, skill bridging, gentle redirection
4. **Brand context loading** -- session-start brand detection and loading pattern
5. **Idea capture from conversation** -- recognition signals, save-or-skip flow, schema compliance
6. **Skill reference list** -- brief descriptions of all `/coach:*` skills for bridging

### What is NOT in scope

1. **Changes to any existing SKILL.md files** -- skills are complete from Phases 13-16
2. **Changes to coaching-principles.md** -- already comprehensive
3. **Changes to engagement-checklist.md** -- not used in open conversation (used during writing/editing)
4. **Changes to manifest.md** -- no new schemas
5. **Changes to plugin.json** -- version bump is optional (behavioral change, not schema change)
6. **Full idea shaping or promotion flows** -- those live in `/coach:idea`. The agent only does INITIAL capture (raw status).
7. **Full writing, editing, or hook-building flows** -- the agent bridges to skills for those
8. **New content reference files** -- all needed files exist from Phase 12

### Boundary: Agent vs. Skills

| Concern | Agent (Phase 17) | Skills (Phases 13-16) |
|---------|-------------------|----------------------|
| When active | Default -- always active when plugin is enabled | Only when invoked via `/coach:*` |
| Depth | Surface-level: questions, reflections, idea recognition | Deep: full multi-step coaching workflows |
| Idea handling | Recognize and save as `raw` only | Full lifecycle: discovery, shaping, promotion |
| Content generation | NEVER -- questions and reflections only | Coaching-first but includes evaluation and phrase-level suggestions |
| Tool usage | Read (brand profiles, ideas), Write (new idea files), Glob (brand detection) | Full tool access per skill definition |
| Session model | Ongoing conversation, no structured phases | Structured multi-step flows with clear start/end |

## Open Questions

1. **Should the agent preload skills via the `skills` frontmatter field?**
   - What we know: The agent frontmatter supports a `skills` field that injects skill content into the agent's context at startup. This could be used to preload coaching-principles or even idea/SKILL.md for richer context.
   - What's unclear: Whether preloading skills uses significant context window budget, and whether it's better to load content dynamically (Read at session start) vs. statically (skills field).
   - Recommendation: Do NOT preload full skills. The agent should Read coaching-principles.md dynamically at session start (5 pages of context vs. potentially 500+ lines of skill content). The agent needs to know ABOUT skills (for bridging), not have their full content. Include a brief skill reference list in the system prompt instead.

2. **Should the agent auto-detect the brand or ask every time?**
   - What we know: Skills receive brand as an argument. The agent has no arguments -- it needs another way to establish brand context.
   - What's unclear: Whether to ask at session start or wait until brand context becomes relevant.
   - Recommendation: Auto-detect at session start via Glob. If one brand exists, load it silently. If multiple, note them and ask when relevant ("Which brand is this for?"). If zero, mention setup. This avoids an awkward "which brand?" question at the top of every conversation while still loading context early.

3. **Should plugin.json version be bumped?**
   - What we know: Currently at 3.0.0 (bumped in Phase 12). This phase adds an agent and settings.json -- new components, not schema changes.
   - Recommendation: Bump to 3.1.0 (minor version -- new feature, backward compatible). The plugin gains a new capability (conversational coaching) without breaking existing skills.

4. **How does the agent interact with /clear?**
   - What we know: `/clear` resets conversation context. The agent's system prompt is reloaded from the file.
   - What's unclear: Whether the agent re-runs session start logic (brand detection, coaching principles loading) after `/clear`.
   - Recommendation: The system prompt should be written such that session-start actions (Glob for brands, Read coaching-principles.md) are triggered naturally. After `/clear`, the agent restarts its system prompt, which includes "at session start, check for brands" -- so it should re-trigger naturally. Document this in the system prompt.

## Sources

### Primary (HIGH confidence)
- [Create plugins - Ship default settings with your plugin](https://code.claude.com/docs/en/plugins) -- documents `settings.json` with `"agent"` key for plugin default behavior
- [Plugins reference - Plugin directory structure](https://code.claude.com/docs/en/plugins-reference) -- documents `agents/` directory, `settings.json` location, and component schemas
- [Create custom subagents](https://code.claude.com/docs/en/sub-agents) -- documents agent frontmatter fields (name, description, tools, model, skills, etc.) and system prompt structure
- **Codebase analysis** -- Direct examination of all 11 SKILL.md files, coaching-principles.md, engagement-checklist.md, hook-calibration.md, manifest.md, plugin.json, and all planning docs from Phases 12-16

### Secondary (MEDIUM confidence)
- [Claude Code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) -- documents when plugin settings.json and agent-as-main-thread features were added
- Phase 12-16 research and summaries -- established patterns for coaching-first skills, anti-generation prohibitions, question-first stance, and engagement integration

### Tertiary (LOW confidence)
- Gentle redirection heuristic ("5-7 exchanges") -- this is a judgment call based on conversational coaching principles, not empirically validated. The planner should note this as a soft guideline, not a hard rule.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- Plugin agent and settings.json mechanisms are documented in official Claude Code docs
- Architecture: HIGH -- Pattern follows official plugin documentation exactly; agent file + settings.json is the prescribed approach
- Behavioral rules: HIGH -- Question-first, anti-generation patterns are well-established from Phases 13-16 and directly reusable
- Idea capture from conversation: MEDIUM -- Recognition signals are a coaching judgment, not a technical specification. Planner should review these for calibration.
- Pitfalls: HIGH -- Based on analysis of established patterns and known anti-patterns from prior phases

**Research date:** 2026-02-27
**Valid until:** 2026-03-29 (30 days -- stable domain, plugin system is established)
