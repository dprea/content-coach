# Feature Research

**Domain:** AI Content Coaching / Writing Assistant (CLI-based Claude Code Skill)
**Researched:** 2026-02-26
**Confidence:** MEDIUM-HIGH (feature categories well-established across ecosystem; CLI-specific advantages are architectural assessment, not market-verified)

## Feature Landscape

### Table Stakes (Users Expect These)

Features users assume exist. Missing these = the tool feels broken or pointless.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Brand voice awareness | Every major tool (Jasper, Supergrow, Copy.ai) has brand voice. Without it, output is generic ChatGPT. | MEDIUM | Store voice docs, tone descriptors, sample posts per brand. Jasper supports multiple voices; our 3-brand model is standard. |
| Writing templates / frameworks | Jasper has 50+ templates; Typeshare and AuthoredUp ship template packs. Users expect structure, not just freeform prompting. | LOW | PAS, AIDA, BAB, storytelling arc, listicle, contrarian take. Map to course framework library. |
| Hook generation | AuthoredUp ships 200+ hook templates. Taplio has a dedicated Hook Generator. Hooks are the #1 engagement driver on LinkedIn/X. | LOW-MEDIUM | This is the user's #1 workflow entry point. Must feel rich: browsable library + generative + fill-in-the-blank templates. |
| Multi-platform formatting | Taplio, Typeshare, Supergrow all format for specific platforms. LinkedIn has different constraints than X threads vs. newsletter. | MEDIUM | Platform-aware output: character limits, formatting conventions, structural expectations (LinkedIn hook + body + CTA vs. X thread pacing vs. newsletter sections). |
| Draft critique / editing | HyperWrite's Creative Writing Coach, Jasper Chat, and every serious writing tool offer feedback. "Does this work?" is the core coaching question. | MEDIUM | Identify weak hooks, pacing issues, unclear CTAs. Must go beyond grammar -- this is strategic content feedback. |
| Conversational interaction | Jasper Chat, ChatGPT, Claude -- all support freeform conversation. Users expect to talk through ideas, not just fill forms. | LOW | This is native to Claude Code. The skill just needs to maintain context (brand, funnel stage, platform). |
| Writer's block assistance | HyperWrite has a dedicated "Writer's Block Buster." Typeshare has "Endless Idea Generator." This is a universal creator pain point. | LOW-MEDIUM | Suggest angles, pull from hook database, riff on trending topics, remix past high-performers. Multiple entry points, not one "generate ideas" button. |

### Differentiators (Competitive Advantage)

Features that set this CLI skill apart from SaaS tools. These are the reasons someone uses this instead of Jasper/Taplio/etc.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Hook-first workflow (not template-first) | SaaS tools start from templates or blank editors. This skill starts from hooks because that matches how the user actually writes. The hook IS the ideation step. No other tool makes hooks the primary creative entry point with a dedicated database, search, and generative layer. | MEDIUM | Hook database (proven hooks + templates) -> expand to body -> platform-format output. AuthoredUp has a hooks library but it's a lookup tool, not a creative workflow engine. |
| Course framework application | No SaaS tool ingests YOUR course notes and applies them. Jasper has AIDA templates but doesn't know the specific principles from YOUR copywriting course, YOUR platform playbook notes, YOUR content strategy frameworks. This is personalized methodology, not generic templates. | HIGH | Must parse mixed-format course material (PDFs, raw notes, distilled principles) and surface relevant frameworks during writing. This is a knowledge base, not just templates. |
| TOFU/MOFU/BOFU tagging and mix tracking | Copy.ai wrote about funnel-stage content but no tool actually tracks your content mix balance across brands. Knowing "80% of your LinkedIn posts are TOFU and you have zero BOFU" is strategic intelligence no SaaS tool provides at the individual creator level. | MEDIUM | Tag posts by funnel stage, track distribution per brand, suggest rebalancing. Requires the post archive to be populated first. |
| Multi-brand context switching | Jasper supports multiple brand voices, but as a SaaS config. A CLI skill can load an entire brand context (voice + ICP + sample posts + best-performers + hook database) in one command. Zero UI navigation, instant context. | MEDIUM | `/write --brand agency` instantly loads everything. SaaS tools require clicking through settings panels. The filesystem IS the database -- brand profiles are directories. |
| Best-performing post archive with "why it worked" annotations | Supergrow and AuthoredUp track post analytics. But they track metrics, not lessons. Storing WHY a post worked (the hook pattern, the emotional trigger, the structural choice) turns analytics into reusable creative intelligence. | LOW-MEDIUM | User manually identifies best posts and annotates why they worked. The skill can then reference these during writing: "Your best agency posts use contrarian hooks with a PAS structure." |
| Coaching modes (critique vs. guide vs. suggest) | HyperWrite offers one feedback mode. Most tools either generate or critique but don't shift between coaching postures. Three distinct modes means the tool adapts to where the user is: stuck (suggest direction), drafting (guide step-by-step), or polishing (critique what exists). | MEDIUM | Critique: "Here's what's weak and why." Guide: "Let's build this hook -> body -> CTA step by step." Suggest: "Based on your brand and what's working, here are 5 angles." |
| Filesystem-native persistence | SaaS tools lock your content in their database. Here, everything is markdown files in a git-trackable directory. You own your data, can version it, grep it, script around it. For a developer-creator, this is profound. | LOW | Brand profiles, hook databases, post archives, course notes -- all readable/editable files. No vendor lock-in. Can be extended with shell scripts. |
| Video script structure (not video generation) | AI video tools (InVideo, Zebracat, VidMakerPro) generate actual video. That's not what a content creator needs during the writing phase. They need script structure: hook (first 3 seconds), retention points, CTA placement, pacing for short-form vs. long-form. | MEDIUM | Short-form (TikTok/Shorts): hook-problem-solution-CTA in 60 seconds. Long-form (YouTube): intro hook, chapter structure, retention valleys, end screen CTA. Text-based output, not video production. |
| No subscription cost | Jasper starts at $39/month. Taplio at $39/month. Supergrow at $19/month. AuthoredUp at ~$20/month. This skill runs on your existing Claude Code subscription -- zero incremental cost for the content tool itself. | LOW | Meaningful for a creator managing 3 brands who would need multiple tool subscriptions or expensive enterprise plans for multi-brand support. |

