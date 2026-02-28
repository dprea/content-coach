# Architecture Research: Milestone 3 -- Distribution Ready

**Domain:** Claude Code plugin distribution via GitHub marketplace
**Researched:** 2026-02-27
**Confidence:** HIGH (verified against official Claude Code documentation)
**Builds on:** Milestone 2 architecture (coaching experience, shipped 2026-02-27)

## Executive Summary

The core architectural question for Milestone 3 is: **How should the `dprea/content-coach` repo be structured so that a stranger can install the plugin with two commands?** The answer, verified against official Claude Code documentation, involves restructuring the current repo from its development layout into a proper marketplace repository with the plugin nested inside.

Claude Code's plugin distribution model works in two layers:

1. **Marketplace** -- a repository with `.claude-plugin/marketplace.json` at root that catalogs available plugins
2. **Plugin** -- a directory with `.claude-plugin/plugin.json` that contains skills, agents, hooks, and content

The current repo structure conflates these two layers. The marketplace.json exists at `.claude/plugins/.claude-plugin/marketplace.json` (a path that only makes sense during development, inside a `.claude/` directory) and the plugin lives at `.claude/plugins/coach/`. For distribution, the repo itself must BE the marketplace, with the plugin inside it.

The critical insight: **plugins are copied to `~/.claude/plugins/cache` upon installation**. This means the plugin cannot reference files outside its own directory. User data (`content/` directory) is created by `/coach:setup` in the user's project -- it is never part of the plugin repo.

## Current Structure vs Required Structure

### Current Layout (Development)

```
dprea/content-coach/            <-- repo root
  .claude/
    settings.json               <-- empty
    plugins/
      .claude-plugin/
        marketplace.json        <-- marketplace manifest (wrong location for distro)
      coach/                    <-- the actual plugin
        .claude-plugin/
          plugin.json           <-- plugin manifest
        agents/
          coach.md
        content/
          manifest.md
          coaching/*.md
          hooks/templates/*.md
          frameworks/**/*.md
        settings.json
        skills/
          setup/SKILL.md
          write/SKILL.md + guides
          edit/SKILL.md + rubric
          hook/SKILL.md
          idea/SKILL.md
          new-brand/SKILL.md
          edit-brand/SKILL.md
          list-brands/SKILL.md
          add-sample/SKILL.md
          add-best-post/SKILL.md
          add-proven-hook/SKILL.md
  .planning/                    <-- development planning (not distributed)
  content/                      <-- user data from development (not distributed)
  README.md
  LICENSE
  CHANGELOG.md
```

### Required Layout (Distribution)

```
dprea/content-coach/            <-- repo root = marketplace root
  .claude-plugin/
    marketplace.json            <-- marketplace manifest at repo root
  plugins/
    coach/                      <-- the plugin directory
      .claude-plugin/
        plugin.json             <-- plugin manifest
      agents/
        coach.md
      content/
        manifest.md
        coaching/*.md
        hooks/templates/*.md
        frameworks/**/*.md
      settings.json
      skills/
        setup/SKILL.md
        write/SKILL.md + guides
        edit/SKILL.md + rubric
        hook/SKILL.md
        idea/SKILL.md
        new-brand/SKILL.md
        edit-brand/SKILL.md
        list-brands/SKILL.md
        add-sample/SKILL.md
        add-best-post/SKILL.md
        add-proven-hook/SKILL.md
  README.md
  LICENSE
  CHANGELOG.md
  .gitignore
```

**Key differences:**
1. `marketplace.json` moves to `.claude-plugin/marketplace.json` at repo root (not inside `.claude/plugins/`)
2. Plugin moves from `.claude/plugins/coach/` to `plugins/coach/`
3. `.planning/` is excluded via `.gitignore`
4. User data (`content/` at root) is excluded via `.gitignore`
5. No `.claude/` directory in the distributed repo

## Installation Flow (Verified)

