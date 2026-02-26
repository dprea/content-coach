# Phase 1: Foundation - Research

**Researched:** 2026-02-26
**Domain:** Claude Code skill architecture -- project skeleton, CLAUDE.md routing, brand profiles, filesystem schema
**Confidence:** HIGH

## Summary

Phase 1 is the most consequential phase in the entire project. Every subsequent phase depends on the directory structure, CLAUDE.md routing layer, and brand profile format established here. Three of the five critical pitfalls identified in project-level research (context saturation, CLAUDE.md bloat, filesystem schema lock-in) must be addressed in this phase. Getting this wrong means painful retrofits later.

The "stack" for this phase is entirely Claude Code's skill system plus filesystem conventions. There are no npm packages, no build tools, no external dependencies. The deliverables are: a directory tree, a CLAUDE.md file under 100 lines, a manifest documenting the schema, and three brand profile files. The primary technology decisions are about file organization and naming conventions, not code.

A critical finding from this research: **the `draft:` prefix convention for skill names is not valid**. The official Claude Code skill naming rules allow only lowercase letters, numbers, and hyphens (max 64 characters). Colons are reserved for plugin namespacing (`plugin-name:skill-name`). The skills must be named `draft-write`, `draft-hook`, `draft-edit`, `draft-idea` using hyphens. The `/draft-write` slash command invocation still reads clearly and maintains the `draft-` grouping prefix.

**Primary recommendation:** Build the directory structure, CLAUDE.md, and brand profiles as pure filesystem artifacts following Claude Code's official patterns. Use markdown + YAML frontmatter for all content files. Keep CLAUDE.md under 100 lines with `@path` imports for anything that needs to be referenced. Design for the fourth-brand test from day one.

## Standard Stack

This is a Claude Code skill project, not a software project. There are no packages to install.

### Core

| Technology | Version | Purpose | Why Standard |
|------------|---------|---------|--------------|
| Claude Code Skills (`.claude/skills/`) | Current (2026) | Skill definitions via SKILL.md + supporting files | Official skill system; auto-discovery, frontmatter config, progressive disclosure. Supersedes `.claude/commands/`. |
| CLAUDE.md | Current | Project-level persistent context loaded every session | The single file that makes Claude "know" this is a content coaching project. Under 100 lines per official guidance. |
| Markdown + YAML frontmatter | N/A | Content storage format for brand profiles, hooks, samples | Human-readable, Claude-native, git-diffable, zero tooling. YAML frontmatter provides structured metadata for filtering/search. |
| `.claude/rules/*.md` | Current | Modular, conditionally-loaded project rules | Rules can be scoped to file paths via `paths:` frontmatter. Loaded automatically alongside CLAUDE.md. |
| Git | Current | Version control for all content and configuration | Already initialized in the project. |

### Supporting

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| `@path/to/file` imports in CLAUDE.md | Reference external files without inlining them | When CLAUDE.md needs to point to brand profiles or schema docs without bloating. First use triggers approval dialog. Max 5 levels of recursive imports. |
| `$ARGUMENTS` substitution in SKILL.md | Dynamic values passed to skills at invocation | Every skill that takes brand name or platform as input. `$ARGUMENTS[0]` for first arg, `$1` shorthand also works. |
| `!`command`` dynamic context injection | Run shell commands before skill content is sent to Claude | Injecting list of available brands, current date, or file listings into skill prompts. |

### Alternatives Considered

| Recommended | Alternative | Tradeoff |
|-------------|-------------|----------|
| Markdown + YAML frontmatter for brand profiles | Pure YAML files (.yaml) for brand profiles | YAML is cleaner for structured-only data, but brand profiles have prose (golden sentences, voice descriptions). Markdown + frontmatter handles both structured metadata and prose naturally. |
| `.claude/rules/` for global behavior rules | Putting all rules in CLAUDE.md | Rules directory supports conditional loading via `paths:` frontmatter and keeps CLAUDE.md lean. Use rules for topic-specific guidelines (voice rules, platform constraints). |
| Project-level skills (`.claude/skills/`) | Personal-level skills (`~/.claude/skills/`) | Project-level keeps skills tied to the content directory they reference. Personal-level would make them available everywhere but break the file path references. |

**Installation:**
```bash
# No packages to install. Create directory structure only.
# See Architecture Patterns section for the full mkdir command.
```