### Anti-Features (Deliberately NOT Building)

Features that seem good but are wrong for a CLI-based Claude Code skill.

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Post scheduling / publishing | Taplio, Supergrow, Buffer all schedule. "Just let me publish from here." | Scheduling requires API integrations with LinkedIn, X, etc. that are fragile, rate-limited, and outside the creative process scope. The user already has a scheduler. Building one duplicates existing tools and creates maintenance burden. | Output polished, platform-formatted text that the user pastes into their scheduler. The boundary is: creative process IN, distribution OUT. |
| Analytics / metrics ingestion | AuthoredUp and Taplio auto-pull post performance. "Show me what's working." | Requires OAuth with social platforms, data storage infrastructure, and ongoing API maintenance. For a single-user CLI tool, this is massive overhead for incremental value. | User manually identifies "best performing" posts and adds them to the archive with annotations. Human judgment on WHY it worked is more valuable than raw metrics anyway. |
| Image / visual generation | Carousel creation is a major feature in Taplio and AuthoredUp. "Make me a carousel." | Image generation is a different modality. Claude Code is text-native. Adding image generation requires external APIs (DALL-E, Midjourney), introduces latency, and splits focus. | Write carousel TEXT content (slide-by-slide copy) that the user drops into Canva or their carousel tool. Optimize the words, not the pixels. |
| SEO optimization / keyword research | Jasper + SurferSEO integration. Writesonic has built-in SEO. "Help me rank." | The user's primary platforms are LinkedIn, X, and newsletter -- none of which are SEO-driven. SEO is for blog/website content which is not the stated priority. Adding SEO features bloats the tool for a use case that's secondary at best. | If the user eventually needs blog content, address it then. Don't pre-build for a hypothetical use case. |
| Real-time collaboration / team features | Jasper Pro has team collaboration. Supergrow supports multi-user. | This is a single-user tool for a solo content creator. Team features add complexity (permissions, concurrent editing, shared state) for zero value. The "team" is the user and the AI. | Stay single-user. If collaboration is ever needed, the filesystem is already shareable via git. |
| Content calendar / editorial planning | Buffer, Taplio, and most tools have content calendars. "Plan my month." | A CLI tool is the wrong interface for visual calendar planning. Calendars need drag-and-drop, visual layout, date pickers -- fundamentally GUI features. | Let the user's scheduler handle calendar planning. The skill's job is to make individual writing sessions productive, not to plan content strategy at the month level. |
| Plagiarism detection | Copy.ai includes plagiarism checks. "Make sure it's original." | Claude already generates original content. Plagiarism detection requires external API integration (Copyscape, etc.) and addresses a problem that doesn't meaningfully exist for AI-assisted short-form social content. | If the user is concerned about a specific piece, they can use standalone plagiarism checkers. Don't build what's not a real problem. |
| Multi-language support | Jasper supports 29+ languages. "Translate my content." | The user writes in English for English-speaking audiences across all 3 brands. Multi-language adds complexity (prompt engineering, quality assurance per language) for a feature with no stated need. | Omit entirely. If needed later, Claude's native multilingual ability can be activated without building dedicated features. |

## Feature Dependencies

