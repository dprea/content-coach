# Stack Research

**Domain:** Claude Code skill -- content coaching assistant with filesystem-based persistence
**Researched:** 2026-02-26
**Confidence:** HIGH

## Recommended Stack

This is not a traditional software project with npm packages and build tools. The entire "stack" is Claude Code's skill system: SKILL.md files with YAML frontmatter, markdown content files, a CLAUDE.md for persistent project context, and a directory structure that serves as the database. There is no code to compile, no server to run, no dependencies to install.

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Claude Code Skills | Current (2026) | Skill definitions with SKILL.md + supporting files | Official, supported skill system. Skills auto-load when relevant, support frontmatter config, and allow supporting file directories. Replaces the older `.claude/commands/` pattern. |
| CLAUDE.md | Current | Project-level persistent memory and system prompt | Loaded at the start of every session. This is how the skill knows brand voices, project conventions, and coaching philosophy. The single most important configuration file. |
| Markdown + YAML Frontmatter | N/A | Content storage format (brand profiles, hooks, samples) | Human-readable, Claude-native (Claude excels at reading/writing markdown), supports structured metadata via YAML frontmatter, diffable in git, and zero tooling required. |
| Filesystem directory structure | N/A | "Database" for all persistent content | Claude Code skills persist data via the local filesystem. No external databases allowed by constraint. Directories = tables, files = records, frontmatter = schema. |
| Git | Current | Version control for all content and configuration | Already initialized in the project. Tracks changes to brand profiles, hooks, and samples over time. Enables rollback and collaboration. |

### Supporting "Libraries" (File Format Patterns)

These are not npm packages. They are file format conventions used across the project.

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| YAML frontmatter on .md files | Structured metadata (tags, brand, platform, funnel stage) on content files | Every content file: hooks, samples, brand profiles. Frontmatter enables filtering and search by Claude. |
| Pure YAML (.yaml) files | Structured data without prose body | Brand profile configuration, platform specs, funnel stage definitions. When the data IS the metadata. |
| Plain markdown (.md) files | Long-form reference content | Course notes, writing frameworks, coaching principles. When the prose IS the content. |
| JSON files | Machine-structured data that needs exact parsing | Avoid for this project. YAML is more readable and Claude handles it natively. Only use if you need to interface with external tools. |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| Claude Code CLI | Primary development and usage environment | `claude` command. All interaction happens here. Skills, agents, and CLAUDE.md load automatically. |
| `--add-dir` flag | Mount the content directory into Claude Code sessions | If running Claude Code from a different working directory, `--add-dir /path/to/redhook/content` loads the skills and CLAUDE.md from this project. |
| `/context` command | Debug which skills and memory are loaded | Use to verify skills are discoverable and within the character budget (2% of context window, fallback 16K chars). |
| `/memory` command | Edit CLAUDE.md and auto-memory files | Quick access to modify project context, brand profiles, or conventions during a session. |
| Git + standard text editor | Edit content files outside Claude Code | Brand profiles, hooks, and samples are plain text. Edit with any editor, commit with git. |

## The Actual "Stack": How It All Fits Together

Since this is a Claude Code skill, the "stack" is really about **how files are organized** and **what Claude reads at session start**. Here is the complete architecture:

### 1. Skill Layer (`.claude/skills/`)

Skills define the slash commands and auto-invocable workflows. Each skill is a directory with SKILL.md plus optional supporting files.

```
.claude/skills/
  write/
    SKILL.md          -- /write command: drafts content for a brand + platform
    templates/
      linkedin.md     -- LinkedIn post template
      twitter.md      -- Twitter/X thread template
      newsletter.md   -- Newsletter template
      video-script.md -- Video script template
  hook/
    SKILL.md          -- /hook command: generates or retrieves hooks
  edit/
    SKILL.md          -- /edit command: critiques and improves drafts
  coach/
    SKILL.md          -- auto-invocable coaching knowledge (voice, frameworks)
```

Key SKILL.md frontmatter fields used:

```yaml
---
name: write
description: Draft content for a specific brand and platform. Use when the user wants to write a post, thread, newsletter, or video script.
argument-hint: [brand] [platform]
allowed-tools: Read, Write, Grep, Glob
---
```

