# Phase 9: Plugin Distribution Setup - Research

**Researched:** 2026-02-26
**Domain:** Claude Code plugin packaging and marketplace distribution
**Confidence:** HIGH

## Summary

This phase prepares the draft plugin for distribution through the Claude Plugin marketplace. The plugin already has the correct structural foundation (`.claude-plugin/plugin.json`, `skills/` directory with 10 skills), but it needs metadata enrichment, distribution-specific packaging, documentation, and a self-contained marketplace for hosting.

The official Claude Code plugin system supports distribution through marketplace repositories -- Git repositories containing a `.claude-plugin/marketplace.json` catalog file. Plugins can be sourced from relative paths within the marketplace repo, GitHub repos, Git URLs, or npm packages. The official Anthropic plugin directory (`anthropics/claude-plugins-official`) accepts third-party submissions through a Google Form after quality and security review.

**Critical architectural insight:** The draft plugin's skills reference `content/` paths (brand profiles, hook templates, samples) that live in the user's project directory, NOT inside the plugin. This is by design and is correct. When a plugin is installed via marketplace, it gets cached to `~/.claude/plugins/cache/`, but the skills execute in the user's working directory context. The `content/` paths in SKILL.md are instructions to Claude about where to find files in the project -- they work because Claude resolves them relative to the current working directory, not the plugin cache. This means the plugin is distributable as-is, but users need a scaffolded `content/` directory to use it. The `new-brand` skill already creates brand directories, and a setup/init skill or README instructions can bootstrap the initial `content/` structure.

**Primary recommendation:** Create a standalone GitHub repository for the draft plugin with a marketplace.json, enriched plugin.json metadata, README documentation, LICENSE, CHANGELOG, and a setup skill or bootstrap script that initializes the `content/` directory structure in the user's project.

## Standard Stack

This phase involves no external libraries or npm packages. The "stack" is the Claude Code plugin system itself.

### Core

| Component | Version | Purpose | Why Standard |
|-----------|---------|---------|--------------|
| `.claude-plugin/plugin.json` | Claude Code 1.0.33+ | Plugin manifest -- name, version, author, description, keywords | Required by Claude Code plugin system. Only `name` is technically required; all other fields are metadata |
| `.claude-plugin/marketplace.json` | Claude Code 1.0.33+ | Marketplace catalog -- lists plugins with sources | Required for distribution via `/plugin marketplace add`. This is how users discover and install plugins |
| `skills/` directory | Claude Code 1.0.33+ | Skill definitions with `SKILL.md` files | Auto-discovered by Claude Code. Each skill directory becomes a `/draft:skill-name` command |
| Semantic versioning | semver | Version tracking for plugin releases | Claude Code uses version to determine whether to update cached plugins. No version bump = no update for users |

### Supporting

| Component | Purpose | When to Use |
|-----------|---------|-------------|
| `README.md` | Plugin documentation for GitHub and marketplace listing | Required for official directory submission. Users see this on GitHub |
| `LICENSE` | License file for open-source distribution | Required for community trust and official directory. MIT is standard for Claude plugins |
| `CHANGELOG.md` | Version history and release notes | Best practice for version tracking. Users check this before updating |
| GitHub repository | Host the plugin and marketplace for distribution | Primary distribution channel. Users add via `/plugin marketplace add owner/repo` |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Self-hosted marketplace repo | npm package distribution | npm adds a build step and package.json complexity. Git repo is simpler for a Markdown-only plugin with no code dependencies |
| Own marketplace repo | Submit directly to `anthropics/claude-plugins-official` | Official directory gives visibility but depends on Anthropic review timeline. Own marketplace gives immediate availability. Can do both |
| Relative-path source in marketplace | GitHub source object | Relative paths only work for Git-based marketplaces (not URL-based). Since this will be a Git repo, relative paths are fine and simpler |

## Architecture Patterns

### Recommended Distribution Repository Structure