## Architecture Patterns

### Recommended Project Structure

```
redhook/content/
|
+-- CLAUDE.md                          # Root prompt: coaching persona + routing (<100 lines)
+-- .claude/
|   +-- skills/
|   |   +-- draft-write/
|   |   |   +-- SKILL.md               # Content creation workflow (Phase 4)
|   |   +-- draft-hook/
|   |   |   +-- SKILL.md               # Hook browsing + generation (Phase 6)
|   |   +-- draft-edit/
|   |   |   +-- SKILL.md               # Draft critique + revision (Phase 5)
|   |   +-- draft-idea/
|   |       +-- SKILL.md               # Ideation + writer's block (Phase 8)
|   |
|   +-- rules/
|       +-- voice-guide.md             # Global voice/coaching behavior rules
|
+-- content/
|   +-- manifest.md                    # Schema documentation: what goes where, file format specs
|   +-- brands/
|   |   +-- agency/
|   |   |   +-- profile.md             # Voice, ICP, tone, golden sentences, platform prefs
|   |   |   +-- samples/               # Writing samples (Phase 2)
|   |   |   +-- best-posts/            # Best-performing posts (Phase 2)
|   |   +-- personal/
|   |   |   +-- profile.md
|   |   |   +-- samples/
|   |   |   +-- best-posts/
|   |   +-- freelance-dev/
|   |       +-- profile.md
|   |       +-- samples/
|   |       +-- best-posts/
|   |
|   +-- hooks/                         # (Phase 3 - create directory only in Phase 1)
|   |   +-- templates/
|   |   +-- proven/
|   |
|   +-- frameworks/                    # (Phase 7 - create directory only in Phase 1)
|
+-- .planning/                         # GSD project planning (not part of skill)
```

**Key structural decisions:**

1. **Skills use `draft-` prefix, not `draft:`**. The name field in SKILL.md frontmatter allows only lowercase letters, numbers, and hyphens. Colons are reserved for plugin namespacing. All skills are named `draft-write`, `draft-hook`, `draft-edit`, `draft-idea`. This creates `/draft-write`, `/draft-hook` etc. as slash commands.

2. **Brand directories are isolated siblings**. Each brand gets its own directory under `content/brands/`. No shared files between brands at the brand level. This is the primary defense against voice cross-contamination and the key enabler for the "fourth brand test" (adding a new brand requires only a new directory).

3. **Manifest file at `content/manifest.md`**. Documents the schema: what files go where, what frontmatter fields are required, what the directory structure means. Skills reference the manifest for path construction rather than hardcoding paths.

4. **Skill directories created in Phase 1 but SKILL.md files populated in later phases**. Phase 1 creates the skeleton; future phases fill in the skill content. This establishes the directory convention early.

5. **`content/hooks/` and `content/frameworks/` created as empty directories**. Establishes the full structure from day one so the manifest is complete and accurate, even though these populate in later phases.

### Pattern 1: CLAUDE.md as Lightweight Router

**What:** CLAUDE.md contains only the coaching persona, brand list, file location conventions, and skill routing hints. All domain knowledge lives in skills and content files.
**When to use:** Always -- this is the foundational pattern for the entire project.

**Example:**
```markdown
# Redhook Content Coach

You are a content coach for three brands. You know their voices, frameworks,
and best-performing content. Every writing session starts with full context.

## Brands

Available brands (each has a profile at content/brands/{name}/profile.md):
- agency -- [one-line description]
- personal -- [one-line description]
- freelance-dev -- [one-line description]

## Skills

- /draft-write [brand] [platform] -- Write content for a brand and platform
- /draft-hook [brand] -- Browse, search, or generate hooks
- /draft-edit -- Critique and improve a draft
- /draft-idea [brand] -- Generate content ideas

## Rules

- Always load the target brand's profile before generating content
- Never mix brand voices in a single response
- Start every writing session with hook selection (hook-first workflow)
- Content files use markdown with YAML frontmatter

## File Structure

- Brand profiles: content/brands/{name}/profile.md
- Writing samples: content/brands/{name}/samples/
- Best posts: content/brands/{name}/best-posts/
- Hook templates: content/hooks/templates/
- Proven hooks: content/hooks/proven/
- Schema docs: content/manifest.md
```

