# Phase 2: Content Library - Research

**Researched:** 2026-02-26
**Domain:** Claude Code plugin skill authoring -- content ingestion workflows for writing samples and best-performing posts, slug generation, file writing with YAML frontmatter, Glob-based content discovery
**Confidence:** HIGH

## Summary

Phase 2 bridges the gap between empty brand directories (created in Phase 1) and a populated content library that downstream skills can reference for voice calibration and quality benchmarking. The directories (`content/brands/{name}/samples/` and `content/brands/{name}/best-posts/`) already exist with .gitkeep files. The schemas for writing samples and best-performing posts are already documented in `content/manifest.md`. What's missing is the mechanism for getting content INTO these directories and the ability for skills to discover and use what's there.

This phase is structurally identical to Phase 1.1 (Brand Management): pure SKILL.md files that instruct Claude to perform filesystem operations using built-in tools. No external libraries, no build tools, no scripts. The primary design questions are: (1) how should the content ingestion skills be structured (one skill per content type vs. a unified content management skill), (2) what slug generation strategy to use for filenames, and (3) how should downstream skills locate and read samples/best-posts at runtime.

A key finding from analyzing the existing codebase: the manifest already defines both schemas completely, the `new-brand` skill already creates the subdirectories, and CLAUDE.md already lists the file paths in the File Structure table. Phase 2 does NOT need to update CLAUDE.md or the manifest -- it needs to create ingestion skills and verify that the existing skill stubs can reference the content library via established Glob patterns. Success criteria #3 ("Skills can locate and read samples/best-posts for any brand using a consistent file path pattern") is already partially satisfied by the path patterns documented in the manifest -- Phase 2 must verify and demonstrate this works end-to-end.

**Primary recommendation:** Create two new skills (`/draft:add-sample` and `/draft:add-best-post`) following the established plugin skill pattern. Each skill collects content from the user, generates a slug-based filename, writes a properly-formatted markdown file with YAML frontmatter, and confirms the file was saved. Update CLAUDE.md's skill table with the two new commands. Verify that existing skill stubs (write, edit, hook, idea) can locate content library files via Glob patterns.

## Standard Stack

This is a Claude Code plugin skill project. There are no packages to install.

### Core

| Technology | Version | Purpose | Why Standard |
|------------|---------|---------|--------------|
| Claude Code Plugin Skills | Current (2026) | SKILL.md files at `.claude/plugins/draft/skills/{name}/SKILL.md` | Established in Phase 1 and 1.1. Plugin gives `/draft:X` colon-namespaced commands. |
| Claude Built-in Tools (Read, Write, Bash, Glob, Grep) | Current | Filesystem CRUD for creating sample/best-post files | Skills declare `allowed-tools` in frontmatter. Write tool creates new content files. |
| Markdown + YAML Frontmatter | N/A | Content storage format for samples and best-posts | Established in Phase 1. Schemas documented in `content/manifest.md`. |
| `$ARGUMENTS` substitution | Current | Pass brand name to skills | Established pattern: `$ARGUMENTS[0]` for brand name. |

### Supporting

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| Glob `content/brands/{name}/samples/*.md` | Discover writing samples for a brand | When loading voice calibration material in writing/editing skills |
| Glob `content/brands/{name}/best-posts/*.md` | Discover best-performing posts for a brand | When loading quality benchmarks in writing/editing skills |
| Slug generation from topic + date | Create human-readable filenames | Every content file needs a unique, descriptive filename |
| `[PLACEHOLDER: ...]` markers | NOT used in this phase | Samples and best-posts contain real content, never placeholders |

### Alternatives Considered

| Recommended | Alternative | Tradeoff |
|-------------|-------------|----------|
| Two separate skills (add-sample, add-best-post) | Single unified skill (add-content [type] [brand]) | Separate skills have clearer descriptions for auto-invocation routing and simpler step-by-step instructions. A unified skill would need branching logic for two different schemas (samples lack the metrics_note and "Why It Worked" section that best-posts require). |
| Slug-based filenames (`shipping-faster-2026-02-26.md`) | Sequential numbering (`post-001.md`) | Slugs are human-readable and self-describing in file listings. Sequential numbering requires tracking a counter and produces meaningless filenames. The topic field in frontmatter makes slug derivation natural. |
| User pastes content directly in conversation | User provides a file path to import | Pasting is simpler and works for the common case (copying from social media or a doc). File path import could be a future enhancement but adds complexity (path validation, file format detection). |
| Content pasted in conversation body | Content stored as a separate supporting file referenced from a metadata file | Direct markdown file with frontmatter + body is the established pattern (matches manifest schema). Splitting metadata from content adds complexity with no benefit for this use case. |