```
draft-plugin/                          # Standalone distribution repo
├── .claude-plugin/
│   ├── plugin.json                    # Enriched plugin manifest
│   └── marketplace.json               # Self-contained marketplace catalog
├── skills/
│   ├── write/
│   │   └── SKILL.md
│   ├── edit/
│   │   └── SKILL.md
│   ├── hook/
│   │   └── SKILL.md
│   ├── idea/
│   │   └── SKILL.md
│   ├── add-sample/
│   │   └── SKILL.md
│   ├── add-best-post/
│   │   └── SKILL.md
│   ├── add-proven-hook/
│   │   └── SKILL.md
│   ├── new-brand/
│   │   └── SKILL.md
│   ├── edit-brand/
│   │   └── SKILL.md
│   └── list-brands/
│       └── SKILL.md
├── content/                           # Bundled starter content (templates, frameworks, manifest)
│   ├── hooks/
│   │   └── templates/                 # Hook template library (ships with plugin)
│   │       ├── contrarian.md
│   │       ├── curiosity-gap.md
│   │       ├── pain-point.md
│   │       ├── question.md
│   │       ├── social-proof.md
│   │       ├── story.md
│   │       └── value-promise.md
│   ├── frameworks/                    # Copywriting frameworks (ships with plugin)
│   └── manifest.md                    # Schema documentation
├── README.md                          # Installation, usage, and configuration docs
├── LICENSE                            # MIT license
└── CHANGELOG.md                       # Version history
```

**Key decision: What ships with the plugin vs what the user creates.**

The plugin has two types of content:
1. **Plugin content** (ships with the plugin): Hook templates, copywriting frameworks, manifest schema. These are reference material that every user needs and are brand-agnostic.
2. **User content** (created per-project): Brand profiles, writing samples, best posts, proven hooks. These are unique to each user and created via the brand management skills.

The plugin should bundle the generic content (templates, frameworks, manifest) so users get value immediately. Brand-specific content gets created when users run `/draft:new-brand`.

### Pattern 1: Self-Contained Marketplace

**What:** The plugin repository IS the marketplace. The `.claude-plugin/marketplace.json` at the repo root lists the plugin with a relative path source.
**When to use:** When distributing a single plugin (or small number of plugins) from one repository.
**Why this pattern:** Simplest distribution model. Users run one command to add the marketplace, one command to install.

```json
// .claude-plugin/marketplace.json
{
  "name": "draft-content-coach",
  "owner": {
    "name": "Drea",
    "email": "drea@example.com"
  },
  "metadata": {
    "description": "Content coaching plugin for multi-brand writing workflows"
  },
  "plugins": [
    {
      "name": "draft",
      "source": ".",
      "description": "Content coaching plugin for multi-brand writing, editing, hooks, and ideation.",
      "version": "1.0.0",
      "category": "productivity",
      "keywords": ["content", "writing", "coaching", "brand", "hooks"],
      "homepage": "https://github.com/OWNER/draft-plugin"
    }
  ]
}
```

Users install with:
```bash
/plugin marketplace add OWNER/draft-plugin
/plugin install draft@draft-content-coach
```

### Pattern 2: Enriched Plugin Manifest

**What:** The `plugin.json` includes all metadata fields for discoverability and attribution.
**When to use:** Always, for distribution-ready plugins.

```json
// .claude-plugin/plugin.json
{
  "name": "draft",
  "version": "1.0.0",
  "description": "Content coaching plugin for multi-brand writing, editing, hooks, and ideation. Manages brand profiles, voice calibration, and hook-first writing workflows.",
  "author": {
    "name": "Drea",
    "url": "https://github.com/OWNER"
  },
  "homepage": "https://github.com/OWNER/draft-plugin",
  "repository": "https://github.com/OWNER/draft-plugin",
  "license": "MIT",
  "keywords": ["content", "writing", "coaching", "brand", "hooks", "linkedin", "newsletter"]
}
```

### Pattern 3: Content Directory Bootstrapping

**What:** The plugin includes starter content that gets used in-place when the plugin is loaded via `--plugin-dir`, or that users can copy to their project when installing from a marketplace.
**When to use:** When a plugin depends on a specific file structure in the user's project.

Two approaches:

**Approach A: README instructions.** Document the required `content/` directory structure in the README. Users create it manually or run `/draft:new-brand` to get started. This is the simplest approach.

**Approach B: Init/setup skill.** Add a `/draft:setup` skill that bootstraps the entire `content/` directory structure (manifest, hook templates, frameworks, brand directories). This is more user-friendly but adds a skill.

**Recommendation: Use Approach B (setup skill).** It aligns with the plugin's existing pattern of filesystem management via skills and provides a one-command onboarding experience.

### Anti-Patterns to Avoid

