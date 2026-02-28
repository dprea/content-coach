# Requirements: v3.0 Distribution Ready

**Defined:** 2026-02-27
**Core Value:** Anyone can clone from GitHub, install, and start coaching -- without asking the author for help.

## v3.0 Requirements

### Metadata Cleanup

- [x] **META-01**: All PLACEHOLDER values replaced with real data (README x3, LICENSE x2, CHANGELOG x1)
- [x] **META-02**: marketplace.json version synced to 3.1.0 with `homepage`, `repository`, `category` fields added
- [x] **META-03**: plugin.json updated with `homepage` and `repository` fields
- [x] **META-04**: .gitignore created excluding user data (`content/`), dev artifacts (`.planning/`), and OS files (`.DS_Store`)

### Repo Structure

- [x] **REPO-01**: Plugin directory moved from `.claude/plugins/coach/` to `plugins/coach/` at repo root (marketplace-as-repo pattern)
- [x] **REPO-02**: marketplace.json moved from `.claude/plugins/.claude-plugin/marketplace.json` to `.claude-plugin/marketplace.json` at repo root
- [x] **REPO-03**: marketplace.json `source` field updated to `./plugins/coach` to reflect new path
- [x] **REPO-04**: All skill SKILL.md files audited for hardcoded `.claude/plugins/coach/content/` paths; converted to work after marketplace install

### Documentation

- [x] **DOCS-01**: README rewritten with outside-in structure: value prop, coaching philosophy, quick start, skills, agent, how it works
- [x] **DOCS-02**: "What Makes This Different" section added -- 5-8 lines on coaching-not-generation philosophy
- [x] **DOCS-03**: Skills table updated: all 11 skills listed with coaching-accurate descriptions (read from SKILL.md `description` fields)
- [x] **DOCS-04**: Coaching agent section added -- explains conversational mode, questions-first behavior, ideas bank integration
- [x] **DOCS-05**: All generation language replaced with coaching language where behavior is actually coaching
- [x] **DOCS-06**: CHANGELOG completed: v3.0.0 and v3.1.0 entries added, v1.0.0 release date filled
- [x] **DOCS-07**: Prerequisites section added with minimum Claude Code version

### Validation

- [ ] **VALD-01**: `claude plugin validate .` passes from repo root with zero errors
- [ ] **VALD-02**: Plugin tested with `--plugin-dir` from a project directory that is NOT the content-coach repo; all 11 skills load and plugin-bundled content paths resolve
- [ ] **VALD-03**: Full marketplace install flow tested from clean environment: `marketplace add dprea/content-coach` then `plugin install coach@content-coach`
- [ ] **VALD-04**: README Quick Start commands executed verbatim from fresh install -- setup, new-brand, and write all work
- [ ] **VALD-05**: Coaching agent activates as default behavior after install

## Future Requirements

Deferred to v4.0 Community Release or later.

- **FUTURE-01**: Example session walkthrough (~30-40 line coaching transcript in README)
- **FUTURE-02**: Getting started guide (first 15 minutes: setup through first coached post)
- **FUTURE-03**: CONTRIBUTING.md (testing instructions, file structure, PR guidance)
- **FUTURE-04**: Screenshots or GIF of coaching session in terminal
- **FUTURE-05**: Community plugin directory submission

## Out of Scope

| Feature | Reason |
|---------|--------|
| CI/CD pipeline | No build step; plugin is pure markdown + JSON |
| Automated testing framework | Validation is manual end-to-end testing |
| Badges in README | No CI/CD to back them; would be cargo-culting |
| Marketing language in README | Plugin's own anti-AI-ism guardrails flag "unlock," "revolutionize" |
| Separate docs site | README is sufficient for a plugin with 11 skills |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| META-01 | Phase 18 | Complete |
| META-02 | Phase 18 | Complete |
| META-03 | Phase 18 | Complete |
| META-04 | Phase 18 | Complete |
| REPO-01 | Phase 18 | Complete |
| REPO-02 | Phase 18 | Complete |
| REPO-03 | Phase 18 | Complete |
| REPO-04 | Phase 18 | Complete |
| DOCS-01 | Phase 19 | Complete |
| DOCS-02 | Phase 19 | Complete |
| DOCS-03 | Phase 19 | Complete |
| DOCS-04 | Phase 19 | Complete |
| DOCS-05 | Phase 19 | Complete |
| DOCS-06 | Phase 19 | Complete |
| DOCS-07 | Phase 19 | Complete |
| VALD-01 | Phase 20 | Pending |
| VALD-02 | Phase 20 | Pending |
| VALD-03 | Phase 20 | Pending |
| VALD-04 | Phase 20 | Pending |
| VALD-05 | Phase 20 | Pending |

**Coverage:**
- v3.0 requirements: 20 total
- Mapped to phases: 20
- Unmapped: 0

---
*Requirements defined: 2026-02-27*
*Last updated: 2026-02-27 after Phase 19 completion*
