# Architecture Research

**Domain:** Claude Code content coaching skill
**Researched:** 2026-02-26
**Confidence:** HIGH

## System Overview

```
+-----------------------------------------------------------------------+
|                         CLAUDE.md (Root)                               |
|  Brand-agnostic coaching instructions, skill routing, global rules    |
+---------------------------+-------------------------------------------+
                            |
          +-----------------+-----------------+
          |                                   |
+---------v-----------+          +------------v-----------+
| .claude/skills/     |          | content/               |
| (Skill Definitions) |          | (Knowledge Base)       |
|                     |          |                        |
| write/   SKILL.md   |   reads  | brands/                |
| hook/    SKILL.md   +--------->|   agency/              |
| edit/    SKILL.md   |          |     profile.md         |
| idea/    SKILL.md   |          |     samples/           |
| coach/   SKILL.md   |          |     best-posts/        |
|                     |          |   personal/            |
+---------------------+          |     profile.md         |
                                 |     samples/           |
                                 |     best-posts/        |
                                 |   freelance-dev/       |
                                 |     profile.md         |
                                 |     samples/           |
                                 |     best-posts/        |
                                 |                        |
                                 | hooks/                 |
                                 |   templates.md         |
                                 |   proven/              |
                                 |     by-brand/          |
                                 |     universal.md       |
                                 |                        |
                                 | frameworks/            |
                                 |   copywriting.md       |
                                 |   platform-playbooks/  |
                                 |   course-notes/        |
                                 |                        |
                                 | funnel/                |
                                 |   taxonomy.md          |
                                 +------------------------+
```

### Design Rationale

This architecture separates **behavior** (skills that define what Claude does) from **knowledge** (content files that skills read on demand). This separation is critical because:

1. **Context window efficiency.** Skills use progressive disclosure -- only SKILL.md frontmatter descriptions load at startup (~100 tokens each). Full skill content and knowledge files load only when invoked. A brand profile is 200-400 lines; loading all three brands plus hooks plus frameworks at startup would waste thousands of tokens on every session, even ones that only need a quick edit.

2. **Independent evolution.** Brand profiles, hook databases, and frameworks change on different cadences. The agency brand profile might update weekly while copywriting frameworks rarely change. Filesystem separation means updating a brand profile never requires touching skill definitions.

3. **Claude Code's native patterns.** The official docs recommend keeping SKILL.md under 500 lines and using supporting files for reference material. The content/ directory serves as the shared supporting file library that all skills reference.

## Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| `CLAUDE.md` | Root system prompt -- coaching persona, global rules, skill routing hints | Single markdown file at project root, under 100 lines |
| `.claude/skills/write/` | Content creation workflow: select brand, pick hook, draft post for target platform | SKILL.md + platform-specific templates as supporting files |
| `.claude/skills/hook/` | Hook generation and browsing: search proven hooks, generate new ones from templates | SKILL.md + references hook database in content/ |
| `.claude/skills/edit/` | Draft critique and revision: analyze weaknesses, suggest improvements, rewrite | SKILL.md with editing rubric and style checklist |
| `.claude/skills/idea/` | Ideation and writer's block: suggest angles, pull from frameworks, generate content calendars | SKILL.md referencing frameworks/ and hooks/ |
| `.claude/skills/coach/` | Open-ended coaching: conversational guidance beyond structured commands | SKILL.md with coaching methodology, references all content/ |
| `content/brands/{name}/profile.md` | Brand identity: voice, tone, ICP, positioning, do/don't rules | One file per brand, 200-400 lines |
| `content/brands/{name}/samples/` | Writing samples that demonstrate the brand voice | 5-15 markdown files per brand, each a complete post |
| `content/brands/{name}/best-posts/` | Top-performing posts with annotations on why they worked | Markdown files with performance notes |
| `content/hooks/` | Hook database: templates and proven hooks | Structured markdown with categories |
| `content/frameworks/` | Copywriting formulas, course notes, platform playbooks | Reference markdown files |
| `content/funnel/taxonomy.md` | TOFU/MOFU/BOFU definitions, tagging rules, content mix guidance | Single reference file |