This example is approximately 30 lines of actual content. The real CLAUDE.md should stay under 100 lines including whitespace and formatting.

### Pattern 2: Brand Profile as Single Source of Truth

**What:** Each brand's `profile.md` contains all voice, ICP, tone, and positioning data for that brand. Skills read this file before generating any brand-specific content.
**When to use:** Every brand-specific interaction.

**Example brand profile structure:**
```markdown
---
brand: agency
tagline: "One-liner positioning statement"
platforms:
  primary: [linkedin, newsletter]
  secondary: [twitter]
---

# Agency Brand Profile

## Voice

**Tone:** Professional, authoritative, approachable
**Personality:** [Brief description of how this brand sounds]

### Dos
- Use data and case studies
- Address pain points directly
- Use "we" (first-person plural)

### Don'ts
- Never use slang or casual abbreviations
- Avoid first-person singular ("I")
- No buzzword salads

## Golden Sentences

These 3-5 sentences exemplify the brand voice. Use them as voice anchors:

1. "[Sentence that perfectly captures the agency voice]"
2. "[Another exemplary sentence]"
3. "[Third voice anchor]"

## ICP (Ideal Customer Profile)

**Role:** [Target audience role]
**Pain points:**
- [Pain point 1]
- [Pain point 2]

**Goals:**
- [Goal 1]
- [Goal 2]

## Platform Preferences

### LinkedIn
- Post style: [description]
- Typical length: [range]
- Content themes: [themes]

### Newsletter
- Style: [description]
- Typical length: [range]
```

### Pattern 3: Manifest as Schema Documentation

**What:** `content/manifest.md` documents the complete filesystem schema -- what directories exist, what files they contain, what frontmatter fields are required, and how to add new content.
**When to use:** Skills reference the manifest to understand file locations and content format. Humans reference it when adding content manually.

**Example:**
```markdown
---
version: 1
last_updated: 2026-02-26
---

# Content Schema

## Directory Structure

| Path | Purpose | Contains |
|------|---------|----------|
| content/brands/{name}/ | Brand identity and content | profile.md, samples/, best-posts/ |
| content/hooks/templates/ | Fill-in-the-blank hook formulas | One .md file per hook category |
| content/hooks/proven/ | User's own proven hooks by brand | One .md file per brand |
| content/frameworks/ | Copywriting formulas, playbooks | Reference .md files |

## Brand Profile Schema

File: `content/brands/{name}/profile.md`

Required frontmatter:
- brand: string (matches directory name)
- tagline: string
- platforms.primary: array of strings
- platforms.secondary: array of strings (optional)

Required sections:
- Voice (tone, personality, dos, don'ts)
- Golden Sentences (3-5 exemplary sentences)
- ICP (role, pain points, goals)
- Platform Preferences

## Adding a New Brand

1. Create directory: content/brands/{brand-name}/
2. Create profile.md following the schema above
3. Create empty subdirectories: samples/, best-posts/
4. Update CLAUDE.md brand list with one-line description
5. No skill files need editing

## Writing Sample Schema

File: `content/brands/{name}/samples/{slug}.md`

Required frontmatter:
- brand: string
- platform: string (linkedin, twitter, newsletter)
- date: YYYY-MM-DD
- funnel_stage: string (tofu, mofu, bofu)

Body: Full post text
```

### Anti-Patterns to Avoid

