# Milestone 2 Pitfalls: Coaching Rework

**Domain:** Reworking Claude Code content plugin from generation to coaching mode
**Researched:** 2026-02-27
**Confidence:** HIGH (verified against existing codebase + official Claude Code docs) / MEDIUM (ecosystem patterns from multiple sources)

**Scope:** This document covers pitfalls specific to Milestone 2. Milestone 1 pitfalls (context window saturation, brand voice cross-contamination, CLAUDE.md bloat, template-dependent output, filesystem schema lock-in) are documented in the original PITFALLS.md from 2026-02-26 and remain valid. This document assumes those mitigations are already in place.

---

## Critical Pitfalls

Mistakes that cause rewrites, break existing functionality, or undermine the core coaching philosophy.

### Pitfall 1: The Coach That Secretly Generates

**What goes wrong:**
The skill instructions say "coach, don't generate" but the actual behavior is generation with extra steps. The coach asks one question ("What's your topic?") then produces a full draft. Or it offers "suggestions" that are complete paragraphs the user copies verbatim. The user experience is identical to generation mode -- the only difference is a few prompts before the AI writes everything.

**Why it happens:**
LLMs default to generating text. That is what they are trained to do. When a skill says "help the user write" and the user says "I want to write about hiring," the model's strongest instinct is to write about hiring. Coaching requires the model to resist its primary behavior -- asking questions, reflecting back ideas, offering alternatives -- instead of doing the thing it is most capable of doing. Without extremely explicit anti-generation guardrails, the model drifts back to generation within 2-3 turns of conversation.

The existing `/coach:write` skill has a 7-step generation workflow (hook selection, body drafting, voice polishing, platform formatting). Rewriting the instructions is not enough. The workflow shape itself must change from "steps that produce a draft" to "steps that help the author produce a draft."

**How to avoid:**
- Define an explicit behavioral contract in each skill: "You MUST NOT write sentences the author did not write or approve. Your output is questions, reflections, examples of what good looks like, and targeted suggestions for specific phrases the author has already written."
- Structure the coaching flow around the author's text, not the AI's text. Every step should begin with the author writing something, and the coach responding to what was written.
- Include concrete anti-generation examples in the skill instructions: "BAD: Here's a draft for you... GOOD: Your second paragraph says X -- what if you tried leading with the specific number instead of the general claim?"
- Test by running the skill and counting who wrote more words -- the coach or the author. If the coach wrote more, the skill is generating, not coaching.
- The `/coach:edit` skill's "anti-ghostwriting rule" (line 184-189) is a good seed pattern but needs to be the dominant instruction, not a subsection.

**Warning signs:**
- Users copy-paste the coach's "suggestions" as-is without modification
- The coach produces paragraphs rather than questions or targeted phrase-level feedback
- Session transcripts show the coach writing 3x more text than the user
- The user never types original sentences -- only approves/rejects AI output

**Phase to address:**
The very first phase of Milestone 2. This is the foundational behavior change. Every subsequent feature (engagement coaching, hook calibration, brain dump parsing) depends on the coaching interaction model being correct. If this is wrong, everything built on top is wrong.

---

### Pitfall 2: Breaking Working Skills During Rework

**What goes wrong:**
The 11 existing skills work. Reworking `/coach:write`, `/coach:edit`, `/coach:hook`, and `/coach:idea` for coaching mode introduces regressions: skills that used to load brand context correctly now fail, cross-skill references break (e.g., `/coach:write` suggesting `/coach:add-sample` at the end), or the skill-to-skill handoff flow degrades. The new coaching logic consumes more context tokens, pushing out brand voice and hook database content that previously fit. Users lose trust because features they relied on stop working.

**Why it happens:**
The existing skills have interconnected behaviors: `/coach:write` references hook templates, loads brand profiles, suggests `/coach:edit` and `/coach:add-sample` as next steps. `/coach:idea` generates ideas that feed into `/coach:write`. Each skill loads supporting files (linkedin-guide.md, critique-rubric.md, funnel-taxonomy.md) at specific workflow steps. Rewriting the core workflow in these skills can silently break any of these connections.

