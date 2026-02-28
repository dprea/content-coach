# Milestone 3 Pitfalls: Plugin Distribution

**Domain:** Preparing a Claude Code plugin for public GitHub distribution
**Researched:** 2026-02-27
**Confidence:** HIGH (verified against official Claude Code plugin docs + codebase audit) / MEDIUM (community patterns from multiple GitHub issues)

**Scope:** This document covers pitfalls specific to Milestone 3 (public distribution). Milestone 1 pitfalls (context window saturation, brand voice cross-contamination, CLAUDE.md bloat, template-dependent output, filesystem schema lock-in) and Milestone 2 pitfalls (coach that secretly generates, engagement evaluation drift, idea bank scope creep) remain valid but are not repeated here. This document focuses on what goes wrong when taking a working internal plugin and shipping it to strangers.

---

## Critical Pitfalls

Mistakes that prevent installation, break the user's first experience, or erode trust before the plugin gets a fair evaluation.

### Pitfall 1: Version Drift Between marketplace.json and plugin.json

**What goes wrong:**
The version in `marketplace.json` says `2.0.0` but `plugin.json` says `3.1.0`. Claude Code uses the `plugin.json` version as the authority (it "wins silently" per official docs). This means the marketplace advertises one version while the plugin installs another. Users who check versions see a mismatch and lose trust. Worse, Claude Code's update detection uses the version to determine cache paths -- if the marketplace version and the installed version disagree, update behavior becomes unpredictable.

This is already present in the current codebase: `marketplace.json` declares version `2.0.0` while `plugin.json` declares `3.1.0`.

**Why it happens:**
During development, plugin.json gets bumped with each feature change, but marketplace.json is updated less frequently -- it feels like "distribution metadata" rather than "plugin metadata." The official docs warn about this: "When possible, avoid setting the version in both places. The plugin manifest always wins silently, which can cause the marketplace version to be ignored."

**How to avoid:**
- For relative-path plugins (which this is -- `"source": "./coach"`), set the version ONLY in `marketplace.json`, not in `plugin.json`. The official docs recommend this exact approach: "For relative-path plugins, set the version in the marketplace entry."
- Alternatively, if keeping version in both places, add a pre-commit check or pre-release checklist item that verifies both files show the same version.
- Document in CONTRIBUTING.md or a release checklist: "When bumping version, update BOTH marketplace.json and plugin.json."

**Warning signs:**
- `marketplace.json` version and `plugin.json` version disagree (grep for `"version"` in both files)
- CHANGELOG.md entries that don't correspond to either version number
- Users reporting "I installed 2.0.0 but it says 3.1.0"

**Phase to address:** Metadata Cleanup (first phase -- this blocks all testing)

---

### Pitfall 2: PLACEHOLDER Text Ships to Production

**What goes wrong:**
Users clone the repo and see `[PLACEHOLDER: OWNER/coach-plugin]` in the README Quick Start section. They don't know what to replace it with. The LICENSE says `[PLACEHOLDER: year] [PLACEHOLDER: author name]`, which makes the legal status ambiguous. The CHANGELOG says `[PLACEHOLDER: release date YYYY-MM-DD]` for v1.0.0, which signals the project isn't actually released.

Current count of PLACEHOLDER instances in distribution files:
- `README.md`: 3 occurrences (lines 9, 24, 112) -- all for GitHub repo URL
- `LICENSE`: 2 occurrences (line 3) -- year and author name
- `CHANGELOG.md`: 1 occurrence (line 26) -- v1.0.0 release date

**Why it happens:**
PLACEHOLDERs are a good development practice -- they mark decisions that haven't been made yet. The problem is when the transition from "development" to "distribution" doesn't include a sweep for PLACEHOLDERs. Authors know what the placeholders should be (they use the plugin daily) so they stop noticing them.

**How to avoid:**
- Run `grep -r "PLACEHOLDER" .` before every release. Zero results is the only passing condition.
- Replace all PLACEHOLDERs in the first distribution phase, before any other documentation work.
- For the LICENSE: `Copyright (c) 2026 Dustin Rea` (use actual year and name from plugin.json author field).
- For the README: Replace with the actual GitHub org/repo once it's created.
- For the CHANGELOG: Use the actual date when v1.0.0 shipped, or the date of the first public commit.