- `name` becomes the `/write` slash command
- `description` enables auto-invocation when Claude detects writing intent
- `argument-hint` shows `[brand] [platform]` during autocomplete
- `allowed-tools` scopes what the skill can do
- `disable-model-invocation: true` should be used for `/edit` (user-triggered only, prevents Claude from self-editing unprompted)

### 2. Memory Layer (CLAUDE.md + rules)

```
CLAUDE.md              -- Project-level: loaded every session
.claude/
  CLAUDE.md            -- Alternative location (same effect)
  rules/
    voice-guide.md     -- Coaching philosophy and tone rules
    platform-rules.md  -- Platform-specific constraints (LinkedIn char limits, etc.)
```

CLAUDE.md should contain:
- Brief project description ("You are a content coach for 3 brands...")
- Brand names and quick identifiers
- The hook-first workflow convention
- File location conventions ("Brand profiles live in `brands/`, hooks in `hooks/`")
- Critical constraints ("Never generate content without loading the brand profile first")

Keep CLAUDE.md under 200 lines. Use `@path/to/file` imports for detailed brand profiles rather than inlining them.

### 3. Data Layer (Content Directory Structure)

This is the "database." All persistent content lives here as markdown/YAML files.

```
brands/
  agency/
    profile.yaml         -- Brand identity, voice, ICP, tone
    samples/
      sample-001.md      -- Writing sample with frontmatter
      sample-002.md
    best-posts/
      post-001.md        -- Top-performing posts with analysis
  personal/
    profile.yaml
    samples/
    best-posts/
  product/
    profile.yaml
    samples/
    best-posts/

hooks/
  templates/
    question-hooks.md    -- Fill-in-the-blank hook templates by type
    story-hooks.md
    stat-hooks.md
    contrarian-hooks.md
    curiosity-hooks.md
  proven/
    agency/
      hook-001.md        -- Proven hooks from actual posts
    personal/
      hook-001.md
    product/
      hook-001.md

frameworks/
  copywriting/
    pas.md               -- Problem-Agitate-Solution framework
    aida.md              -- Attention-Interest-Desire-Action
    bab.md               -- Before-After-Bridge
    four-ps.md           -- Promise-Picture-Proof-Push
  content-strategy/
    funnel-stages.md     -- TOFU/MOFU/BOFU definitions and tactics
    platform-playbooks/
      linkedin.md
      twitter.md
      newsletter.md
      video.md
  courses/
    [course-name]/
      notes.md           -- Raw notes from the course
      principles.md      -- Distilled principles
      reference.pdf      -- Original material (Claude can read PDFs)
```

### 4. File Format Standards

**Brand profile (YAML):**

```yaml
# brands/agency/profile.yaml
brand: Agency Name
tagline: "One-liner positioning"
voice:
  tone: [professional, authoritative, approachable]
  personality: "Brief description of how this brand sounds"
  dos:
    - "Use data and case studies"
    - "Address pain points directly"
  donts:
    - "Never use slang or casual abbreviations"
    - "Avoid first-person singular (use 'we')"
icp:
  role: "Marketing directors at B2B SaaS companies"
  pain_points:
    - "Content creation takes too long"
    - "Inconsistent brand voice across channels"
  goals:
    - "Scale content production"
    - "Build thought leadership"
platforms:
  primary: [linkedin, newsletter]
  secondary: [twitter]
funnel_focus: [tofu, mofu]
```

**Writing sample (Markdown + YAML frontmatter):**

```markdown
---
brand: agency
platform: linkedin
date: 2026-01-15
funnel_stage: tofu
performance: high
engagement_notes: "142 likes, 23 comments, 8 reposts. The question hook drove engagement."
hook_type: question
---

Here's the thing about content strategy nobody talks about:

[Full post text here]
```

**Hook template (Markdown + YAML frontmatter):**

```markdown
---
type: template
category: question
platforms: [linkedin, twitter]
funnel_stages: [tofu, mofu]
---

# Question Hooks

## The Uncomfortable Truth
"Here's what nobody tells you about [TOPIC]:"

## The Challenge
"What would happen if you [BOLD ACTION] for [TIME PERIOD]?"

## The Reframe
"Stop asking [COMMON QUESTION]. Start asking [BETTER QUESTION]."
```

**Proven hook (Markdown + YAML frontmatter):**