Additionally, coaching mode skills tend to be longer and more complex than generation mode skills because they need to specify interaction patterns, not just output formats. The official recommendation is to keep SKILL.md under 500 lines. The current `/coach:write` is 217 lines; adding coaching interaction patterns, anti-generation rules, brain dump parsing, and engagement coaching could easily double or triple this.

**How to avoid:**
- Document every cross-skill reference before starting rewrites. Map which skills reference which other skills, which supporting files they load, and which next-step suggestions they offer.
- Rewrite one skill at a time. Complete the rewrite, test it in isolation, test its cross-skill references, then move to the next.
- Preserve the existing skill structure (step numbering, supporting file references) as much as possible. Change what happens within steps, not the step structure itself.
- Keep a copy of the pre-rework SKILL.md files. If a regression appears, diff the old and new versions to find what changed.
- After each skill rewrite, run through the full user journey: invoke the skill, complete a coaching session, verify next-step suggestions work, verify brand context loads correctly, verify supporting files are referenced correctly.

**Warning signs:**
- A skill that previously loaded brand context now skips it or errors
- Cross-skill suggestions at the end of a session point to skills that no longer exist or have changed names
- SKILL.md files exceed 500 lines after adding coaching logic
- `/context` shows warnings about excluded skills due to description budget overflow

**Phase to address:**
Every phase that rewrites an existing skill. This is not a one-phase concern -- it is a discipline that applies throughout Milestone 2. Consider a dedicated verification step after each skill rewrite.

---

### Pitfall 3: Coaching Becomes Interrogation

**What goes wrong:**
The coach asks too many questions before the author can start writing. "What's your topic? Who is your audience? What funnel stage? What platform? What hook framework? What's the controversy level? What emotional driver?" The author came in wanting to write a post about a bad hiring experience, and the coach has asked 8 questions before any writing happens. The user abandons the tool and writes their post directly.

**Why it happens:**
Coaching tools over-index on "understanding the user's intent" before providing any value. Each new Milestone 2 feature (engagement coaching, hook calibration, brain dump parsing) adds its own upfront questions. The existing skills already ask for brand and platform. Stacking coaching questions on top of configuration questions creates an interrogation.

The user's stated workflow is hook-first: start from a hook or idea and build outward. Coaching should follow this natural process, not front-load a requirements-gathering phase.

**How to avoid:**
- The coach should do useful work within the first 1-2 exchanges. If the user says "I want to write about a bad hiring experience," the coach's first response should be a coaching response ("What specifically went wrong? Was it a process failure or a people failure? That distinction shapes the hook.") -- not a configuration question.
- Move all configuration to progressive disclosure: default to last-used brand and platform, infer funnel stage from the topic, defer hook calibration until a hook actually exists to calibrate.
- Engagement coaching, hook calibration, and brain dump parsing should activate based on context, not upfront selection. If the user dumps multiple topics, the coach recognizes it and offers to split. If the user shares a hook, the coach evaluates its controversy level. The user never "selects engagement coaching mode."
- Cap the pre-writing question count at 2 maximum (brand if ambiguous, one clarifying question about the idea).

**Warning signs:**
- Users type "just let me write" or skip prompts
- The average number of turns before the user writes original text exceeds 4
- Users start providing minimal single-word answers to coach questions
- Adoption drops after the coaching rework

**Phase to address:**
The phase that reworks each core skill. The interaction design must be validated for each skill individually. Also relevant to brain dump parsing (which must avoid "tell me more about each topic" loops).

---

### Pitfall 4: Ideas Bank and Drafts Become a Graveyard

**What goes wrong:**
The ideas bank and saved drafts features are built but no retrieval or resurfacing mechanism exists. Users dump ideas into `content/brands/{name}/ideas/` and save drafts to `content/brands/{name}/drafts/`, but these files are never presented again. The coach never says "You have 3 unfinished drafts for this brand" or "Here's an idea you saved last week that relates to what you're talking about." The filesystem fills with abandoned stubs that add context overhead without providing value.

**Why it happens:**
Building "save" is much easier than building "resurface." Saving an idea is a Write operation. Resurfacing relevant ideas requires: reading the ideas directory, evaluating relevance to the current conversation, deciding when to surface them without being annoying, and presenting them in a useful format. Most implementations build the save path and defer the retrieval path indefinitely.