**Warning signs:**
- `grep -ri "placeholder\|TODO\|FIXME\|TBD\|XXX" *.md LICENSE` returns any results
- README Quick Start instructions cannot be followed verbatim by a stranger
- LICENSE file has template markers

**Phase to address:** Metadata Cleanup (first phase -- legal and identity files)

---

### Pitfall 3: No .gitignore Exposes Internal and User Files

**What goes wrong:**
The repository currently has NO `.gitignore` file. When users clone and start using the plugin, their brand profiles, writing samples, drafts, and ideas will show up as untracked files. If they commit carelessly, they publish their private content. If the original author pushes without a `.gitignore`, `.DS_Store`, `.planning/`, and other development artifacts ship with the plugin.

For a plugin that stores personal brand voice data, writing samples, and drafts in a `content/` directory, this is a privacy and usability issue, not just a housekeeping one.

**Why it happens:**
The repo started as a personal project where the author IS the only user. A `.gitignore` wasn't needed because the author knew what to commit. Distribution changes the audience: strangers need guardrails.

**How to avoid:**
- Create a `.gitignore` that excludes at minimum:
  - `.DS_Store` and OS files
  - `.planning/` (internal development artifacts)
  - `content/brands/` (user-specific data -- should NOT be in the plugin distribution repo)
  - Any editor/IDE files
- Decide the distribution boundary: what ships with the plugin vs. what users create. The plugin ships `.claude/plugins/coach/` (code) but NOT `content/brands/` (data).
- Consider whether the distribution repo should be a separate repo from the author's working project, or if `.gitignore` is sufficient to separate concerns.

**Warning signs:**
- No `.gitignore` in root (current state)
- `git status` shows `.DS_Store` as untracked (current state)
- `.planning/` directory would ship with clone
- User data directories are tracked in the distribution repo

**Phase to address:** Metadata Cleanup (first phase -- must exist before first public push)

---

### Pitfall 4: Plugin Name Collides with Marketplace Name

**What goes wrong:**
If the `name` field in `plugin.json` matches the marketplace name in `marketplace.json`, installation fails on Linux systems with a cryptic `EXDEV: cross-device link not permitted` error. This happens because Claude Code stages files at `cache/<plugin-name>` then moves them to `cache/<marketplace>/<plugin>/<version>`. When the names match, the destination becomes nested inside the staging directory, triggering a cross-filesystem rename that fails on Linux tmpfs.

Currently: `plugin.json` name is `"coach"` and `marketplace.json` name is `"content-coach"`. These are different, so this pitfall is NOT currently triggered. But it is a landmine for the future if either name changes.