- **Bundling user-specific content in the plugin:** Hook templates and frameworks ship with the plugin. Brand profiles, writing samples, and proven hooks do NOT. These are user-created and project-specific.
- **Hardcoding the content path:** Skills currently use `content/` as a relative path. This works because Claude resolves paths relative to the working directory. Do NOT try to use `${CLAUDE_PLUGIN_ROOT}/content/` -- the plugin cache is read-only and user content must live in the project.
- **Skipping version bumps:** Claude Code uses the version field to determine if a plugin needs updating. If code changes but version stays the same, users get stale cached copies.
- **Putting CLAUDE.md in the plugin:** The CLAUDE.md routing layer is project-level configuration. It should NOT be part of the distributed plugin. Instead, the setup skill or README should instruct users to add the relevant CLAUDE.md content to their project.

## Don't Hand-Roll

Problems that look simple but have existing solutions:

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Plugin validation | Custom JSON schema checks | `claude plugin validate .` or `/plugin validate` | Built-in CLI command validates plugin.json and marketplace.json against the official schema |
| Plugin testing | Manual file copying | `claude --plugin-dir ./path` flag | Loads plugin directly for development without marketplace installation |
| Version management | Custom version tracking | Semantic versioning in plugin.json | Claude Code's cache system relies on semver for update detection |
| Marketplace hosting | Custom web server | GitHub repository with marketplace.json | Claude Code natively supports GitHub-based marketplaces via `/plugin marketplace add owner/repo` |

**Key insight:** The Claude Code plugin system handles all distribution mechanics (caching, versioning, discovery, installation). The work here is metadata authoring, documentation, and structuring the repository -- not building infrastructure.

## Common Pitfalls

### Pitfall 1: Plugin Cache Staleness

**What goes wrong:** Plugin code changes but users don't see updates because the cached version is served.
**Why it happens:** Claude Code caches plugins by name+version to `~/.claude/plugins/cache/`. If the version in plugin.json doesn't change, the cache is considered valid and the new code is never fetched.
**How to avoid:** Always bump the version in plugin.json before pushing changes. Use semantic versioning: patch for fixes, minor for new features, major for breaking changes.
**Warning signs:** Users report old behavior after you've pushed updates. The `installed_plugins.json` shows an old `gitCommitSha`.

### Pitfall 2: Content Path Assumptions

**What goes wrong:** After marketplace installation, skills fail because they can't find `content/` files.
**Why it happens:** Skills reference `content/brands/...` paths relative to the working directory. If the user hasn't set up the content directory structure, those paths don't exist.
**How to avoid:** Add a setup/init skill that bootstraps the directory structure. Include clear error messaging in skills when expected files are missing (e.g., "No brands found. Run `/draft:setup` to initialize, or `/draft:new-brand` to create your first brand."). Also document the required directory structure in the README.
**Warning signs:** New users report "file not found" errors immediately after installing.

### Pitfall 3: CLAUDE.md Coupling

**What goes wrong:** The plugin is distributed but doesn't work without the project-level CLAUDE.md that provides the coaching persona and brand table.
**Why it happens:** The current architecture relies on CLAUDE.md for brand context loading, voice rules, and skill routing. The plugin's skills assume this context exists.
**How to avoid:** The plugin's skills should be self-sufficient. Each SKILL.md should include its own instructions for brand context loading rather than depending on CLAUDE.md. The setup skill can optionally create/update CLAUDE.md, but the plugin should work without it. Alternatively, accept that CLAUDE.md setup is part of the installation process and document it clearly.
**Warning signs:** Skills work in the development project but not in a fresh project with only the plugin installed.

### Pitfall 4: Path Traversal in Cached Plugins

**What goes wrong:** The plugin tries to reference files outside its directory using `../` paths after marketplace installation.
**Why it happens:** Marketplace-installed plugins are copied to `~/.claude/plugins/cache/`. Path traversal (`../`) breaks because the surrounding directory structure is different from the development environment.
**How to avoid:** All file references within the plugin must be self-contained (no `../`). Content files in the user's project are accessed via working-directory-relative paths (like `content/brands/...`), which is correct. Just don't reference anything via `${CLAUDE_PLUGIN_ROOT}/../`.
**Warning signs:** "File not found" errors that reference paths starting with `../`.

### Pitfall 5: Forgetting to Bundle Starter Content