- **Monolithic CLAUDE.md:** Never put brand profiles, hook templates, or frameworks in CLAUDE.md. It loads every session. Keep it under 100 lines.
- **Hardcoded brand logic in skills:** Skills must never contain `if agency then X, if personal then Y`. Skills read `profile.md` dynamically from `content/brands/$ARGUMENTS[0]/profile.md`.
- **Shared brand files:** Never store multiple brands in a single file. Each brand is an isolated directory. This is the primary defense against voice cross-contamination.
- **Deeply nested file references:** SKILL.md should directly reference content files. No intermediate index files that reference other files that reference the actual content. Claude may partially read deeply nested references (using `head -100`), missing critical content.
- **Using `@path` imports for large files in CLAUDE.md:** Each `@` import embeds the entire file into every session's context. Only import small, critical files. Brand profiles should be loaded by skills on demand, not imported into CLAUDE.md.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| File search / content queries | Custom search scripts, index files | Claude's built-in Grep, Glob, and Read tools | Claude's native tools are the "query engine" for the filesystem database. Grep does regex search across files; Glob finds files by pattern. No custom tooling needed. |
| Brand profile parsing | Custom YAML parser or structured extraction | Claude's native markdown/YAML reading ability | Claude reads markdown + YAML frontmatter natively. No parsing library needed. |
| Skill routing / command dispatch | Custom routing logic in CLAUDE.md | Claude Code's native skill discovery + description-based matching | Claude uses skill descriptions for automatic routing. The description field IS the router. |
| Schema validation | Custom validation scripts | The manifest file + human review | For a single-user content tool, the manifest documents the schema; validation is done by review, not automation. |
| Template rendering / variable substitution | Handlebars, Jinja, or custom templating | Claude's language capability + `$ARGUMENTS` substitution | Claude IS the templating engine. It reads templates and fills them in. `$ARGUMENTS` handles dynamic values in skill content. |
| Session state management | Custom state files or environment variables | Claude Code's auto-memory + skill re-loading | Skills are designed to be stateless. Each invocation re-loads the needed brand context. Auto-memory handles session-to-session learnings. |

**Key insight:** This is a Claude Code skill, not a software project. The "database" is the filesystem. The "query engine" is Claude's Grep/Glob/Read tools. The "router" is skill descriptions. The "templating engine" is Claude itself. Building custom tools for any of these would be over-engineering.

## Common Pitfalls

### Pitfall 1: Skill Name Validation Failure

**What goes wrong:** Using `draft:write` as a skill name causes validation failure. The colon is not allowed in skill names.
**Why it happens:** The project's prior decisions specified `draft:` as the skill prefix. Colons are reserved for plugin namespacing (`plugin-name:skill-name`). The `name` field in SKILL.md frontmatter allows only lowercase letters, numbers, and hyphens (max 64 characters).
**How to avoid:** Use `draft-write`, `draft-hook`, `draft-edit`, `draft-idea` as skill names. The hyphen achieves the same grouping effect. Slash commands become `/draft-write`, `/draft-hook`, etc.
**Warning signs:** Skill fails to register, does not appear in `/` autocomplete, or is not discoverable by Claude.

### Pitfall 2: CLAUDE.md Exceeding 100-Line Budget

**What goes wrong:** CLAUDE.md grows beyond the target during Phase 1 because brand descriptions, file structure documentation, and skill routing all feel like they "belong" in the root prompt.
**Why it happens:** The natural instinct is to front-load everything Claude needs. But CLAUDE.md loads every session, and official docs warn that instruction-following quality degrades uniformly as CLAUDE.md grows. Claude's system prompt already uses ~50 instruction slots.
**How to avoid:** Strict line budget. Brand profiles live in `content/brands/`. Schema documentation lives in `content/manifest.md`. Skill details live in SKILL.md. CLAUDE.md contains ONLY: persona, brand list (one line each), skill list with argument hints, critical behavioral rules, and file location conventions.
**Warning signs:** CLAUDE.md exceeds 80 lines of actual content. Claude starts ignoring instructions that are clearly documented.

### Pitfall 3: Filesystem Schema Lock-in

**What goes wrong:** The initial directory structure becomes impossible to change once subsequent phases populate it with content. Every skill references hardcoded paths.
**Why it happens:** Claude Code skills use the local filesystem for persistence with no migration framework. Path references are spread across CLAUDE.md, SKILL.md files, and the manifest.
**How to avoid:** Design the directory structure with the known future in mind (personal/CTO brand split). Use the manifest as an indirection layer -- skills reference logical concepts ("brand profile for X") and construct paths from the manifest pattern, not from hardcoded absolute paths. Use a consistent path pattern: `content/brands/{brand-name}/profile.md`.
**Warning signs:** Adding a fourth brand requires editing more than CLAUDE.md's brand list and creating a new directory.

### Pitfall 4: Brand Profile Missing Key Sections

