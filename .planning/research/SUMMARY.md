# Project Research Summary

**Project:** Milestone v3.0 — Distribution Ready (dprea/content-coach)
**Domain:** Claude Code plugin public distribution via GitHub marketplace
**Researched:** 2026-02-27
**Confidence:** HIGH with one known testing gap (path resolution post-marketplace-install)

## Executive Summary

The content-coach plugin (v3.1.0) is fully functional and feature-complete. Milestone 3 is not a build milestone — it is a distribution milestone. The goal is to make a working internal tool credible, installable, and understandable to strangers who have never seen the author's project directory. Research across four dimensions converges on the same three-phase structure: metadata and structure cleanup, documentation rewrite, end-to-end validation. The plugin requires no new code; it requires correctness in JSON files, accuracy in markdown, and a verified install path from GitHub to working coaching session.

The single highest-risk item identified across all four research files is path resolution. Skills currently reference plugin-bundled content (coaching principles, hook templates, frameworks) using paths anchored to `.claude/plugins/coach/content/...`. When the plugin is installed via marketplace, it is copied to `~/.claude/plugins/cache/coach/` — not to `.claude/plugins/coach/`. If those paths break post-installation, the plugin's coaching guidance becomes inaccessible to new users. This cannot be fixed by documentation; it requires testing with `--plugin-dir` pointing to a non-default location, and a full end-to-end install from the GitHub URL before the repo goes public. Everything else in Milestone 3 is polish; path resolution is the one item that could make the plugin non-functional for strangers.

The second category of risk is first-impression failures: placeholder text in README and LICENSE, a CHANGELOG that stops at v2.0.0 while the plugin reports v3.1.0, and a README written from the inside out (here's what exists) rather than the outside in (here's what you get). These are not difficult to fix, but they are the difference between a plugin that earns a second look and one that signals "not ready for you." The mchowning pattern — philosophy section first, usage example, then command reference — is the recommended README structure. The current README inverts this, leading with technical architecture before the user knows what the plugin is.

## Key Findings

### Recommended Stack

See [STACK.md](.planning/research/STACK.md) for full detail.

The distribution stack is the Claude Code plugin system itself: file conventions, JSON schemas, and CLI commands. No build tools, no package managers, no compilation. The plugin is pure markdown and JSON. The primary structural change is a file reorganization: move the plugin directory from `.claude/plugins/coach/` (a development path) to `plugins/coach/` at the repo root, and move the marketplace manifest from `.claude/plugins/.claude-plugin/marketplace.json` to `.claude-plugin/marketplace.json` at the repo root. The repo itself becomes the marketplace. After this reorganization, the two-command install flow works:

```
/plugin marketplace add dprea/content-coach
/plugin install coach@content-coach
```

**Core files and their current state:**
- `marketplace.json` — version stuck at 2.0.0 (plugin.json says 3.1.0); missing `homepage`, `repository`, `category` fields; source path `./coach` will need to become `./plugins/coach` after reorganization
- `plugin.json` — version correct at 3.1.0; missing `homepage` and `repository` fields
- `settings.json` — correct as-is; `{"agent": "coach"}` activates the coaching agent as default behavior
- `LICENSE` — has `[PLACEHOLDER: year]` and `[PLACEHOLDER: author name]`; needs `Copyright (c) 2026 Dustin Rea`
- `CHANGELOG.md` — missing v3.0.0 and v3.1.0 entries; v1.0.0 entry has placeholder date
- `README.md` — 3 PLACEHOLDER instances; install commands non-functional; generation language misrepresents coaching behavior
- `.gitignore` — does not exist; user data, development artifacts, and OS files have no protection

**Version precedence rule:** When `version` appears in both `marketplace.json` and `plugin.json`, `plugin.json` wins silently. Current state: marketplace.json says 2.0.0, plugin.json says 3.1.0. Installation is not broken, but the marketplace shows a stale version. Best practice for relative-path plugins: set version in `plugin.json` only, or keep both files manually synchronized. Either way, sync both to 3.1.0 now.

### Expected Features

See [FEATURES.md](.planning/research/FEATURES.md) for full detail.

For a distribution milestone, "features" are documentation requirements — what the README and supporting files must provide for a stranger to successfully install, understand, and use the plugin.