## Recommended Project Structure

```
redhook/content/
|
+-- CLAUDE.md                          # Root prompt: coaching persona + routing
+-- .claude/
|   +-- skills/
|   |   +-- write/
|   |   |   +-- SKILL.md               # Content creation workflow
|   |   |   +-- linkedin-template.md   # LinkedIn post structure
|   |   |   +-- twitter-template.md    # Twitter/X thread structure
|   |   |   +-- newsletter-template.md # Newsletter structure
|   |   |   +-- video-script-template.md # Video script structure
|   |   |
|   |   +-- hook/
|   |   |   +-- SKILL.md               # Hook generation + browsing
|   |   |
|   |   +-- edit/
|   |   |   +-- SKILL.md               # Draft critique + revision
|   |   |   +-- rubric.md              # Editing criteria reference
|   |   |
|   |   +-- idea/
|   |   |   +-- SKILL.md               # Ideation + writer's block
|   |   |
|   |   +-- coach/
|   |       +-- SKILL.md               # Open-ended coaching
|   |
|   +-- settings.json                  # Permission config (optional)
|
+-- content/
|   +-- brands/
|   |   +-- agency/
|   |   |   +-- profile.md             # Voice, ICP, tone, positioning
|   |   |   +-- samples/
|   |   |   |   +-- post-001.md        # Writing sample
|   |   |   |   +-- post-002.md
|   |   |   +-- best-posts/
|   |   |       +-- linkedin-q4-launch.md  # Best post + why it worked
|   |   |       +-- twitter-thread-devtools.md
|   |   |
|   |   +-- personal/
|   |   |   +-- profile.md
|   |   |   +-- samples/
|   |   |   +-- best-posts/
|   |   |
|   |   +-- freelance-dev/
|   |       +-- profile.md
|   |       +-- samples/
|   |       +-- best-posts/
|   |
|   +-- hooks/
|   |   +-- templates.md               # Fill-in-the-blank hook templates
|   |   +-- proven/
|   |       +-- agency.md              # Proven hooks from agency brand
|   |       +-- personal.md            # Proven hooks from personal brand
|   |       +-- freelance-dev.md       # Proven hooks from freelance-dev brand
|   |       +-- universal.md           # Platform-agnostic proven hooks
|   |
|   +-- frameworks/
|   |   +-- copywriting.md             # PAS, AIDA, BAB, etc.
|   |   +-- content-strategy.md        # Content pillars, themes
|   |   +-- platform-playbooks/
|   |   |   +-- linkedin.md            # LinkedIn-specific tactics
|   |   |   +-- twitter.md             # Twitter/X-specific tactics
|   |   |   +-- newsletter.md          # Newsletter-specific tactics
|   |   |   +-- video.md               # Video script tactics
|   |   +-- course-notes/
|   |       +-- course-a-notes.md      # Raw or distilled course material
|   |       +-- course-b-principles.md
|   |
|   +-- funnel/
|       +-- taxonomy.md                # TOFU/MOFU/BOFU definitions + tagging rules
|       +-- mix-tracker.md             # Content mix balance per brand (optional)
|
+-- .planning/                         # GSD project planning (not part of skill)
```

### Structure Rationale

- **`CLAUDE.md` at root:** Loaded every session. Contains only the coaching persona, global behavior rules, and brief descriptions of what each skill does. Kept under 100 lines to avoid context bloat -- the official best practices docs explicitly warn that bloated CLAUDE.md files cause Claude to ignore instructions.

- **`.claude/skills/` with one directory per workflow:** Each skill is a self-contained directory with SKILL.md as the entrypoint. This follows Claude Code's native skill architecture. Supporting files (templates, rubrics) live alongside each SKILL.md and are referenced via relative links for progressive disclosure.

