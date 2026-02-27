# Redhook Content Coach

## What This Is

A Claude Code plugin that acts as a content coach — not a ghostwriter. It knows the user's brands, voice, frameworks, and best-performing content so every session starts with full context. The coach helps authors think, organize, sharpen, and iterate on their own writing. It never generates posts; it helps the author tease out their ideas so the writing stays authentic. It pushes for engagement — open loops, unresolved tension, hooks that drive comments, and CTAs that convert. It covers the creative and writing process only; scheduling happens elsewhere.

## Core Value

Eliminate the friction between "I have something to say" and "here's a polished post I actually wrote" — by providing an AI coach that already knows your voice, your frameworks, and what works for your audience. The coach never writes for you; it helps you write better.

## Requirements

### Validated

<!-- Shipped in Milestone 1 and confirmed working. -->

- [x] Brand profile storage — brand identity, voice, ICP, tone for 3 brands with split support — *Milestone 1*
- [x] Brand management skills — /coach:new-brand, /coach:edit-brand, /coach:list-brands — *Milestone 1*
- [x] Writing sample library — sample posts per brand as voice/style reference — *Milestone 1*
- [x] Best-performing post archive — top posts per brand with "why it worked" annotations — *Milestone 1*
- [x] Hook database — fill-in-the-blank templates + proven hooks, browsable and searchable — *Milestone 1*
- [x] Course framework library — copywriting formulas (PAS/AIDA/BAB), platform playbooks — *Milestone 1*
- [x] TOFU/MOFU/BOFU tagging — funnel stage tagging and content mix tracking — *Milestone 1*
- [x] Multi-platform output — LinkedIn long-form + newsletter/email formatting — *Milestone 1*
- [x] Slash commands — /coach:write, /coach:hook, /coach:edit, /coach:idea + content management skills — *Milestone 1*
- [x] Basic coaching modes — critique drafts, guided step-by-step writing — *Milestone 1*
- [x] Plugin distribution setup — plugin.json, marketplace.json, README, setup skill — *Milestone 1*

### Active

<!-- Milestone 2: Coaching Experience — rework from generation to coaching -->

- [ ] Coaching rework — rework /coach:write, /coach:edit, /coach:hook, /coach:idea from generation to coaching mode (help authors express their own ideas, never generate for them)
- [ ] Engagement coaching — push for open loops, unresolved tension, comment-driving hooks, and effective CTAs
- [ ] Hook calibration — gauge controversy level and emotional driver of a hook, confirm it matches author's intent
- [ ] Ideas bank — persistent scratch pad for half-formed ideas, stubs, and brain dumps that the author can return to later with full coaching context
- [ ] Saved drafts — work-in-progress posts saved and resumable across sessions
- [ ] Brain dump organization — coach identifies separate topics in a brain dump and proposes splitting into distinct posts
- [ ] Writer's block prompts — actionable prompts like "scroll social media until you find a post you disagree with or have an additional take on" to spark ideas from friction
- [ ] Post + comment pairing — when writing from a reaction to another post, coach helps write both the post AND a comment on the original (content + distribution in one session)
- [ ] Conversational coaching — natural language interaction for open-ended creative work beyond structured commands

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
| `draft` → `coach` rename | Renamed plugin from "draft" to "coach" — skills are /coach:write, /coach:hook, etc. | ✓ Good |
| Coach, don't generate | Core experience shifted from AI-generates-drafts to AI-coaches-the-author | — Pending |

## Current Milestone: Milestone 2 — Coaching Experience

**Goal:** Rework the core experience from "AI generates drafts" to "AI coaches the author." Add new capabilities for persistent ideas, saved drafts, brain dump organization, and engagement coaching.

**Target features:**
- Rework all core skills (write, edit, hook, idea) to coaching mode
- Engagement coaching and hook calibration
- Ideas bank + saved drafts + brain dump organization
- Writer's block prompts and post + comment pairing
- Conversational coaching for open-ended creative work

---
*Last updated: 2026-02-27 after Milestone 2 start*