**Must have (P0 — required before repo goes public):**
- Working installation commands — replace all 3 PLACEHOLDER instances with `dprea/content-coach`
- Accurate skills table — add missing `/coach:add-proven-hook`; update descriptions to reflect coaching (not generation) behavior for all 11 skills
- One-liner value proposition — opening paragraph must lead with "what this is" before listing features
- `plugin.json` completeness — add `homepage` and `repository` fields
- `marketplace.json` version sync — align to 3.1.0
- LICENSE file — replace placeholders with `Copyright (c) 2026 Dustin Rea`
- Zero placeholders — no PLACEHOLDER, TODO, TBD, or XXX in any distribution file

**Should have (P1 — include in launch README):**
- "What Makes This Different" section — explicitly state the coaching-not-generation philosophy; without this, the plugin is indistinguishable from AI content generators
- Coaching agent documentation — the conversational coach is a primary feature currently absent from the README entirely

**Defer (P2 — add after initial public release):**
- Example session walkthrough — highest-value differentiator; requires running an actual session and editing it to ~30-40 lines; add within first week post-launch
- Getting started guide — walk through the first 15 minutes: setup, new-brand, add-sample, first write session
- Architecture quick reference — restructure existing content directory section for clarity

**Future (v2+ or when feedback warrants):**
- Screenshots or GIF of coaching session in terminal
- Separate GETTING_STARTED.md when README length becomes unwieldy
- Official Anthropic marketplace submission

**Anti-features to avoid:**
- Exhaustive SKILL.md documentation embedded in README — becomes 2,000+ lines; users bounce
- Marketing language — the plugin's own anti-AI-ism guardrails flag "unlock," "revolutionize," "game-changer"; using them in the README is ironic
- Meaningless badges — no CI/CD, no build pipeline; badges would signal cargo-culting, not quality

### Architecture Approach

See [ARCHITECTURE.md](.planning/research/ARCHITECTURE.md) for full detail.