- **`content/` as the shared knowledge base:** All brand data, hooks, frameworks, and funnel taxonomy live here. Skills reference these files using relative paths like `../../content/brands/agency/profile.md`. This creates a clean separation -- skills define behavior, content/ stores knowledge.

- **Brand directories with consistent structure:** Every brand gets the same subdirectory layout (profile.md, samples/, best-posts/). This makes it trivial to add a fourth brand later (e.g., when personal/CTO splits into two). A skill just needs to know the brand name to construct the path.

- **Hooks split by brand + universal:** Hooks are searchable by brand context. When writing for the agency brand, Claude looks at agency-specific proven hooks first, then universal ones. Templates are brand-agnostic.

- **Frameworks as reference files:** Course notes and copywriting formulas are loaded on demand, not at startup. A user doing a quick edit does not need PAS/AIDA loaded. A user doing deep ideation does.

## Architectural Patterns

### Pattern 1: Brand Context Injection

**What:** Every content-producing skill starts by reading the target brand's profile before generating output.
**When to use:** Any skill that produces or evaluates brand-specific content (/write, /edit, /hook, /coach).
**Trade-offs:** Costs ~200-400 tokens per brand profile read, but ensures voice consistency. Without this, output drifts generic.

**How it works in SKILL.md:**

```yaml
---
name: write
description: Write content for any brand and platform. Use when creating new posts,
  threads, newsletters, or video scripts. Handles LinkedIn, Twitter/X, newsletter,
  and video formats.
argument-hint: [brand] [platform]
allowed-tools: Read, Grep, Glob, Write, Edit
---

# Content Writing Workflow

## Step 1: Identify brand and platform

Parse $ARGUMENTS for brand name and target platform.
If not provided, ask the user which brand and platform.

Valid brands: agency, personal, freelance-dev
Valid platforms: linkedin, twitter, newsletter, video-short, video-long

## Step 2: Load brand context

Read the brand profile and recent best-performing posts:
- Brand profile: content/brands/$ARGUMENTS[0]/profile.md
- Best posts: content/brands/$ARGUMENTS[0]/best-posts/
  (read 2-3 most recent files for voice calibration)

## Step 3: Select or generate hook

Ask if the user has a hook in mind, or:
- Browse proven hooks: content/hooks/proven/$ARGUMENTS[0].md
- Generate from templates: content/hooks/templates.md
- Reference copywriting frameworks: content/frameworks/copywriting.md

## Step 4: Draft content

Use the platform template for structure:
- LinkedIn: [linkedin-template.md](linkedin-template.md)
- Twitter/X: [twitter-template.md](twitter-template.md)
- Newsletter: [newsletter-template.md](newsletter-template.md)
- Video: [video-script-template.md](video-script-template.md)

## Step 5: Apply funnel tag

Reference content/funnel/taxonomy.md to tag the post as TOFU/MOFU/BOFU.
Suggest adjustments if the content mix for this brand is skewed.

## Additional resources

- For editing criteria: see the /edit skill
- For hook-specific workflows: see the /hook skill
```

### Pattern 2: Progressive Disclosure via Skill Supporting Files

**What:** Platform-specific templates, rubrics, and other reference material live as supporting files within skill directories. SKILL.md links to them but Claude only reads them when the specific platform/workflow is triggered.
**When to use:** Whenever a skill serves multiple platforms or sub-workflows with distinct structural requirements.
**Trade-offs:** Slightly more files to maintain, but keeps SKILL.md focused and under the 500-line recommendation.

**Example:** The /write skill has four platform templates. When a user runs `/write personal linkedin`, Claude reads linkedin-template.md but never touches video-script-template.md. If all four templates were in SKILL.md, that file would be 300+ lines of mostly irrelevant content per invocation.

### Pattern 3: Hook-First Content Creation

