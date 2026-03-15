# Redhook Content Coach

## What This Is

A Claude Code plugin that acts as a content coach -- not a ghostwriter. It knows the user's brands, voice, frameworks, and best-performing content so every session starts with full context. The coach helps authors think, organize, sharpen, and iterate on their own writing through questions, observations, and phrase-level suggestions. It never generates posts; it helps the author tease out their ideas so the writing stays authentic. It pushes for engagement -- open loops, unresolved tension, hooks that drive comments, and CTAs that convert. Ideas and drafts persist across sessions. It covers the creative and writing process only; scheduling happens elsewhere.

## Core Value

Eliminate the friction between "I have something to say" and "here's a polished post I actually wrote" -- by providing an AI coach that already knows your voice, your frameworks, and what works for your audience. The coach never writes for you; it helps you write better.

## Requirements

### Validated

<!-- Shipped and confirmed working across Milestones 1 and 2. -->

- [x] Brand profile storage -- brand identity, voice, ICP, tone for 3 brands with split support -- *v1.0*
- [x] Brand management skills -- /coach:new-brand, /coach:edit-brand, /coach:list-brands -- *v1.0*
- [x] Writing sample library -- sample posts per brand as voice/style reference -- *v1.0*
- [x] Best-performing post archive -- top posts per brand with "why it worked" annotations -- *v1.0*
- [x] Hook database -- fill-in-the-blank templates + proven hooks, browsable and searchable -- *v1.0*
- [x] Course framework library -- copywriting formulas (PAS/AIDA/BAB), platform playbooks -- *v1.0*
- [x] TOFU/MOFU/BOFU tagging -- funnel stage tagging and content mix tracking -- *v1.0*
- [x] Multi-platform output -- LinkedIn long-form + newsletter/email formatting -- *v1.0*
- [x] Slash commands -- /coach:write, /coach:brands, /coach:vault, /coach:setup (consolidated from 11 to 4 in v4.0) -- *v1.0, v4.0*
- [x] Basic coaching modes -- critique drafts, guided step-by-step writing -- *v1.0*
- [x] Plugin distribution setup -- plugin.json, marketplace.json, README, setup skill -- *v1.0*
- [x] Coaching rework -- all 4 core skills rewritten from generation to coaching mode -- *v2.0*
- [x] Engagement coaching -- open loops, unresolved tension, comment-driving hooks, CTA specificity -- *v2.0*
- [x] Hook calibration -- controversy gauge, emotional driver analysis, author intent confirmation -- *v2.0*
- [x] Ideas bank -- persistent per-brand ideas with lifecycle tracking and proactive surfacing -- *v2.0*
- [x] Saved drafts -- work-in-progress posts with lifecycle states and coaching history, resumable across sessions -- *v2.0*
- [x] Post + comment pairing -- coach both standalone post and authentic comment on original -- *v2.0*
- [x] Conversational coaching -- questions-first agent as default plugin behavior with ideas bank integration -- *v2.0*
- [x] Anti-AI-ism guardrails -- extensible pattern list flagging AI-telling patterns in author's text -- *v2.0*

### Active

<!-- v5.0 Saved Posts -->

- [ ] Rename samples to saved-posts -- rename `samples/` directories and all references to `saved-posts/` across the plugin
- [ ] Update vault skill -- rename Workflow A from "Writing Sample" to "Saved Post" with updated labels and messaging
- [ ] Draft-to-saved-post transition -- when a draft reaches `final` status, coach asks to save as published post; creates saved post file and removes draft
- [ ] Dual-purpose saved posts -- saved posts serve as both a publishing record and voice calibration reference for coaching

### Shipped (v4.0)

- [x] Placeholder cleanup -- fill all PLACEHOLDER values in README, LICENSE, CHANGELOG, marketplace.json
- [x] Version alignment -- sync marketplace.json version with plugin.json (4.0.0)
- [x] CHANGELOG completion -- add v3.0, v3.1, and v4.0 entries
- [x] README rewrite -- comprehensive README for strangers: what it is, how to install, getting started, full command reference
- [x] Skill consolidation -- 11 skills consolidated into 4 single-word commands for autocomplete discoverability
- [x] Install flow validation -- test that clone → install → /coach:setup works end to end for a fresh user

