# Phase 3: Hook Database - Research

**Researched:** 2026-02-26
**Domain:** Content hook taxonomy, fill-in-the-blank template authoring, proven hook curation, markdown flat-file organization for browsable/searchable hook libraries
**Confidence:** HIGH

## Summary

Phase 3 populates two empty directories with hook content: `content/hooks/templates/` (generic fill-in-the-blank formulas, one .md file per framework category) and `content/brands/{name}/proven-hooks/` (per-brand hooks extracted from the user's top-performing content). The directories already exist with .gitkeep files. The schemas are already documented in `content/manifest.md`. What's missing is (1) the actual template files with fill-in-the-blank hook formulas and (2) a skill to help users save their proven hooks.

This phase is a hybrid: it has a **content authoring** component (creating the hook template files with real, usable fill-in-the-blank formulas) and a **skill authoring** component (creating an `add-proven-hook` skill for ingesting the user's own hooks). The template files are authored by the system -- they are generic copywriting formulas that work across brands. The proven hooks are authored by the user -- they are brand-specific voice artifacts.

A key finding: the hook taxonomy should use 7-8 framework categories that are well-established in copywriting practice, not a flat list of 50+ templates in one file. Each framework category gets its own file (e.g., `content/hooks/templates/contrarian.md`, `content/hooks/templates/curiosity-gap.md`). This matches the manifest schema ("one .md file per hook category") and keeps files small enough for Claude to load selectively in the writing workflow.

**Primary recommendation:** Create 7-8 hook template files in `content/hooks/templates/` with 5-8 fill-in-the-blank formulas per file, organized by framework category. Create an `add-proven-hook` skill following the established plugin skill pattern. Optionally create an `add-hook-template` skill for users to extend the template library. Update CLAUDE.md and list-brands with proven-hook counts. The template files should be immediately usable -- real copywriting formulas, not placeholders.

## Standard Stack

This is a Claude Code plugin skill project with content files. There are no packages to install.

### Core

| Technology | Version | Purpose | Why Standard |
|------------|---------|---------|--------------|
| Claude Code Plugin Skills | Current (2026) | SKILL.md files at `.claude/plugins/draft/skills/{name}/SKILL.md` | Established in Phases 1, 1.1, and 2. Plugin gives `/draft:X` colon-namespaced commands. |
| Claude Built-in Tools (Read, Write, Glob, Grep) | Current | Filesystem CRUD for creating proven hook files and reading templates | Skills declare `allowed-tools` in frontmatter. |
| Markdown + YAML Frontmatter | N/A | Content storage format for hook templates and proven hooks | Established in Phase 1. Schemas documented in `content/manifest.md`. |
| `$ARGUMENTS` substitution | Current | Pass brand name to proven-hook skill | Established pattern: `$ARGUMENTS[0]` for brand name. |

### Supporting

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| Glob `content/hooks/templates/*.md` | Discover all hook template categories | When browsing or listing available hook frameworks |
| Glob `content/brands/{name}/proven-hooks/*.md` | Discover proven hooks for a brand | When loading hooks for writing workflow or browsing |
| Grep within template files | Search hooks by keyword across templates | When searching for hooks about a specific topic |
| One file per framework category | Keep template files focused and loadable | Every template file -- avoids monolithic hook database |

### Alternatives Considered

| Recommended | Alternative | Tradeoff |
|-------------|-------------|----------|
| One .md file per hook framework category (7-8 files) | Single monolithic templates.md file | Multiple files enable selective loading (write skill loads only the relevant category). A single file would force loading all templates (~200+ lines) every time. Multiple files also enable Glob-based browsing by category. |
| Plain markdown with curly-brace placeholders | YAML frontmatter on each template | Hook templates are prose formulas, not structured data. Curly-brace placeholders (`{audience}`, `{pain point}`) are more readable and natural for fill-in-the-blank content than YAML fields. The filename serves as the category identifier per manifest. |
| Proven hooks as per-brand files with annotations | Proven hooks in a shared directory by framework category | Decision [01-03] already locked this: proven hooks are brand-specific voice artifacts. They live in `content/brands/{name}/proven-hooks/` not in a shared location. This prevents voice cross-contamination. |
| Dedicated add-proven-hook skill | User creates proven hook files manually | An ingestion skill follows the Phase 2 pattern (add-sample, add-best-post) and ensures consistent formatting, proper frontmatter, and annotation. Manual creation is still possible but the skill reduces friction. |

**Installation:**
```bash
# No packages to install. Create SKILL.md files and hook template files.
mkdir -p .claude/plugins/draft/skills/add-proven-hook
# Hook template files created in content/hooks/templates/ (directory already exists)
```

## Architecture Patterns

### Content File Locations

```
content/
├── hooks/
│   └── templates/
│       ├── contrarian.md           # Contrarian/counter-narrative hooks
│       ├── curiosity-gap.md        # Open loop / curiosity gap hooks
│       ├── story.md                # Story-based / narrative hooks
│       ├── pain-point.md           # Problem-focused / PAS hooks
│       ├── social-proof.md         # Authority / credibility / proof hooks
│       ├── value-promise.md        # Direct value / "how to" hooks
│       ├── question.md             # Question-based / interrogative hooks
│       └── stat-surprise.md        # Statistic / surprising fact hooks
│
├── brands/
│   ├── agency/
│   │   └── proven-hooks/
│   │       ├── .gitkeep            # Already exists
│   │       └── {slug}.md           # User's proven hooks (Phase 3 skill)
│   ├── personal/
│   │   └── proven-hooks/
│   │       └── {slug}.md
│   └── freelance-dev/
│       └── proven-hooks/
│           └── {slug}.md
```

New skill location:
```
.claude/plugins/draft/
└── skills/
    └── add-proven-hook/
        └── SKILL.md                # NEW -- Phase 3
```

### Pattern 1: Hook Template File Structure

**What:** Each template file contains 5-8 fill-in-the-blank hook formulas for one framework category. No frontmatter required -- the filename is the category identifier (per manifest). Formulas use curly braces for placeholders.
**When to use:** Every hook template file follows this structure.
**Confidence:** HIGH -- matches manifest schema and established content file patterns.

**Structure:**
```markdown
# Contrarian Hooks

Hooks that challenge conventional wisdom or popular beliefs. These work by creating
cognitive dissonance -- the reader's existing belief conflicts with your bold claim,
compelling them to read on to resolve the tension.

**When to use:** When you have a genuinely different perspective backed by experience.
Best for thought leadership and authority-building content.

**Platform notes:** Especially effective on LinkedIn where professional audiences
value informed dissent. Keep the contrarian claim in the first line (before the
"See more" fold).

## Templates

Most {professionals} think {common belief}. Here's why they're wrong:

I stopped {common practice} {timeframe} ago. {Surprising positive outcome}.

{Common advice} is the worst advice in {industry}. Here's what actually works:

The {industry} industry has a dirty secret: {uncomfortable truth}.

Everyone is talking about {trending topic}. Nobody is talking about {overlooked angle}.

Unpopular opinion: {bold claim that contradicts mainstream thinking}.

{Number} years of {experience type} taught me one thing: {counterintuitive lesson}.
```

**Key design decisions:**
- No frontmatter per manifest: "No frontmatter required -- the filename is the category identifier."
- Introductory paragraph explains when and why to use this hook type
- Platform notes help the writing skill make informed recommendations
- Templates are separated by blank lines for readability
- Placeholders use `{descriptive name}` format -- readable and easy for Claude to fill in

### Pattern 2: Proven Hook File Structure

**What:** Each proven hook file contains hooks extracted from the user's own top-performing content, with annotations explaining why each hook worked. Follows the Proven Hook Schema from the manifest.
**When to use:** Every proven hook file for every brand.
**Confidence:** HIGH -- manifest defines the schema.

**Structure:**
```markdown
---
brand: agency
---

# Proven Hooks: Agency

Hooks extracted from top-performing agency brand content. Each hook includes
the original text and notes on why it worked.

## Hook 1: {descriptive title}

**Hook text:**
> Stop measuring developer productivity by lines of code.

**Source:** linkedin post, 2026-01-15 (3x avg engagement)
**Framework:** contrarian
**Why it worked:** Opens with a direct challenge to a widely-held belief in
engineering leadership. Creates immediate tension -- the reader either agrees
(validation) or disagrees (curiosity about the argument).

## Hook 2: {descriptive title}

**Hook text:**
> We fired our best developer. Revenue went up 40%.

**Source:** linkedin post, 2026-02-01 (viral, 200+ comments)
**Framework:** story + stat-surprise
**Why it worked:** Combines a shocking narrative premise with a concrete
statistic. The reader MUST know the story behind this.
```

**Key design decisions:**
- YAML frontmatter with brand field (per manifest: "Required frontmatter: brand: string")
- Each hook is a separate H2 section for easy browsing
- Hook text in blockquote format for visual distinction
- Source, framework, and annotation fields provide context for remix
- Framework field cross-references the template categories -- enables searching by framework type

### Pattern 3: Proven Hook Ingestion Workflow

**What:** The add-proven-hook skill collects a hook from the user, annotates it, and saves it to the brand's proven-hooks directory. Follows the content ingestion pattern established by add-sample and add-best-post.
**When to use:** add-proven-hook skill.
**Confidence:** HIGH -- identical workflow pattern to Phase 2 skills.

**Workflow:**
```
1. Resolve brand (from $ARGUMENTS[0] or ask user)
2. Verify brand exists (Glob content/brands/{name}/profile.md)
3. Collect the hook text from the user
4. Collect metadata:
   - source (where the hook was used -- platform, date, performance notes)
   - framework (which hook category -- contrarian, curiosity-gap, story, etc.)
     Offer to auto-detect by comparing against template categories
5. Collect annotation: why did this hook work?
6. Decide file strategy:
   - If brand has no proven hooks yet, create a collection file (e.g., hooks-collection.md)
   - If adding to existing collection, use Edit to append
   - OR create one file per hook (simpler, matches slug pattern)
7. Write/Edit the proven hook file
8. Confirm save with file path and next-step suggestions
```

**File strategy recommendation:** Use a single collection file per brand (`content/brands/{name}/proven-hooks/hooks.md`) rather than one file per hook. Reasons:
- Proven hooks are short (1-3 lines each) -- one file per hook creates many tiny files
- Browsing is easier in a single file (Phase 6 hook skill reads one file, not N files)
- The manifest says "One .md file per hook or collection" -- collection is explicitly supported
- Appending to a collection is cleaner than managing many individual files
- Each hook is an H2 section, making them individually addressable

If the collection grows beyond ~50 hooks, split by framework category. But for initial use, a single collection file per brand is sufficient.

### Pattern 4: Hook Template Taxonomy

**What:** The hook framework categories are based on established copywriting psychology and social media engagement patterns. Each category targets a different psychological trigger.
**When to use:** Organizing the template library and tagging proven hooks.
**Confidence:** HIGH -- based on multiple verified sources (Buffer, Neal O'Grady, ContentStudio, and established copywriting frameworks like PAS/AIDA/BAB).

**Taxonomy (7-8 categories):**

| Category | File | Psychological Trigger | Best For |
|----------|------|-----------------------|----------|
| Contrarian | contrarian.md | Cognitive dissonance, curiosity about opposing view | Thought leadership, authority building |
| Curiosity Gap | curiosity-gap.md | Open loop, dopamine-seeking, need to resolve unknown | Tips, lessons, exclusive insights |
| Story | story.md | Narrative engagement, empathy, "then what happened?" | Personal stories, case studies, journey posts |
| Pain Point | pain-point.md | Loss aversion, problem recognition, fear of mistakes | Problem-solution content, PAS framework |
| Social Proof | social-proof.md | Bandwagon effect, credibility, authority | Results, testimonials, milestone posts |
| Value Promise | value-promise.md | Direct benefit, utility, "what's in it for me?" | How-to content, educational posts, tutorials |
| Question | question.md | Automatic mental response, self-reflection trigger | Engagement posts, identity-targeting content |
| Stat/Surprise | stat-surprise.md | Pattern interruption, social currency, "I didn't know that" | Data-driven content, research-backed posts |

These categories cover the major hook types identified across multiple sources. They map to established copywriting frameworks:
- **PAS hooks** map to pain-point.md (Problem-Agitation-Solution)
- **AIDA hooks** map to curiosity-gap.md and value-promise.md (Attention via curiosity or value)
- **BAB hooks** map to story.md and pain-point.md (Before-After-Bridge via narrative)

### Pattern 5: CLAUDE.md and list-brands Updates

**What:** Add the new add-proven-hook skill to CLAUDE.md's skill table. Enhance list-brands to show proven-hook counts alongside sample/best-post counts.
**When to use:** One-time update as part of Phase 3.
**Confidence:** HIGH -- identical pattern to Phase 2's CLAUDE.md and list-brands updates.

**New CLAUDE.md skill row:**
```markdown
| /draft:add-proven-hook | [brand] | Add a proven hook from your top-performing content |
```

**list-brands enhancement:**
Add proven-hook count via Glob: `content/brands/{name}/proven-hooks/*.md`

### Anti-Patterns to Avoid

- **Empty template files with placeholders:** Unlike brand profiles, hook templates should contain REAL formulas that are immediately usable. The user needs a populated hook library from day one -- empty templates defeat the purpose of Phase 3.
- **Monolithic hook database:** Do NOT put all templates in one file. The write skill (Phase 4) needs to load only the relevant category. A single 300-line templates.md wastes context tokens.
- **Mixing brand-specific hooks in template files:** Templates are generic formulas. Proven hooks are brand-specific. Never put a brand's actual hooks in the shared template library.
- **Over-engineering the proven hook schema:** Proven hooks are short text snippets with annotations. Do not build a complex schema with 10 frontmatter fields. Keep it simple: brand in frontmatter, hooks as H2 sections with text, source, framework, and annotation.
- **Requiring the user to categorize hooks on save:** The add-proven-hook skill should offer to auto-detect the framework category by comparing the hook text against template descriptions. The user can confirm or override. Don't make categorization mandatory or burdensome.
- **Creating proven-hook files without user content:** Unlike templates (which are generic formulas we author), proven hooks must come from the user's actual content. Never fabricate example proven hooks.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Hook template authoring | Script or generator for templates | Hand-authored markdown files with copywriting expertise | Hook templates are creative content, not generated artifacts. Each formula needs human judgment about what works. |
| Hook search/browse | Custom search index or database | Claude's Grep and Glob tools | Grep searches hook text and metadata across files. Glob lists categories. Claude's native tools are the query engine. |
| Framework auto-detection | ML classifier or regex matcher | Claude's natural language understanding | Claude can read a hook and compare it against the template category descriptions to suggest the best fit. No custom logic needed. |
| Hook deduplication | Hash-based duplicate detection | Claude's conversational comparison | When adding a proven hook, Claude reads existing hooks and flags if a similar one already exists. Simple and sufficient for a single-user tool. |
| Category management | Dynamic category registry or config file | Static template files with filenames as categories | Categories are stable (contrarian, curiosity-gap, etc.) and change rarely. The filesystem IS the category registry. Adding a category means adding a .md file. |
| Random hook selection | Random number generator script | Claude's ability to pick randomly from a list | Phase 6's hook skill will ask Claude to pick a random hook from a file. Claude can do this natively. |

**Key insight:** Phase 3 is primarily a CONTENT phase, not a SKILL phase. The template files are the most important deliverable -- they provide the hook library that Phases 4 and 6 consume. The add-proven-hook skill is secondary (but still valuable for consistent hook ingestion).

## Common Pitfalls

### Pitfall 1: Template Files That Are Too Generic

**What goes wrong:** Hook templates are so generic they produce bland output. "Write something interesting about {topic}" is not a useful template.
**Why it happens:** Template authoring requires copywriting expertise. Without concrete, specific formulas, the templates become abstract guidelines instead of actionable fill-in-the-blank patterns.
**How to avoid:** Each template must be a SPECIFIC sentence structure with clear placeholders. "Most {professionals} think {common belief}. Here's why they're wrong:" is specific and actionable. "Write a hook about {topic}" is not. Include 5-8 templates per category with varying structures (statement, question, story opener, etc.).
**Warning signs:** Templates read like instructions rather than sentence patterns. No curly-brace placeholders. Templates require Claude to invent the entire sentence structure rather than fill in blanks.

### Pitfall 2: Wrong Number of Categories

**What goes wrong:** Too few categories (3-4) collapse distinct hook types into blurry groups. Too many categories (15+) create overlapping, confusing taxonomies that are hard to browse.
**Why it happens:** Hook types exist on a spectrum. Contrarian and curiosity-gap can overlap. Story and social-proof can overlap. The taxonomy needs to balance precision with usability.
**How to avoid:** Use 7-8 categories based on the PRIMARY psychological trigger, not the secondary effects. A contrarian hook may also create curiosity, but its primary mechanism is cognitive dissonance. Test: can you explain each category in one sentence without overlapping with another? If not, merge them.
**Warning signs:** User asks "what's the difference between X and Y categories?" frequently. Multiple templates in different files feel interchangeable.

### Pitfall 3: Proven Hook Files Without Annotations

**What goes wrong:** User saves hooks as raw text without context. Later, they can't remember why a hook worked or what content it was part of. The hook loses its "proven" quality -- it's just a sentence without evidence.
**Why it happens:** Users want to save quickly. Annotation feels like extra work.
**How to avoid:** The add-proven-hook skill must prompt for annotation but accept minimal input. At minimum: source (where/when) and one-line "why it worked." If the user skips entirely, save with a TODO placeholder (same pattern as add-best-post). The framework field should be auto-suggested by Claude.
**Warning signs:** Proven hook files with bare text and no annotations. Hooks that look like templates rather than actual sentences from real posts.

### Pitfall 4: Template Library Disconnected from Writing Workflow

**What goes wrong:** Templates exist but Phase 4's write skill and Phase 6's hook skill don't know how to find or use them. The template format doesn't support the browse/search/random operations that Phase 6 needs.
**Why it happens:** Template files are authored without considering how downstream skills will consume them. File format, placeholder syntax, or organization doesn't match what the skills expect.
**How to avoid:** Design template files for consumption by skills:
- One file per category enables browsing by framework type (Glob `content/hooks/templates/*.md`)
- Consistent placeholder syntax (`{placeholder}`) enables Claude to fill them in
- Introductory paragraph per file enables Claude to explain categories when browsing
- Blank-line separation between templates enables Claude to parse individual hooks
- Grep-friendly text enables keyword search across all templates
**Warning signs:** Phase 4 or 6 implementer needs to redesign the template format. Write skill loads templates but can't parse them reliably.

### Pitfall 5: Conflicting Path Patterns Between Architecture Research and Manifest

**What goes wrong:** The original architecture research (`ARCHITECTURE.md`) used `content/hooks/proven/{brand}.md` for proven hooks. Decision [01-03] moved them to `content/brands/{name}/proven-hooks/`. If Phase 3 follows the old pattern, hooks end up in the wrong place.
**Why it happens:** Architecture research predates the brand isolation decision. The old `content/hooks/proven/` directory was removed but stale references may exist in planning docs.
**How to avoid:** Follow the MANIFEST as the single source of truth for paths, not architecture research or old planning docs. The correct paths are:
- Templates: `content/hooks/templates/{framework}.md`
- Proven hooks: `content/brands/{name}/proven-hooks/{slug}.md`
The old `content/hooks/proven/` directory no longer exists. The manifest and CLAUDE.md's file structure table both reflect the current paths.
**Warning signs:** Hook files appearing in `content/hooks/proven/` instead of `content/brands/{name}/proven-hooks/`.

### Pitfall 6: Template Files Not Immediately Usable

**What goes wrong:** Phase 3 creates template files with placeholder descriptions of what hooks should go in each category, but no actual fill-in-the-blank formulas. The hook library is empty in practice.
**Why it happens:** Following the Phase 1 pattern of using `[PLACEHOLDER: ...]` markers for content that needs user input. But hook templates are GENERIC formulas, not brand-specific content. They should be populated with real formulas, not placeholders.
**How to avoid:** Template files must contain real, usable fill-in-the-blank formulas from day one. This is different from brand profiles (which need user input). Hook formulas like "Most {professionals} think {common belief}. Here's why they're wrong:" are universal copywriting patterns that can be authored immediately.
**Warning signs:** Template files that look like brand profiles with `[PLACEHOLDER: ...]` markers instead of actual hook formulas.

## Code Examples

### Hook Template File: contrarian.md

```markdown
# Contrarian Hooks

Hooks that challenge conventional wisdom or popular beliefs. These create cognitive
dissonance -- the reader's existing belief conflicts with your bold claim, compelling
them to keep reading to resolve the tension.

**When to use:** When you have a genuinely different perspective backed by experience
or evidence. Best for thought leadership and authority-building content.

**Platform notes:** Especially effective on LinkedIn where professional audiences
value informed dissent. Keep the contrarian claim in the first line (before the
"See more" fold at ~210 characters).

## Templates

Most {professionals} think {common belief}. Here's why they're wrong:

I stopped {common practice} {timeframe} ago. {Surprising positive outcome}.

{Common advice} is the worst advice in {industry}. Here's what actually works:

Unpopular opinion: {bold claim that contradicts mainstream thinking}.

Everyone is talking about {trending topic}. Nobody is talking about {overlooked angle}.

The {industry} industry has a dirty secret: {uncomfortable truth that insiders know but outsiders don't}.

{Number} years of {experience type} taught me one thing: {counterintuitive lesson that contradicts the obvious answer}.
```

### Hook Template File: curiosity-gap.md

```markdown
# Curiosity Gap Hooks

Hooks that create an open loop -- presenting partial information that the reader's
brain compels them to close. Leverages dopamine-seeking behavior: the gap between
what you know and what you want to know creates psychological tension.

**When to use:** When you have a specific insight, lesson, or reveal to share. The
hook promises the payoff; the post delivers it. Never use a curiosity gap without
a satisfying resolution.

**Platform notes:** Works across all platforms. On LinkedIn, the "See more" fold
naturally amplifies curiosity gaps -- place the open loop before the fold.

## Templates

I just discovered something about {topic} that changed how I {activity}:

The one thing nobody tells you about {experience/role/industry}:

{Specific result} -- and it only took {surprisingly small effort/time}. Here's how:

There's a reason {common outcome} keeps happening. It's not what you think.

I asked {number} {experts/practitioners} the same question about {topic}. The answer surprised me.

What {successful person/company} knows about {topic} that you don't:

{Specific situation} taught me the most important lesson of my career. Here it is:

The biggest mistake I see {target audience} make with {topic} -- and the fix takes {timeframe}:
```

### Proven Hook Collection File

```markdown
---
brand: agency
---

# Proven Hooks: Agency

Hooks extracted from the agency brand's top-performing content. Each hook includes
the original text, source context, and analysis of why it worked.

Use these as inspiration for new content. Remix the patterns but adapt to the
current topic and audience context.

## Stop measuring developer productivity

**Hook text:**
> Stop measuring developer productivity by lines of code.

**Source:** LinkedIn post, 2026-01-15 (3x avg engagement, 47 comments)
**Framework:** contrarian
**Why it worked:** Direct challenge to a widely-held engineering management belief.
Creates immediate tension. Readers who agree feel validated; readers who disagree
need to see the argument. The imperative "Stop" adds authority.
```

### SKILL.md for add-proven-hook

```yaml
---
name: add-proven-hook
description: "Add a proven hook from your top-performing content to a brand's hook collection. Use when the user wants to save a hook that worked well for future remix and reference."
argument-hint: "[brand]"
allowed-tools: [Read, Write, Edit, Glob, Grep]
---
```

Rationale for tool selection:
- **Read:** Load manifest schema, verify brand exists, read existing proven hooks
- **Write:** Create new proven hook collection file if none exists
- **Edit:** Append a new hook entry to an existing collection file
- **Glob:** Discover brands, check for existing proven-hook files
- **Grep:** Search existing hooks for duplicates, search template categories for framework auto-detection

Note: Edit tool is needed here (unlike add-sample/add-best-post which always create new files). The add-proven-hook skill may append to an existing collection file.

### CLAUDE.md Skill Table Update

```markdown
| /draft:add-proven-hook | [brand] | Add a proven hook from your top-performing content |
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Proven hooks in shared `content/hooks/proven/{brand}.md` | Proven hooks per-brand at `content/brands/{name}/proven-hooks/` | Decision [01-03] during Phase 1 | Proven hooks are brand-specific voice artifacts. Per-brand storage prevents cross-contamination and aligns with the brand isolation principle. |
| Empty hook template directory with .gitkeep | Populated template library with real fill-in-the-blank formulas | Phase 3 (this phase) | Writing and hook skills can reference actual templates instead of empty directories. Hook-first workflow becomes functional. |
| No mechanism for saving proven hooks | add-proven-hook skill with annotation workflow | Phase 3 (this phase) | Users can build their proven hook library through a guided conversational workflow instead of manually creating files. |

**Deprecated/outdated:**
- `content/hooks/proven/` directory: This was the original architecture research path. It was removed. Proven hooks now live at `content/brands/{name}/proven-hooks/`. Do NOT reference or create the old path.
- `content/hooks/templates.md` (singular): Architecture research referenced a single templates.md file. The manifest specifies one file per category. Use `content/hooks/templates/{framework}.md` (multiple files).

## Open Questions

1. **Should there be an add-hook-template skill for extending the template library?**
   - What we know: Phase 3's primary template files are system-authored (generic formulas). But users may want to add their own custom template formulas.
   - What's unclear: Is this a Phase 3 need or a future enhancement?
   - Recommendation: Do NOT create an add-hook-template skill in Phase 3. The template library is a curated set of established copywriting formulas. Users can manually add templates to the .md files if needed. A dedicated skill would be over-engineering for a rarely-used operation. If demand emerges, it can be a future insertion.

2. **How many templates per category file?**
   - What we know: Too few (2-3) limits variety. Too many (15+) makes files unwieldy and increases context consumption.
   - What's unclear: The optimal number for balancing variety, file size, and usability.
   - Recommendation: 5-8 templates per category. This provides enough variety for the hook skill to offer meaningful choices without bloating context. Each template file should be 30-50 lines including the introductory description and platform notes.

3. **Collection file vs. individual files for proven hooks?**
   - What we know: The manifest says "One .md file per hook or collection." Both patterns are valid.
   - What's unclear: Which pattern is better for the initial implementation.
   - Recommendation: Start with a single collection file per brand (`content/brands/{name}/proven-hooks/hooks.md`). Individual hooks are short (5-10 lines each), so many tiny files would be noisy. The collection file is easier to browse (Phase 6 reads one file) and easier to append to (add-proven-hook skill uses Edit). If a brand accumulates 50+ hooks, consider splitting by framework category as a future optimization.

4. **Should proven hooks reference their source best-post?**
   - What we know: Proven hooks are extracted from top-performing content. If that content is also saved as a best-post, there's a natural cross-reference.
   - What's unclear: Whether to add a formal link between proven hooks and best-post files.
   - Recommendation: Include source metadata (platform, date, performance note) in the proven hook entry but do NOT create formal file cross-references. The add-proven-hook skill can suggest "Also save the full post with /draft:add-best-post" but should not require it. Loose coupling is better than tight coupling for a content library.

5. **CLAUDE.md line count after Phase 2 + Phase 3 skill additions**
   - What we know: CLAUDE.md is 61 lines currently. Phase 2 adds 2 rows. Phase 3 adds 1 row. Total would be ~64 lines.
   - What's unclear: Whether Phase 2 has been executed yet (plans exist but may not be completed).
   - Recommendation: Check the current state of CLAUDE.md before the Phase 3 plan adds the skill row. If Phase 2's rows are already present, add after them. If not, add after list-brands (same position either way). The file remains well under the 100-line budget.

## Sources

### Primary (HIGH confidence)

- `content/manifest.md` -- Direct file read 2026-02-26. Confirmed: Hook Template Schema (one .md file per hook category, filename as category identifier, curly-brace placeholders, no frontmatter required) and Proven Hook Schema (brand in frontmatter, list of hooks with annotations). Both schemas fully documented and stable.
- Existing directory structure -- Direct filesystem inspection 2026-02-26. Confirmed: `content/hooks/templates/` exists with .gitkeep. `content/brands/{agency,personal,freelance-dev}/proven-hooks/` exists with .gitkeep files. Old `content/hooks/proven/` does NOT exist (was removed per decision [01-03]).
- Existing plugin structure at `.claude/plugins/draft/` -- Direct filesystem inspection 2026-02-26. Confirmed: 7 skill directories, plugin.json, SKILL.md files with established frontmatter patterns. New skill follows identical conventions.
- Phase 2 Research (`02-RESEARCH.md`) -- Established patterns for content ingestion skills: brand resolution, content collection, metadata collection, slug generation, Write tool file creation, confirmation display.
- Phase 1.1 Skills (new-brand, edit-brand, list-brands SKILL.md) -- Established patterns for Glob-based brand discovery, CLAUDE.md table mutation, Edit-based file updates.
- CLAUDE.md -- Direct file read 2026-02-26. Confirmed: 61 lines, skill table, file structure table lists proven-hooks path correctly.

### Secondary (MEDIUM confidence)

- [Buffer - Social Media Hooks: 6 Psychological Techniques](https://buffer.com/resources/social-media-hooks/) -- WebFetch 2026-02-26. Verified 6 hook categories: open loop (curiosity gap), bandwagon, storytelling, social proof, contrarian, FOMO. Well-researched article with psychological basis for each category.
- [Neal O'Grady - 10 Ways to Hook People](https://www.nealsnewsletter.com/p/10-ways-to-hook-people-with-examples) -- WebFetch 2026-02-26. Verified 10 hook types: credibility, fear, curiosity, counter-narrative, eloquence, faces, value, surprise, celebration, identity. Practitioner-level analysis with examples.
- [ContentStudio - Social Media Hooks Guide](https://contentstudio.io/blog/social-media-hooks) -- WebFetch 2026-02-26. Verified fill-in-the-blank templates and 7 strategy types. Multiple specific template formulas extracted.
- Architecture Research (`.planning/research/ARCHITECTURE.md`) -- Documents hook database usage patterns in data flow diagrams. Note: uses OLD path pattern (`content/hooks/proven/{brand}.md`) that was superseded by decision [01-03]. Template patterns are still valid.

### Tertiary (LOW confidence)

- [MarketingBlocks - 50+ Viral Hook Templates 2026](https://www.marketingblocks.ai/50-viral-hook-templates-for-ads-reels-tiktok-or-captions-2026-frameworks-examples-ai-prompts-included/) -- WebSearch result. Cited for quantity of templates and framework coverage. Not directly verified.
- [HeyOrca - Best Social Media Hooks 2026](https://www.heyorca.com/blog/the-best-social-media-hooks-for-2026) -- WebSearch result. Cited for 2026 trends (more human, less polished). Not directly verified.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- Identical technology to Phases 1, 1.1, and 2 (SKILL.md files, Write/Edit tools, Glob, YAML frontmatter). No new technology introduced.
- Architecture: HIGH -- Template file structure follows manifest schema. Proven hook structure follows manifest schema. Skill follows established plugin pattern. File paths verified against filesystem.
- Pitfalls: HIGH -- Identified from analyzing manifest vs. old architecture research (path conflict), Phase 2 patterns (content modification risk), and the specific nature of hook template authoring (generic vs. bland, taxonomy granularity).
- Hook taxonomy: MEDIUM -- Based on multiple web sources (Buffer, Neal O'Grady, ContentStudio) that agree on major categories. The specific 7-8 category taxonomy is a synthesis -- no single source defines exactly this grouping. But the individual categories (contrarian, curiosity gap, story, etc.) are universally recognized in copywriting.

**Research date:** 2026-02-26
**Valid until:** 2026-03-26 (30 days -- hook frameworks are stable; copywriting principles don't change rapidly)