**What:** The content creation flow always passes through the hook database before drafting. Either the user brings a hook, selects from proven hooks, or generates one from templates.
**When to use:** Every content creation session. This matches the user's stated natural workflow.
**Trade-offs:** Adds one step to the workflow, but aligns with how the user actually works (hook-first, build outward). Skipping this step would feel unnatural.

**Data flow:**

```
User invokes /write [brand] [platform]
    |
    v
Read brand profile
    |
    v
Hook selection (3 paths):
    |-- User provides hook directly
    |-- Browse content/hooks/proven/{brand}.md
    |-- Generate from content/hooks/templates.md
    |      (optionally using content/frameworks/copywriting.md)
    |
    v
Draft using platform template
    |
    v
Tag TOFU/MOFU/BOFU
    |
    v
Output + offer /edit for refinement
```

### Pattern 4: Conversational Fallback via /coach

**What:** The /coach skill is a catch-all for open-ended creative work that does not fit structured commands. It has broad read access to the entire content/ directory.
**When to use:** When the user wants brainstorming, strategy discussion, or creative direction rather than a specific content artifact.
**Trade-offs:** More context consumption since the skill may need to read multiple files to give good advice. But for open-ended coaching, this is acceptable.

## Data Flow

### Content Creation Flow (Primary)

```
User: /write agency linkedin
         |
         v
[/write SKILL.md loads]
         |
         v
[Read content/brands/agency/profile.md]     ~300 tokens
[Read content/brands/agency/best-posts/X.md] ~200 tokens
         |
         v
[Hook selection]
  |-- Browse: [Read content/hooks/proven/agency.md]     ~150 tokens
  |-- Generate: [Read content/hooks/templates.md]        ~200 tokens
  |             [Read content/frameworks/copywriting.md] ~300 tokens (if needed)
         |
         v
[Read .claude/skills/write/linkedin-template.md]  ~100 tokens
         |
         v
[Draft generated in conversation context]
         |
         v
[Read content/funnel/taxonomy.md]  ~100 tokens
         |
         v
[Output: tagged draft + funnel label]
```

### Editing Flow

```
User: /edit (pastes or references draft)
         |
         v
[/edit SKILL.md loads]
         |
         v
[Read .claude/skills/edit/rubric.md]  ~150 tokens
         |
         v
[Identify brand from draft context or ask user]
         |
         v
[Read content/brands/{brand}/profile.md]  ~300 tokens
         |
         v
[Critique against rubric + brand voice]
         |
         v
[Output: annotated feedback + revised draft]
```

### Hook Browsing/Generation Flow

```
User: /hook agency
         |
         v
[/hook SKILL.md loads]
         |
         v
[Read content/hooks/proven/agency.md]      ~150 tokens
[Read content/hooks/proven/universal.md]   ~150 tokens
[Read content/hooks/templates.md]          ~200 tokens
         |
         v
[Display categorized hooks + offer to generate new ones]
         |
         v
[If generating: Read content/frameworks/copywriting.md]
         |
         v
[Output: hook options, optionally saved back to proven/{brand}.md]
```

### Brand Context Inheritance

```
content/brands/{brand}/
    |
    +-- profile.md          Always read first by content-producing skills
    |                       Contains: voice, tone, ICP, positioning, constraints
    |
    +-- samples/            Read for voice calibration when:
    |   +-- post-001.md       - User asks to "match my voice"
    |   +-- post-002.md       - First session with this brand
    |                         - Claude detects voice drift in draft
    |
    +-- best-posts/         Read for quality benchmarking when:
        +-- post-a.md         - Starting any new content piece
        +-- post-b.md         - User asks "what works for this brand?"
                              - Annotations explain WHY each post worked
```

## Anti-Patterns to Avoid

### Anti-Pattern 1: Monolithic CLAUDE.md