**Installation:**
```bash
# No packages to install. Create SKILL.md files only.
mkdir -p .claude/plugins/draft/skills/add-sample
mkdir -p .claude/plugins/draft/skills/add-best-post
```

## Architecture Patterns

### New Skill File Locations

```
.claude/plugins/draft/
├── .claude-plugin/
│   └── plugin.json              # Already exists
└── skills/
    ├── write/SKILL.md           # Already exists (Phase 4 stub)
    ├── edit/SKILL.md            # Already exists (Phase 5 stub)
    ├── hook/SKILL.md            # Already exists (Phase 6 stub)
    ├── idea/SKILL.md            # Already exists (Phase 8 stub)
    ├── new-brand/SKILL.md       # Already exists (Phase 1.1)
    ├── edit-brand/SKILL.md      # Already exists (Phase 1.1)
    ├── list-brands/SKILL.md     # Already exists (Phase 1.1)
    ├── add-sample/SKILL.md      # NEW -- Phase 2
    └── add-best-post/SKILL.md   # NEW -- Phase 2
```

Skill names become `/draft:add-sample` and `/draft:add-best-post` via plugin namespacing.

### Pattern 1: Content Ingestion Workflow

**What:** User pastes content, skill collects metadata (brand, platform, date, topic), generates a slug filename, writes a markdown file with YAML frontmatter, and confirms the save.
**When to use:** Both add-sample and add-best-post skills follow this pattern.
**Confidence:** HIGH -- follows the same Write-tool pattern used by new-brand for profile creation.

**Workflow:**
```
1. Resolve brand (from $ARGUMENTS[0] or ask user)
2. Verify brand exists (Glob content/brands/{name}/profile.md)
3. Collect content -- user pastes the full post text
4. Collect metadata:
   - platform (linkedin/twitter/newsletter)
   - date (YYYY-MM-DD, default to today)
   - topic (brief topic descriptor, used for slug)
   - [best-post only] metrics_note (why it's "best-performing")
5. Generate slug from topic (lowercase, hyphens, no special chars)
6. Write file to content/brands/{name}/samples/{slug}.md (or best-posts/)
7. Confirm save with file path and metadata summary
```

### Pattern 2: Slug Generation from Topic

**What:** Convert a topic string into a filesystem-safe slug for the filename.
**When to use:** Every time a sample or best-post is saved.
**Confidence:** HIGH -- standard text normalization that Claude handles natively.

**Rules:**
1. Convert to lowercase
2. Replace spaces with hyphens
3. Strip characters that are not lowercase letters, numbers, or hyphens
4. Truncate to 50 characters (at word boundary)
5. If the resulting slug already exists as a file, append `-2`, `-3`, etc.

**Example:**
```
Topic: "Why We Stopped Using Kubernetes for Small Projects"
Slug: "why-we-stopped-using-kubernetes-for-small"
File: content/brands/agency/samples/why-we-stopped-using-kubernetes-for-small.md
```

### Pattern 3: Content Library Discovery via Glob

**What:** Downstream skills use Glob to find samples and best-posts for voice calibration and quality benchmarking.
**When to use:** In the write, edit, hook, and idea skills (Phases 4-8).
**Confidence:** HIGH -- Glob is a built-in tool, and the path pattern is already documented in the manifest.

**Discovery patterns:**
```
# Find all samples for a brand
Glob: content/brands/{brand}/samples/*.md

# Find all best-posts for a brand
Glob: content/brands/{brand}/best-posts/*.md

# Find samples for a specific platform
Grep: platform: linkedin
Path: content/brands/{brand}/samples/

# Count samples per brand (for list-brands enhancement)
Glob: content/brands/*/samples/*.md
```

**Important:** The .gitkeep files will also match `*.md` glob if they were `.md` files, but they are named `.gitkeep` so they will NOT appear in Glob results for `*.md`. No filtering needed.

### Pattern 4: Best-Post Annotation Structure

**What:** Best-performing posts include a "Why It Worked" annotation section that explains what made the post successful. This is the key differentiator from regular writing samples.
**When to use:** add-best-post skill only.
**Confidence:** HIGH -- schema is defined in manifest.md.