```markdown
---
brand: personal
source_post: best-posts/post-003.md
platform: linkedin
date: 2026-02-01
performance: high
hook_type: contrarian
---

"Everyone says you need a content calendar. I threw mine away 6 months ago."

## Why it worked
- Contrarian take on accepted wisdom
- Personal experience creates credibility
- Creates curiosity gap (what happened when you threw it away?)
```

## Installation

There is no installation step. This is a Claude Code skill, not a software package.

**Setup steps:**

```bash
# 1. Navigate to the project
cd /Users/drea/repos/redhook/content

# 2. Create the directory structure
mkdir -p .claude/skills/{write,hook,edit,coach}
mkdir -p .claude/rules
mkdir -p brands/{agency,personal,product}/{samples,best-posts}
mkdir -p hooks/{templates,proven/{agency,personal,product}}
mkdir -p frameworks/{copywriting,content-strategy/platform-playbooks,courses}

# 3. Create initial CLAUDE.md (project root)
# Then populate with project context

# 4. Create SKILL.md files for each skill
# /write, /hook, /edit, /coach

# 5. Launch Claude Code
claude

# Or from another directory:
claude --add-dir /Users/drea/repos/redhook/content
```

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| YAML frontmatter on .md files | JSON files for structured data | Only if you need to interface with external tools that require JSON. Claude reads both equally well, but YAML is more human-readable and standard for markdown frontmatter. |
| `.claude/skills/` directories | `.claude/commands/` single files | Never for this project. Commands are legacy (still supported but skills supersede them). Skills allow supporting files (templates, examples) which this project needs heavily. |
| YAML files for brand profiles | Markdown files for brand profiles | If brand profiles have significant prose explanation, markdown works. But brand profiles are primarily structured data (voice rules, ICP, platforms), so YAML is cleaner. |
| Flat file structure per brand | Single monolithic brand file | Never. Splitting samples, best-posts, and profile into separate files keeps context manageable. Claude only loads what it needs. |
| Separate `/hooks/templates/` and `/hooks/proven/` dirs | Single hooks directory | Never. Templates (fill-in-the-blank) and proven hooks (from real posts) serve different purposes and should be browsed separately. |
| Plain markdown for course notes | PDF-only storage | When you have raw course PDFs, keep them as reference, but always create a distilled `principles.md` alongside. Claude reads PDFs but markdown is faster to load and easier to excerpt. |
| Project-level skills (`.claude/skills/`) | Personal-level skills (`~/.claude/skills/`) | Only if you want these writing commands available across ALL projects. For a content-specific tool, project-level keeps the skill tied to the content library it references. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| SQLite or any database | Claude Code skills use filesystem for persistence. Databases add complexity with zero benefit here. Claude's Grep/Glob/Read tools ARE the query engine. | Directory structure + YAML frontmatter + markdown files |
| JSON for content files | Less readable than YAML, no prose support, harder to edit by hand. JSON is for APIs, not knowledge bases. | YAML frontmatter on markdown files |
| Complex templating engines (Handlebars, Jinja) | Over-engineering. Claude itself IS the templating engine. It reads templates and fills them in via its language capability. | Plain markdown templates with placeholder brackets like `[TOPIC]` |
| MCP servers for data storage | Unnecessary complexity. The content library is local files. MCP is for external service integration (Notion, Figma, databases). | Direct filesystem access via Claude's built-in Read/Write/Glob/Grep tools |
| Custom scripts for search/filter | Claude's Grep tool already does regex search across files. Glob finds files by pattern. Building custom search adds a maintenance burden. | Claude's built-in Grep (content search) and Glob (file pattern matching) tools |
| A web UI or dashboard | This is a CLI tool. The user works in Claude Code daily. Adding a UI is scope creep that contradicts the project constraint. | Claude Code's interactive terminal interface |
| Subagents for every command | Subagents run in forked context and lose conversation history. For a coaching workflow where back-and-forth matters, inline skills are better. | Inline skills (default context, no `context: fork`) for /write, /hook, /edit. Reserve subagents for isolated research tasks. |

## Stack Patterns by Variant

**If the personal and fractional CTO brands split in the future:**
- Create a new directory under `brands/fractional-cto/` with its own profile.yaml, samples/, and best-posts/
- Update `hooks/proven/` to add a `fractional-cto/` subdirectory
- Update CLAUDE.md to list the new brand
- No structural changes needed -- the directory-per-brand pattern already supports this