**What goes wrong:** Brand profiles are created with voice and ICP but missing golden sentences, anti-voice definitions, or platform preferences. Later phases discover the profiles are incomplete for their needs.
**Why it happens:** Golden sentences and anti-voice ("what this brand does NOT sound like") are easy to skip because they require creative work. Platform preferences feel like "Phase 4 concerns."
**How to avoid:** The manifest defines required sections for brand profiles. Phase 1 validation checks that all three profiles have: voice (tone, dos, don'ts), golden sentences (3-5), ICP (role, pain points, goals), and platform preferences. Anti-voice is recommended but not blocking.
**Warning signs:** Skills in Phase 4+ produce generic-sounding content despite loading the brand profile. Voice cross-contamination between brands with similar tones.

### Pitfall 5: @path Import Overuse in CLAUDE.md

**What goes wrong:** CLAUDE.md uses `@content/brands/agency/profile.md` imports to "helpfully" load brand profiles. This embeds all three full profiles into every session's context, consuming thousands of tokens on every interaction.
**Why it happens:** `@path` imports are convenient and it feels helpful to pre-load brand context. But each import embeds the entire file into every session.
**How to avoid:** CLAUDE.md should NOT import brand profiles. Skills load brand profiles on demand when invoked. CLAUDE.md references brands by name only (one line per brand). The `@path` syntax should only be used for small, critical files like a brief voice-guide rule file.
**Warning signs:** Running `/context` shows high token usage at session start. Auto-compaction triggers early in sessions.

## Code Examples

### Creating the Directory Structure

```bash
# Run from project root: /Users/drea/repos/redhook/content/
# Create skill directories (SKILL.md files added in later phases)
mkdir -p .claude/skills/draft-write
mkdir -p .claude/skills/draft-hook
mkdir -p .claude/skills/draft-edit
mkdir -p .claude/skills/draft-idea
mkdir -p .claude/rules

# Create content directories
mkdir -p content/brands/agency/{samples,best-posts}
mkdir -p content/brands/personal/{samples,best-posts}
mkdir -p content/brands/freelance-dev/{samples,best-posts}
mkdir -p content/hooks/{templates,proven}
mkdir -p content/frameworks
```

### SKILL.md Frontmatter for draft-write (Skeleton)

```yaml
---
name: draft-write
description: Write content for a specific brand and platform. Use when the user wants to create a new post, thread, newsletter, or video script.
argument-hint: [brand] [platform]
allowed-tools: Read, Write, Grep, Glob
---

# Content Writing Workflow

(Full instructions added in Phase 4)

## Step 1: Load brand context

Read the brand profile:
- content/brands/$ARGUMENTS[0]/profile.md
```

This skeleton establishes the naming convention and argument pattern. Phase 4 fills in the full workflow.

### YAML Frontmatter for Brand Profile

```yaml
---
brand: agency
tagline: "One-liner positioning"
platforms:
  primary:
    - linkedin
    - newsletter
  secondary:
    - twitter
---
```

### Path-Scoped Rule File Example

```markdown
# .claude/rules/voice-guide.md
# (No paths: frontmatter -- loads unconditionally)

## Voice Rules

- Always load the target brand's profile.md before generating content
- Never blend voice attributes from different brands
- Use the brand's golden sentences as voice anchors
- If brand voice sounds generic, check that the profile was loaded
- One brand per writing session; suggest /clear between brand switches
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| `.claude/commands/review.md` (single file) | `.claude/skills/review/SKILL.md` (directory with supporting files) | 2026 (skills merge) | Skills support supporting files, frontmatter config, auto-invocation. Commands still work but skills are recommended. |
| Putting everything in CLAUDE.md | CLAUDE.md as lightweight router + skills for domain knowledge | 2026 best practices | Official guidance is explicit: bloated CLAUDE.md causes instruction amnesia. ~150-200 instruction budget total, system prompt uses ~50. |
| No skill description budget | 2% of context window (fallback 16K chars) for skill descriptions | Current | Skills with long descriptions can be excluded from context. Keep descriptions concise (1-2 sentences). |
| Manual slash command invocation only | Auto-invocation based on skill description matching | Current | Claude uses skill descriptions for LLM-based routing. Write descriptions that include trigger words and use cases. |

**Deprecated/outdated:**
- `.claude/commands/` directory: Still works but superseded by `.claude/skills/`. Skills take precedence if both exist with the same name.
- `name` field in SKILL.md: Optional (defaults to directory name). But recommended to include explicitly for clarity.

## Open Questions

1. **Skill name prefix convention with hyphens**
   - What we know: The `draft:` prefix is not valid (colons not allowed). `draft-` with hyphens is the correct pattern.
   - What's unclear: Whether the user wants to update the naming convention project-wide or find an alternative grouping mechanism.
   - Recommendation: Use `draft-write`, `draft-hook`, `draft-edit`, `draft-idea` as the skill names. Update all project documentation to reflect hyphens instead of colons. The grouping effect is preserved.

2. **Brand profile content for three brands**
   - What we know: Three brands exist (agency, personal/fractional CTO, freelance dev product). The profile schema is well-defined.
   - What's unclear: The actual content for each brand (voice attributes, golden sentences, ICP details) requires user input. The planner cannot generate this content -- it must come from the user.
   - Recommendation: Phase 1 plans should create profile files with the correct structure and placeholder content, then mark a task for the user to fill in actual brand-specific content.

3. **Personal/fractional CTO brand split timeline**
   - What we know: These may split into two brands in the future. The directory structure already accommodates this (just add a new directory).
   - What's unclear: Whether to create a single `personal/` directory now or preemptively create both `personal/` and `fractional-cto/`.
   - Recommendation: Create only `personal/` now. The manifest and fourth-brand test ensure adding `fractional-cto/` later requires only a new directory and CLAUDE.md update. Do not preemptively split.

4. **Placeholder SKILL.md files in Phase 1**
   - What we know: Skills directories are created in Phase 1 but populated in later phases (4, 5, 6, 8).
   - What's unclear: Whether to create empty directories, skeleton SKILL.md files with just frontmatter, or nothing.
   - Recommendation: Create skeleton SKILL.md files with name, description, and argument-hint in frontmatter plus a brief comment that full instructions come in a later phase. This establishes the naming convention early and lets users see available skills via `/` autocomplete even before they are functional.

## Sources

### Primary (HIGH confidence)
- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills) -- Verified via WebFetch 2026-02-26. Skill naming rules (lowercase, numbers, hyphens only, max 64 chars), frontmatter fields, progressive disclosure, `$ARGUMENTS` substitution, `!`command`` dynamic injection, `context: fork`, supporting files, skill budget (2% context window / 16K chars fallback).
- [Claude Code Memory Documentation](https://code.claude.com/docs/en/memory) -- Verified via WebFetch 2026-02-26. CLAUDE.md hierarchy, `@path` imports (max 5 levels recursive), `.claude/rules/` with conditional `paths:` frontmatter, auto-memory behavior, first-use approval dialog for imports.
- [Anthropic Skill Authoring Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) -- Verified via WebFetch 2026-02-26. SKILL.md body under 500 lines, progressive disclosure patterns, naming conventions (gerund or action-oriented, hyphens), description field as primary routing signal, one-level-deep file references.
- [Claude Code Best Practices](https://code.claude.com/docs/en/best-practices) -- Referenced in project research. CLAUDE.md sizing (~150-200 instruction budget, system prompt uses ~50), instruction-following degradation with bloat.

### Secondary (MEDIUM confidence)
- [Project-Level Research: ARCHITECTURE.md](/.planning/research/ARCHITECTURE.md) -- Verified architecture patterns, brand context injection, progressive disclosure, anti-patterns.
- [Project-Level Research: STACK.md](/.planning/research/STACK.md) -- Verified stack recommendations, file format standards, development tools.
- [Project-Level Research: PITFALLS.md](/.planning/research/PITFALLS.md) -- Verified critical pitfalls, phase mapping, recovery strategies.
- [Plugin Skill Namespacing](https://code.claude.com/docs/en/skills) -- Confirmed colons are reserved for plugin namespacing (`plugin-name:skill-name`), not available for regular skill names.

### Tertiary (LOW confidence)
- Community blog posts on CLAUDE.md optimization referenced in project research SUMMARY.md -- patterns are consistent with official docs but are individual accounts.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- All based on official Claude Code documentation, verified via WebFetch
- Architecture: HIGH -- Patterns directly from official skill authoring best practices and project-level research verified against official docs
- Pitfalls: HIGH -- Naming constraint verified directly against official docs; CLAUDE.md bloat and schema lock-in confirmed by official best practices
- Brand profile format: MEDIUM -- Schema pattern is well-established (markdown + YAML frontmatter) but actual profile content requires user input

**Research date:** 2026-02-26
**Valid until:** 2026-03-26 (30 days -- Claude Code skill system is stable; no major changes expected)
