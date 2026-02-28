# Technology Stack: Claude Code Plugin Distribution

**Project:** content-coach GitHub distribution
**Researched:** 2026-02-27
**Confidence:** HIGH (verified against official Claude Code documentation at code.claude.com)

## Overview

This is not a typical "technology stack" document. The plugin is already built. The distribution stack is the Claude Code plugin system itself -- a set of file conventions, JSON schemas, and CLI commands that make a directory of markdown files installable as a plugin. No build tools, no package managers, no compilation. Just the right files in the right places.

## How Claude Code Plugin Distribution Works

### The Two-Layer System

Claude Code uses a **marketplace + plugin** model:

1. **Marketplace** = a catalog (JSON file) listing available plugins and where to find them
2. **Plugin** = a directory with skills, agents, hooks, and a manifest

A single GitHub repository can be BOTH the marketplace AND the plugin. This is the recommended approach for `dprea/content-coach`: the repo root is the marketplace, and the plugin lives inside it.

### Install Flow for a New User

**Confidence: HIGH** (verified against [official docs](https://code.claude.com/docs/en/discover-plugins))

```
Step 1: User adds the marketplace
/plugin marketplace add dprea/content-coach

Step 2: User installs the plugin
/plugin install coach@content-coach

Step 3: User initializes their content directory
/coach:setup

Step 4: User creates their first brand
/coach:new-brand my-brand
```

That's it. Four commands. Steps 3-4 are plugin skills that already exist and work.

**What happens under the hood:**
- Step 1: Claude Code clones the GitHub repo and reads `.claude-plugin/marketplace.json`
- Step 2: Claude Code copies the plugin directory to `~/.claude/plugins/cache/` (versioned by plugin version)
- Step 3-4: Plugin skills execute from the cache

### Installation Scopes

Users choose where to install (default is `user`):

| Scope | Settings File | Effect |
|-------|--------------|--------|
| `user` | `~/.claude/settings.json` | Available in all projects for this user |
| `project` | `.claude/settings.json` | Available to all collaborators on this repo |
| `local` | `.claude/settings.local.json` | This user, this repo only |

For content-coach, **user scope** is correct -- the plugin should be available everywhere the author works.

## Required Files for Distribution

### File Structure in the GitHub Repo

**Confidence: HIGH** (verified against [plugins reference](https://code.claude.com/docs/en/plugins-reference) and [marketplace docs](https://code.claude.com/docs/en/plugin-marketplaces))

```
dprea/content-coach/              # GitHub repo root
├── .claude-plugin/
│   └── marketplace.json          # REQUIRED: marketplace catalog
├── coach/                        # The plugin directory
│   ├── .claude-plugin/
│   │   └── plugin.json           # REQUIRED: plugin manifest
│   ├── skills/                   # REQUIRED: skill definitions
│   │   ├── setup/SKILL.md
│   │   ├── write/
│   │   │   ├── SKILL.md
│   │   │   ├── linkedin-guide.md
│   │   │   └── newsletter-guide.md
│   │   ├── edit/
│   │   │   ├── SKILL.md
│   │   │   └── critique-rubric.md
│   │   ├── hook/SKILL.md
│   │   ├── idea/SKILL.md
│   │   ├── new-brand/SKILL.md
│   │   ├── edit-brand/SKILL.md
│   │   ├── list-brands/SKILL.md
│   │   ├── add-sample/SKILL.md
│   │   ├── add-best-post/SKILL.md
│   │   └── add-proven-hook/SKILL.md
│   ├── agents/                   # Agent definitions
│   │   └── coach.md
│   ├── content/                  # Plugin-bundled content
│   │   ├── manifest.md
│   │   ├── hooks/templates/      # 8 hook templates
│   │   ├── frameworks/           # 10 formulas + 2 playbooks
│   │   └── coaching/             # 3 coaching reference files
│   └── settings.json             # Default plugin settings
├── README.md                     # REQUIRED: user-facing docs
├── LICENSE                       # REQUIRED: MIT license
└── CHANGELOG.md                  # Recommended: version history
```

**Critical structural note:** The plugin directory (`coach/`) must be at the repo root level, NOT nested inside `.claude/plugins/`. When Claude Code installs a plugin, it copies the plugin directory to cache. The marketplace `source` field tells it where to find the plugin within the repo. Files outside the plugin directory are NOT copied -- so README.md, LICENSE, and CHANGELOG.md at the repo root are for GitHub browsers, not for the installed plugin.

### marketplace.json (Root Level)

**Location:** `.claude-plugin/marketplace.json` at the repo root

**Confidence: HIGH** (schema verified against [official marketplace schema](https://code.claude.com/docs/en/plugin-marketplaces#marketplace-schema) and [Anthropic's own demo marketplace](https://github.com/anthropics/claude-code/blob/main/.claude-plugin/marketplace.json))

```json
{
  "name": "content-coach",
  "description": "Content coaching plugin for multi-brand writing workflows",
  "owner": {
    "name": "Dustin Rea",
    "email": "dustin@redhook.agency"
  },
  "plugins": [
    {
      "name": "coach",
      "source": "./coach",
      "description": "Content coaching plugin for multi-brand writing. Coaches authors through ideation, writing, editing, and hook crafting with engagement evaluation, anti-AI-ism guardrails, and persistent ideas bank and drafts.",
      "version": "3.1.0",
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
      ],
      "category": "productivity"
    }
  ]
}
```

**Required marketplace fields:**
- `name` (string, kebab-case) -- marketplace identifier, appears in install command as `@content-coach`
- `owner.name` (string) -- maintainer name
- `plugins` (array) -- list of available plugins

**Each plugin entry requires:**
- `name` (string, kebab-case) -- plugin identifier, appears in install command as `coach@`
- `source` (string or object) -- path to plugin directory, relative to repo root, must start with `./`

**Recommended plugin entry fields:**
- `description` -- shown in the Discover tab when browsing
- `version` -- drives cache invalidation and update detection
- `author` -- attribution
- `category` -- organization in discovery UI (common values: `development`, `productivity`, `learning`, `security`)
- `homepage` -- link to documentation
- `license` -- SPDX identifier
- `keywords` -- discovery tags

**Reserved marketplace names (cannot use):** `claude-code-marketplace`, `claude-code-plugins`, `claude-plugins-official`, `anthropic-marketplace`, `anthropic-plugins`, `agent-skills`, `life-sciences`

### plugin.json (Plugin Level)

**Location:** `coach/.claude-plugin/plugin.json`

**Confidence: HIGH** (schema verified against [plugin manifest schema](https://code.claude.com/docs/en/plugins-reference#plugin-manifest-schema))

```json
{
  "name": "coach",
  "version": "3.1.0",
  "description": "Content coaching plugin for multi-brand writing. Coaches authors through ideation, writing, editing, and hook crafting with engagement evaluation, anti-AI-ism guardrails, and persistent ideas bank and drafts.",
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
```

**Only required field:** `name` (string, kebab-case). The `name` field determines skill namespacing -- skills become `/coach:setup`, `/coach:write`, etc.

**Version precedence rule:** If `version` appears in BOTH `marketplace.json` and `plugin.json`, **`plugin.json` wins silently**. This means the marketplace version can show a stale number while the plugin uses a different one. Best practice: set `version` in `plugin.json` (the plugin is the authority on its own version). Either omit it from `marketplace.json` or keep them manually synchronized.

### settings.json (Plugin Level)

**Location:** `coach/settings.json`

**Confidence: HIGH** (verified against [plugin docs](https://code.claude.com/docs/en/plugins))

Currently `{"agent": "coach"}`. This activates the coach agent as the default agent when the plugin is enabled. Only the `agent` key is currently supported by the plugin settings system.

**Distribution consideration:** The `settings.json` with `"agent": "coach"` means that when a user enables this plugin, the coach agent becomes their default agent for ALL interactions in that session. This is the intended behavior for this plugin -- the coach agent's purpose is to be the always-on conversational coaching layer. Users who want standard Claude Code behavior can disable the plugin or switch agents via `/agents`.

## Structural Differences: Current vs Distribution

### What Must Change

The current plugin lives at `.claude/plugins/coach/` inside a project repo. For GitHub distribution as a standalone repo, the structure needs reorganization:

| Current Path (in project) | Distribution Path (in GitHub repo) |
|--------------------------|-----------------------------------|
| `.claude/plugins/.claude-plugin/marketplace.json` | `.claude-plugin/marketplace.json` |
| `.claude/plugins/coach/` | `coach/` |
| `.claude/plugins/coach/.claude-plugin/plugin.json` | `coach/.claude-plugin/plugin.json` |
| `.claude/plugins/coach/skills/` | `coach/skills/` |
| `.claude/plugins/coach/agents/` | `coach/agents/` |
| `.claude/plugins/coach/content/` | `coach/content/` |
| `.claude/plugins/coach/settings.json` | `coach/settings.json` |

The key change: strip the `.claude/plugins/` prefix. The plugin directory moves to the repo root.

### What the README Must Cover

The current README has the right structure but uses PLACEHOLDER values. The install commands need to match the actual plugin system:

```bash
# WRONG (current README)
/plugin marketplace add [PLACEHOLDER: OWNER/coach-plugin]
/plugin install coach@content-coach

# RIGHT (actual commands)
/plugin marketplace add dprea/content-coach
/plugin install coach@content-coach
```

The `@content-coach` suffix comes from the marketplace `name` field. The `coach` prefix comes from the plugin `name` field.

## Validation and Testing

### Built-in Validation Tool

**Confidence: HIGH** (verified against [official docs](https://code.claude.com/docs/en/plugin-marketplaces#validation-and-testing))

```bash
# From the command line (outside Claude Code)
claude plugin validate .

# From inside Claude Code
/plugin validate .
```

This checks:
- JSON syntax in marketplace.json and plugin.json
- Required fields present
- Source paths resolve to existing directories
- Semantic versioning format
- No duplicate plugin names
- No path traversal (`..` in source paths)

### Local Testing Before Publishing

```bash
# Test the plugin directly (no marketplace needed, loads for current session only)
claude --plugin-dir ./coach

# Test the full marketplace flow locally
/plugin marketplace add ./path/to/content-coach-repo
/plugin install coach@content-coach
```

The `--plugin-dir` flag loads the plugin for the current session without installing it. Use this during development.

### Post-Publish Verification

After pushing to GitHub, verify the full install flow from scratch:

```bash
# Add the marketplace from GitHub
/plugin marketplace add dprea/content-coach

# Check it appears in the marketplace list
/plugin marketplace list

# Install the plugin
/plugin install coach@content-coach

# Verify skills are available
/coach:setup
```

## Updates and Versioning

### How Updates Work

**Confidence: HIGH** (verified against [official docs](https://code.claude.com/docs/en/discover-plugins#configure-auto-updates))

- Third-party marketplaces have auto-update **disabled** by default
- Users can enable auto-update per marketplace through the `/plugin` UI (Marketplaces tab)
- When auto-update is enabled, Claude Code refreshes marketplace data and updates plugins at startup
- Users can manually update: `/plugin marketplace update content-coach`
- **Version bumps are required** -- if you change code but don't bump the version in `plugin.json`, existing users won't see changes due to caching

### Version Management

**Confidence: HIGH** (verified against [plugins reference](https://code.claude.com/docs/en/plugins-reference#version-management))

- Use semantic versioning: `MAJOR.MINOR.PATCH`
- Version in `plugin.json` takes precedence over `marketplace.json`
- Claude Code uses version to determine cache key -- same version = cached version is used, changes are invisible
- Bump version BEFORE pushing changes
- Pre-release versions supported: `3.2.0-beta.1`

### Current Version Sync Issue

| File | Current Version | Issue |
|------|----------------|-------|
| `plugin.json` | 3.1.0 | Correct -- this is the authority |
| `marketplace.json` | 2.0.0 | Stale, never updated past 2.0.0 |

Since `plugin.json` takes precedence, this won't break installation. But it's confusing for anyone reading the marketplace.json. Sync both to 3.1.0.

## Files That Need Fixes Before Publishing

### LICENSE

Current state: has `[PLACEHOLDER: year]` and `[PLACEHOLDER: author name]`

Fix: `Copyright (c) 2026 Dustin Rea`

### CHANGELOG.md

Current state:
- Missing v3.0.0 and v3.1.0 entries
- v1.0.0 has `[PLACEHOLDER: release date YYYY-MM-DD]`

Fix: Add v3.0.0 (coaching rework) and v3.1.0 (conversational coaching, settings) entries. Backfill v1.0.0 date.

### README.md

Current state:
- Has `[PLACEHOLDER: OWNER/coach-plugin]` in install commands
- Quick Start section shows correct flow but wrong marketplace path
- Development section has placeholder

Fix: Replace all placeholders with `dprea/content-coach`.

### marketplace.json

Current state:
- Version stuck at 2.0.0
- Missing `homepage`, `repository`, `license`, `category` fields
- Name is `content-coach` (fine)
- Source is `./coach` (fine, but the directory doesn't exist at repo root yet)

Fix: Update version to 3.1.0, add recommended fields.

### plugin.json

Current state: mostly correct. Missing `homepage`, `repository` fields.

Fix: Add `homepage` and `repository` fields pointing to the GitHub repo.

## What Is NOT Needed

Things that do NOT apply to this distribution:

| Not Needed | Why |
|-----------|-----|
| Build step | Plugin is pure markdown + JSON. No compilation. |
| package.json / npm | Not an npm package. No dependencies. |
| CI/CD pipeline | Push to GitHub and users can install. No build artifacts. |
| Docker / containers | Plugin runs inside Claude Code's runtime. |
| API keys or secrets | Plugin reads/writes local files only. |
| MCP servers | Plugin uses Claude Code's built-in tools. |
| Hooks / event handlers | Plugin uses skills and agents only. |
| LSP servers | Content coaching, not code intelligence. |
| `.mcp.json` or `.lsp.json` | Not applicable. |
| npm submission | GitHub marketplace distribution is the path. |
| Official marketplace submission | Self-hosted via GitHub first. Official submission possible later via claude.ai/settings/plugins/submit. |
| `.gitignore` in plugin | No generated files, no build artifacts to ignore. |
| Testing framework | Skills are markdown instructions, not executable code. Validation is via `claude plugin validate`. |

## Plugin Caching Behavior

**Confidence: HIGH** (verified against [plugins reference](https://code.claude.com/docs/en/plugins-reference#plugin-caching-and-file-resolution))

When a user installs the plugin, Claude Code copies the plugin directory to `~/.claude/plugins/cache/`. This means:

1. **Files outside the plugin directory are not copied.** README.md, LICENSE, CHANGELOG.md at the repo root are for GitHub only. They don't travel with the plugin.
2. **Paths cannot traverse outside the plugin.** No `../` references. All paths in skills must be relative to the plugin root.
3. **Symlinks are followed during copy.** If you need shared files, use symlinks (but this plugin doesn't need them).
4. **Version determines cache key.** If you push changes without bumping the version, users with the old version cached will not see updates.

This is why the plugin's `content/` directory (hooks, frameworks, coaching) lives INSIDE the plugin directory -- so it gets copied to cache and is always available.

## Recommended: .gitignore for the Distribution Repo

The distribution repo should have a `.gitignore` to prevent users' local content from being committed if they clone the repo for development:

```
# User content (created by /coach:setup, not part of the plugin)
content/brands/
content/hooks/
content/frameworks/

# OS files
.DS_Store
Thumbs.db

# Claude Code local settings
.claude/settings.local.json
```

## Sources

All findings verified against official Claude Code documentation (2026):

- [Discover and install plugins](https://code.claude.com/docs/en/discover-plugins) -- install flow, marketplace commands, scopes, auto-updates
- [Create and distribute a plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces) -- marketplace.json schema, hosting, validation, version resolution
- [Plugins reference](https://code.claude.com/docs/en/plugins-reference) -- plugin.json schema, directory structure, caching behavior, CLI commands
- [Create plugins](https://code.claude.com/docs/en/plugins) -- plugin creation, testing with --plugin-dir, migration from standalone, settings.json
- [Anthropic demo marketplace.json](https://github.com/anthropics/claude-code/blob/main/.claude-plugin/marketplace.json) -- real-world schema example with 13 plugins
- [Official plugins directory](https://github.com/anthropics/claude-plugins-official) -- official marketplace structure reference