### Future

- Community plugin submission -- submit to Claude Community Plugin directory for other creators to discover and use
- Brain dump organization -- coach identifies separate topics in a brain dump and proposes splitting into distinct posts
- Writer's block prompts -- actionable prompts to spark ideas from friction
- Twitter/X posts and threads
- Video scripts -- short-form (TikTok/Shorts) and long-form (YouTube)
- Content calendar integration

### Out of Scope

- Post scheduling -- handled by existing scheduler tool
- Analytics/metrics ingestion -- user identifies "best performing" posts manually
- Image/visual creation -- text content only
- Social media account management -- no API integrations with platforms
- Team collaboration -- single-user tool
- Auto-generate full posts -- undermines coaching philosophy
- Automatic hook optimization -- AI rewrites author's hook, voice disappears
- AI-written comments -- LinkedIn detects manufactured engagement patterns
- Engagement score predictions -- optimizes for metrics, not authentic expression
- Fill-and-publish templates -- antithesis of coached authentic voice

## Context

- This is a Claude Code plugin, meaning it runs inside Claude Code's CLI environment and uses the local filesystem for persistent storage
- Plugin is at version 4.0.0 with 4 skills (consolidated from 11), 1 conversational agent
- The user has three brands today: an agency brand, a personal brand (also fractional CTO positioning), and a product brand for freelance devs -- each with distinct voice, audience, and content strategy
- The personal and fractional CTO brands may split in the future; the data model should accommodate this
- The user already has a working content workflow -- they typically start from a hook or idea and build outward
- Course material comes in mixed formats: some as PDFs/docs, some as pasted notes, some as distilled principles
- The hook-first workflow means the hook database is central to the experience

## Constraints

- **Platform**: Must be a Claude Code plugin (slash commands + CLAUDE.md system prompts + agents) -- not a standalone app
- **Storage**: Local filesystem only -- content persists in the project directory structure across sessions
- **Scope**: Creative/writing process only -- no scheduling, publishing, or analytics

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Claude Code plugin (not standalone app) | User works in Claude Code daily, wants this integrated into existing workflow | Good |
| Local filesystem storage | Claude Code plugins use filesystem for persistence; no external DB needed | Good |
| Three-brand architecture with split support | Current reality is 3 brands, but personal/CTO may diverge | Good |
| Hook-first content creation flow | Matches user's natural writing process -- start from hook, build outward | Good |
| `draft` to `coach` rename | Renamed plugin from "draft" to "coach" -- skills are /coach:write, /coach:hook, etc. | Good |
| Coach, don't generate | Core experience shifted from AI-generates-drafts to AI-coaches-the-author | Good |
| Build over Generate | Hook skill Generate mode renamed to Build mode -- signals collaboration | Good |
| Complete rewrite over patch | Write and edit skills required full replacement -- generation assumptions pervasive | Good |
| Agent as orchestrator | Conversational coaching agent orchestrates, does not replicate skill workflows | Good |
| Reflective calibration | Hook calibration is reflective not prescriptive -- Safe is not worse than Spicy | Good |
| Bidirectional linking | Ideas link forward to drafts (promoted_to), drafts link back to ideas (source_idea) | Good |

## Current Milestone: v5.0 Saved Posts

**Goal:** Replace writing samples with saved posts -- a dual-purpose archive that tracks what was published and calibrates the coach's voice awareness. Final drafts auto-transition to saved posts when the author is done.

**Target features:**
- Rename `samples/` to `saved-posts/` across the plugin
- Update vault Workflow A from "Writing Sample" to "Saved Post"
- Auto-transition: final drafts become saved posts (coach asks, then moves the file)
- Saved posts serve as both publishing record and voice reference

---
*Last updated: 2026-03-05 -- v5.0 milestone started*