**Structure:**
```markdown
---
brand: agency
platform: linkedin
date: 2026-01-15
topic: Developer productivity metrics
metrics_note: "3x average engagement, 50+ comments"
---

## Why It Worked

- **Hook:** Opened with a contrarian take that challenged conventional wisdom
- **Structure:** Used numbered list format that LinkedIn algorithm favors
- **Timing:** Posted Tuesday morning when dev audience is most active
- **CTA:** Asked a specific question that drove comment engagement

---

[Full post text here, exactly as published]
```

The "Why It Worked" section is freeform text. The skill should guide the user with prompts like "What made this post perform better than average?" and suggest annotation categories (hook quality, structure, timing, topic resonance, CTA effectiveness) but let the user write the actual annotation.

### Pattern 5: CLAUDE.md Skill Table Update

**What:** Add two new rows to CLAUDE.md's skill table for the new content library skills.
**When to use:** One-time update as part of Phase 2.
**Confidence:** HIGH -- identical pattern to Phase 1.1's CLAUDE.md update.

**New rows:**
```markdown
| /draft:add-sample | [brand] | Add a writing sample to a brand's voice library |
| /draft:add-best-post | [brand] | Add a best-performing post with annotations |
```

### Anti-Patterns to Avoid

- **Auto-generating content for samples or best-posts:** These are REAL content from the user's actual published work. The skill must never fabricate or "improve" the content. It saves exactly what the user pastes.
- **Requiring all metadata upfront:** Collect the post content first (the most valuable part), then ask for metadata. If the user forgets the exact date, accept an approximate date or "unknown".
- **Overcomplicating slug generation:** Claude can normalize a topic string to a slug conversationally. Don't build a complex slug generation pipeline. Simple lowercase + hyphens + truncation is sufficient.
- **Modifying the manifest schema:** The manifest is stable. Phase 2 consumes the existing schema definitions -- it does not change them.
- **Creating an "import" skill that reads from external files:** This adds complexity (path validation, file format detection, encoding issues). The paste-in-conversation workflow handles the 90% use case. File import can be a future enhancement.
- **Combining samples and best-posts into one directory:** They have different schemas (best-posts have metrics_note and "Why It Worked"). The directory separation is already established and meaningful.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Content file creation | Script or template engine | Claude's Write tool with skill instructions | Claude generates the YAML frontmatter and markdown body from user input. No templating needed. |
| Slug generation | Custom slug library or script | Simple rules in skill instructions | Claude can normalize "My Great Post Title" to "my-great-post-title" conversationally. No library needed for a single-user tool. |
| Duplicate detection | Index file or database of existing slugs | Glob to check if file exists | Before writing `{slug}.md`, Glob for `content/brands/{name}/samples/{slug}.md`. If exists, append suffix. |
| Content search/browse | Custom search index | Claude's Grep and Glob tools | Grep searches YAML frontmatter (platform, topic). Glob lists all files. Claude's native tools are the query engine. |
| Platform validation | Enum validation library | Skill instructions listing valid values | The skill lists valid platforms (linkedin, twitter, newsletter). Claude validates conversationally. |
| Date validation | Date parsing library | Claude's native date understanding | Claude understands "2026-01-15", "January 15 2026", "last Tuesday". It normalizes to YYYY-MM-DD format. |

**Key insight:** This phase adds two SKILL.md files. The "implementation" is writing clear instructions that tell Claude how to collect content from the user and save it as properly-formatted markdown files. The filesystem infrastructure (directories, schemas, path patterns) already exists from Phase 1.

## Common Pitfalls

### Pitfall 1: Content Modification During Save

**What goes wrong:** The skill "cleans up" or "improves" the user's pasted content before saving it. Formatting changes, markdown normalization, or "helpful" edits corrupt the original voice sample.
**Why it happens:** Claude's natural instinct is to be helpful and fix things. A skill instruction like "Save the content" might be interpreted as "Save a cleaned-up version."
**How to avoid:** Explicit instruction in SKILL.md: "Save the content EXACTLY as the user provided it. Do not modify, reformat, improve, or normalize the post text. The purpose of writing samples is to capture the user's authentic voice, including any informal language, formatting quirks, or stylistic choices."
**Warning signs:** Samples read more polished than the user's actual writing. Voice calibration produces generic output because the samples were sanitized.

### Pitfall 2: Missing "Why It Worked" Annotation on Best Posts