**Why it happens:**
This is a documented Claude Code bug (GitHub issue #24389). There is no validation or helpful error message -- it silently fails. Plugin authors who test only on macOS (where tmp and home are on the same filesystem) never encounter it.

**How to avoid:**
- Verify that `plugin.json` `name` and `marketplace.json` `name` are different strings. They are currently (`coach` vs `content-coach`) -- do not change them to match.
- Add this as a release checklist item: "Confirm plugin name !== marketplace name."
- Test installation on Linux (or at least document this known platform issue).

**Warning signs:**
- `plugin.json` `name` field equals `marketplace.json` `name` field
- Installation reports succeed on macOS but fail on Linux
- Users report EXDEV errors

**Phase to address:** Validation (verify during end-to-end testing phase)

---

### Pitfall 5: README Describes Install Flow That Doesn't Work

**What goes wrong:**
The Quick Start section instructs users to run `/plugin marketplace add [PLACEHOLDER: OWNER/coach-plugin]` followed by `/plugin install coach@content-coach`. But this flow has never been tested end-to-end from a fresh clone. Possible failures include:
- The marketplace.json path structure is wrong for GitHub-hosted distribution
- The `source: "./coach"` relative path doesn't resolve after GitHub clone
- The plugin directory structure doesn't match what Claude Code expects after caching
- Permissions or file references break when the plugin is copied to `~/.claude/plugins/cache/`

A README that shows an install flow nobody has actually run is worse than no README -- it wastes the user's first impression on an error they can't diagnose.

**Why it happens:**
The author develops and tests the plugin locally (it's already in their `.claude/plugins/`). They never go through the actual install-from-GitHub flow because the plugin is already installed. The README describes the intended flow, not the verified flow.

**How to avoid:**
- Before publishing: clone the repo to a fresh directory (or a different machine), follow the README instructions step by step, and verify every command works.
- Test both flows: `marketplace add` from GitHub URL, AND local testing from a clone.
- Document the exact marketplace add command with the real GitHub URL (not a placeholder).
- Run `claude plugin validate .` from the repo root to catch structural issues.
- After install, verify all 11 skills are available and load correctly.

**Warning signs:**
- README Quick Start has never been executed by anyone except the author
- Install commands contain placeholders
- No record of end-to-end install testing
- `claude plugin validate .` has never been run against the repo

**Phase to address:** Validation (dedicated end-to-end testing phase after all cleanup is done)

---

## Moderate Pitfalls

Mistakes that cause confusion or erode confidence but don't prevent installation.

### Pitfall 6: CHANGELOG Tells a Confusing Version Story

**What goes wrong:**
The CHANGELOG shows v1.0.0 (with a placeholder date) and v2.0.0 (2026-02-27), but plugin.json says v3.1.0. There are no entries for v3.0.0 or v3.1.0. Users who check the CHANGELOG see a project that apparently hasn't been updated since v2.0.0, even though the plugin reports itself as v3.1.0. This creates a "is this maintained?" signal that discourages adoption.

**Why it happens:**
Version bumps happened in plugin.json during development, but the CHANGELOG wasn't updated to match. The CHANGELOG was treated as a formal document that only gets updated at "real" milestones, while plugin.json version was bumped more casually.

**How to avoid:**
- Decide on the release version for public distribution (probably v3.1.0 since that's what the plugin currently says, or start fresh at v1.0.0 for the public release).
- Write CHANGELOG entries for every version the public will see. If consolidating, clearly mark it: "## [3.1.0] - 2026-XX-XX (Initial Public Release)" with all features listed.
- Going forward: CHANGELOG entry is a required step for every version bump. No version in plugin.json without a corresponding CHANGELOG section.

**Warning signs:**
- Version numbers in CHANGELOG don't reach the current plugin.json version
- Gaps in version sequence without explanation
- Placeholder dates in any CHANGELOG entry

**Phase to address:** Documentation (after metadata cleanup, before validation)

---

### Pitfall 7: README Describes the Plugin but Not the User's Journey

**What goes wrong:**
The README lists 11 skills, explains the storage model, describes dual-search, and documents the directory structure. What it doesn't do: tell a first-time user what this plugin actually does for them, what the experience feels like, or what to do after `setup` and `new-brand`. The README is a reference manual for someone who already decided to use the plugin, not a pitch for someone evaluating it.

Specific gaps:
- No "What is this?" section that explains the value proposition in user terms (not technical terms)
- No example session showing what a coaching interaction looks like
- No "What you'll need" prerequisites section (do they need Claude Code installed? What version?)
- No "After setup" guide showing the typical workflow progression: setup, new-brand, add samples, write
- The development section says "Run any skill directly" but doesn't explain what that means or looks like

**Why it happens:**
The author knows what the plugin does because they built it. The README was written from inside-out (here's what exists) rather than outside-in (here's what you get). This is the most common README failure in open source: comprehensive technical documentation that leaves newcomers stranded.

**How to avoid:**
- Add a "What is Coach?" section at the very top that describes the user benefit in one paragraph, before any code or commands.
- Add a "Prerequisites" section: Claude Code version, terminal requirements, etc.
- Add a "Your First Session" guide that walks through: install, setup, new-brand, add a sample, write first post. This can be a separate GETTING-STARTED.md linked from the README.
- Include one concrete example of what a coaching interaction looks like (input/output snippet).
- Move technical details (dual-search, storage model) below the getting-started content, or into a separate ARCHITECTURE.md for contributors.

**Warning signs:**
- A first-time user can't answer "what does this do for me?" from the first screen of the README
- The README has no section for prerequisites or requirements
- There's no example of actual plugin usage (not just command names)
- Skills table lists commands but doesn't show what happens when you run them

**Phase to address:** Documentation (dedicated documentation rewrite phase)

---

### Pitfall 8: README Language Misrepresents the Plugin's Behavior

**What goes wrong:**
The README uses "generation" language in several places (`"hook selection or generation"`, `"generating a replacement"`, `"generate hooks"`, `"generate content ideas"`), but the plugin was reworked in Milestone 2 to be a coaching tool, not a generation tool. Users who read "generate" expect the plugin to write content for them. When the coaching workflow asks them to write and then provides feedback, they feel the plugin is broken or underpowered.

This expectation mismatch is the single fastest path to a negative first impression.

**Why it happens:**
The README was written during or shortly after Milestone 1 (which was generation-focused). Milestone 2 reworked the skills to be coaching-oriented, but the README wasn't fully updated to reflect the philosophical shift. Some generation language is accurate (hook generation is still a feature), but the overall framing should emphasize coaching.

**How to avoid:**
- Audit every sentence in the README for generation-vs-coaching alignment.
- Replace "generate" with coaching-appropriate language where the plugin actually coaches: "develop ideas" instead of "generate ideas", "craft hooks with you" instead of "generate hooks".
- Keep "generate" only where the plugin genuinely generates (if hook generation is still a pure generation step, that's fine to say).
- The README opening paragraph is good ("acts as a content coach") -- ensure the rest of the file follows through on that framing.

**Warning signs:**
- `grep -i "generat" README.md` returns results that describe coaching features
- Skills table descriptions use generation verbs for coaching behaviors
- Users report "I expected it to write for me"

**Phase to address:** Documentation (README rewrite must align with v2.0 coaching identity)

---

### Pitfall 9: Distribution Repo Ships Development Artifacts

**What goes wrong:**
Users clone the repo and find `.planning/` with dozens of phase plans, research documents, summaries, and debug logs. They also find `.claude/settings.local.json` with the author's personal permission settings. These artifacts signal "this is someone's working directory" rather than "this is a polished tool." They also clutter the file tree and confuse users who think these files are part of the plugin.

**Why it happens:**
The development repo and the distribution repo are currently the same repo. All the GSD planning files, phase artifacts, and debug logs are mixed in with the distributable plugin code. This is fine during development but inappropriate for distribution.

**How to avoid:**
- Option A (recommended): Use `.gitignore` to exclude `.planning/`, `.claude/settings.local.json`, and any other development-only files from the distribution.
- Option B: Create a separate distribution repo that contains only the distributable files (plugin code, README, LICENSE, CHANGELOG, marketplace.json).
- Option C: Use a release branch that strips development artifacts.
- Regardless of approach, audit `git ls-files` before the first public push to verify only distribution-appropriate files are included.

**Warning signs:**
- `.planning/` directory is tracked in git
- `git ls-files` shows files a user would never need (phase plans, research, debug logs)
- `.claude/settings.local.json` with author's personal permissions is tracked
- Users open issues asking "what is .planning/ for?"

**Phase to address:** Metadata Cleanup (decide distribution boundary before first push)

---

### Pitfall 10: No Prerequisites or Compatibility Information

**What goes wrong:**
Users try to install the plugin on an older version of Claude Code that doesn't support the marketplace system, or on a Claude Code version where plugin APIs have changed. The README doesn't specify what Claude Code version is required. Since the Claude Code plugin ecosystem is young and evolving rapidly, version compatibility is not something users can assume.

**Why it happens:**
The author always has the latest Claude Code version. They don't think about compatibility because their environment always works.

**How to avoid:**
- Add a "Requirements" section to the README specifying the minimum Claude Code version.
- Test on the oldest Claude Code version you want to support.
- If the plugin uses features specific to recent Claude Code versions (marketplace system, agent support, settings.json), document those requirements.
- Consider adding a version check in the setup skill that warns if the Claude Code version is too old (if such detection is possible).

**Warning signs:**
- README has no mention of Claude Code version requirements
- Plugin uses features (agents, settings.json, marketplace install) without documenting when those were introduced
- Users report install failures on older Claude Code versions

**Phase to address:** Documentation (add to README and getting-started guide)

---

## Minor Pitfalls

Mistakes that cause friction but are quickly resolved.

### Pitfall 11: The "10 Frameworks" Count Is Fragile

**What goes wrong:**
The README says "10 copywriting frameworks" and lists them by name. If a framework is added or removed during a future update, the README count becomes wrong. Users who count and find a mismatch lose confidence in the documentation's accuracy.

**Why it happens:**
Hard-coded counts in documentation always drift from reality over time. Every content addition requires updating every place that references a count.

**How to avoid:**
- Either remove specific counts from the README (say "copywriting frameworks" instead of "10 copywriting frameworks") or establish a release checklist that verifies counts match actual file counts.
- A quick verification: `ls .claude/plugins/coach/content/frameworks/formulas/ | wc -l` should match the stated count.

**Warning signs:**
- Counts in README don't match `ls` output for the referenced directories
- New templates/frameworks are added without updating README

**Phase to address:** Documentation (verify during README rewrite)

---

### Pitfall 12: Missing CONTRIBUTING.md for Open Source

**What goes wrong:**
Someone wants to contribute (fix a bug, add a framework, improve a skill) but there's no guidance on how to do it. They don't know: Can they add skills? How should they test? What's the PR process? What file structure to follow? Without contribution guidelines, well-intentioned PRs break the plugin's structure.

**Why it happens:**
For a solo project, contribution guidelines feel premature. But the act of publishing on GitHub is an implicit invitation to contribute.

**How to avoid:**
- Create a basic CONTRIBUTING.md covering: how to test locally, plugin directory structure, how to add a skill, how to add a framework/template, PR requirements.
- Keep it short -- even 20 lines is better than nothing.
- Link from README: "See [CONTRIBUTING.md](CONTRIBUTING.md) for development guidelines."

**Warning signs:**
- No CONTRIBUTING.md file exists
- README Development section is sparse (current: 4 lines)
- PRs arrive that break directory conventions

**Phase to address:** Documentation (create during documentation phase, low priority)

---

## Technical Debt Patterns

Shortcuts that seem reasonable but create long-term problems.

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Version only in plugin.json, not in marketplace.json | One fewer file to update | Users see wrong version in marketplace listing; update detection may misbehave | Never for relative-path plugins (official docs say to set version in marketplace.json only) |
| Skipping end-to-end install test | Saves 30 minutes per release | First user to install hits the bug you would have caught; trust is lost permanently | Never for initial public release |
| Hard-coding counts in README | Easy to write, feels comprehensive | Counts drift, documentation becomes unreliable | Acceptable if you verify counts in a release checklist |
| Keeping .planning/ in distribution | No work required | Signals "unpolished internal project" to every visitor | Never for public distribution |
| No .gitignore | One fewer file to maintain | User data (brands, samples) may leak into version control; OS files clutter the repo | Never for a repo that stores user-generated content |

## UX Pitfalls

Common user experience mistakes specific to plugin distribution.

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Quick Start requires a placeholder replacement before it works | User cannot follow instructions; 50%+ will give up immediately | Ship with the actual GitHub URL or remove the install section until the URL exists |
| README leads with technical architecture (storage model, dual-search) | User doesn't know what the plugin does or why they should care | Lead with value proposition and usage example; move architecture to a later section or separate doc |
| No example of what a coaching session looks like | User installs but doesn't understand what "coaching" means in practice | Include a 5-10 line example showing a typical exchange |
| Development section says "Run any skill directly" | New users don't know what this means or how to do it | Show the actual command: "After cloning, open the directory in Claude Code and run `/coach:setup`" |
| CHANGELOG stops at v2.0.0 but plugin is v3.1.0 | User thinks the project is abandoned or poorly maintained | Keep CHANGELOG current with every version bump |

## "Looks Done But Isn't" Checklist

Things that appear complete but are missing critical pieces.

- [ ] **README Quick Start:** Appears complete but contains 3 PLACEHOLDERs that make it non-functional -- verify by running each command verbatim
- [ ] **LICENSE file:** Appears to be MIT but has template markers instead of actual year/author -- verify by reading the copyright line
- [ ] **CHANGELOG:** Appears to follow Keep a Changelog format but has a placeholder date and is missing 2 version entries -- verify by comparing versions to plugin.json
- [ ] **marketplace.json:** Appears valid but version (2.0.0) doesn't match plugin.json (3.1.0) -- verify by diffing version fields
- [ ] **Skills table in README:** Appears to list all skills (11 rows) -- verify by diffing against `ls skills/` output
- [ ] **Install flow:** Appears documented but has never been tested end-to-end from a fresh clone -- verify by actually doing it
- [ ] **.gitignore:** Appears unnecessary (no sensitive files committed) but absence means user content directories have no protection -- verify by checking `git status` for OS artifacts
- [ ] **Plugin directory structure:** Appears correct for local use but may not survive the clone-to-cache pipeline Claude Code uses for installed plugins -- verify by installing from a remote marketplace

## Recovery Strategies

When pitfalls occur despite prevention, how to recover.

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Version mismatch | LOW | Update both files to the same version, push, tell users to run `/plugin marketplace update` |
| PLACEHOLDER in production | LOW | Replace values, push. Users who already cloned will see fix on next pull. |
| Missing .gitignore | LOW | Add .gitignore, but existing clones may already have user data committed. Add instructions for cleanup. |
| Install flow broken | MEDIUM | Fix the structural issue, push, update README. But users who already tried and failed may not come back. |
| README sets wrong expectations | MEDIUM | Rewrite README, but users who already installed expecting generation won't re-read it. May need in-plugin messaging. |
| Development artifacts in distribution | LOW | Add to .gitignore, remove from tracking. But git history retains them forever unless you rewrite history (don't). |
| Name collision breaks Linux install | HIGH | Requires renaming either the plugin or marketplace, which breaks existing installations. Prevent, don't recover. |

## Pitfall-to-Phase Mapping

How roadmap phases should address these pitfalls.

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| P1: Version drift | Metadata Cleanup | `grep "version" marketplace.json plugin.json` shows same value (or version only in marketplace.json) |
| P2: PLACEHOLDER text | Metadata Cleanup | `grep -r "PLACEHOLDER" . --include="*.md" --include="LICENSE"` returns zero results |
| P3: No .gitignore | Metadata Cleanup | `.gitignore` exists, `git status` shows no OS artifacts or planning files |
| P4: Name collision | Validation | `plugin.json` name !== `marketplace.json` name (currently safe: coach !== content-coach) |
| P5: Untested install flow | Validation | End-to-end install test passes from a fresh clone on a different machine/directory |
| P6: CHANGELOG gaps | Documentation | CHANGELOG versions match plugin.json; no placeholder dates; entries exist for all versions |
| P7: No user journey | Documentation | README has "What is this?", prerequisites, and getting-started content before technical details |
| P8: Generation language | Documentation | `grep -i "generat" README.md` returns only results where generation is the actual behavior |
| P9: Dev artifacts in dist | Metadata Cleanup | `git ls-files` shows no .planning/, no settings.local.json, no debug files |
| P10: No prerequisites | Documentation | README has "Requirements" section listing Claude Code version |
| P11: Fragile counts | Documentation | Counts in README match `ls` output for referenced directories |
| P12: No CONTRIBUTING.md | Documentation | CONTRIBUTING.md exists with basic guidelines (can be minimal) |

## Phase Ordering Rationale

The pitfalls above cluster into three natural phases:

**Phase 1: Metadata Cleanup** (P1, P2, P3, P9)
Fix the files that are objectively broken -- version mismatches, placeholders, missing .gitignore, development artifacts in distribution. These are prerequisites for everything else. No point rewriting the README if the LICENSE still says PLACEHOLDER.

**Phase 2: Documentation** (P6, P7, P8, P10, P11, P12)
Rewrite the user-facing documentation to be accurate, complete, and newcomer-friendly. This depends on Phase 1 being done (you need the correct version number, the real GitHub URL, etc. before writing documentation around them).

**Phase 3: Validation** (P4, P5)
End-to-end testing of the install flow and verification of all previous fixes. This must be last because it tests everything that was fixed in Phases 1 and 2. Validation that happens before all fixes are in place will need to be re-run.

## Sources

- [Create and distribute a plugin marketplace - Claude Code Docs](https://code.claude.com/docs/en/plugin-marketplaces) -- Official docs on marketplace.json schema, plugin sources, version resolution, troubleshooting
- [Plugin.json name collision with marketplace name - GitHub Issue #24389](https://github.com/anthropics/claude-code/issues/24389) -- Documented name collision bug on Linux
- [Official marketplace plugins fail validation - GitHub Issue #26555](https://github.com/anthropics/claude-code/issues/26555) -- Metadata field leakage from marketplace.json to cached plugin.json
- [Claude Code Plugin Template](https://github.com/ivan-magda/claude-code-plugin-template) -- Community template showing recommended structure and CI/CD validation
- [README Checklist](https://github.com/ddbeck/readme-checklist/blob/main/checklist.md) -- Checklist for writing READMEs that serve first-time users
- Codebase audit: README.md, LICENSE, CHANGELOG.md, marketplace.json, plugin.json (all read directly from the repository at `/Users/drea/repos/redhook/content/`)

---
*Pitfalls research for: Claude Code plugin distribution (Milestone 3)*
*Researched: 2026-02-27*