**What goes wrong:** Users install the plugin but have no hook templates or frameworks to work with.
**Why it happens:** The hook templates and copywriting frameworks are currently in the user's `content/` directory, not in the plugin. When distributed, these don't come along automatically.
**How to avoid:** Either bundle the starter content (templates, frameworks, manifest) inside the plugin and have the setup skill copy them to the user's project, OR include them as reference material within the plugin that skills read via `${CLAUDE_PLUGIN_ROOT}/content/`.
**Warning signs:** `/draft:hook` returns no templates. `/draft:write` can't find platform formatting guides.

### Pitfall 6: Official Directory Submission Timing

**What goes wrong:** Submitting to `anthropics/claude-plugins-official` before the plugin is polished and documented.
**Why it happens:** Eagerness to get listed. But Anthropic reviews submissions for quality and security. A half-baked submission may get rejected, and resubmission friction is unknown.
**How to avoid:** Phase 9 focuses on packaging. Phase 10 handles submission. Use Phase 9 to iterate on the plugin in a real distribution test (install from your own marketplace in a fresh project). Only submit when the entire flow works end-to-end for a new user.
**Warning signs:** N/A -- this is a sequencing concern.

## Code Examples

### Enriched plugin.json

```json
{
  "name": "draft",
  "version": "1.0.0",
  "description": "Content coaching plugin for multi-brand writing, editing, hooks, and ideation. Manages brand profiles, voice calibration, and hook-first writing workflows.",
  "author": {
    "name": "Author Name",
    "url": "https://github.com/OWNER"
  },
  "homepage": "https://github.com/OWNER/draft-plugin",
  "repository": "https://github.com/OWNER/draft-plugin",
  "license": "MIT",
  "keywords": [
    "content",
    "writing",
    "coaching",
    "brand",
    "hooks",
    "linkedin",
    "newsletter",
    "voice"
  ]
}
```

### Self-contained marketplace.json

```json
{
  "$schema": "https://anthropic.com/claude-code/marketplace.schema.json",
  "name": "draft-content-coach",
  "description": "Content coaching plugin marketplace",
  "owner": {
    "name": "Author Name",
    "email": "author@example.com"
  },
  "plugins": [
    {
      "name": "draft",
      "source": ".",
      "description": "Content coaching plugin for multi-brand writing, editing, hooks, and ideation.",
      "version": "1.0.0",
      "category": "productivity",
      "keywords": ["content", "writing", "brand", "coaching", "hooks"]
    }
  ]
}
```

### Installation flow (for README)

```bash
# Add the marketplace
/plugin marketplace add OWNER/draft-plugin

# Install the plugin
/plugin install draft@draft-content-coach

# Initialize content directory (creates content/ structure, hook templates, manifest)
/draft:setup

# Create your first brand
/draft:new-brand my-brand

# Start writing
/draft:write my-brand linkedin
```

### Validation commands