**What people do:** Put all brand profiles, hook templates, frameworks, and instructions in a single CLAUDE.md file.
**Why it is wrong:** CLAUDE.md loads every session. A 2000-line CLAUDE.md with three brand profiles, a hook database, and copywriting formulas would consume enormous context on every interaction -- including simple ones like "fix this typo." The official docs explicitly state: "As instruction count increases, instruction-following quality decreases uniformly." More critically, with Claude Code's system prompt already containing ~50 instructions, a bloated CLAUDE.md causes Claude to ignore your actual rules.
**Do this instead:** Keep CLAUDE.md under 100 lines. Store brand profiles, hooks, and frameworks in content/ and let skills load them on demand via progressive disclosure.

### Anti-Pattern 2: One Mega-Skill

**What people do:** Create a single /content skill that handles writing, editing, hooking, ideating, and coaching.
**Why it is wrong:** SKILL.md loads fully when invoked. A mega-skill would be 1000+ lines, consuming context even for simple tasks. It also makes the skill description vague ("does everything content-related"), which hurts Claude's automatic invocation accuracy.
**Do this instead:** One skill per workflow. Each skill has a focused description that Claude can match precisely. A quick edit does not load the full content creation workflow.

### Anti-Pattern 3: Hardcoded Brand Logic in Skills

**What people do:** Write brand-specific instructions directly in SKILL.md ("if agency brand, use formal tone; if personal brand, use casual tone").
**Why it is wrong:** Adding a new brand requires editing every skill. Brand voice rules are duplicated across skills and drift out of sync. When personal/CTO splits into two brands, you rewrite multiple files.
**Do this instead:** Skills read brand profiles from content/brands/{name}/profile.md. The profile is the single source of truth for voice and tone. Skills are brand-agnostic -- they follow the same workflow regardless of which brand is active.

### Anti-Pattern 4: Deeply Nested File References

**What people do:** SKILL.md references a file that references another file that references the actual content.
**Why it is wrong:** The official Anthropic skill authoring best practices explicitly warn: "Claude may partially read files when they are referenced from other referenced files." Claude might use `head -100` on nested references, missing critical content. Keep references one level deep from SKILL.md.
**Do this instead:** SKILL.md directly references content/ files. No intermediate index files. If a skill needs brand profile + hook database + copywriting framework, it references all three directly.

### Anti-Pattern 5: Storing State in CLAUDE.md

**What people do:** Use CLAUDE.md to track things like "current brand context" or "last hook used" between sessions.
**Why it is wrong:** CLAUDE.md is instructions, not state. Modifying it programmatically degrades its quality as an instruction file. Use Claude Code's auto-memory feature for session-to-session state, or simply ask the user at session start.
**Do this instead:** Each session starts fresh. The user specifies their brand when invoking a skill (`/write agency linkedin`). If conversational coaching needs continuity, use auto-memory or a dedicated state file outside CLAUDE.md.

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 3 brands (current) | Current structure handles this cleanly. Each brand is a directory. |
| 5-7 brands (personal/CTO split + growth) | No architectural change needed. Add a directory per brand. Skills dynamically read from content/brands/{name}/. Consider a brand index file (content/brands/index.md) listing all brands with one-line descriptions for skill routing. |
| 20+ hooks per brand | Current flat-file structure works. If hooks exceed ~500 lines per brand file, split into category files (content/hooks/proven/agency/curiosity.md, agency/contrarian.md, etc.). |
| 50+ writing samples per brand | Add date-based subdirectories (content/brands/agency/samples/2026-q1/) or tag files with frontmatter for searchability. Claude can use Grep to find relevant samples. |
| Multiple content formats beyond current 4 | Add template files to .claude/skills/write/ (carousel-template.md, etc.). No skill logic change needed -- just add a template and update the platform list. |

### Scaling Priorities

1. **First bottleneck: Hook database size.** As proven hooks accumulate, brand-specific hook files grow. Solution: split by hook category (curiosity, contrarian, story, stat, etc.) when any file exceeds ~300 lines.
2. **Second bottleneck: Writing sample volume.** Many samples improve voice calibration but cost context tokens. Solution: curate aggressively -- keep 10-15 "gold standard" samples per brand rather than every post ever written. Archive older samples in a separate directory.
3. **Third bottleneck: Context window per session.** A full /write workflow reads 5-8 files. This is well within Claude Code's context budget but means long coaching sessions that mix multiple brands should use `/compact` or `/clear` between brand switches.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| None required | This is a fully local Claude Code skill | No APIs, no external DB, no network calls |