**If course material comes as PDFs:**
- Store the PDF in `frameworks/courses/[course-name]/reference.pdf`
- Create a `principles.md` alongside with distilled key takeaways
- Claude can read PDFs directly, but markdown loads faster and is more context-efficient
- Over time, the principles.md becomes the primary reference, PDF becomes archival

**If the hook database grows very large (100+ hooks):**
- Keep the directory-per-type structure (`question-hooks.md`, `story-hooks.md`)
- Each file can hold many hooks -- markdown is linear, Claude can Grep across them
- If a single file exceeds ~500 lines, split by sub-category
- Add an `index.md` in `hooks/` that summarizes what's available for quick browsing

**If you want Claude to auto-invoke coaching without a slash command:**
- Create a skill with `user-invocable: false` that contains coaching principles
- Claude loads it automatically when it detects writing/editing context
- Use this for background knowledge like "always suggest TOFU/MOFU/BOFU tagging"

## Version Compatibility

| Component | Compatible With | Notes |
|-----------|-----------------|-------|
| `.claude/skills/` (SKILL.md) | Claude Code current (2026) | Skills system is the current standard. Merged from older `.claude/commands/` system. Both still work, but skills are recommended. |
| YAML frontmatter in .md files | Any text editor, git, Claude Code | Universal format. No version concerns. |
| `$ARGUMENTS` substitution | Claude Code current | Supported in both skills and legacy commands. Use `$ARGUMENTS` for full text, `$0`, `$1` for positional args. |
| `!` backtick command injection | Claude Code current | Dynamic context injection. Runs shell commands before skill content reaches Claude. Use for injecting live data (e.g., `!`ls brands/`` to show available brands). |
| `@path/to/file` imports in CLAUDE.md | Claude Code current | Import external files into CLAUDE.md. First use in a project triggers an approval dialog. |
| `.claude/rules/*.md` | Claude Code current | Modular rules with optional `paths:` frontmatter for conditional loading. |
| Auto-memory (`~/.claude/projects/`) | Claude Code current | Claude automatically saves learnings. First 200 lines of MEMORY.md loaded per session. |

## Context Budget Considerations

Skill descriptions are loaded into context so Claude knows what is available. The budget is 2% of the context window (fallback: 16,000 characters). With 4 skills (write, hook, edit, coach), descriptions should be concise to stay within budget.

Recommendations:
- Keep each skill description under 200 characters
- Keep SKILL.md content under 500 lines (official guidance)
- Move detailed reference content to supporting files within the skill directory
- Use `@` imports in CLAUDE.md to reference brand profiles rather than inlining them
- Claude loads supporting files on demand, not at session start

## Sources

- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills) -- HIGH confidence. Official documentation on skill structure, frontmatter fields, supporting files, invocation control, and advanced patterns like dynamic context injection and subagent execution.
- [Claude Code Slash Commands Documentation](https://code.claude.com/docs/en/slash-commands) -- HIGH confidence. Official docs confirming commands are merged into skills, directory structure, and $ARGUMENTS substitution.
- [Claude Code Memory Documentation](https://code.claude.com/docs/en/memory) -- HIGH confidence. Official docs on CLAUDE.md hierarchy, auto-memory, rules, imports, and loading behavior.
- [Claude Code Subagents Documentation](https://code.claude.com/docs/en/sub-agents) -- HIGH confidence. Official docs on agent configuration, preloading skills, persistent memory, and execution patterns.
- [Claude Code Best Practices](https://code.claude.com/docs/en/best-practices) -- HIGH confidence. Official guidance on CLAUDE.md length, progressive disclosure, context management, and common failure patterns.
- [Claude Code Showcase Repository](https://github.com/ChrisWiles/claude-code-showcase) -- MEDIUM confidence. Community example showing real-world skill/agent/command organization patterns.
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) -- MEDIUM confidence. Curated list of community skills and commands, including content writing examples.
- [YAML Frontmatter Best Practices](https://www.markdownlang.com/advanced/frontmatter.html) -- MEDIUM confidence. Standard YAML frontmatter conventions for markdown files.
- [Categorizing Markdown for Knowledge Bases](https://dev.to/hexshift/categorizing-markdown-files-for-a-scalable-knowledge-base-2g4m) -- LOW confidence. Community patterns for filesystem-based knowledge organization.

---
*Stack research for: Claude Code content coaching skill with filesystem persistence*
*Researched: 2026-02-26*