```
[Brand Profiles]
    |
    +--requires--> [Writing Templates / Frameworks]
    |                  |
    |                  +--enhances--> [Hook Generation]
    |                  |
    |                  +--enhances--> [Draft Critique]
    |
    +--requires--> [Writing Sample Library]
    |                  |
    |                  +--enhances--> [Brand Voice Matching]
    |
    +--enables--> [Multi-Brand Context Switching]

[Hook Database]
    |
    +--enables--> [Hook-First Workflow]
    |                 |
    |                 +--feeds--> [Multi-Platform Formatting]
    |
    +--enhances--> [Writer's Block Assistance]

[Course Framework Library]
    |
    +--enhances--> [Writing Templates]
    |
    +--enhances--> [Coaching Modes]

[Best-Performing Post Archive]
    |
    +--enhances--> [Hook Generation] (patterns from winners)
    |
    +--enables--> [TOFU/MOFU/BOFU Tracking]
    |
    +--enhances--> [Writer's Block Assistance] (remix past hits)

[Coaching Modes]
    |
    +--requires--> [Brand Profiles] (know who you're coaching for)
    |
    +--requires--> [Draft Critique] (critique mode needs editing capability)
    |
    +--enhances--> [Hook-First Workflow] (guide mode walks through hook -> body -> CTA)
```

### Dependency Notes

- **Brand Profiles are foundational:** Nearly every other feature depends on knowing which brand context is active. Build first.
- **Hook Database before Hook-First Workflow:** You need hooks to browse before the workflow makes sense. Seed with templates, then grow with user's own hooks.
- **Course Framework Library is an enhancer, not a blocker:** The tool works without it, but gets significantly more valuable with it. Can be loaded incrementally as the user adds course notes.
- **Best-Performing Post Archive grows over time:** Cannot pre-populate. Design the archive structure early but expect it to fill gradually through use.
- **TOFU/MOFU/BOFU Tracking requires post archive:** You can't track funnel mix without posts to tag. This feature becomes valuable after the user has accumulated content.
- **Multi-Platform Formatting is independent:** Can work as soon as brand profiles exist. Doesn't depend on hooks or archives.

## MVP Definition

### Launch With (v1)

Minimum viable product -- what's needed to validate the concept works for the user's daily workflow.

- [ ] Brand profile storage (3 brands with voice, ICP, tone) -- without this, the skill is just generic Claude
- [ ] Writing templates with framework application (PAS, AIDA, BAB at minimum) -- structural scaffolding for every post
- [ ] Hook database (seeded with fill-in-the-blank templates + ability to add own) -- the user's primary creative entry point
- [ ] Hook-first writing workflow (pick/generate hook -> expand to body -> format for platform) -- the core differentiating workflow
- [ ] Draft critique mode (analyze a draft for hook strength, structure, clarity, CTA) -- the #1 coaching feature
- [ ] Multi-platform output formatting (LinkedIn, X, newsletter at minimum) -- content must be ready to use

### Add After Validation (v1.x)

Features to add once the core loop (hook -> write -> critique -> format) is working.

- [ ] Course framework library -- trigger: user has course notes ready to ingest and wants framework-aware coaching
- [ ] Writing sample library per brand -- trigger: brand voice matching feels too generic, needs examples
- [ ] Best-performing post archive with annotations -- trigger: user wants to study what's working and remix patterns
- [ ] Coaching mode switching (critique/guide/suggest) -- trigger: user finds they need different levels of help at different times
- [ ] Writer's block assistance (idea generation, angle suggestions, hook riffing) -- trigger: "I don't know what to write about" happens enough to warrant dedicated tooling
- [ ] Video script structure (short-form + long-form) -- trigger: user starts creating video content and needs script frameworks

### Future Consideration (v2+)

Features to defer until the writing workflow is battle-tested.