Additionally, Claude Code sessions are stateless between sessions. The coach does not automatically know what ideas or drafts exist unless the skill explicitly reads the filesystem at the start of a session. Without proactive retrieval in the skill instructions, saved content is invisible.

**How to avoid:**
- Build retrieval and resurfacing at the same time as persistence. If a phase adds "save ideas," that same phase must add "surface relevant ideas when starting a new coaching session."
- Add a session-start step to coaching skills: "Before starting, check for existing ideas and drafts for this brand. If any exist, summarize them briefly: 'You have N ideas and M drafts saved. Want to work on one of those, or start fresh?'"
- Implement a lightweight index or summary mechanism. Rather than reading every idea file on every session start, maintain a `_index.md` file in each ideas/drafts directory that lists titles and dates. The coach reads the index (small), not every idea file (potentially large).
- Define lifecycle states for ideas and drafts: `stub` (raw idea), `developing` (actively being coached), `ready` (ready for publishing), `published` (done). Surface `stub` and `developing` items; archive `published` ones.

**Warning signs:**
- Ideas directory grows but ideas are never referenced in coaching sessions
- Users forget what ideas they saved
- `/coach:idea` generates new ideas without checking if related ideas already exist
- Draft files accumulate with `status: draft` frontmatter and never progress

**Phase to address:**
The phase that implements ideas bank and saved drafts. Retrieval must be in the same phase as persistence -- not a "future enhancement."

---

### Pitfall 5: Brain Dump Parsing Produces Wrong Splits

**What goes wrong:**
The coach parses a brain dump and splits it into separate post topics, but the splits are wrong. Related ideas get separated into different posts, or distinct ideas get merged into one. The user spends more time correcting the coach's splits than they would have spent organizing manually. Worse, the user accepts bad splits, writes separate posts, and realizes mid-draft that two posts should have been one.

**Why it happens:**
Brain dumps are inherently ambiguous. When a user writes "I spent 3 hours interviewing someone who didn't know basic SQL and then my manager told me we need to lower the hiring bar because we're behind on headcount," there are at least three possible post topics: the interview experience, the SQL skills gap, the tension between quality and speed. An LLM will split these based on surface-level topic boundaries, but the user may see them as a single narrative.

The fundamental challenge: topic splitting requires understanding the user's intent, not just the text's semantics. The same brain dump from two different authors might split differently based on their content strategy, audience, and personal perspective.

**How to avoid:**
- Never auto-split. Present the proposed splits to the user and ask for confirmation: "I see three possible posts here: (1) The interview story, (2) The SQL skills gap, (3) Quality vs speed tension. Does that match what you're thinking, or should some of these stay together?"
- Allow the user to re-merge proposed splits or split further. The coach's initial parse is a suggestion, not a decision.
- Anchor splits to the brand's content pillars when available. If the user has defined content pillars in their profile, use those as splitting guides: "This brain dump touches your 'hiring' and 'engineering culture' pillars -- want to split along those lines?"
- Keep the original brain dump intact. Save it as a single file with proposed splits as annotations (headers, comments), not as pre-separated files. The user can split into separate files when they choose to develop a specific post.

**Warning signs:**
- User frequently merges topics the coach split apart
- User says "no, those are the same post" repeatedly
- Brain dump files are saved as pre-split individual topics without user confirmation
- The coach cannot explain why it chose to split at a particular boundary

**Phase to address:**
The phase that implements brain dump organization. This needs careful UX design, not just NLP parsing. The interaction pattern matters more than the splitting algorithm.

---

## Moderate Pitfalls

Mistakes that cause delays, rework, or technical debt.

### Pitfall 6: Engagement Coaching Triggers LinkedIn's Algorithm Penalties

**What goes wrong:**
The engagement coaching pushes for techniques that LinkedIn's 2026 algorithm actively penalizes. Open loops, controversy hooks, and comment-driving CTAs were effective in 2024-2025 but LinkedIn's "authenticity update" (March 2025) and subsequent Depth Score algorithm (2026) now penalize engagement bait by up to 60%. The coach teaches tactics that hurt the user's reach.