**What goes wrong:** User adds a best-performing post but skips the annotation. The file has the post text and frontmatter but no "Why It Worked" section. Downstream skills that reference best-posts for quality benchmarking get raw posts without context on what made them effective.
**Why it happens:** Users want to save the post quickly and skip the reflection step. The skill doesn't enforce the annotation requirement.
**How to avoid:** The skill must prompt for the annotation before saving. Guide the user with specific questions: "What was the hook strategy? Why did this topic resonate? What structural choices contributed to engagement?" If the user truly can't annotate now, save with a placeholder annotation: `## Why It Worked\n\n[TODO: Add annotation explaining what made this post perform well]` -- and warn them it reduces the value of the best-post archive.
**Warning signs:** Best-post files with empty or missing "Why It Worked" sections. The `metrics_note` field in frontmatter is filled but the annotation body is absent.

### Pitfall 3: Inconsistent Slug Format

**What goes wrong:** Some files are named `post-about-kubernetes.md`, others `2026-01-15-kubernetes.md`, others `kubernetes_deployment_tips.md`. Inconsistent naming makes the content library harder to browse manually and creates confusion.
**Why it happens:** Without explicit slug generation rules, Claude generates different filename formats each time based on slightly different inputs.
**How to avoid:** SKILL.md must define explicit slug rules: lowercase, hyphens only (no underscores), derived from topic string, no date prefix in slug (date is in frontmatter), max 50 characters, truncated at word boundary. The skill applies these rules consistently.
**Warning signs:** `ls content/brands/agency/samples/` shows mixed naming conventions.

### Pitfall 4: Skill Table in CLAUDE.md Not Updated

**What goes wrong:** New skills exist but CLAUDE.md's skill table doesn't list them. Users don't know `/draft:add-sample` or `/draft:add-best-post` exist. Auto-invocation still works via description matching, but discoverability suffers.
**Why it happens:** Same pitfall as Phase 1.1 -- creating skills without updating the routing table.
**How to avoid:** Plan must include a task to update CLAUDE.md's skill table with both new commands. This is a prerequisite or co-task with skill creation, not an afterthought.
**Warning signs:** User types `/draft:` and doesn't see the content library skills listed in CLAUDE.md documentation.

### Pitfall 5: No Feedback After Content Save

**What goes wrong:** The skill writes the file silently and the user isn't sure what was saved, where, or whether the frontmatter is correct.
**Why it happens:** Skill instructions focus on the write step but omit the confirmation step.
**How to avoid:** After saving, the skill must display: (1) the full file path, (2) the generated frontmatter, (3) a character/word count of the post body, and (4) a reminder of what to do next ("Add more samples with `/draft:add-sample {brand}` or list all brands with `/draft:list-brands`").
**Warning signs:** User repeatedly runs the skill without confidence that previous saves succeeded.

### Pitfall 6: .gitkeep Files Interfere with Glob Patterns

**What goes wrong:** Glob patterns like `content/brands/agency/samples/*` match .gitkeep files, producing unexpected results when counting or listing samples.
**Why it happens:** The .gitkeep file exists in every empty subdirectory.
**How to avoid:** Use the pattern `content/brands/{name}/samples/*.md` (not `*`). The .gitkeep files don't have the `.md` extension, so they are excluded naturally. Skills should always use the `*.md` suffix in Glob patterns for content directories. Additionally, when the first real content file is added to a directory, the .gitkeep file is no longer needed -- but removing it is optional and not worth the complexity.
**Warning signs:** Sample counts show unexpected numbers. File listings include `.gitkeep` entries.

## Code Examples

### SKILL.md Frontmatter for add-sample

```yaml
---
name: add-sample
description: "Add a writing sample to a brand's content library for voice calibration. Use when the user wants to save an example post, article, or newsletter as a voice reference."
argument-hint: "[brand]"
allowed-tools: [Read, Write, Glob, Grep]
---
```

Rationale for tool selection:
- **Read:** Load manifest schema for reference, verify brand exists by reading profile
- **Write:** Create new sample .md file
- **Glob:** Discover brand profiles, check for duplicate filenames
- **Grep:** Optional -- search existing samples for duplicate content

No Bash needed -- Write tool creates files, Glob discovers them.
No Edit needed -- samples are new files, not modifications to existing files.

### SKILL.md Frontmatter for add-best-post

```yaml
---
name: add-best-post
description: "Add a best-performing post with annotations to a brand's content library. Use when the user wants to save a top-performing post with notes on why it worked."
argument-hint: "[brand]"
allowed-tools: [Read, Write, Glob, Grep]
---
```

Same tool set as add-sample. The difference is in the skill body instructions (additional metadata collection and "Why It Worked" annotation prompting).

