# Redhook Content Coach

## What This Is

A Claude Code skill that acts as a content coach, writing assistant, researcher, and editor. It knows the user's brands, voice, frameworks, and best-performing content — so every writing session starts with full context instead of a blank slate. It covers the creative and writing process only; scheduling happens elsewhere.

## Core Value

Eliminate the friction between "I should write something" and "here's a polished post" — by providing an AI coach that already knows your voice, your frameworks, and what works for your audience.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Brand profile storage — persist brand identity, voice, ICP, and tone for 3 brands (agency, personal/fractional CTO, freelance dev product) with support for future splits
- [ ] Writing sample library — store sample posts per brand as voice/style reference
- [ ] Best-performing post archive — save top posts per brand with notes on why they worked
- [ ] Hook database — both fill-in-the-blank templates and proven hooks from the user's own content, browsable and searchable
- [ ] Course framework library — store principles, frameworks, and notes from courses (copywriting formulas like PAS/AIDA, content strategy, platform playbooks) in mixed formats (raw notes, summarized principles, reference docs)
- [ ] TOFU/MOFU/BOFU tagging — tag posts by funnel stage, track content mix balance across brands, and optimize each post for its target stage
- [ ] Coaching modes — critique drafts (identify weaknesses, suggest improvements), guide step-by-step writing (hook > body > CTA), and suggest content direction/angles
- [ ] Multi-platform output — write for LinkedIn (long-form posts, carousels), Twitter/X (threads, short posts), newsletter/email, and video scripts (short-form TikTok/Shorts + long-form YouTube)
- [ ] Slash commands — `/draft:write`, `/draft:hook`, `/draft:edit` and similar commands for common writing workflows (all skills use `draft:` prefix)
- [ ] Conversational coaching — natural language interaction for open-ended creative work beyond structured commands
- [ ] Writer's block assistance — help generate ideas, suggest angles, pull from hook database, and get past the blank page

### Out of Scope

- Post scheduling — handled by existing scheduler tool
- Analytics/metrics ingestion — user identifies "best performing" posts manually
- Image/visual creation — text content only
- Social media account management — no API integrations with platforms
- Team collaboration — single-user tool

## Context

- This is a Claude Code skill, meaning it runs inside Claude Code's CLI environment and uses the local filesystem for persistent storage
- The user has three brands today: an agency brand, a personal brand (also fractional CTO positioning), and a product brand for freelance devs — each with distinct voice, audience, and content strategy
- The personal and fractional CTO brands may split in the future; the data model should accommodate this
- The user already has a working content workflow — they typically start from a hook or idea and build outward
- Course material comes in mixed formats: some as PDFs/docs, some as pasted notes, some as distilled principles
- The hook-first workflow means the hook database is central to the experience

## Constraints

- **Platform**: Must be a Claude Code skill (slash commands + CLAUDE.md system prompts) — not a standalone app
- **Storage**: Local filesystem only — content persists in the project directory structure across sessions
- **Scope**: Creative/writing process only — no scheduling, publishing, or analytics

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Claude Code skill (not standalone app) | User works in Claude Code daily, wants this integrated into existing workflow | — Pending |
| Local filesystem storage | Claude Code skills use filesystem for persistence; no external DB needed | — Pending |
| Three-brand architecture with split support | Current reality is 3 brands, but personal/CTO may diverge | — Pending |
| Hook-first content creation flow | Matches user's natural writing process — start from hook, build outward | — Pending |
| `draft` plugin structure | All skills live under .claude/plugins/draft/ — colon namespace gives /draft:write, /draft:hook, etc. | Implemented |

---
*Last updated: 2026-02-26 after initialization*