**Why it happens:**
Engagement coaching based on pre-2025 content marketing best practices is outdated. The pattern of "create open loops to drive comments" and "use controversy to spark engagement" maps directly to what LinkedIn now classifies as engagement bait via their NLP filter. Phrases like "Comment if you agree," artificially unresolved tension designed to provoke comments, and hooks calibrated for maximum controversy are exactly what the algorithm suppresses.

The user's stated goal -- "push for engagement, open loops, unresolved tension, hooks that drive comments" -- is partially misaligned with current platform dynamics. The coach needs to distinguish between authentic engagement drivers (genuine expertise, specific stories, vulnerable takes) and manipulative engagement bait (manufactured controversy, artificial open loops, forced CTAs).

**How to avoid:**
- Distinguish between types of engagement coaching. "Authentic engagement" (genuine stories, specific expertise, real vulnerability) still works. "Manufactured engagement" (artificial controversy, engagement bait CTAs, rage-bait hooks) is now penalized.
- Build engagement coaching around LinkedIn's current Depth Score signals: comment length, conversation threading, time spent reading, saves, and shares. These reward substance over bait.
- Hook calibration should include a "platform risk" dimension: "This hook is high-controversy. On LinkedIn, this style is currently being flagged as engagement bait. Consider leading with the specific example instead of the provocative claim."
- Update the LinkedIn playbook (`content/frameworks/playbooks/linkedin.md`) to reflect 2026 algorithm reality. The current playbook's "Last verified" date should be checked and updated.
- Include a "staleness warning" in engagement coaching: engagement best practices change faster than any other content dimension. Flag coaching advice with dates.

**Warning signs:**
- User's reach drops after following engagement coaching advice
- Coach suggests CTAs that match LinkedIn's known engagement bait patterns ("Comment YES if...")
- Hook calibration always pushes toward higher controversy without platform-specific caveats
- Engagement coaching advice is identical regardless of platform (LinkedIn vs newsletter)

**Phase to address:**
The phase that implements engagement coaching and hook calibration. Must include current platform algorithm research, not just generic engagement principles.

---

### Pitfall 7: Conversational Coaching Becomes Unbounded Chat

**What goes wrong:**
The conversational coaching feature ("natural language interaction for open-ended creative work") has no structure, so sessions drift. The user and coach chat aimlessly about content ideas without producing anything concrete. After 30 minutes, the user has consumed most of their context window and has nothing to show for it. The session ends with "that was interesting but I didn't get a post out of it."

**Why it happens:**
Conversational coaching is the hardest mode to design because it lacks the structure of the other skills. `/coach:write` has steps. `/coach:edit` has a rubric. `/coach:idea` has modes. Conversational coaching is intentionally open-ended, which means the AI's tendency to be agreeable and follow the user's conversational direction goes unchecked. Without guardrails, the conversation meanders.

Context window consumption is a real concern. Claude Code sessions have finite context. Long, unstructured conversations consume tokens rapidly. The existing skills use progressive loading and on-demand file reads specifically to preserve context budget. An unbounded conversation undermines this.

**How to avoid:**
- Conversational coaching needs invisible structure. The coach should have a mental model of where the conversation is going even if the user does not. After every 3-5 exchanges, the coach should silently check: "Have we produced something concrete (an idea, a hook, a draft section)? If not, nudge toward production."
- Set a soft time limit in the skill instructions: "After 10 exchanges without producing concrete output (a saved idea, a hook, a draft paragraph), gently redirect: 'We've explored a lot of ground. What's the one idea here you want to capture right now?'"
- Provide lightweight scaffolding the user can ignore: "I'm hearing three threads: X, Y, Z. Want to pull on one of those?"
- Save intermediate outputs to the filesystem during conversation. If the user says something interesting, the coach should ask to save it to the ideas bank rather than letting it exist only in conversation context.

**Warning signs:**
- Sessions last 20+ exchanges without producing any saved output
- Context window fills during conversational coaching and auto-compaction triggers
- User reports "good conversation but nothing actionable"
- Coach agrees with everything the user says without challenging or redirecting

**Phase to address:**
The phase that implements conversational coaching. This is likely the last feature to build because it depends on the ideas bank (for saving conversational output) and the coaching interaction model (for the underlying behavior).