- [ ] TOFU/MOFU/BOFU tagging and content mix tracking -- why defer: needs a meaningful post archive before tracking is useful
- [ ] Content repurposing (LinkedIn post -> X thread -> newsletter section) -- why defer: requires all platform formats to be mature and tested
- [ ] Hook effectiveness tracking (which hook patterns get annotated as "best performers") -- why defer: needs the post archive and annotation habit to be established
- [ ] Cross-brand content adaptation (rewrite an agency post as a personal brand post) -- why defer: requires deep understanding of all brand voices, which improves over time

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Brand profile storage | HIGH | LOW | P1 |
| Hook database (templates + user hooks) | HIGH | MEDIUM | P1 |
| Hook-first writing workflow | HIGH | MEDIUM | P1 |
| Writing templates / frameworks (PAS, AIDA, etc.) | HIGH | LOW | P1 |
| Draft critique mode | HIGH | MEDIUM | P1 |
| Multi-platform output formatting | HIGH | MEDIUM | P1 |
| Conversational coaching (freeform) | MEDIUM | LOW | P1 (it's free -- Claude Code is natively conversational) |
| Writing sample library | MEDIUM | LOW | P2 |
| Course framework library | HIGH | HIGH | P2 |
| Coaching mode switching | MEDIUM | MEDIUM | P2 |
| Writer's block assistance | MEDIUM | LOW-MEDIUM | P2 |
| Best-performing post archive | MEDIUM | LOW | P2 |
| Video script structure | MEDIUM | MEDIUM | P2 |
| TOFU/MOFU/BOFU tagging | MEDIUM | MEDIUM | P3 |
| Content repurposing across platforms | MEDIUM | MEDIUM | P3 |
| Hook effectiveness tracking | LOW | LOW | P3 |
| Cross-brand adaptation | LOW | MEDIUM | P3 |

**Priority key:**
- P1: Must have for launch -- the tool is broken without these
- P2: Should have, add when core loop is validated and working
- P3: Nice to have, future consideration after workflow is established

## Competitor Feature Analysis

| Feature | Jasper | Taplio | AuthoredUp | Typeshare | Supergrow | Our Approach |
|---------|--------|--------|------------|-----------|-----------|--------------|
| Brand voice | Multiple voices, enterprise | Single voice per account | N/A (formatting only) | N/A | Learns your style | 3 distinct brand profiles with voice, ICP, samples |
| Hook tools | Generic templates | Hook Generator + viral post library | 200+ hook templates with filtering | Idea Generator | AI trained on viral posts | Hook database (templates + user's proven hooks) + generative hooks from brand context |
| Writing frameworks | 50+ templates incl. AIDA | Post format templates | N/A | Template packs | Post templates | PAS/AIDA/BAB + user's course frameworks -- personalized methodology |
| Multi-platform | Blog, email, social, ads | LinkedIn only | LinkedIn only | LinkedIn, X, Medium | LinkedIn only | LinkedIn, X, newsletter, video scripts -- write once, format per platform |
| Coaching/feedback | Jasper Chat (conversational) | N/A (generation only) | N/A | N/A | N/A | Three modes: critique, guide, suggest -- adapts to where the user is in the process |
| Content strategy | SEO integration | Viral content curation | Analytics-driven insights | N/A | Analytics | TOFU/MOFU/BOFU tagging, funnel mix tracking, "why it worked" annotations |
| Scheduling | Via integrations | Built-in | Built-in | Built-in | Built-in | OUT OF SCOPE -- creative process only |
| Pricing | $39-125/mo | $39-149/mo | ~$20/mo | ~$15/mo | $19-69/mo | $0 incremental (runs on existing Claude Code sub) |
| Data ownership | Vendor-locked | Vendor-locked | Chrome extension (partial) | Vendor-locked | Vendor-locked | Full ownership -- markdown files on your filesystem, git-trackable |
| Interface | Web app | Web app / Chrome ext | Chrome extension | Web app | Web app | CLI (Claude Code) -- instant, keyboard-driven, no context switching for dev-creators |

## Sources

- [Jasper AI features and pricing](https://www.jasper.ai/) -- official site, verified 2026-02-26 [MEDIUM confidence]
- [Jasper AI Review 2026 - DemandSage](https://www.demandsage.com/jasper-ai-review/) [MEDIUM confidence]
- [Taplio content creation](https://taplio.com/) -- official site [MEDIUM confidence]
- [AuthoredUp features](https://authoredup.com/) -- official site, WebFetch verified [MEDIUM confidence]
- [Typeshare features](https://contentcreation.fyi/tools/typeshare) [LOW confidence - third-party source]
- [Supergrow review](https://brandled.app/blog/supergrow-review) [MEDIUM confidence]
- [Copy.ai review 2026](https://reply.io/blog/copy-ai-review/) [MEDIUM confidence]
- [HyperWrite Creative Writing Coach](https://www.hyperwriteai.com/aitools/creative-writing-coach) [MEDIUM confidence]
- [Claude Code skills documentation](https://code.claude.com/docs/en/skills) [HIGH confidence - official docs]
- [AI content for TOFU-MOFU-BOFU funnels - WriteRush](https://writerush.ai/ai-content-for-tofu-mofu-bofu-funnels/) [LOW confidence]
- [Copy.ai funnel content](https://www.copy.ai/blog/build-daily-content-for-each-funnel-phase) [MEDIUM confidence]
- [AI video script generators 2026](https://reelbase.io/blog/best-ai-video-generators-for-tiktok-reels) [LOW confidence]

---
*Feature research for: AI Content Coaching / Writing Assistant (CLI-based Claude Code Skill)*
*Researched: 2026-02-26*