The entire system runs on the local filesystem. This is a deliberate constraint of the Claude Code skill model and a strength for this use case -- all brand knowledge persists in version-controlled markdown files.

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| CLAUDE.md <-> Skills | CLAUDE.md provides global persona; skills provide workflow logic | CLAUDE.md should not duplicate skill instructions |
| Skills <-> content/ | Skills read content/ files via filesystem paths | One-directional: skills read content, never write to it (the user adds/curates content manually or conversationally) |
| /write <-> /hook | /write may suggest invoking /hook for hook selection | Skills can reference each other in instructions but do not programmatically chain |
| /write <-> /edit | /write output may be passed to /edit for refinement | Sequential user workflow, not automated chaining |
| Brand profiles <-> all skills | Every content-producing skill reads the brand profile first | Brand profile is the single source of truth for voice |

## Build Order Dependencies

The following build order reflects real dependencies -- components that must exist before downstream components can function.

```
Phase 1: Foundation
  CLAUDE.md (root prompt)
  content/brands/{name}/profile.md (at least one brand)

Phase 2: Core Workflow
  .claude/skills/write/SKILL.md + one platform template
  content/hooks/templates.md (minimal hook templates)
  content/funnel/taxonomy.md

Phase 3: Refinement Loop
  .claude/skills/edit/SKILL.md + rubric.md
  .claude/skills/hook/SKILL.md
  content/hooks/proven/{brand}.md (populate from real posts)

Phase 4: Knowledge Expansion
  content/brands/{name}/samples/ (populate with real writing)
  content/brands/{name}/best-posts/ (populate with annotated winners)
  content/frameworks/copywriting.md
  content/frameworks/platform-playbooks/

Phase 5: Open-Ended Coaching
  .claude/skills/idea/SKILL.md
  .claude/skills/coach/SKILL.md

Phase 6: Remaining Brands + Polish
  Repeat Phase 1-4 pattern for brands 2 and 3
  content/frameworks/course-notes/ (add as acquired)
```

**Rationale:** You need a brand profile before any skill can produce voice-accurate content. You need /write before /edit (nothing to edit without drafts). Hooks and frameworks enhance output quality but are not blockers -- a minimal template set is enough to start. Coaching and ideation skills depend on the full knowledge base being populated.

## Sources

- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills) -- Official docs on skill architecture, frontmatter, progressive disclosure, supporting files (HIGH confidence)
- [Claude Code Memory Documentation](https://code.claude.com/docs/en/memory) -- Official docs on CLAUDE.md scoping, hierarchy, auto-memory, rules (HIGH confidence)
- [Claude Code Sub-agents Documentation](https://code.claude.com/docs/en/sub-agents) -- Official docs on subagent architecture, when to use skills vs subagents (HIGH confidence)
- [Claude Code Best Practices](https://code.claude.com/docs/en/best-practices) -- Official guidance on CLAUDE.md sizing, context management, progressive disclosure (HIGH confidence)
- [Anthropic Skill Authoring Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) -- Official Anthropic guidance on SKILL.md structure, progressive disclosure patterns, file organization, token budgets (HIGH confidence)
- [Claude Skills for Writing Voice](https://aiblewmymind.substack.com/p/claude-skills-ai-write-like-you) -- Real-world content writing skill patterns: Voice DNA, Audience Profile, Business Profile skills (MEDIUM confidence)
- [Awesome Claude Skills - Content Writer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/content-research-writer/SKILL.md) -- Community example of content writing skill structure (LOW confidence)

---
*Architecture research for: Claude Code content coaching skill*
*Researched: 2026-02-26*
