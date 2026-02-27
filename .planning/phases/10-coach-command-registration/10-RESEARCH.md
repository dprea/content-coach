# Phase 10: Coach Command Registration - Research

**Researched:** 2026-02-27
**Domain:** Claude Code plugin registration, command discovery, and namespace migration
**Confidence:** HIGH

## Summary

This phase fixes a known gap: the coach plugin exists at `.claude/plugins/coach/` with a valid `plugin.json` (name: "coach") and 11 skills, but has never been registered with Claude Code. The debug investigation from Phase 9 (`.planning/debug/draft-skills-not-discoverable.md`) confirmed the root cause: placing files at `.claude/plugins/` does nothing -- plugins must be explicitly installed.

Claude Code has two command discovery mechanisms:
1. **Standalone commands:** `.claude/commands/{namespace}/{name}.md` -- auto-discovered, no config needed, produces `/{namespace}:{name}` commands
2. **Plugins:** directories with `.claude-plugin/plugin.json` -- requires explicit installation via `--plugin-dir`, marketplace install, or `enabledPlugins` in settings.json

The plugin is correctly structured for mechanism #2 but was never installed. Additionally, there are lingering "draft" references in several files that need updating to "coach".

**Primary recommendation:** Register the plugin using `enabledPlugins` in `.claude/settings.json` with a directory source pointing to the local plugin path. Then update all lingering "draft" references in SKILL.md files, plugin.json, CHANGELOG.md, README.md, and CLAUDE.md (committed versions) to use "coach" consistently.

## Standard Stack

This phase involves no external libraries. The "stack" is the Claude Code plugin registration system.

### Core

| Component | Version | Purpose | Why Standard |
|-----------|---------|---------|--------------|
| `.claude/settings.json` `enabledPlugins` | Claude Code 1.0.33+ | Register plugin for project-scoped discovery | Official mechanism for project-level plugin activation. Shared via version control. |
| `--plugin-dir` flag | Claude Code 1.0.33+ | Development testing of local plugins | Official dev/test mechanism. Loads plugin for one session without permanent installation. |
| `.claude-plugin/plugin.json` `name` field | Claude Code 1.0.33+ | Defines command namespace prefix | The `name` field determines the `/name:skill` prefix for all skills in the plugin |

### Supporting

| Component | Purpose | When to Use |
|-----------|---------|-------------|
| `claude plugin install --scope project` | Install from marketplace with project scope | When installing from a marketplace -- writes to `.claude/settings.json` `enabledPlugins` |
| `claude --debug` | Debug plugin loading | To verify plugin is loaded, commands are registered, and no errors occur |
| `/plugin` UI (Installed tab) | Verify plugin status | To confirm the plugin appears as installed and enabled |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| `enabledPlugins` in settings.json | `--plugin-dir .claude/plugins/coach` on every launch | Works but not persistent -- user must remember the flag every session. Not suitable for distribution. |
| `enabledPlugins` in settings.json | `.claude/commands/coach/` standalone commands | Would require restructuring all skills from `skills/{name}/SKILL.md` to `commands/coach/{name}.md`. Loses plugin packaging, versioning, and marketplace distribution. |
| Project-scope settings.json | User-scope `~/.claude/settings.json` | Project scope is correct -- the plugin ships with the project. User scope would install globally. |

## Architecture Patterns

### Pattern 1: Project-Scoped Plugin Registration via enabledPlugins

**What:** Add an `enabledPlugins` entry to `.claude/settings.json` that points to the local plugin directory using a `directory` source type.

**When to use:** When a plugin lives inside the project repository and should be auto-enabled for anyone who clones the project.

**Example:**

```json
// .claude/settings.json
{
  "enabledPlugins": {
    "coach": {
      "type": "directory",
      "path": ".claude/plugins/coach"
    }
  }
}
```