### Writing Sample File Output

```markdown
---
brand: agency
platform: linkedin
date: 2026-01-15
topic: Developer productivity metrics
---

Stop measuring developer productivity by lines of code.

I've seen engineering leaders obsess over velocity metrics for years.
Here's what actually moves the needle:

1. Time to first deploy for new hires
2. Cycle time from commit to production
3. How often teams voluntarily refactor

The teams shipping the fastest aren't the ones writing the most code.
They're the ones who've eliminated friction from their delivery pipeline.

What's your team's most underrated productivity metric?
```

### Best-Performing Post File Output

```markdown
---
brand: agency
platform: linkedin
date: 2026-01-15
topic: Developer productivity metrics
metrics_note: "3x avg engagement, 47 comments, 12 reposts"
---

## Why It Worked

- **Hook:** "Stop measuring developer productivity by lines of code" -- contrarian opening that challenges a widely-held belief. Creates immediate tension.
- **Structure:** Numbered list of 3 items -- scannable, LinkedIn-algorithm-friendly format.
- **Specificity:** Named concrete metrics instead of vague advice. Readers could immediately apply these.
- **CTA:** "What's your team's most underrated productivity metric?" -- specific question that invites expertise-sharing, not just agreement.
- **Timing:** Posted Tuesday 8am EST when engineering leadership audience is active.

---

Stop measuring developer productivity by lines of code.

I've seen engineering leaders obsess over velocity metrics for years.
Here's what actually moves the needle:

1. Time to first deploy for new hires
2. Cycle time from commit to production
3. How often teams voluntarily refactor

The teams shipping the fastest aren't the ones writing the most code.
They're the ones who've eliminated friction from their delivery pipeline.

What's your team's most underrated productivity metric?
```

### Content Library Discovery (for downstream skills)

```markdown
## Loading voice calibration material (for /draft:write, Phase 4)

# Find all writing samples for this brand
Use Glob: content/brands/$ARGUMENTS[0]/samples/*.md

# If samples exist, read 2-3 recent ones for voice calibration
# Sort by date frontmatter, read the most recent

# Find all best-performing posts for this brand
Use Glob: content/brands/$ARGUMENTS[0]/best-posts/*.md

# If best-posts exist, read 1-2 for quality benchmarking
# Focus on posts for the target platform if available
```

### CLAUDE.md Skill Table Update

Current last row:
```markdown
| /draft:list-brands | | List all brands with metadata and fill status |
```

