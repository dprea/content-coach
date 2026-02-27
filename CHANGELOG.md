# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [2.0.0] - 2026-02-27

### Changed

- **Architecture: separated plugin code from user data.** The plugin no longer ships with pre-made brands or requires forking. Users create their own brands with `/coach:new-brand` after running `/coach:setup`.
- Hook templates and copywriting frameworks are now bundled inside `.claude/plugins/coach/content/` and auto-update with the plugin.
- Skills use dual-search: plugin-bundled templates + user extensions in `content/`. User files override plugin files on same filename.
- Setup skill simplified from 8 steps to 3 (no CLAUDE.md or voice-guide creation needed).
- New-brand skill no longer writes to CLAUDE.md (removed dependency).
- Voice isolation rules embedded directly in write, edit, idea, and hook skills.

### Removed

- Pre-made brand directories (agency, personal, freelance-dev) -- users create their own brands.
- Root CLAUDE.md requirement -- skills are self-contained.
- `.claude/rules/voice-guide.md` -- voice rules embedded in skills.
- Template/framework copying during setup -- plugin-bundled content is always available.

## [1.0.0] - [PLACEHOLDER: release date YYYY-MM-DD]

### Added

- Brand management skills: `/coach:new-brand`, `/coach:edit-brand`, `/coach:list-brands`
- Content library skills: `/coach:add-sample`, `/coach:add-best-post`, `/coach:add-proven-hook`
- Writing skill: `/coach:write` with hook-first workflow and platform formatting
- Editing skill: `/coach:edit` with critique mode and guided writing
- Hook skill: `/coach:hook` for browsing, searching, and generating hooks
- Ideation skill: `/coach:idea` for content ideas and writer's block assistance
- Setup skill: `/coach:setup` for one-command project initialization
- Hook template library with 8 framework categories (contrarian, curiosity-gap, pain-point, question, social-proof, stat-surprise, story, value-promise)
- Content schema documentation via `content/manifest.md`
- Self-contained marketplace for distribution via `/plugin marketplace add`