Source: [Claude Code Discover Plugins docs](https://code.claude.com/docs/en/discover-plugins), [Plugin Marketplaces docs](https://code.claude.com/docs/en/plugin-marketplaces)

### Step 1: User adds the marketplace

```
/plugin marketplace add dprea/content-coach
```

This clones the repo and reads `.claude-plugin/marketplace.json` to discover available plugins. The marketplace is now registered locally.

### Step 2: User installs the plugin

```
/plugin install coach@content-coach
```

Claude Code:
1. Reads the marketplace entry for "coach"
2. Resolves `source: "./plugins/coach"` relative to marketplace root
3. **Copies** the `plugins/coach/` directory into `~/.claude/plugins/cache/`
4. Registers the plugin in the user's settings (scope-dependent)

### Step 3: User initializes their project

```
/coach:setup
```

This runs the setup skill which creates `content/brands/`, `content/hooks/templates/`, and `content/frameworks/` in the user's **current project directory** -- not inside the plugin cache.

### Step 4: User creates a brand and starts writing

```
/coach:new-brand my-brand
/coach:write my-brand linkedin
```

### Alternative: Direct testing with --plugin-dir

For development or quick testing without marketplace registration:

```bash
git clone https://github.com/dprea/content-coach.git
claude --plugin-dir ./content-coach/plugins/coach
```

This loads the plugin directly without caching, useful for development.

## Plugin Manifest Configuration

### marketplace.json (at repo root)

Source: [Anthropic's official marketplace.json](https://github.com/anthropics/claude-code/blob/main/.claude-plugin/marketplace.json)

```json
{
  "name": "content-coach",
  "description": "Content coaching plugin marketplace for multi-brand writing workflows",
  "owner": {
    "name": "Dustin Rea",
    "email": "dustin@redhook.agency"
  },
  "plugins": [
    {
      "name": "coach",
      "source": "./plugins/coach",
      "description": "Content coaching plugin for multi-brand writing. Coaches authors through ideation, writing, editing, and hook crafting with engagement evaluation, anti-AI-ism guardrails, and persistent ideas bank and drafts.",
      "version": "3.1.0",
      "category": "productivity",
      "author": {
        "name": "Dustin Rea"
      },
      "homepage": "https://github.com/dprea/content-coach",
      "repository": "https://github.com/dprea/content-coach",
      "license": "MIT",
      "keywords": [
        "content",
        "writing",
        "coaching",
        "brand",
        "hooks",
        "linkedin",
        "newsletter",
        "voice",
        "multi-brand"
      ]
    }
  ]
}
```

**Important notes on versioning:** Per official docs, avoid setting version in both `marketplace.json` and `plugin.json`. For relative-path plugins (which this is), set the version in the marketplace entry. The plugin.json version takes priority if both are set, which can cause confusion.

**Recommendation:** Keep `version` in `plugin.json` and omit it from `marketplace.json`, OR keep it in `marketplace.json` and remove it from `plugin.json`. Pick one place. Since `plugin.json` is the canonical identity of the plugin, keep it there.

### plugin.json (inside plugin directory)

Current `plugin.json` is already well-structured:

```json
{
  "name": "coach",
  "version": "3.1.0",
  "description": "Content coaching plugin for multi-brand writing. Coaches authors through ideation, writing, editing, and hook crafting with engagement evaluation, anti-AI-ism guardrails, and persistent ideas bank and drafts. Install once, bring your own brands.",
  "author": {
    "name": "Dustin Rea"
  },
  "license": "MIT",
  "keywords": [
    "content", "writing", "coaching", "brand", "hooks",
    "linkedin", "newsletter", "voice", "multi-brand"
  ]
}
```

**Additions needed:**
- `homepage` field pointing to GitHub repo
- `repository` field pointing to GitHub repo

```json
{
  "name": "coach",
  "version": "3.1.0",
  "description": "Content coaching plugin for multi-brand writing. Coaches authors through ideation, writing, editing, and hook crafting with engagement evaluation, anti-AI-ism guardrails, and persistent ideas bank and drafts. Install once, bring your own brands.",
  "author": {
    "name": "Dustin Rea"
  },
  "homepage": "https://github.com/dprea/content-coach",
  "repository": "https://github.com/dprea/content-coach",
  "license": "MIT",
  "keywords": [
    "content", "writing", "coaching", "brand", "hooks",
    "linkedin", "newsletter", "voice", "multi-brand"
  ]
}
```

### settings.json (inside plugin directory)

Current setting:
```json
{
  "agent": "coach"
}
```

This is correct per official docs. It activates the `coach` agent (from `agents/coach.md`) as the default behavior when the plugin is enabled. This means when users simply talk to Claude in a project with the plugin enabled, they get the coaching agent's conversational behavior.

## Plugin Caching and Path Resolution

Source: [Plugins Reference - Caching](https://code.claude.com/docs/en/plugins-reference#plugin-caching-and-file-resolution)

**Critical architectural constraint:** When users install a plugin via marketplace, Claude Code copies the plugin directory to `~/.claude/plugins/cache/`. This means:

1. The plugin **cannot reference files outside its own directory** after installation
2. Paths like `../shared-utils` will not work
3. The `content/` user data directory is NOT part of the plugin -- it lives in the user's project
4. All skill paths that reference `content/brands/*/profile.md` work because they resolve relative to the user's project working directory, not the plugin installation path

**This is already correct in the current implementation.** Skills reference user data via paths like `content/brands/*/profile.md` (relative to project root) and plugin-bundled content via paths like `.claude/plugins/coach/content/hooks/templates/*.md`.

**Wait -- problem identified.** After installation via marketplace, the plugin lives at `~/.claude/plugins/cache/coach/` (or similar), NOT at `.claude/plugins/coach/`. This means any skill that references `.claude/plugins/coach/content/...` will BREAK because that path does not exist in the user's project.

### Path Problem Analysis

Let me trace through the skills to find all references to plugin-internal paths.

Skills that reference plugin-bundled content use paths like:
- `.claude/plugins/coach/content/hooks/templates/*.md`
- `.claude/plugins/coach/content/frameworks/formulas/*.md`
- `.claude/plugins/coach/content/frameworks/playbooks/*.md`
- `.claude/plugins/coach/content/coaching/coaching-principles.md`
- `.claude/plugins/coach/content/coaching/engagement-checklist.md`
- `.claude/plugins/coach/content/coaching/hook-calibration.md`
- `.claude/plugins/coach/content/manifest.md`

**These paths assume the plugin is at `.claude/plugins/coach/` in the project directory.** When installed via marketplace to the cache, these paths will not resolve.

### Solution: Use Relative Paths Within the Plugin

Claude Code resolves skill file references (like `[reference.md](reference.md)`) relative to the skill's own directory. The `${CLAUDE_PLUGIN_ROOT}` environment variable is available for hooks, MCP servers, and scripts -- but NOT directly in skill markdown content.

**However**, skills can use the Read tool with Glob patterns. The question is: how does a marketplace-installed plugin reference its own bundled content?

**Answer from official docs on skills:** "Reference supporting files from `SKILL.md` so Claude knows what each file contains and when to load it." Supporting files are referenced via relative paths from the skill directory.

**Architecture decision required:** Plugin-bundled content (`content/` directory inside the plugin) needs to be accessible from skills. Two approaches:

**Approach A: Move bundled content into skill directories as supporting files**

Each skill that needs hook templates gets a symlink or copy. This is fragile and duplicative.

**Approach B: Keep content directory, reference via relative paths from skills**

From `skills/write/SKILL.md`, reference `../../content/hooks/templates/` using relative paths. Claude Code resolves these within the plugin's installed directory.

**Approach C: Use Glob/Read tool patterns that work regardless of installation location**

Skills currently instruct Claude to "use Glob to find `content/hooks/templates/*.md`" in the user's project. For plugin-bundled content, the skill needs to also search within its own plugin directory.

**The actual mechanism:** When Claude processes a skill from a plugin, it knows the plugin's installation path. Tool calls like `Glob` and `Read` work with absolute paths. The skill instructions can tell Claude to "Read the file at `../../content/coaching/coaching-principles.md` relative to this skill" -- but this depends on how Claude resolves the path.

**More likely correct approach:** The skill markdown can reference supporting files using relative paths (as documented), and Claude will read them from the plugin's actual installation location. This means the `content/` directory inside the plugin is accessible as long as the skill knows the relative path to it.

### Recommended Path Strategy

1. **Plugin-bundled content**: Skills reference these via relative markdown links. From `skills/write/SKILL.md`: `See [../../content/hooks/templates/](../../content/hooks/templates/)`. Claude reads these from wherever the plugin is installed.

2. **User data**: Skills reference these via absolute-ish project paths: `content/brands/*/profile.md`. These resolve in the user's working directory.

3. **Explicit instructions in skills**: Each skill should explicitly instruct Claude:
   - "Read plugin-bundled templates from the `content/` directory within this plugin"
   - "Read user content from `content/` in the project root"

**Confidence: MEDIUM.** The exact path resolution behavior for marketplace-installed plugins referencing their own internal files via skill instructions needs validation. The official docs confirm that supporting files referenced from `SKILL.md` work via relative paths, but large directory trees referenced via Glob/Read in skill instructions may behave differently.

**Testing required:** Install the plugin via `--plugin-dir` and verify that all content paths resolve correctly. Then test via actual marketplace installation.

## .gitignore Recommendations

The distribution repo should exclude:

```gitignore
# User data -- created by /coach:setup in user's project, not part of plugin
content/

# Development planning files
.planning/

# OS files
.DS_Store
*.swp
*~

# Development-only Claude settings
.claude/settings.json
.claude/settings.local.json

# Old development plugin path (if any files linger)
.claude/plugins/
```

**What to include in the repo:**
- `plugins/coach/` -- the entire plugin with all skills, agents, content, settings
- `.claude-plugin/marketplace.json` -- the marketplace manifest
- `README.md`, `LICENSE`, `CHANGELOG.md` -- standard repo files

**What NOT to include:**
- `content/` at project root (user data from development)
- `.planning/` (development planning)
- `.claude/` directory (development settings and old plugin path)
- Any user-specific brand profiles, samples, ideas, drafts

## Migration Plan: Current to Distribution Structure

### Files that move:

| Current Location | New Location |
|-----------------|-------------|
| `.claude/plugins/.claude-plugin/marketplace.json` | `.claude-plugin/marketplace.json` |
| `.claude/plugins/coach/` (entire directory) | `plugins/coach/` |

### Files that stay at root:

| File | Action |
|------|--------|
| `README.md` | Rewrite for distribution audience |
| `LICENSE` | Keep as-is |
| `CHANGELOG.md` | Update with current entries |

### Files to exclude via .gitignore:

| File/Dir | Reason |
|----------|--------|
| `content/` | User data from development |
| `.planning/` | Development planning |
| `.claude/` | Development settings |
| `.DS_Store` | OS artifact |

### Files to delete from repo:

| File/Dir | Reason |
|----------|--------|
| `.claude/settings.json` | Empty, development-only |
| `.claude/plugins/` | Moved to `plugins/` |

## Architecture Patterns to Follow

### Pattern 1: Marketplace-as-Repo

Source: [Anthropic's claude-code repo](https://github.com/anthropics/claude-code), [Plugin Marketplaces docs](https://code.claude.com/docs/en/plugin-marketplaces)

The repo IS the marketplace. The `.claude-plugin/marketplace.json` sits at repo root. Plugins live in a `plugins/` subdirectory. This is the pattern used by Anthropic's own demo marketplace.

```
repo-root/
  .claude-plugin/
    marketplace.json          <-- lists plugins
  plugins/
    plugin-a/                 <-- each plugin is self-contained
      .claude-plugin/
        plugin.json
      skills/
      agents/
      ...
    plugin-b/
      ...
  README.md
```

**Why this pattern:** It allows the marketplace to grow to multiple plugins later. Even with a single plugin, the pattern is clean and matches community expectations.

### Pattern 2: Plugin Content Separation

Plugin-bundled content (templates, frameworks, playbooks) lives INSIDE the plugin directory. User content (brands, samples, ideas, drafts) lives in the user's project directory. This separation is already implemented correctly.

```
Plugin directory (distributed):
  content/                    <-- read-only reference material
    coaching/
    hooks/templates/
    frameworks/

User's project (created by /coach:setup):
  content/                    <-- user's writable data
    brands/
    hooks/templates/          <-- user overrides
    frameworks/               <-- user extensions
```

### Pattern 3: Version in One Place

Per official docs: "When possible, avoid setting the version in both places."

**Recommendation:** Keep `version` in `plugin.json` only. Remove from `marketplace.json` plugin entry. The plugin manifest is the single source of truth for version.

## Anti-Patterns to Avoid

### Anti-Pattern 1: Plugin Assumes Its Own Installation Path

**What:** Skills hardcode `.claude/plugins/coach/content/...` as the path to plugin-bundled content.

**Why bad:** When installed via marketplace, the plugin is at `~/.claude/plugins/cache/coach/`, not `.claude/plugins/coach/`. The hardcoded path breaks.

**Instead:** Skills should reference plugin-internal files via relative paths from the skill file, or instruct Claude to find them relative to the plugin root. Supporting files referenced in SKILL.md use relative path resolution.

### Anti-Pattern 2: User Data in Plugin Repo

**What:** Including example brands, sample user data, or development content in the distributed plugin.

**Why bad:** Gets copied to the plugin cache. Creates confusion about what's "real" content vs examples. Gets overwritten on plugin updates.

**Instead:** User data is always created by `/coach:setup` and `/coach:new-brand` in the user's project. Examples belong in README documentation, not in the plugin directory.

### Anti-Pattern 3: Version Duplication

**What:** Setting version in both `marketplace.json` plugin entry and `plugin.json`.

**Why bad:** `plugin.json` version silently takes priority. Marketplace shows one version, plugin reports another.

**Instead:** Set version in `plugin.json` only.

## Scoping and Installation Considerations

### Scope Options

| Scope | Settings File | Use Case |
|-------|--------------|----------|
| `user` (default) | `~/.claude/settings.json` | Personal install, works across all projects |
| `project` | `.claude/settings.json` | Team install, committed to version control |
| `local` | `.claude/settings.local.json` | Project-specific, gitignored |

**Recommendation for README:** Guide users to install at `user` scope (default). This makes the plugin available in any project where they want to coach content.

### Team Configuration

Teams can auto-install the marketplace by adding to their project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "content-coach": {
      "source": {
        "source": "github",
        "repo": "dprea/content-coach"
      }
    }
  },
  "enabledPlugins": {
    "coach@content-coach": true
  }
}
```

## Open Questions Requiring Validation

### 1. Path Resolution for Plugin-Internal Content (MEDIUM confidence)

**Question:** When a marketplace-installed skill instructs Claude to "Read `.claude/plugins/coach/content/coaching/coaching-principles.md`", does Claude resolve this relative to the project working directory (where the file does NOT exist) or relative to the plugin's cache location?

**Hypothesis:** Claude resolves tool calls (Read, Glob) against the project working directory. Plugin-internal files are only accessible via relative path references in SKILL.md markdown, not via tool instructions in skill content.

**Impact:** If this hypothesis is correct, all skills that instruct Claude to Glob or Read plugin-bundled content need their paths updated. This is the single biggest risk in the migration.

**Validation approach:** Test with `--plugin-dir` pointing to `plugins/coach/` from a different project directory. Check if Glob/Read instructions find the plugin-bundled content.

**Possible fix if paths break:** Move coaching reference content into skill supporting files (e.g., `skills/write/coaching-principles.md` alongside `skills/write/SKILL.md`). This guarantees accessibility via relative paths but creates duplication.

### 2. Plugin Content Directory Naming Collision

**Question:** The plugin has a `content/` directory (bundled templates) and the user's project also has a `content/` directory (user data). Skills currently search both. After marketplace installation, do skills still find the plugin's `content/` directory?

**Related to question 1.** If plugin-internal files are only accessible via relative path resolution from SKILL.md, then the dual-search pattern (Glob both plugin content and user content) may need rethinking.

### 3. Settings.json Agent Activation

**Question:** The plugin's `settings.json` sets `"agent": "coach"`, which activates the coaching agent as default behavior. Does this work correctly when the plugin is marketplace-installed, or does it only work with `--plugin-dir`?

**Hypothesis:** This works for marketplace-installed plugins per official docs: "Setting `agent` activates one of the plugin's custom agents as the main thread."

**Confidence:** HIGH based on documentation.

## Confidence Assessment

| Area | Confidence | Reason |
|------|-----------|--------|
| Repo structure (marketplace pattern) | HIGH | Verified against Anthropic's own repos and official docs |
| marketplace.json format | HIGH | Schema and examples from official docs |
| plugin.json format | HIGH | Current format is correct, minor additions needed |
| Installation commands | HIGH | Documented in official discover-plugins page |
| Plugin caching behavior | HIGH | Explicitly documented in plugins-reference |
| .gitignore requirements | HIGH | Straightforward: exclude user data and dev files |
| Path resolution for plugin content | MEDIUM | Documented for supporting files, uncertain for tool instructions |
| settings.json agent activation | HIGH | Explicitly documented feature |
| Dual-search content pattern | MEDIUM | Works in development, needs validation post-install |

## Sources

- [Claude Code Plugins - Create Plugins](https://code.claude.com/docs/en/plugins) - Official plugin creation guide
- [Claude Code Plugins Reference](https://code.claude.com/docs/en/plugins-reference) - Complete technical specifications
- [Claude Code Discover Plugins](https://code.claude.com/docs/en/discover-plugins) - Installation and marketplace usage
- [Claude Code Plugin Marketplaces](https://code.claude.com/docs/en/plugin-marketplaces) - Marketplace creation and distribution
- [Claude Code Skills](https://code.claude.com/docs/en/slash-commands) - Skills system documentation
- [Anthropic claude-code marketplace.json](https://github.com/anthropics/claude-code/blob/main/.claude-plugin/marketplace.json) - Official example marketplace
- [Anthropic claude-code plugins directory](https://github.com/anthropics/claude-code/tree/main/plugins) - Official example plugins
- [Claude Code Plugin Template](https://github.com/ivan-magda/claude-code-plugin-template) - Community template repo