The plugin uses a two-layer architecture that is already correctly designed but incorrectly positioned for distribution. The marketplace-as-repo pattern (verified against Anthropic's own demo marketplace) puts `.claude-plugin/marketplace.json` at the repo root and plugins in a `plugins/` subdirectory. This is a file reorganization, not an architectural change.

**Major components:**

1. **Marketplace layer** — `.claude-plugin/marketplace.json` at repo root; catalogs the coach plugin; `source` field must point to `./plugins/coach` after reorganization
2. **Plugin directory** — `plugins/coach/`; contains all skills, agents, content, settings; copied wholesale to `~/.claude/plugins/cache/` on install
3. **Skills** (11) — each a SKILL.md with optional supporting files; referenced via relative paths from the skill directory; the path resolution question is whether tool instructions (Glob, Read) in skill content resolve against the project working directory or the plugin's cache location
4. **Plugin-bundled content** — `plugins/coach/content/`; hook templates, frameworks, playbooks, coaching principles; must be inside the plugin directory to survive the cache copy; currently referenced by hardcoded paths that will break after marketplace install
5. **User content** — `content/` in the user's project (NOT in the plugin repo); created by `/coach:setup`; brand profiles, samples, drafts, ideas bank

**Critical path resolution constraint:** Supporting files referenced in SKILL.md via relative markdown links are resolved relative to the skill's own directory (confirmed by official docs). Tool instructions (Glob, Read) in skill content are resolved relative to the user's project working directory. This means any skill that uses `Read` or `Glob` tool instructions to find plugin-bundled content at `.claude/plugins/coach/content/...` will break when installed via marketplace, because that path does not exist in the user's project directory.

### Critical Pitfalls

See [PITFALLS.md](.planning/research/PITFALLS.md) for full detail.

1. **Path resolution breaks after marketplace install** — Skills reference plugin-bundled content via `.claude/plugins/coach/content/...`. That path does not exist when the plugin lives at `~/.claude/plugins/cache/coach/`. Must audit all skill files for hardcoded plugin paths; convert to relative path references or restructure content into skill supporting files. Validate with `--plugin-dir` pointing to a non-default location before publishing. This is the only potential functional failure in Milestone 3; everything else is documentation.

2. **Version drift between marketplace.json and plugin.json** — marketplace.json says 2.0.0, plugin.json says 3.1.0. `plugin.json` wins silently; update check behavior becomes unpredictable. Fix: sync both to 3.1.0, or remove version from marketplace.json entirely and let plugin.json be sole authority.

3. **PLACEHOLDER text ships to production** — 6 confirmed instances across README (3), LICENSE (2), CHANGELOG (1). Fix: global search before any public push; `grep -ri "placeholder" . --include="*.md" --include="LICENSE"` must return zero results.

4. **Untested install flow from fresh clone** — README documents a flow that has never been executed from a clean environment. Install commands contain placeholders. Directory structure may not survive the cache pipeline. Fix: end-to-end install test from a different machine or clean directory after all structural changes are complete.

5. **README generation language sets wrong expectations** — README uses "generate hooks," "generate content ideas," "generating a replacement." Plugin was reworked in Milestone 2 to be coaching-first, not generation-first. Users who read "generate" expect a content generator; they get a coach who asks questions. Fix: audit every sentence for generation-vs-coaching alignment; `grep -i "generat" README.md` results must either reflect actual generation behavior or be replaced.

## Implications for Roadmap

All four research files independently identify the same phase structure. The ordering is driven by hard dependencies: you cannot validate what has not been fixed, and you cannot document what has not been correctly structured.

### Phase 1: Metadata and Structure Cleanup

**Rationale:** These items are prerequisites for everything that follows. The repo directory structure must match the Claude Code marketplace pattern before install commands can be tested or documented accurately. Placeholders must be resolved before the documentation phase can write around correct values. Version must be synced before validation can confirm correct behavior. This phase contains zero creative or editorial work — it is mechanical correctness.

**Delivers:** A repo that is structurally correct and could be installed by a stranger, even before documentation is polished. All distribution blockers removed.

**Addresses:** TS-1, TS-4, TS-5, TS-6, TS-7 from FEATURES.md table stakes

**Avoids:** Pitfalls 1 (path resolution), 2 (version drift), 3 (placeholder text), 9 (dev artifacts in distribution)

**Specific work items:**
- Reorganize repo: move marketplace.json to `.claude-plugin/marketplace.json`; move plugin to `plugins/coach/`; update marketplace source path from `./coach` to `./plugins/coach`
- Update marketplace.json: version 3.1.0, add `homepage`, `repository`, `category` fields
- Update plugin.json: add `homepage` and `repository` fields
- Fix LICENSE: `Copyright (c) 2026 Dustin Rea`
- Create `.gitignore`: exclude `content/`, `.planning/`, `.claude/`, `.DS_Store`
- Audit all skill SKILL.md files for hardcoded `.claude/plugins/coach/content/` paths; convert to relative path references
- Run `claude plugin validate .` to confirm structural correctness before proceeding

**Research flag:** NONE needed. All fixes are verified against official docs; correct answers are known.

---

### Phase 2: Documentation Rewrite

**Rationale:** Depends on Phase 1 because documentation must reference the correct GitHub URL, install commands, version number, and skill count. Writing documentation around incorrect metadata creates rework. This phase is entirely editorial: reframe the README from inside-out to outside-in, add the coaching philosophy and agent sections that are currently absent, align all language with the v2.0 coaching paradigm, and complete the CHANGELOG.

**Delivers:** A README a stranger can read in 3 minutes and leave feeling confident enough to install. All generation language replaced with coaching language where behavior is actually coaching. CHANGELOG complete through v3.1.0. Prerequisites section added.

**Addresses:** DF-2 (What Makes This Different), DF-7 (Coaching Agent Docs), TS-2 (Accurate Skills Table), TS-3 (One-Liner Value Prop) from FEATURES.md

**Avoids:** Pitfalls 6 (CHANGELOG gaps), 7 (no user journey), 8 (generation language), 10 (no prerequisites), 11 (fragile counts)

**Recommended README structure (per FEATURES.md research):**
1. Title + one-liner value proposition
2. "What Makes This Different" — 5-8 lines on coaching philosophy; the plugin asks questions, the author writes every word
3. Quick Start — install commands plus first 5 commands (setup through first write session)
4. Skills — complete 11-skill table with coaching-accurate descriptions
5. Coaching Agent — 4-6 lines on conversational mode; currently absent from README entirely
6. How It Works — storage model, voice calibration, dual-search (existing content, restructured)
7. Supported Platforms
8. License

**Specific work items:**
- Rewrite README opening with one-liner and philosophy section; no marketing language
- Update skills table: add `/coach:add-proven-hook`, update descriptions for coaching accuracy, read all 11 SKILL.md `description` fields as canonical source
- Add coaching agent section
- Replace generation language in all places where behavior is actually coaching
- Add prerequisites section with Claude Code version requirement
- Complete CHANGELOG: add v3.0.0 and v3.1.0 entries, backfill v1.0.0 date
- Verify framework and template counts against `ls` output; remove hard-coded numbers or verify them
- Create minimal CONTRIBUTING.md (20-30 lines; basic testing instructions, file structure, PR guidance)

**Research flag:** NONE for structure and content (well-established README patterns, sources documented). MEDIUM if adding example session walkthrough — requires running an actual session and editing it for clarity; editorial judgment required.

---

### Phase 3: Validation

**Rationale:** Must be last. Testing before Phase 1 is complete will fail on structural issues. Testing before Phase 2 is complete will find documentation inaccuracies that do not reflect the final state. Validation means: can a stranger follow the README from a fresh install on a clean environment and end up in a working coaching session?

**Delivers:** Verified install flow from a clean environment. Confirmed that all skill content paths resolve correctly after marketplace install. A launch checklist with zero open items.

**Avoids:** Pitfall 4 (name collision breaks Linux install — currently safe: `coach` != `content-coach`; confirm names have not changed), Pitfall 5 (untested install flow)

**Specific work items:**
- Run `claude plugin validate .` from repo root
- Test with `--plugin-dir ./plugins/coach` from a project directory that is NOT the content-coach repo; verify all 11 skills load and plugin-bundled content paths resolve
- Test the full marketplace flow from a clean environment: `marketplace add dprea/content-coach`, then `plugin install coach@content-coach`
- Walk through README Quick Start verbatim; execute every command exactly as written
- Verify all 11 skills are available and coaching agent activates
- Confirm plugin name (`coach`) does not equal marketplace name (`content-coach`)
- Document any issues found; loop back to Phase 1 or 2 as needed before declaring launch-ready

**Research flag:** HIGH — path resolution behavior for marketplace-installed plugins referencing plugin-internal content via tool instructions can only be resolved by running the test, not by reading documentation. ARCHITECTURE.md Open Question 1 explicitly flags this as requiring validation.

---

### Phase Ordering Rationale

- **Phase 1 before Phase 2:** The README must reference the correct GitHub URL, install commands, version, and skill counts. Writing documentation around incorrect or placeholder values creates rework when those values are fixed.
- **Phase 1 before Phase 3:** Install flow testing requires the correct directory structure. Testing before reorganization will produce structural failures that are not meaningful signals about content quality.
- **Phase 2 before Phase 3:** Validation includes reading the README as a stranger would. A README with missing sections, generation language, or stale skill descriptions fails the stranger test even if the install flow is technically correct.
- **The path resolution issue spans Phase 1 and Phase 3:** Identifying hardcoded paths and converting them belongs in Phase 1 (mechanical fix). Verifying that those conversions work correctly belongs in Phase 3 (testing). This is the only item that cannot be fully resolved in a single phase — it requires both fix and validation.

### Research Flags

**Requires execution during Phase 3 (cannot be resolved by reading documentation):**
- Path resolution for plugin-internal content via Glob/Read tool instructions in skill markdown — ARCHITECTURE.md explicitly flags as MEDIUM confidence and requires validation
- Dual-search content pattern (skills searching both plugin-bundled and user-created content) — depends on path resolution behavior post-marketplace-install; may need restructuring if tool instructions cannot find plugin-internal files
- Settings.json agent activation via marketplace install — HIGH confidence per docs but not yet tested end-to-end for this plugin

**Standard patterns (no research phase needed):**
- Phase 1 (Metadata Cleanup): all correct values are documented in official Claude Code docs; the work is mechanical
- Phase 2 (Documentation): README best practices are well-established; mchowning/claude-code-plugins is the validated structural model
- Phase 3 (Validation): `claude plugin validate` and `--plugin-dir` testing are documented; execution is the only uncertainty

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack / Distribution Mechanics | HIGH | All findings verified against official Claude Code docs at code.claude.com; Anthropic's own marketplace.json used as schema reference |
| Features / Documentation Requirements | HIGH | README best practices are mature and multiply-sourced; plugin manifest requirements confirmed against official schema |
| Architecture — Directory Structure | HIGH | Marketplace-as-repo pattern verified against Anthropic's demo marketplace; migration path is fully specified |
| Architecture — Path Resolution | MEDIUM | Official docs confirm relative path links from SKILL.md work; Glob/Read tool instruction behavior for plugin-internal files after marketplace install needs testing |
| Pitfalls | HIGH | Pitfalls 1-3 and 9 confirmed by direct codebase audit; Pitfall 4 confirmed by GitHub issue #24389; Pitfall 5 is a logical consequence of undocumented install flow |

**Overall confidence:** HIGH with one known testing gap.

### Gaps to Address

- **Path resolution post-marketplace-install (ARCHITECTURE Open Question 1):** When a marketplace-installed skill instructs Claude to Glob or Read plugin-internal files, does the path resolve against the project working directory (where the file does not exist) or the plugin's cache location? Handle in Phase 1 by auditing and converting hardcoded paths to relative references; confirm during Phase 3 testing. If tool instructions cannot find plugin-internal files, the fallback is to restructure coaching content into skill supporting files within each skill directory.

- **Skill description accuracy before Phase 2:** The README skills table is incomplete (10 of 11 skills) and uses stale language from pre-Milestone 2. Before writing Phase 2 documentation, read all 11 SKILL.md `description` fields directly — do not rely on memory or the current README.

- **Minimum Claude Code version:** The plugin uses marketplace install, agent activation via settings.json, and other features introduced in Claude Code 1.x. The minimum supported version must be confirmed before the Prerequisites section can be written accurately.

## Sources

### Primary (HIGH confidence)
- [Discover and install plugins — Claude Code Docs](https://code.claude.com/docs/en/discover-plugins) — install flow, marketplace commands, scopes, auto-updates
- [Create and distribute a plugin marketplace — Claude Code Docs](https://code.claude.com/docs/en/plugin-marketplaces) — marketplace.json schema, version resolution, validation, GitHub hosting
- [Plugins reference — Claude Code Docs](https://code.claude.com/docs/en/plugins-reference) — plugin.json schema, directory structure, caching behavior, path resolution
- [Create plugins — Claude Code Docs](https://code.claude.com/docs/en/plugins) — plugin creation, --plugin-dir testing, settings.json behavior
- [Anthropic demo marketplace.json](https://github.com/anthropics/claude-code/blob/main/.claude-plugin/marketplace.json) — real-world marketplace-as-repo pattern reference
- Direct codebase audit of README.md, LICENSE, CHANGELOG.md, marketplace.json, plugin.json

### Secondary (MEDIUM confidence)
- [Make a README](https://www.makeareadme.com/) — essential sections, patterns, anti-patterns
- [Command Line Interface Guidelines](https://clig.dev/) — "lead with examples," progressive disclosure, first-run experience
- [mchowning/claude-code-plugins](https://github.com/mchowning/claude-code-plugins) — closest model for README structure: philosophy + workflow + command reference
- [awesome-claude-code-plugins](https://github.com/ccplugins/awesome-claude-code-plugins) — documentation quality patterns from top-rated plugins
- [awesome-readme](https://github.com/matiassingers/awesome-readme) — curated README examples, visual element patterns

### Tertiary (LOW confidence — referenced for awareness, not relied on for decisions)
- [Plugin.json name collision — GitHub Issue #24389](https://github.com/anthropics/claude-code/issues/24389) — Linux name collision bug; current naming (coach / content-coach) avoids it
- [Official marketplace plugins fail validation — GitHub Issue #26555](https://github.com/anthropics/claude-code/issues/26555) — metadata field leakage from marketplace.json to cached plugin.json

---
*Research completed: 2026-02-27*
*Supersedes: Milestone 2 SUMMARY.md (2026-02-27)*
*Ready for roadmap: yes*