---

### Pitfall 8: Post + Comment Pairing Creates Inauthentic Engagement

**What goes wrong:**
The post + comment pairing feature (write a post AND a comment on the original inspiring post in one session) produces comments that feel manufactured. The comment reads like a strategic play rather than a genuine reaction because it was composed alongside the post as part of a "content + distribution" workflow. The author's comment on the inspiring post sounds like a trailer for their own post rather than a genuine contribution to the conversation.

**Why it happens:**
When you compose a comment with the explicit goal of distributing your own post, the comment optimizes for self-promotion rather than genuine engagement. This is exactly what LinkedIn's 2026 algorithm detects and penalizes. The "coordinated activity" detection that killed engagement pods also flags patterns where a user consistently comments on posts and then publishes related content within a short window.

The coaching workflow compounds this: if the coach helps draft both the comment and the post, the language and framing will be suspiciously aligned. A genuine comment reacts to someone else's ideas; a manufactured comment sets up your own.

**How to avoid:**
- Sequence the workflow correctly. The comment should come first, as a genuine reaction to the inspiring post. The user's own post comes second, as a natural expansion of the reaction. The coach should treat these as separate writing exercises with different goals.
- Coach the comment as a genuine contribution, not distribution. "What do you actually think about this post? What would you add?" not "How can you comment in a way that drives traffic to your own post?"
- Do not link the comment and post explicitly. The comment should stand on its own. The post should stand on its own. The user's audience will connect them organically.
- Consider splitting this into two separate sessions rather than one "pairing" session. The cognitive frame of "I'm writing a comment AND a post" corrupts the comment.

**Warning signs:**
- Comments read like teasers ("I wrote about this in detail here...")
- Comment and post use identical phrasing or frameworks
- The coach drafts the comment rather than coaching the user through it
- The user treats comments as a distribution channel rather than a conversation

**Phase to address:**
The phase that implements post + comment pairing. The interaction design must prioritize comment authenticity over distribution efficiency.

---

### Pitfall 9: Context Window Pressure from New Features

**What goes wrong:**
Milestone 1 carefully managed context through progressive loading and on-demand file reads. Milestone 2 adds multiple new persistent data sources: ideas bank files, saved draft files, brain dump content, engagement coaching rules, hook calibration logic, and conversational coaching state. Each coaching skill now needs to check for existing ideas, existing drafts, the brain dump backlog, AND the original brand context + hooks + samples. The cumulative context load exceeds what Milestone 1 budgeted for.

**Why it happens:**
Each new feature seems lightweight in isolation. "Check for existing ideas" is one Glob + a few Read operations. "Check for existing drafts" is another Glob + Read. "Load engagement coaching rules" is one supporting file. But when a coaching session needs all of these plus the brand profile, writing samples, hook templates, and platform guide, the total exceeds what fits comfortably in a coaching conversation.

The coaching interaction model itself consumes more context than generation mode because the conversation is longer (multiple back-and-forth exchanges vs one generation step) and the coach's responses include reasoning about the user's writing (which is verbose).