Updated (last row + 2 new rows):
```markdown
| /draft:list-brands | | List all brands with metadata and fill status |
| /draft:add-sample | [brand] | Add a writing sample to a brand's voice library |
| /draft:add-best-post | [brand] | Add a best-performing post with annotations |
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Empty directories with .gitkeep | Populated directories with real content files | Phase 2 (this phase) | Skills can now reference actual voice samples and best-performing posts for calibration |
| Brand profiles as sole voice reference | Brand profiles + writing samples + annotated best-posts | Phase 2 (this phase) | Voice calibration shifts from declarative rules (profile) to demonstrated examples (samples). Both are needed -- profile defines the voice, samples demonstrate it. |
| Skills reference content library conceptually (Phase 4+ stubs) | Skills can actually locate and read content library files | Phase 2 (this phase) | The Glob patterns in skill stubs (`content/brands/{name}/samples/*.md`) will return real results instead of empty sets |

**Deprecated/outdated:**
- None. Phase 2 builds on top of all Phase 1 and 1.1 artifacts without deprecating anything.

## Open Questions

1. **Should list-brands show sample/best-post counts?**
   - What we know: The current `list-brands` skill shows brand name, tagline, platforms, and placeholder status. It does not report how many samples or best-posts each brand has.
   - What's unclear: Is adding content counts to `list-brands` a Phase 2 concern or a future enhancement?
   - Recommendation: Include this as a minor update to `list-brands` in Phase 2. It's a small Glob count (`content/brands/{name}/samples/*.md` and `content/brands/{name}/best-posts/*.md`) that provides valuable context. The user should see at a glance which brands have voice calibration material and which don't.

2. **Should there be a skill to browse/list existing samples and best-posts?**
   - What we know: Phase 2 success criteria says "Skills can locate and read samples/best-posts for any brand." The add-sample and add-best-post skills handle ingestion. Browsing is not explicitly required.
   - What's unclear: Whether a dedicated browse skill is needed or if listing samples is a feature of `list-brands` or a future enhancement.
   - Recommendation: Do NOT create a dedicated browse skill in Phase 2. The "Skills can locate and read" success criterion is about downstream skills (write, edit, idea) being able to find content library files via Glob, not about a user-facing browse command. If the user wants to see what samples exist, `list-brands` with content counts plus filesystem browsing (which Claude does naturally) is sufficient. A dedicated browse/search skill could be a Phase 2.1 insertion if needed.

3. **Date handling: what if the user doesn't know the exact publication date?**
   - What we know: The manifest schema requires `date: YYYY-MM-DD` in frontmatter.
   - What's unclear: What if the user is importing old content and doesn't remember the exact date?
   - Recommendation: Accept approximate dates. If the user says "sometime in January 2026", use `2026-01-01`. If they say "I don't remember", use today's date as a placeholder with a comment. The date is metadata for sorting and reference, not a critical system constraint. The skill should ask for the date but not block on precision.

4. **Bulk import: what if the user wants to add 10 samples at once?**
   - What we know: The add-sample skill is designed for one-at-a-time conversational ingestion.
   - What's unclear: Whether bulk import is a Phase 2 requirement.
   - Recommendation: Bulk import is NOT a Phase 2 requirement. The one-at-a-time flow is correct for initial setup. If the user wants to add many samples, they can run the skill multiple times or manually create files following the manifest schema. A bulk import feature (read from a directory or list of URLs) could be a future enhancement but adds significant complexity for edge cases (file format detection, content extraction, metadata inference).

## Sources

### Primary (HIGH confidence)

- Existing plugin structure at `.claude/plugins/draft/` -- Direct filesystem inspection 2026-02-26. Confirmed: 7 skill directories, plugin.json, SKILL.md files with established frontmatter patterns. New skills follow identical conventions.
- `content/manifest.md` -- Direct file read 2026-02-26. Confirmed: Writing Sample Schema (brand, platform, date, topic frontmatter) and Best-Performing Post Schema (brand, platform, date, topic, metrics_note frontmatter + "Why It Worked" section) fully documented. No schema changes needed for Phase 2.
- Existing brand directories -- Direct filesystem inspection 2026-02-26. Confirmed: `content/brands/{agency,personal,freelance-dev}/{samples,best-posts}/` directories exist with .gitkeep files. Infrastructure is ready for content files.
- CLAUDE.md -- Direct file read 2026-02-26. Confirmed: 61 lines, skill table with 7 rows, file structure table already lists samples/ and best-posts/ paths. Needs 2 new skill rows added.
- Phase 1 Research (`01-RESEARCH.md`) and Phase 1.1 Research (`01.1-RESEARCH.md`) -- Comprehensive documentation of Claude Code skill patterns, plugin architecture, Glob-based discovery, Edit-based CLAUDE.md mutation. All patterns directly applicable to Phase 2.
- Phase 1.1 Skills (new-brand, edit-brand, list-brands SKILL.md files) -- Direct file reads 2026-02-26. Established patterns for: brand resolution from $ARGUMENTS[0], brand existence verification via Glob, interactive metadata collection, file creation with Write tool, CLAUDE.md table mutation with Edit tool.

### Secondary (MEDIUM confidence)

- Architecture Research (`.planning/research/ARCHITECTURE.md`) -- Documents content library usage patterns: "samples/ read for voice calibration", "best-posts/ read for quality benchmarking", Glob patterns for content discovery. Aligns with Phase 2 requirements.
- Phase 1 Plan 01 Summary (`01-01-SUMMARY.md`) -- Confirms path patterns `content/brands/{name}/samples/{slug}.md` and `content/brands/{name}/best-posts/{slug}.md` are established conventions.

### Tertiary (LOW confidence)

- None. All findings verified against primary sources (direct file inspection and established codebase patterns).

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- Identical technology to Phase 1 and 1.1 (SKILL.md files, Write tool, Glob, YAML frontmatter). No new technology introduced.
- Architecture: HIGH -- New skills follow established patterns exactly (brand resolution, Glob discovery, Write tool for file creation, CLAUDE.md table update). Schemas already exist in manifest.
- Pitfalls: HIGH -- Identified from analyzing existing skill patterns and the specific nature of content ingestion (content modification risk, slug consistency, annotation completeness).
- Code examples: HIGH -- Based on existing SKILL.md files in the plugin, manifest schema definitions, and architecture research data flow diagrams.

**Research date:** 2026-02-26
**Valid until:** 2026-03-26 (30 days -- plugin skill system is stable; content schemas are stable)