```bash
# Validate plugin structure
claude plugin validate .

# Test locally without marketplace installation
claude --plugin-dir ./path/to/draft-plugin

# Debug plugin loading
claude --debug --plugin-dir ./path/to/draft-plugin
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| `.claude/skills/` standalone | `.claude/plugins/draft/` plugin structure | Architecture decision (this project) | Enables `/draft:X` namespaced commands and marketplace distribution |
| Manual file sharing | Marketplace-based distribution | Claude Code 1.0.33+ (2025) | Users install with `/plugin marketplace add` + `/plugin install` |
| No version management | Semantic versioning in plugin.json | Claude Code plugin cache system | Version bumps trigger cache invalidation for installed users |
| No official directory | `anthropics/claude-plugins-official` submission form | 2025 | Third-party plugins can be listed in Anthropic's curated directory |

**Current ecosystem state:**
- 60+ plugins in the official Anthropic directory
- 9,000+ plugins in the broader ecosystem
- Categories include: development, productivity, security, database, deployment, monitoring, design, learning, testing
- The "productivity" category is the best fit for this content coaching plugin
- Community marketplaces are common (many hosted on GitHub)

## Open Questions

1. **Repository name and owner**
   - What we know: The plugin needs its own GitHub repository for marketplace distribution
   - What's unclear: The exact GitHub owner/org name and repository name to use
   - Recommendation: Decide during planning. Likely `OWNER/draft-plugin` or `OWNER/claude-draft` or similar

2. **Starter content bundling strategy**
   - What we know: Hook templates, frameworks, and manifest should ship with the plugin so new users get value immediately
   - What's unclear: Whether to bundle them inside the plugin (read via `${CLAUDE_PLUGIN_ROOT}/content/`) or have the setup skill copy them to the user's project (`content/` in working directory). The caching behavior means plugin-internal files are read-only after install.
   - Recommendation: Have the setup skill copy starter content from the plugin into the user's project. This way the content is editable and the skills' existing `content/` path references work unchanged. The plugin bundles the starter content, the setup skill deploys it.

3. **CLAUDE.md handling for distributed users**
   - What we know: The current CLAUDE.md provides coaching persona, brand table, and voice rules. Distributed users won't have this.
   - What's unclear: Whether the plugin should generate CLAUDE.md content during setup, or whether skills should be fully self-sufficient without CLAUDE.md.
   - Recommendation: The setup skill should create or append to CLAUDE.md with the coaching context. This is consistent with how other plugins handle project-level configuration. The `.claude/rules/voice-guide.md` can also be created by the setup skill.

4. **License choice**
   - What we know: MIT is the most common license for Claude plugins in the official directory. Each plugin in `claude-plugins-official` includes its own LICENSE file.
   - What's unclear: Whether the user prefers MIT or another license.
   - Recommendation: Default to MIT. Decide during planning.

5. **Official directory submission form fields**
   - What we know: Submission goes through a Google Form at `https://clau.de/plugin-directory-submission`. External plugins must meet "quality and security standards."
   - What's unclear: The exact form fields and specific quality criteria (the form requires authentication to view).
   - Recommendation: This is a Phase 10 concern. For Phase 9, focus on making the plugin high-quality enough to pass any reasonable review. Phase 10 handles the actual submission.

## Sources

### Primary (HIGH confidence)
- [Claude Code Plugins Reference](https://code.claude.com/docs/en/plugins-reference) -- Complete plugin.json schema, component specifications, file locations, CLI commands, debugging, version management. Official Anthropic docs.
- [Create and Distribute a Plugin Marketplace](https://code.claude.com/docs/en/plugin-marketplaces) -- marketplace.json schema, hosting on GitHub, plugin sources (relative path, GitHub, Git URL, npm, pip), strict mode, version resolution. Official Anthropic docs.
- [Create Plugins](https://code.claude.com/docs/en/plugins) -- Plugin quickstart, structure overview, testing with --plugin-dir, converting standalone to plugin, sharing. Official Anthropic docs.
- [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) -- Official Anthropic plugin directory. Submission via Google Form. External plugins in /external_plugins/. 60+ plugins listed. marketplace.json structure examined.
- [anthropics/claude-code marketplace.json](https://github.com/anthropics/claude-code/blob/main/.claude-plugin/marketplace.json) -- Anthropic's own bundled plugins marketplace. 16 internal plugins. Schema reference for category, keywords, source format.

### Secondary (MEDIUM confidence)
- [Plugin Cache Behavior](https://dev.to/wkusnierczyk/claude-code-plugin-cache-1dn) -- Community documentation of cache mechanics, staleness issues, version-bump requirement.
- [Claude Code Plugin Cache Issue #15642](https://github.com/anthropics/claude-code/issues/15642) -- Confirms CLAUDE_PLUGIN_ROOT points to stale version after update if version not bumped.
- [Claude Code Plugins Ecosystem Overview](https://www.morphllm.com/claude-code-plugins) -- 9,000+ plugins as of Feb 2026, ecosystem context.

### Tertiary (LOW confidence)
- [Plugin directory submission form](https://clau.de/plugin-directory-submission) -- Redirects to Google Form. Could not extract form fields (requires auth). Exact submission requirements unknown.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- Official docs thoroughly document plugin.json schema, marketplace.json schema, and all distribution mechanics
- Architecture: HIGH -- Plugin structure is well-defined by official docs. The content-path-resolution behavior (skills read from working directory, not plugin cache) is confirmed by documentation
- Pitfalls: HIGH -- Cache staleness and path traversal issues are well-documented in GitHub issues. Content bootstrapping challenge is project-specific but straightforward

**Research date:** 2026-02-26
**Valid until:** 2026-03-28 (30 days -- stable domain, official docs unlikely to change significantly)