**How to avoid:**
- Apply the same progressive loading discipline from Milestone 1 to all new data sources. The ideas bank index (not full ideas), the drafts index (not full drafts), and engagement rules should load on-demand, not at session start.
- Design an explicit context budget for coaching sessions. Example: brand profile (always loaded), 1-2 writing samples (loaded on demand), ideas index (loaded on demand), engagement rules (loaded only if the user's draft triggers engagement coaching), hook calibration (loaded only when evaluating a specific hook).
- Use the `_index.md` pattern for new directories: a lightweight index file that lists titles, dates, and one-line summaries. The coach reads the index and only loads full files when the user selects one.
- Keep coaching supporting files (engagement rules, hook calibration rubric) under 50 lines each. Distill principles, do not document exhaustively.

**Warning signs:**
- `/context` shows warnings about excluded skills after adding new ones
- Auto-compaction triggers during coaching sessions that previously fit in context
- The coach "forgets" brand voice mid-session (compaction dropped the voice anchors)
- Sessions feel slow because Claude is reading many files at startup

**Phase to address:**
Every phase of Milestone 2. Each phase must validate its context footprint against the total budget. The final phase should do an end-to-end context audit.

---

### Pitfall 10: Skill Proliferation and Discovery Overhead

**What goes wrong:**
Milestone 2 adds new capabilities that need skill access points: ideas bank management, draft management, brain dump parsing, engagement coaching, hook calibration, post + comment pairing, writer's block prompts, and conversational coaching. If each becomes its own skill, the plugin goes from 11 skills to 18-20+. The skill description budget (2% of context window, ~16K characters) fills up. Claude starts excluding skills from context, making some undiscoverable.

**Why it happens:**
The natural approach is "new feature = new skill." But the official docs warn: "If you have many skills, they may exceed the character budget. Run `/context` to check for a warning about excluded skills." Each skill needs a description that stays in context so Claude knows when to invoke it. With 20 skills, even short descriptions (100 chars each) consume 2,000 characters of the budget, and realistic descriptions are longer.

**How to avoid:**
- Extend existing skills rather than creating new ones. Ideas bank and saved drafts can be modes within `/coach:idea` or a new `/coach:workspace` skill, not separate skills. Brain dump parsing can be a mode within `/coach:idea`. Engagement coaching and hook calibration can be capabilities within `/coach:edit` and `/coach:hook`.
- Use the `disable-model-invocation: true` frontmatter for any skills that are only useful when manually invoked, removing them from the auto-discovery budget entirely.
- Review the total description footprint after adding each new capability. Run `/context` and verify no skills are excluded.
- Consider consolidating management skills. Currently there are separate skills for add-sample, add-best-post, add-proven-hook, new-brand, edit-brand, list-brands. Some of these could be consolidated into fewer skills with mode selection.

**Warning signs:**
- `/context` reports excluded skills
- Users cannot find new features because Claude does not suggest them
- The skill list in `/help` is overwhelming
- Multiple skills have overlapping descriptions (Claude picks the wrong one)

**Phase to address:**
Must be considered in the roadmap phase structure itself. The roadmap should specify which existing skills absorb new capabilities vs which become new skills, keeping the total skill count manageable.

---

## Minor Pitfalls

Mistakes that cause annoyance but are recoverable.

### Pitfall 11: Writer's Block Prompts That Feel Generic

**What goes wrong:**
Writer's block prompts ("scroll social media until you find a post you disagree with") are hardcoded and quickly become stale. After the third time seeing the same prompts, the user ignores them. The prompts are not personalized to the brand, the user's content pillars, or their recent writing activity.

**How to avoid:**
- Store prompts in a supporting file that can be expanded over time, not hardcoded in skill instructions.
- Personalize prompts using brand context: "Check your {brand} ICP's biggest pain point. What did you learn about it this week?"
- Rotate prompts -- never show the same one twice in a row. Track which prompts were shown (simple file with last-shown dates).
- Include prompts that reference the user's own content: "Reread your best-performing post about {topic}. What has changed since you wrote it?"

**Phase to address:** The phase implementing writer's block prompts.

---

### Pitfall 12: Hook Calibration Without Calibration Data

**What goes wrong:**
Hook calibration (gauging controversy level and emotional driver) is built as a feature but has no ground truth to calibrate against. The coach says "this hook is a 7/10 on the controversy scale" but that number means nothing without data on how the user's audience actually responds to different controversy levels. The calibration is the AI's opinion, not a calibrated measurement.

**How to avoid:**
- Frame calibration as qualitative, not quantitative. "This hook is confrontational -- it directly challenges a widely-held belief. Are you comfortable with pushback in the comments?" is more useful than "controversy level: 7/10."
- Use the user's best-performing posts as calibration anchors. "Your top-performing post for {brand} opened with a contrarian hook at about this level. This one is more provocative. Is that intentional?"
- Ask the user to rate a few of their own hooks during onboarding to establish a personal baseline. Store this in the brand profile.
- Do not present calibration as a measurement. Present it as a coaching question: "How much heat do you want from this one?"

**Phase to address:** The phase implementing hook calibration.

---

### Pitfall 13: Saved Drafts Schema Incompatible with Existing Drafts Directory

**What goes wrong:**
The current `/coach:write` skill (line 201-217) already saves drafts to `content/brands/{name}/drafts/{slug}.md` with a basic frontmatter schema (`brand`, `platform`, `date`, `topic`, `status: draft`). The Milestone 2 saved drafts feature needs richer metadata: coaching state, last coaching step, related ideas, engagement coaching notes. If the new schema is incompatible with existing draft files, old drafts become unreadable by the new system, or the new system cannot distinguish between Milestone 1 drafts (generated) and Milestone 2 drafts (coached).

**How to avoid:**
- Extend the existing draft schema additively. New fields (`coaching_step`, `related_ideas`, `engagement_notes`) are optional. Old drafts missing these fields are treated as "uncoached" drafts -- fully valid, just without coaching metadata.
- Add a `source` field to distinguish provenance: `source: generated` (Milestone 1) vs `source: coached` (Milestone 2). Old files without this field default to `generated`.
- Update the manifest (`content/manifest.md`) with the extended draft schema before implementing any draft management features.
- Do not rename or move the existing drafts directory. The path `content/brands/{name}/drafts/` is already established.

**Phase to address:** The first phase that touches draft persistence. Schema extension must happen before any draft management logic.

---

## Integration Regression Checklist

When rewriting any existing skill, verify these connections still work:

| Connection | How to Test |
|-----------|-------------|
| Brand profile loading | Invoke skill with brand argument. Verify profile loads and voice is applied. |
| Writing samples loading | Invoke skill for a brand with samples. Verify samples are read and referenced. |
| Best-performing posts loading | Invoke skill for brand with best-posts. Verify they influence output. |
| Hook template dual-search | Verify both `.claude/plugins/coach/content/hooks/templates/` AND `content/hooks/templates/` are searched, with user files winning on conflict. |
| Framework dual-search | Same as hooks but for `content/frameworks/`. |
| Placeholder detection | Invoke skill for a brand with `[PLACEHOLDER:` markers. Verify warning is shown but skill continues. |
| Cross-skill suggestions | Complete a coaching session. Verify suggested next skills exist and have correct syntax (`/coach:skill-name`). |
| Platform formatting | If the skill produces formatted output, verify platform-specific guides are loaded correctly. |
| Voice isolation rules | Verify the skill includes "never mix voices" and suggests `/clear` for brand switching. |
| Graceful degradation | Invoke skill for a brand with no samples, no proven hooks, no best-posts. Verify skill works with reduced context. |

---

## Phase-Specific Risk Map

| Feature Area | Primary Pitfall | Secondary Pitfall | Risk Level |
|-------------|----------------|-------------------|------------|
| Coaching rework (write, edit, hook, idea) | #1 (Coach that generates) + #2 (Breaking working skills) | #3 (Interrogation) | HIGH |
| Ideas bank + saved drafts | #4 (Graveyard without retrieval) | #13 (Schema incompatibility) | MEDIUM |
| Brain dump parsing | #5 (Wrong splits) | #3 (Interrogation) | MEDIUM |
| Engagement coaching | #6 (Algorithm penalties) | #9 (Context pressure) | MEDIUM |
| Hook calibration | #12 (No calibration data) | #6 (Algorithm penalties) | LOW |
| Post + comment pairing | #8 (Inauthentic engagement) | #6 (Algorithm penalties) | MEDIUM |
| Writer's block prompts | #11 (Generic prompts) | -- | LOW |
| Conversational coaching | #7 (Unbounded chat) | #9 (Context pressure) | HIGH |
| All new features (aggregate) | #10 (Skill proliferation) | #9 (Context pressure) | MEDIUM |

---

## Recovery Strategies

When pitfalls occur despite prevention, how to recover.

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| #1 Coach that generates | MEDIUM | Rewrite skill instructions with stronger anti-generation guardrails. Does not require schema changes, only SKILL.md rewrites. |
| #2 Breaking working skills | LOW-MEDIUM | Diff against pre-rework SKILL.md. Restore broken connections. Test cross-skill references. |
| #3 Interrogation | LOW | Remove upfront questions, add progressive disclosure. SKILL.md edit only. |
| #4 Ideas graveyard | MEDIUM | Build retrieval logic after the fact. Add session-start idea/draft checks to coaching skills. |
| #5 Wrong brain dump splits | LOW | Change to "propose, don't auto-split" pattern. SKILL.md edit only. |
| #6 Algorithm penalties | MEDIUM | Update engagement coaching rules and LinkedIn playbook. Requires research into current algorithm. |
| #7 Unbounded chat | LOW | Add soft structure and redirect triggers to conversational coaching skill. |
| #8 Inauthentic comments | LOW | Resequence workflow: comment-first, post-second, as separate exercises. |
| #9 Context pressure | MEDIUM | Audit context usage. Add indexes. Move to on-demand loading. May require refactoring multiple skills. |
| #10 Skill proliferation | HIGH | Consolidating skills after they are built requires migrating user mental models and any documentation. Better to prevent than recover. |
| #11 Generic prompts | LOW | Add personalization and rotation. Supporting file edit only. |
| #12 No calibration data | LOW | Reframe from quantitative to qualitative. SKILL.md edit only. |
| #13 Schema incompatibility | MEDIUM | Write a migration to backfill new fields on existing drafts. Tedious but mechanical. |

---

## Sources

- [Claude Code Skills - Official Documentation](https://code.claude.com/docs/en/skills) -- HIGH confidence. Skill architecture, context budget (2% of context window), progressive disclosure, supporting files, and 500-line SKILL.md recommendation.
- [Claude Code Plugins Reference - Official Documentation](https://code.claude.com/docs/en/plugins-reference) -- HIGH confidence. Plugin component architecture, SessionStart hook, path traversal limitations.
- [Create Plugins - Claude Code Official Docs](https://code.claude.com/docs/en/plugins) -- HIGH confidence. Plugin development patterns, skill structure, frontmatter reference.
- [LinkedIn's 2026 Algorithm: The Engagement Bait Era Is Finally Over](https://future.forem.com/synergistdigitalmedia/linkedins-2026-algorithm-the-engagement-bait-era-is-finally-over-68) -- MEDIUM confidence. LinkedIn Depth Score, engagement bait penalties (up to 60%), NLP filter detection of manufactured engagement.
- [LinkedIn Algorithm 2026: How to Boost Reach & Engagement](https://blog.linkboost.co/linkedin-algorithm-2026-guide/) -- MEDIUM confidence. Current LinkedIn engagement patterns, comment quality standards.
- [LinkedIn Content Strategy 2025-2026: What Actually Works](https://postiv.ai/blog/linkedin-content-strategy-2025) -- MEDIUM confidence. Data from 2M+ posts on what drives real engagement vs bait.
- [The End of LinkedIn's Engagement Bait Era: Why Authenticity Finally Wins in 2026](https://expertlinked.in/posts/2026-02-10-linkedin-authenticity-algorithm-shift/) -- MEDIUM confidence. LinkedIn VP briefing on engagement bait prevalence and algorithm response.
- [What I Learned While Building a Trilogy of Claude Code Plugins](https://pierce-lamb.medium.com/what-i-learned-while-building-a-trilogy-of-claude-code-plugins-72121823172b) -- MEDIUM confidence (could not access full article due to 403, findings via search summary). Filesystem state management, session recovery, context window management for long-horizon plugin tasks.
- [Common AI Writing Mistakes and How to Avoid Them](https://www.yomu.ai/resources/common-ai-writing-mistakes-and-how-to-avoid-them) -- LOW confidence. General AI writing anti-patterns (voice loss, repetitive phrasing).
- [Best Practices When Using AI Writing Tools in 2026](https://aijourn.com/best-practices-when-using-ai-writing-tools-in-2026/) -- MEDIUM confidence. Human-AI collaboration patterns, coaching vs replacement dynamic.
- Existing codebase analysis: `/coach:write` SKILL.md (217 lines), `/coach:edit` SKILL.md (200 lines), `/coach:idea` SKILL.md (256 lines), `/coach:hook` SKILL.md (219 lines) -- HIGH confidence. Direct inspection of current skill architecture, cross-skill references, and context loading patterns.

---
*Pitfalls research for: Milestone 2 Coaching Experience rework*
*Researched: 2026-02-27*
*Supersedes: PITFALLS.md from 2026-02-26 (Milestone 1) for Milestone 2-specific concerns only*