Source: [Plugins reference - Plugin installation scopes](https://code.claude.com/docs/en/plugins-reference)

**Confidence:** MEDIUM -- The exact format of the directory source entry in `enabledPlugins` is not fully documented in the official reference. The docs describe `type: "directory"` as a valid source type for marketplace entries, but the `enabledPlugins` format for local directory references may differ. The safest approach may be to use `claude plugin install` with `--scope project` to let Claude Code write the correct format.

### Pattern 2: Plugin Name as Command Namespace

**What:** The `name` field in `plugin.json` determines the command prefix. A plugin named `"coach"` produces `/coach:skill-name` for each skill directory.

**When to use:** Always -- this is automatic behavior.

**How it works:**
- Skill at `skills/write/SKILL.md` in a plugin named `"coach"` becomes `/coach:write`
- Skill at `skills/add-best-post/SKILL.md` becomes `/coach:add-best-post`
- The directory name under `skills/` becomes the command suffix

Source: [Create plugins - Quickstart](https://code.claude.com/docs/en/plugins): "The folder name becomes the skill name, prefixed with the plugin's namespace"

**Confidence:** HIGH -- Explicitly documented in official docs.

### Pattern 3: Dev Testing with --plugin-dir

**What:** Test plugin registration before committing settings changes.

**When to use:** Before finalizing the `enabledPlugins` entry, verify the plugin works.

**Example:**

```bash
claude --plugin-dir .claude/plugins/coach
# Then in session:
/coach:write personal linkedin
/coach:list-brands
```

Source: [Create plugins - Test your plugin](https://code.claude.com/docs/en/plugins)

**Confidence:** HIGH -- Explicitly documented, well-tested mechanism.

### Recommended Implementation Approach

```
Step 1: Test with --plugin-dir (verify all 11 skills register)
Step 2: Register permanently (enabledPlugins in .claude/settings.json OR claude plugin install --scope project)
Step 3: Fix "draft" references across files
Step 4: Verify commands work end-to-end
```

### Anti-Patterns to Avoid

- **Placing plugin at .claude/plugins/ and assuming auto-discovery:** This was the original bug. Claude Code does NOT auto-discover plugins from `.claude/plugins/`. Plugins require explicit registration.
- **Using settings.local.json alone for enabledPlugins:** There is a known bug (GitHub issue #27247) where `enabledPlugins` in `settings.local.json` is silently ignored unless the key also exists in `settings.json`. Always ensure the key exists in `settings.json` (even as `{}`) before adding local overrides.
- **Mixing /draft: and /coach: references:** All user-facing references must use consistent /coach: naming. Stale /draft: references confuse users and break command suggestions.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Plugin registration | Manual settings.json editing | `claude plugin install --scope project` from a local marketplace, OR `--plugin-dir` for testing | CLI writes the correct enabledPlugins format and handles edge cases |
| Command namespace | Renaming skill directories or adding prefixes | Set `name: "coach"` in plugin.json (already done) | Namespace is automatic from plugin name |
| Plugin validation | Manual JSON/structure checking | `claude plugin validate .` or `/plugin validate` | Built-in validation catches structural errors |
| Verifying registration | Manually checking settings files | `claude --debug` or `/plugin` Installed tab | Debug mode shows exact loading behavior |

**Key insight:** The plugin structure is already correct. The ONLY missing piece is registration (telling Claude Code the plugin exists). This is a configuration task, not a structural one.

## Common Pitfalls

### Pitfall 1: enabledPlugins in settings.local.json Silently Ignored

**What goes wrong:** Plugin is added to `.claude/settings.local.json` `enabledPlugins` but Claude Code doesn't load it. No error messages appear.
**Why it happens:** Known bug (GitHub issue #27247): if `enabledPlugins` key doesn't exist in `settings.json`, the `settings.local.json` values are silently dropped during settings merge.
**How to avoid:** Always use `.claude/settings.json` for the primary `enabledPlugins` entry, OR ensure `settings.json` has at least `"enabledPlugins": {}` before adding entries to `settings.local.json`.
**Warning signs:** `/plugin` Installed tab shows "No plugins or MCP servers installed" despite the plugin being configured.

### Pitfall 2: Stale "draft" References Breaking User Experience

**What goes wrong:** Skills suggest `/draft:write` or `/draft:setup` in their output, but the commands are registered as `/coach:write` and `/coach:setup`. Users try the suggested commands and get errors.
**Why it happens:** The plugin was renamed from "draft" to "coach" but not all text references inside SKILL.md files were updated.
**How to avoid:** Systematic find-and-replace of all `/draft:` references to `/coach:` across all skill files, plugin.json, README, CHANGELOG, and any other user-facing files.
**Warning signs:** Skills output text containing `/draft:` commands.

### Pitfall 3: Plugin Cache Serving Stale Version

**What goes wrong:** After making changes to the plugin, the old version is still served from `~/.claude/plugins/cache/`.
**Why it happens:** Marketplace-installed plugins are cached by name+version. If version isn't bumped, cache serves the old copy.
**How to avoid:** For local directory-based plugins, this is less of a concern (directory source typically reads live). But if using marketplace installation: always bump version in plugin.json when making changes.
**Warning signs:** Changes to SKILL.md files don't take effect. `--debug` shows old content being loaded.

### Pitfall 4: Forgetting to Restart Claude Code After Registration

**What goes wrong:** Plugin is registered in settings.json but commands don't appear.
**Why it happens:** Claude Code reads settings on startup. Changes to settings.json don't take effect until restart.
**How to avoid:** Always restart Claude Code after modifying `enabledPlugins`.
**Warning signs:** Settings file is correct but `/plugin` UI doesn't show the plugin.

### Pitfall 5: CLAUDE.md and README Still Referencing /draft: Commands

**What goes wrong:** The committed CLAUDE.md (currently deleted in working tree) and README both contain `/draft:` command references. If regenerated or viewed from git history, they reference the wrong commands.
**Why it happens:** The rename from draft to coach happened at the plugin level but documentation files weren't updated.
**How to avoid:** Update the committed README.md. For CLAUDE.md, since it's been deleted (the plugin is now self-contained), ensure the setup skill doesn't regenerate it with `/draft:` references. The setup skill already generates correct `/coach:` references.
**Warning signs:** README quick start shows `/draft:setup` instead of `/coach:setup`.

## Code Examples

### enabledPlugins Registration (project scope)

The most reliable approach is to use the CLI:

```bash
# From within the project directory, test first:
claude --plugin-dir .claude/plugins/coach

# If working, register permanently:
claude plugin install coach --scope project
```

If manual settings.json editing is needed:

```json
// .claude/settings.json
{
  "enabledPlugins": {
    "coach": {
      "type": "directory",
      "path": ".claude/plugins/coach"
    }
  }
}
```

Note: The exact format of directory-type enabledPlugins entries should be verified by first using `--plugin-dir` to test, then using `claude plugin install --scope project` to let the CLI write the correct format.

### Files Requiring "draft" to "coach" Updates

**plugin.json (2 references):**
```json
// BEFORE:
"homepage": "[PLACEHOLDER: https://github.com/YOUR-USERNAME/draft-plugin]",
"repository": "[PLACEHOLDER: https://github.com/YOUR-USERNAME/draft-plugin]",

// AFTER:
"homepage": "[PLACEHOLDER: https://github.com/YOUR-USERNAME/coach-plugin]",
"repository": "[PLACEHOLDER: https://github.com/YOUR-USERNAME/coach-plugin]",
```

**setup/SKILL.md (2 references):**
```markdown
// BEFORE:
description: "Initialize the content directory structure for the draft plugin..."
Initialize the user's content directory for the draft content coaching plugin.

// AFTER:
description: "Initialize the content directory structure for the coach plugin..."
Initialize the user's content directory for the coach content coaching plugin.
```

**CHANGELOG.md (1 reference):**
```markdown
// BEFORE:
- Hook templates and copywriting frameworks are now bundled inside `.claude/plugins/draft/content/`

// AFTER:
- Hook templates and copywriting frameworks are now bundled inside `.claude/plugins/coach/content/`
```

**README.md (committed version has ~30 /draft: references):**
All `/draft:` commands, `draft-plugin` repo references, and `draft-content-coach` marketplace name need updating to `/coach:`, `coach-plugin`, and `content-coach` respectively.

**CLAUDE.md (committed version has ~11 /draft: references):**
This file is deleted in the working tree. If it's being kept (for non-plugin use), all `/draft:` references need updating. If it's permanently deleted (plugin is self-contained), no action needed.

### Verification Commands

```bash
# 1. Test plugin loads
claude --debug --plugin-dir .claude/plugins/coach

# 2. Verify all 11 skills register
# In session, type /coach: and check autocomplete shows:
# write, hook, edit, idea, setup, new-brand, edit-brand, list-brands,
# add-sample, add-best-post, add-proven-hook

# 3. Verify no stale /draft: references remain in plugin files
grep -r "/draft:" .claude/plugins/coach/

# 4. Verify no stale /draft: references in project docs
grep -r "/draft:" README.md CLAUDE.md CHANGELOG.md 2>/dev/null
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| `.claude/skills/draft-{name}/` standalone | `.claude/plugins/coach/skills/{name}/` plugin | Architecture decision (this project) | Enables `/coach:X` namespaced commands and marketplace distribution |
| Plugin name "draft" | Plugin name "coach" | Project rename decision | All commands become `/coach:X` instead of `/draft:X` |
| No registration | `enabledPlugins` in settings.json | This phase | Plugin becomes discoverable and commands work |

**Current state summary:**
- Plugin structure: CORRECT (`.claude-plugin/plugin.json` with `name: "coach"`, skills in `skills/` directory)
- Plugin registration: MISSING (no `enabledPlugins`, no `--plugin-dir`, no marketplace install)
- Internal references: MOSTLY CORRECT (skills use `/coach:` in cross-references) with 5 files having stale "draft" references
- External references: STALE (README, CLAUDE.md committed versions still use `/draft:`)

## Open Questions

1. **Exact enabledPlugins format for directory sources**
   - What we know: `enabledPlugins` supports entries keyed by plugin name. Directory source type exists for marketplace entries. `claude plugin install --scope project` writes the correct format.
   - What's unclear: The exact JSON structure for a directory-based enabledPlugins entry (whether it uses `{type: "directory", path: "..."}` or a different format)
   - Recommendation: Use `claude plugin install` CLI to write the entry, then inspect the resulting settings.json. Or test with `--plugin-dir` first and document the approach.

2. **Whether CLAUDE.md deletion is intentional and permanent**
   - What we know: CLAUDE.md is deleted in the working tree (git status shows ` D CLAUDE.md`). The committed version has all `/draft:` references. The setup skill does NOT create CLAUDE.md (per Phase 9 changes -- "Removed: Root CLAUDE.md requirement -- skills are self-contained").
   - What's unclear: Whether CLAUDE.md should be formally removed from the repo, or kept/updated for non-plugin use cases.
   - Recommendation: If the plugin is fully self-contained (skills don't need CLAUDE.md), formally `git rm CLAUDE.md` as part of this phase. If it might still be useful, update it with `/coach:` references.

3. **Whether .claude/rules/voice-guide.md deletion is intentional**
   - What we know: voice-guide.md is deleted in the working tree. The committed version exists. The CHANGELOG says "Removed: `.claude/rules/voice-guide.md` -- voice rules embedded in skills."
   - What's unclear: Whether it should be formally removed from the repo.
   - Recommendation: Formally `git rm .claude/rules/voice-guide.md` since voice rules are now embedded in each skill.

4. **Whether marketplace.json name field should also be updated**
   - What we know: marketplace.json has `"name": "content-coach"` for the marketplace and `"name": "coach"` for the plugin entry. The plugin in marketplace.json shows `"source": "."`.
   - What's unclear: Whether `content-coach` is the intended marketplace name or if it should change.
   - Recommendation: `content-coach` is fine as the marketplace name (it's the marketplace catalog name, not the command prefix). Only the plugin entry's `"name": "coach"` matters for command registration. No change needed.

5. **Whether the old .claude/plugins/draft/ directory content is tracked in git**
   - What we know: The git status shows many ` D` (deleted from working tree) files from the old draft plugin structure (content/brands/*, content/hooks/*, etc.) and CLAUDE.md. These are NOT in `.claude/plugins/draft/` but in the root.
   - What's unclear: Whether there are committed files under `.claude/plugins/draft/` that should be formally removed.
   - Recommendation: Check `git ls-files .claude/plugins/draft/` to see if any old draft plugin files are still tracked. If so, `git rm` them.

## Inventory: All Files Needing Changes

### Files with stale "draft" references (inside plugin)

| File | Reference | Type | Count |
|------|-----------|------|-------|
| `.claude/plugins/coach/.claude-plugin/plugin.json` | `draft-plugin` in homepage/repository PLACEHOLDERs | PLACEHOLDER text | 2 |
| `.claude/plugins/coach/skills/setup/SKILL.md` | "draft plugin" and "draft content coaching plugin" in description and body | Descriptive text | 2 |

### Files with stale "draft" references (project-level, committed)

| File | Reference | Type | Count |
|------|-----------|------|-------|
| `README.md` (committed) | `/draft:` commands, `draft-plugin`, `draft-content-coach` | User-facing documentation | ~30 |
| `CLAUDE.md` (committed) | `/draft:` commands | User-facing documentation | ~11 |
| `CHANGELOG.md` | `.claude/plugins/draft/content/` path reference | Documentation | 1 |
| `.claude/rules/voice-guide.md` (committed) | No draft refs, but file should be removed per CHANGELOG | Deleted file | 0 |

### Files with correct /coach: references (no changes needed)

All 11 SKILL.md files under `.claude/plugins/coach/skills/` already use `/coach:` in cross-skill references. The only exceptions are the 2 "draft" references in setup/SKILL.md noted above (which are descriptive text, not command references).

### Files needing creation

| File | Purpose |
|------|---------|
| `.claude/settings.json` | Must contain `enabledPlugins` entry for the coach plugin |

### Files needing deletion (committed but should be removed)

| File | Reason |
|------|--------|
| `CLAUDE.md` | Plugin is self-contained; CLAUDE.md routing layer removed per v2.0.0 |
| `.claude/rules/voice-guide.md` | Voice rules embedded in skills per v2.0.0 |
| Old root-level content files (brands, hooks, frameworks, manifest) | These were moved into the plugin; git status shows ` D` for many |

## Sources

### Primary (HIGH confidence)
- [Create plugins - Claude Code Docs](https://code.claude.com/docs/en/plugins) -- Plugin creation, `--plugin-dir` testing, skill naming/namespacing, plugin structure
- [Plugins reference - Claude Code Docs](https://code.claude.com/docs/en/plugins-reference) -- Plugin manifest schema, installation scopes, `enabledPlugins`, component discovery, debugging
- [Discover and install plugins - Claude Code Docs](https://code.claude.com/docs/en/discover-plugins) -- Plugin installation flow, scope flags, marketplace configuration

### Secondary (MEDIUM confidence)
- [enabledPlugins settings.local.json bug - GitHub #27247](https://github.com/anthropics/claude-code/issues/27247) -- Confirmed bug: `enabledPlugins` silently ignored in settings.local.json unless key exists in settings.json
- `.planning/debug/draft-skills-not-discoverable.md` -- Project-internal diagnosis confirming the root cause of missing commands

### Tertiary (LOW confidence)
- Exact format of directory-type `enabledPlugins` entries -- not fully documented in official sources. The CLI (`claude plugin install --scope project`) is the safest way to generate the correct format.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- Official docs thoroughly document plugin registration via `enabledPlugins` and `--plugin-dir`
- Architecture: HIGH -- Plugin namespace derivation from `name` field is explicitly documented. The plugin structure is already correct.
- Pitfalls: HIGH -- The `settings.local.json` bug is confirmed via GitHub issue with reproduction steps. The "draft" reference inventory is based on direct grep of actual files.

**Research date:** 2026-02-27
**Valid until:** 2026-03-29 (30 days -- stable domain, plugin system unlikely to change significantly)
