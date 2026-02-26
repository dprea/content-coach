# Phase 4: Core Writing Skill - Research

**Researched:** 2026-02-26
**Domain:** Claude Code plugin skill authoring -- multi-step conversational writing workflow with hook-first flow, platform-specific formatting (LinkedIn, newsletter), brand voice loading, anti-template output quality, and progressive disclosure via supporting files
**Confidence:** HIGH

## Summary

Phase 4 replaces the write skill stub with a fully functional `/draft:write` workflow that takes the user from brand selection through hook choice, body drafting, voice polishing, and platform-formatted output. It also upgrades the hook skill stub with enough inline hook functionality to support the write skill's hook-selection step (the full standalone `/draft:hook` browsing skill ships in Phase 6, but Phase 4 needs hook selection to work within the writing flow). The two platform outputs required are LinkedIn (PLAT-01) and newsletter/email (PLAT-02).

This phase is the most complex skill authored so far. Unlike Phase 2's ingestion skills (collect content from user, write file) or Phase 1.1's management skills (CRUD on brand directories), the write skill is a multi-step generative workflow where Claude produces content, not just stores it. The skill must: (1) load the right brand context, (2) facilitate hook selection from multiple sources, (3) generate a full draft in the brand's voice, (4) apply anti-template rules to prevent generic output, and (5) format the output for the target platform with proper structure, spacing, and character awareness.

A key architectural finding: the write skill should use **supporting files** for platform-specific formatting guides. The official Anthropic skill authoring best practices documentation confirms that skills can include multiple files in their directory, and SKILL.md should reference them so Claude loads them only when needed. This keeps SKILL.md under the 500-line recommendation while providing detailed platform formatting rules. The write skill directory should contain `SKILL.md` (main workflow) plus `linkedin-guide.md` and `newsletter-guide.md` as supporting files.

Another key finding: the anti-template instructions are CRITICAL to Phase 4's success. The pitfalls research (PITFALLS.md, Pitfall 4) identifies template-dependent output as a high-recovery-cost problem. The write skill must include explicit instructions to vary sentence structure, avoid AI-tell phrases, use the brand's writing samples and golden sentences as voice anchors, and break predictable patterns. This is not a polish step -- it must be woven into the drafting instructions themselves.

**Primary recommendation:** Replace the write skill stub with a 7-step interactive SKILL.md workflow (resolve brand, load brand context, select/generate hook, draft body, polish for voice, format for platform, present output). Create two supporting files (`linkedin-guide.md` and `newsletter-guide.md`) with platform-specific formatting rules. The hook selection step should work inline (read hook templates and proven hooks directly) rather than invoking the separate `/draft:hook` skill, since Phase 6 has not shipped yet. Bake anti-template instructions directly into the drafting step, not as a separate polish pass.

## Standard Stack

This is a Claude Code plugin skill project with supporting files. There are no packages to install.

### Core

| Technology | Version | Purpose | Why Standard |
|------------|---------|---------|--------------|
| Claude Code Plugin Skills | Current (2026) | SKILL.md files at `.claude/plugins/draft/skills/{name}/SKILL.md` | Established in Phases 1, 1.1, 2, and 3. Plugin gives `/draft:X` colon-namespaced commands. |
| Claude Built-in Tools (Read, Write, Grep, Glob) | Current | Load brand profiles, read hook templates, read samples/best-posts, write draft files | Skills declare `allowed-tools` in frontmatter. |
| Markdown + YAML Frontmatter | N/A | Content storage for drafts (if saved), content reading for brand context | Established in Phase 1. Schemas documented in `content/manifest.md`. |
| `$ARGUMENTS` substitution | Current | Pass brand name and platform to write skill | Established pattern: `$ARGUMENTS[0]` for brand, `$ARGUMENTS[1]` for platform. |
| Supporting files in skill directory | Current | Platform-specific formatting guides (linkedin-guide.md, newsletter-guide.md) | Official Anthropic best practice: "Skills can include multiple files in their directory. This keeps SKILL.md focused on the essentials while letting Claude access detailed reference material only when needed." Source: Anthropic Skill Authoring Best Practices documentation. |

### Supporting

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| Glob `content/brands/*/profile.md` | Discover available brands when no argument provided | Step 1: brand resolution |
| Read `content/brands/{name}/profile.md` | Load brand voice, golden sentences, ICP, platform preferences | Step 2: before any content generation |
| Glob `content/brands/{name}/samples/*.md` | Discover writing samples for voice calibration | Step 2: load 2-3 recent samples for voice reference |
| Glob `content/brands/{name}/best-posts/*.md` | Discover best-performing posts for quality benchmarking | Step 2: load 1-2 best posts for structure reference |
| Glob `content/hooks/templates/*.md` | Discover hook template categories | Step 3: hook selection |
| Read `content/hooks/templates/{category}.md` | Load specific hook template formulas | Step 3: when user selects a hook category |
| Glob `content/brands/{name}/proven-hooks/*.md` | Discover brand's proven hooks | Step 3: offer proven hooks as options |
| Read supporting file `linkedin-guide.md` or `newsletter-guide.md` | Load platform-specific formatting rules | Step 6: format output for target platform |

### Alternatives Considered

| Recommended | Alternative | Tradeoff |
|-------------|-------------|----------|
| Supporting files for platform guides (`linkedin-guide.md`, `newsletter-guide.md`) | All platform formatting rules inline in SKILL.md | Supporting files keep SKILL.md under 500 lines. Platform guides are 40-60 lines each. Inline would push SKILL.md to 400+ lines. The official best practice recommends splitting when approaching the 500-line limit. Supporting files also enable selective loading -- a LinkedIn draft never loads newsletter rules. |
| Inline hook selection within write skill (read templates/proven hooks directly) | Invoke `/draft:hook` as a sub-skill from within write | Phase 6 has not shipped. The hook skill is still a stub. The write skill must handle hook selection itself. Once Phase 6 ships, the write skill can optionally delegate to `/draft:hook`, but the inline flow must work independently. Invoking a stub skill would fail or produce unhelpful output. |
| Single write skill serving all platforms | Separate skills per platform (`write-linkedin`, `write-newsletter`) | A single skill with platform branching matches the existing stub pattern (`/draft:write [brand] [platform]`). Separate skills would require duplicating brand loading and hook selection logic. The architecture research specifically warns against this: "Acceptable in MVP if the skill internally branches by platform." |
| Anti-template instructions woven into drafting step | Separate "polish for voice" step after drafting | Anti-template must be in the drafting instructions, not a post-hoc filter. Pitfalls research (Pitfall 4): "The anti-template safeguards must be baked into the coaching prompts and writing skill instructions, not bolted on later." A separate polish step means the first draft is already generic, and polishing rarely fixes the fundamental voice issues. |
| Output presented to user in conversation (not saved to file) | Auto-save draft to a file on disk | Phase 4 focuses on the writing session, not content management. The user will copy-paste the output into their scheduler/editor. File saving can be offered as an option but should not be the default flow. This avoids creating a `drafts/` directory management overhead and keeps the skill simpler. |

**Installation:**
```bash
# No packages to install. Create/update SKILL.md files and supporting files.
# The write skill directory already exists:
ls .claude/plugins/draft/skills/write/
# Supporting files will be created alongside SKILL.md:
# .claude/plugins/draft/skills/write/linkedin-guide.md
# .claude/plugins/draft/skills/write/newsletter-guide.md
```

## Architecture Patterns

### Recommended Skill Directory Structure

```
.claude/plugins/draft/skills/write/
├── SKILL.md              # Main writing workflow (under 500 lines)
├── linkedin-guide.md     # LinkedIn formatting rules (NEW)
└── newsletter-guide.md   # Newsletter formatting rules (NEW)
```

### Pattern 1: Multi-Step Generative Workflow

**What:** The write skill is a conversational workflow with 7 steps. Unlike ingestion skills (collect, save) or management skills (CRUD), this skill GENERATES content. Each step builds on the previous one, and the user participates at decision points (hook selection, draft review, revision requests).
**When to use:** The `/draft:write` skill.
**Confidence:** HIGH -- established by architecture research (Pattern 3: Hook-First Content Creation) and CLAUDE.md rules (Rule 3: Hook-first workflow).

**Workflow:**
```
Step 1: Resolve brand and platform
  ├── $ARGUMENTS[0] for brand (or ask user)
  ├── $ARGUMENTS[1] for platform (or ask user)
  └── Verify brand exists (Glob content/brands/{name}/profile.md)

Step 2: Load brand context
  ├── Read content/brands/{name}/profile.md
  ├── Read 2-3 writing samples (Glob content/brands/{name}/samples/*.md)
  └── Read 1-2 best-performing posts (Glob content/brands/{name}/best-posts/*.md)

Step 3: Hook selection (3 paths)
  ├── User provides their own hook
  ├── Browse/select from proven hooks (content/brands/{name}/proven-hooks/)
  └── Pick from hook templates (content/hooks/templates/) and adapt to topic

Step 4: Collect topic context
  └── Ask: "What's the core message or topic for this post?"

Step 5: Draft content with anti-template rules
  ├── Use hook from Step 3 as opening
  ├── Draft body anchored to golden sentences and writing samples
  ├── Apply anti-template instructions (vary structure, avoid AI tells)
  └── Follow platform-specific structure from supporting file

Step 6: Present draft and iterate
  ├── Show the draft with character/word count
  ├── Ask for feedback and revisions
  └── Iterate until user approves

Step 7: Final output
  ├── Present the polished, platform-formatted draft
  ├── Show character count (LinkedIn awareness)
  └── Suggest next steps (/draft:edit, /draft:add-sample, save to file)
```

### Pattern 2: Progressive Disclosure via Supporting Files

**What:** Platform-specific formatting guides live as separate files in the write skill directory. SKILL.md references them with relative links. Claude reads the appropriate guide only when formatting for that platform.
**When to use:** Every platform-specific operation in the write skill.
**Confidence:** HIGH -- verified against official Anthropic Skill Authoring Best Practices documentation.

**Source:** [Anthropic Skill Authoring Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) -- "Keep SKILL.md body under 500 lines for optimal performance. Split content into separate files when approaching this limit."

**SKILL.md reference pattern:**
```markdown
## Platform formatting

Format the draft for the target platform:

- **LinkedIn:** See [linkedin-guide.md](linkedin-guide.md) for formatting rules
- **Newsletter:** See [newsletter-guide.md](newsletter-guide.md) for formatting rules
```

**Key requirement:** References must be one level deep from SKILL.md. No nested references (SKILL.md -> guide.md -> details.md). The official docs warn: "Claude may partially read files when they're referenced from other referenced files."

### Pattern 3: Anti-Template Instructions

**What:** Explicit instructions baked into the drafting step that prevent Claude from producing generic, formulaic output. These are not suggestions -- they are hard rules that override Claude's default tendency toward uniform, predictable prose.
**When to use:** Every content generation step in the write skill.
**Confidence:** HIGH -- established by Pitfalls research (Pitfall 4) and Features research (differentiator: authentic voice output).

**Anti-template rules to embed in SKILL.md:**
```markdown
## Voice and anti-template rules

CRITICAL: The draft must sound like the user, not like a template or a generic AI.

1. **Anchor to golden sentences.** Re-read the brand's golden sentences before
   drafting. Match their rhythm, vocabulary level, and attitude. If the golden
   sentences are casual, the draft is casual. If they use short punchy sentences,
   the draft uses short punchy sentences.

2. **Mirror writing samples.** If the brand has writing samples, match the style
   of those samples -- sentence length distribution, paragraph patterns, how they
   open sections, how they transition between ideas.

3. **Vary sentence structure.** Never start consecutive sentences the same way.
   Mix short sentences (under 8 words) with medium ones. Use fragments
   occasionally. One-sentence paragraphs are powerful -- use them for emphasis.

4. **Break the formula.** If you notice a predictable pattern forming (intro,
   3 points, conclusion), break it. Add an unexpected aside, a question to the
   reader, a personal detail, or a sudden pivot.

5. **Avoid these AI-tell phrases.** Do not use: "In today's", "It's important
   to note", "Let's dive in", "Here's the thing", "At the end of the day",
   "Game-changer", "Landscape", "Leverage", "Unlock", "Navigate", "Delve",
   "Embark", "Crucial", "Pivotal", "Realm", "Tapestry", "Moreover",
   "Furthermore", "In conclusion", "Revolutionize".

6. **Write for one reader.** Address the ICP as "you" (singular), not "readers"
   or "professionals." Write like you're talking to ONE specific person from the
   ICP description.

7. **Specificity over abstraction.** Replace vague claims with specific examples,
   numbers, or stories. "We saw results" becomes "engagement jumped 3x in two
   weeks." "Many companies struggle" becomes "Last quarter, three of my clients
   hit the same wall."
```

### Pattern 4: Brand Context Loading Strategy

**What:** The write skill loads the brand profile, writing samples, and best-performing posts before generating any content. The loading strategy balances voice accuracy against context window efficiency.
**When to use:** Step 2 of the write skill.
**Confidence:** HIGH -- voice-guide.md rule: "Before generating any content, read the target brand's content/brands/{name}/profile.md."

**Loading strategy:**
```
Required (always load):
  - content/brands/{name}/profile.md    (~300 tokens, contains voice, golden sentences, ICP)

Conditional (load if available):
  - 2-3 most recent writing samples     (~200-400 tokens each)
  - 1-2 best-performing posts           (~200-400 tokens each, includes "Why It Worked")

Skip (loaded on demand in later steps):
  - Hook templates                      (loaded only during hook selection step)
  - Platform guide                      (loaded only during formatting step)
```

**Important:** If the brand profile still has `[PLACEHOLDER: ...]` markers in the golden sentences or voice section, WARN the user: "Your {brand} profile has unfilled sections. The draft may sound generic. Consider running `/draft:edit-brand {brand}` to fill in your voice and golden sentences first." Do NOT refuse to write -- the user may want to draft anyway and iterate on their profile later.

### Pattern 5: Hook Selection Within Write Skill

**What:** The write skill provides inline hook selection because the standalone `/draft:hook` skill (Phase 6) is not yet built. The write skill reads hook templates and proven hooks directly, presents options to the user, and uses the selected hook as the draft's opening.
**When to use:** Step 3 of the write skill.
**Confidence:** HIGH -- the hook template files and proven hook format are defined by Phase 3 research, and the file paths are established by the manifest.

**Hook selection flow:**
```
1. Ask the user: "How would you like to start?"
   a) "I have a hook in mind" → user provides it
   b) "Show me some hooks" → browse proven hooks + template categories
   c) "Generate hooks for my topic" → Claude generates 3-5 hooks using templates

2. If (b) browse mode:
   - Check proven hooks: Glob content/brands/{name}/proven-hooks/*.md
     If found: read and show 3-5 proven hooks
   - List template categories: Glob content/hooks/templates/*.md
     Show categories with one-line descriptions (from intro paragraph)
   - User selects a category → Read that template file → Show templates
   - User picks a template → ask for topic → fill in placeholders

3. If (c) generate mode:
   - Ask for topic if not already provided
   - Read 2-3 hook template files relevant to the brand's tone
   - Generate 3-5 original hooks inspired by the templates
   - User picks one (or asks for more)

4. Selected hook becomes the opening of the draft
```

**Note:** This is a SIMPLIFIED version of what Phase 6 will deliver. Phase 6 adds dedicated browsing, keyword search, random hook surfacing, and framework-aware generation. Phase 4's inline hook selection just needs to be FUNCTIONAL -- get the user a hook so they can start writing.

### Anti-Patterns to Avoid

- **Loading all 8 hook template files at once.** The hook selection step should load templates SELECTIVELY. List categories first (Glob + read first 10 lines for description), then load the full template file only when the user picks a category. Loading all 8 files (~400 lines total) would waste context.

- **Generating the full draft without user input on topic.** The hook provides the opening, but the write skill needs to know the core message/topic before drafting the body. Don't generate a full post from just a hook -- ask what the user wants to say.

- **Formatting for all platforms simultaneously.** Load ONLY the relevant platform guide. A LinkedIn draft never needs newsletter formatting rules in context.

- **Saving drafts automatically.** Phase 4 presents output in conversation. Auto-saving creates file management complexity (where? what filename? overwrite?). Offer "Would you like to save this draft?" as an option at the end, but don't make it the default.

- **Invoking `/draft:hook` as a sub-skill.** The hook skill is a Phase 6 stub. Invoking it would produce "Full hook workflow added in Phase 6." which is useless. The write skill must handle hook selection inline.

- **Over-polishing after drafting.** The anti-template rules should be in the DRAFTING instructions, not a separate polish pass. If the draft is generated generically and then "polished for voice," the fundamental structure will still be generic. Voice must be in the DNA of the draft, not applied as a filter.

- **Ignoring the "See more" fold on LinkedIn.** The first 210 characters are CRITICAL on LinkedIn. The hook must appear entirely before this fold. The LinkedIn guide should make this explicit with a character count check.

## Don't Hand-Roll

Problems that look simple but have existing solutions:

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Hook template browsing | Custom hook browser with categories, search, filters | Glob to list files + Read to load selected file | The filesystem IS the browsing interface. Glob `content/hooks/templates/*.md` lists categories. Claude reads the intro paragraph to describe each. Simple and sufficient for Phase 4. |
| Character counting for LinkedIn | Script or tool for character counting | Claude's native ability to count characters | Claude can count characters in its output. The LinkedIn guide should instruct Claude to check that the hook appears within the first 210 characters and the total post is under 3,000 characters. |
| Platform-specific line break insertion | Regex or formatter script | Instructions in the platform guide | LinkedIn line breaks are just `\n\n` between short paragraphs. Claude handles this natively. The guide provides the rules; Claude applies them. |
| Voice matching | Embedding-based similarity scoring | Claude's pattern matching on golden sentences + samples | Claude is excellent at matching writing style when given examples. Golden sentences + 2-3 writing samples provide enough voice signal. No custom tooling needed. |
| Draft revision loop | State machine tracking revision count | Claude's conversational memory | The write skill presents a draft and asks for feedback. If the user gives revisions, Claude revises. This is natural conversation -- no state tracking needed within a session. |

**Key insight:** Phase 4's complexity is in the INSTRUCTIONS (what to tell Claude to do), not in the TOOLING (what Claude needs to run). Every operation uses Claude's built-in tools: Read, Write, Glob, Grep. The challenge is crafting SKILL.md instructions that produce consistent, high-quality, voice-authentic output across different brands and platforms.

## Common Pitfalls

### Pitfall 1: SKILL.md Exceeds 500 Lines

**What goes wrong:** The write skill tries to include everything inline: workflow steps, hook selection logic, anti-template rules, LinkedIn formatting rules, newsletter formatting rules, output templates, and examples. The file balloons past 500 lines. Claude starts ignoring later instructions (official docs: "once Claude loads it, every token competes with conversation history and other context").
**Why it happens:** The write skill is the most complex skill in the system. It touches brand profiles, hooks, samples, best-posts, and platform formatting. The temptation is to document everything exhaustively.
**How to avoid:** Use supporting files for platform guides (40-60 lines each). Keep SKILL.md focused on the workflow steps and anti-template rules. Target SKILL.md at 200-300 lines (well under 500). Each platform guide adds detail only when loaded.
**Warning signs:** SKILL.md line count exceeds 400. Claude produces LinkedIn output that ignores newsletter rules (or vice versa) -- a sign that platform instructions are being mixed or truncated.

### Pitfall 2: Hook Selection Stalls the Workflow

**What goes wrong:** The hook selection step becomes a rabbit hole. Claude presents too many options, the user can't decide, or the browse/generate flow has too many sub-steps. What should be a 2-minute hook selection becomes a 10-minute indecision loop.
**Why it happens:** Hook selection is inherently generative and open-ended. Without constraints, Claude will show all 8 template categories, all proven hooks, and offer to generate unlimited variations.
**How to avoid:** Limit initial presentation. Show 3-5 options maximum. If browsing, show categories as a numbered list (8 items) -- don't load all template files. If generating, produce exactly 3-5 hooks and let the user pick or ask for more. Keep the pace moving toward drafting.
**Warning signs:** More than 3 back-and-forth exchanges in the hook selection step. User says "just pick one for me." User abandons the skill.

### Pitfall 3: Generic Output Despite Having Brand Context

**What goes wrong:** Claude loads the brand profile but produces output that could be from any brand. The tone is "professional and engaging" (generic) rather than matching the specific voice attributes and golden sentences in the profile.
**Why it happens:** Claude's default writing style is strong. Without EXPLICIT instructions to override it with the brand's voice, the profile data gets acknowledged but not applied. The brand profile is "in context" but not "in use."
**How to avoid:** The anti-template rules must be ACTIVE, not passive. Instead of "Consider the brand's voice," write "Re-read golden sentence #1. Match its sentence length, vocabulary level, and attitude. If golden sentence #1 is 8 words, your sentences should average 8-12 words." Make the voice anchoring concrete and specific.
**Warning signs:** Output for agency brand and personal brand sound interchangeable. Golden sentences are never echoed or referenced in the draft. Writing samples are loaded but not reflected in style.

### Pitfall 4: LinkedIn Post Ignores the "See More" Fold

**What goes wrong:** The hook is long (300+ characters), or the first paragraph is a slow buildup. On LinkedIn, only ~210 characters appear before "See more." If the hook doesn't appear ENTIRELY before this fold, engagement drops dramatically. The user copies the output to LinkedIn and the hook is truncated.
**Why it happens:** Claude doesn't know about LinkedIn's display constraints unless explicitly told. The 3,000-character limit is well-known, but the 210-character "See more" fold is the more critical constraint for hook visibility.
**How to avoid:** The LinkedIn guide must include: "The hook MUST fit within 210 characters (including spaces). If the hook exceeds 210 characters, rewrite it shorter. After generating the draft, verify: count the characters before the first line break. If >210, the hook will be truncated on mobile."
**Warning signs:** Hook is more than 2 sentences. Hook includes attribution or preamble before the attention-grabbing statement. Character count before first line break exceeds 210.

### Pitfall 5: Newsletter Output Is Just a Long LinkedIn Post

**What goes wrong:** The newsletter output uses the same short-paragraph, line-break-heavy style as LinkedIn. It reads like a social media post stretched to 800 words instead of an intentionally-structured newsletter with sections, headers, and a different reading rhythm.
**Why it happens:** Claude defaults to one writing style per session. If the LinkedIn guide's formatting rules leak into newsletter output (or if no newsletter guide is loaded), the output homogenizes.
**How to avoid:** The newsletter guide must specify a DISTINCT structure: subject line, intro hook, multiple sections with subheadings, longer paragraphs (3-5 sentences), a different CTA style (reply vs. comment), and a sign-off. The loading strategy must ensure that LinkedIn guide is NOT loaded when writing a newsletter, and vice versa.
**Warning signs:** Newsletter output has no subheadings. All paragraphs are 1-2 sentences. CTA says "comment below." No subject line is generated.

### Pitfall 6: Brand Profiles With Placeholders Produce Unusable Output

**What goes wrong:** The user runs `/draft:write agency linkedin` but the agency profile still has `[PLACEHOLDER: ...]` markers for voice, golden sentences, and ICP. Claude reads the profile, sees placeholders, and either (a) ignores the voice section entirely (producing generic output), or (b) attempts to use the placeholder text as actual voice guidance (producing absurd output).
**Why it happens:** Phase 1 created profiles with placeholder markers by design (decision [01-03]: "Brand profiles use [PLACEHOLDER: ...] markers only -- no fabricated brand content"). The user hasn't filled them in yet.
**How to avoid:** The write skill must CHECK for placeholders after loading the profile. Use Grep for `\[PLACEHOLDER:` in the profile content. If found, warn the user clearly but don't block: "Your {brand} profile has N unfilled sections (voice, golden sentences, ICP). The draft may sound generic. Run `/draft:edit-brand {brand}` to fill in your profile for better results. Continuing with available context..."
**Warning signs:** User complains output sounds generic. Profile has been loaded but Grep shows placeholder markers.

## Code Examples

### Write Skill SKILL.md Structure

```markdown
---
name: write
description: "Write content for a specific brand and platform. Use when the user wants to create a new post, article, newsletter, or any written content. Handles hook selection, body drafting, voice matching, and platform formatting."
argument-hint: "[brand] [platform]"
allowed-tools: [Read, Write, Grep, Glob]
---

# Write Content

Full writing workflow: hook selection -> body drafting -> voice polishing -> platform formatting.

## Step 1: Resolve brand and platform

If `$ARGUMENTS[0]` is provided, use it as the brand name.
If `$ARGUMENTS[1]` is provided, use it as the platform.

If brand not provided:
- Use Glob: `content/brands/*/profile.md` to discover available brands
- List them and ask the user which brand to write for

If platform not provided:
- Read the brand profile to check `platforms.primary` in frontmatter
- Suggest the primary platforms and ask the user which to target

Valid platforms: linkedin, newsletter
(twitter and video are v2 features -- if requested, tell the user and suggest linkedin or newsletter)

Verify the brand exists:
- Check that `content/brands/{name}/profile.md` exists via Glob
- If not found, tell the user and suggest `/draft:new-brand` or `/draft:list-brands`

## Step 2: Load brand context

[...loads profile, samples, best-posts, checks for placeholders...]

## Step 3: Select or generate a hook

[...three-path hook selection: user provides, browse, or generate...]

## Step 4: Collect topic context

[...ask user for core message/topic...]

## Step 5: Draft content

[...draft with anti-template rules, voice anchoring, golden sentence matching...]

## Step 6: Format for platform

Format the draft for the target platform:

- **LinkedIn:** See [linkedin-guide.md](linkedin-guide.md) for formatting rules
- **Newsletter:** See [newsletter-guide.md](newsletter-guide.md) for formatting rules

## Step 7: Present and iterate

[...show draft with character count, iterate on feedback, suggest next steps...]
```

### LinkedIn Guide Supporting File

```markdown
# LinkedIn Post Formatting Guide

Rules for formatting LinkedIn long-form posts. Read this when the target
platform is "linkedin."

## Structure

1. **Hook (first line):** MUST be under 210 characters. This is all that shows
   before the "See more" fold on mobile. The hook from Step 3 goes here.
   Verify character count. If over 210, rewrite shorter.

2. **Blank line after hook:** Always add a blank line after the first line.
   This creates visual separation and makes the hook stand out.

3. **Body paragraphs:** Short paragraphs (1-3 sentences each). Use blank lines
   between ALL paragraphs. Single-sentence paragraphs are powerful on LinkedIn.
   Aim for 5-10 paragraphs.

4. **CTA (last paragraph):** End with engagement driver. Options:
   - Ask a specific question ("What's the biggest mistake you've seen in X?")
   - Invite sharing ("Share this if you agree -- or tell me why I'm wrong")
   - Offer value ("DM me X and I'll send you Y")
   - Simple agreement ask ("Agree? ♻️ Share to help others")

## Character and Length Rules

- Maximum: 3,000 characters (hard limit, LinkedIn truncates beyond this)
- Optimal: 1,300-1,600 characters (sweet spot for engagement)
- Minimum for long-form: 800 characters (below this, consider a shorter format)
- Hook: under 210 characters (before "See more" fold)

## Formatting Conventions

- NO bold or italic (LinkedIn does not support native markdown formatting in posts)
- Use CAPS sparingly for emphasis (one word per post maximum)
- Use emojis as bullet point alternatives: ✅ ❌ → 🔑 💡
  (but don't overdo it -- max 3-5 per post)
- Numbered lists work well for "X things I learned" formats
- Hashtags: 3-5 at the end of the post, not inline
  (one broad + 2-3 niche)

## Line Break Strategy

LinkedIn compresses multiple blank lines to one. To create visual spacing:
- One blank line between every paragraph
- Short paragraphs (1-2 sentences) naturally create whitespace
- Single-sentence paragraphs create a "breathing" rhythm

## After Generating

- Count total characters. If over 3,000, cut. If under 800, expand.
- Count characters before the first line break. If over 210, rewrite the hook.
- Verify CTA is present and specific (not generic "thoughts?").
- Read the post aloud -- does it sound like the brand's golden sentences?
```

### Newsletter Guide Supporting File

```markdown
# Newsletter/Email Formatting Guide

Rules for formatting newsletter and email content. Read this when the target
platform is "newsletter."

## Structure

1. **Subject line:** Generate a compelling subject line (under 60 characters for
   mobile display, under 40 is ideal). The subject line is NOT the same as the
   hook -- it's a curiosity-driven reason to open the email.

2. **Opening hook:** The hook from Step 3, adapted for email. Newsletter hooks
   can be slightly longer than LinkedIn (readers chose to open, so they're
   already invested). 1-3 sentences that set up the topic.

3. **Introduction paragraph:** 2-4 sentences providing context. Who is this for,
   why now, what will the reader learn or gain? This is the bridge between hook
   and body.

4. **Body sections:** 2-4 sections with clear subheadings (## H2 or ### H3).
   Each section is 2-4 paragraphs (3-5 sentences per paragraph -- longer than
   LinkedIn). Use concrete examples, data, or mini-stories in each section.

5. **Key takeaway or summary:** 2-3 sentences distilling the core message. Some
   newsletters use a "TL;DR" or "Bottom line" section for scanners.

6. **CTA:** Different from LinkedIn. Newsletter CTAs are personal:
   - "Hit reply and tell me X"
   - "Forward this to someone who needs to hear it"
   - "If you found this useful, share with one person"
   - Link to a resource, course, or offer (if appropriate for the brand)

7. **Sign-off:** Personal sign-off that matches the brand voice. First name
   or a consistent closing phrase.

## Length Rules

- Optimal: 600-1,200 words (3-6 minute read)
- Minimum for value: 400 words
- Maximum before fatigue: 1,500 words (unless the brand's style is deep-dive)

## Formatting Conventions

- Use markdown headings (## and ###) for section breaks
- **Bold** key phrases for scanners (newsletters support rich formatting)
- Use bullet lists for actionable items or key points
- Blockquotes (>) for pulling out key quotes or statistics
- Short paragraphs (3-5 sentences) -- longer than LinkedIn but still scannable
- Visual hierarchy: headings > bold text > regular text > bullets

## Tone Differences from LinkedIn

- More personal and direct (the reader subscribed -- they want YOUR perspective)
- Can go deeper on a topic (no character limit, no algorithm)
- Less "engagement bait" -- no need for comments/shares to boost visibility
- More narrative and exploratory (LinkedIn rewards punchy; newsletters reward depth)
- Can include calls to action that require more commitment (courses, paid resources)

## After Generating

- Verify subject line is under 60 characters
- Verify 2-4 body sections with clear headings
- Verify CTA is appropriate for email (not "comment below")
- Verify word count is 600-1,200 words
- Verify sign-off is present and matches brand voice
```

### Hook Selection Step Example

```markdown
## Step 3: Select or generate a hook

Ask the user how they want to start:

"How would you like to start this post?"
1. **I have a hook** -- I'll write from something I already have
2. **Show me options** -- browse proven hooks and template categories
3. **Generate hooks for my topic** -- give me a topic and I'll create options

### If user chooses (1): Provide own hook
Accept the hook text and move to Step 4.

### If user chooses (2): Browse hooks
First, check for proven hooks:
- Use Glob: `content/brands/{name}/proven-hooks/*.md`
- If found, Read the file(s) and show up to 5 proven hooks with their
  framework tags and annotations

Then list hook template categories:
- Use Glob: `content/hooks/templates/*.md`
- For each file, read the first 10 lines to get the category name and
  one-line description (the intro paragraph)
- Present as a numbered list:
  1. Contrarian -- challenges conventional wisdom
  2. Curiosity gap -- creates an open loop
  3. Story -- opens with narrative moment
  ...etc.

When user selects a category:
- Read the full template file
- Show the templates with placeholders
- Ask which template to use (or generate a variation)

### If user chooses (3): Generate hooks
Ask for the topic if not yet provided.
- Read 2-3 hook template files most relevant to the brand's typical tone
  (check platform preferences in the profile for guidance)
- Generate 3-5 original hooks for the topic, each using a different template
  structure as inspiration (NOT filling in blanks literally, but using the
  structure as a creative launchpad)
- Present hooks numbered for easy selection
- User picks one, or says "more" for additional options
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Skills as `.claude/commands/` flat files | Skills as `.claude/skills/{name}/SKILL.md` with supporting files | 2025-2026 (Claude Code merged commands into skills) | Supporting files enable progressive disclosure. The write skill can have platform guides without bloating SKILL.md. |
| All platform rules in SKILL.md | Supporting files per platform (linkedin-guide.md, newsletter-guide.md) | Official best practice (Anthropic Skill Authoring Best Practices) | SKILL.md stays under 500 lines. Platform-irrelevant content never loads. |
| Hook database as single monolithic file | Hook templates split by category (8 files, Phase 3) | Phase 3 decision (this project) | Write skill loads only the relevant hook category, not the entire template library. Saves context tokens. |
| Proven hooks in shared directory | Proven hooks per-brand at `content/brands/{name}/proven-hooks/` | Decision [01-03] | Write skill reads only the target brand's proven hooks. No cross-contamination. |
| Skill descriptions as discovery mechanism | `description` field in frontmatter for auto-invocation + manual `/draft:write` | Current Claude Code standard | Write skill description must include trigger words ("write", "create", "draft", "post", "article", "newsletter") for auto-invocation routing. |

**Deprecated/outdated:**
- Architecture research referenced `.claude/skills/write/linkedin-template.md` as a "platform template" -- this was before the plugin architecture conversion. The correct location is `.claude/plugins/draft/skills/write/linkedin-guide.md`. Do NOT reference the old `.claude/skills/` path.
- Architecture research referenced `content/hooks/proven/{brand}.md` for proven hooks. Decision [01-03] moved these to `content/brands/{name}/proven-hooks/`. Use the current path.
- Architecture research referenced `content/hooks/templates.md` (singular). Phase 3 uses multiple files: `content/hooks/templates/{category}.md`.
- Architecture research suggested a separate `/coach` skill. This project does not include a `/draft:coach` skill -- coaching behavior is distributed across `/draft:write`, `/draft:edit`, and `/draft:idea`.

## Open Questions

1. **Should the write skill save drafts to a file by default?**
   - What we know: The manifest does not define a "draft" schema. The architecture research suggests "Store work-in-progress drafts to the filesystem." But current skills (add-sample, add-best-post) save FINAL content, not WIP.
   - What's unclear: Whether users want auto-saved drafts or prefer to copy-paste from the conversation.
   - Recommendation: Do NOT auto-save drafts in Phase 4. Present the draft in conversation. Offer "Would you like me to save this as a file?" as an option at the end (Step 7). If yes, save to `content/brands/{name}/drafts/{slug}.md` and create the `drafts/` directory if needed. This avoids creating file management overhead and keeps the skill focused on writing. If draft saving becomes a common request, it can be formalized in a future phase.

2. **How should the write skill handle the case where Phase 3 has NOT been executed?**
   - What we know: Phase 4 depends on Phase 3 (hook templates and add-proven-hook skill). But Phase 3 plans exist but may not be executed when Phase 4 runs.
   - What's unclear: Whether all 8 hook template files and the add-proven-hook skill will exist when Phase 4 is implemented.
   - Recommendation: The write skill should be DEFENSIVE about hook availability. Use Glob to check for hook template files. If `content/hooks/templates/*.md` returns no results, skip the "browse template categories" option and only offer "provide your own hook" and "generate from scratch" (Claude generates hooks without templates). If proven hooks directory has no `.md` files, skip "browse proven hooks." The skill degrades gracefully without Phase 3 content.

3. **Should the write skill update the hook skill stub?**
   - What we know: The hook skill is a Phase 6 stub. Phase 4 builds inline hook selection that duplicates some of what Phase 6 will deliver.
   - What's unclear: Whether Phase 4 should update the hook stub to include basic functionality, or leave it for Phase 6.
   - Recommendation: Do NOT update the hook skill stub in Phase 4. The write skill's inline hook selection is purpose-built for the writing flow (quick selection, move on to drafting). Phase 6's hook skill will be a standalone browsing/search/generation tool with different UX goals. Updating the stub would create merge conflicts when Phase 6 ships. Leave the hook stub as-is with its "Full hook workflow added in Phase 6" message.

4. **What happens when the user requests a platform not yet supported?**
   - What we know: Phase 4 supports LinkedIn and newsletter. Twitter and video are v2 features (PLAT-03, PLAT-04).
   - What's unclear: Whether to fail hard or suggest an alternative.
   - Recommendation: If the user requests "twitter" or "video," respond: "Twitter and video formats are coming in a future update. For now, would you like to write for LinkedIn or newsletter? Your content can be adapted for Twitter later." Do not attempt to generate unsupported platform output -- it would be unformatted and low quality.

5. **How deeply should the skill reference copywriting frameworks (PAS, AIDA)?**
   - What we know: The `content/frameworks/` directory is empty (Phase 7 populates it). Architecture research references PAS, AIDA, BAB frameworks. Hook templates implicitly embed some frameworks (pain-point templates map to PAS).
   - What's unclear: Whether the write skill should reference copywriting frameworks in its body-drafting instructions.
   - Recommendation: Do NOT reference `content/frameworks/` in Phase 4. The directory is empty. Instead, embed lightweight framework awareness in the drafting instructions: "Structure the body using a clear flow: open with the hook's promise, build tension or evidence in the middle, resolve with a takeaway or action. This naturally follows problem-solution or story-resolution patterns." This provides structural guidance without depending on Phase 7 content.

## Sources

### Primary (HIGH confidence)

- [Anthropic Skill Authoring Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) -- WebFetch 2026-02-26. Verified: supporting files pattern, SKILL.md under 500 lines, progressive disclosure, one-level-deep references, workflow patterns, conciseness principles, naming conventions. The authoritative source for skill design decisions.
- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills) -- WebFetch 2026-02-26. Verified: plugin skill structure, `$ARGUMENTS` substitution, `allowed-tools` frontmatter, supporting file directories, skill description requirements, frontmatter reference table.
- Existing codebase (`.claude/plugins/draft/skills/`) -- Direct filesystem inspection 2026-02-26. Verified: 9 existing skills, established patterns for brand resolution, content ingestion, Glob-based discovery, SKILL.md frontmatter conventions.
- `content/manifest.md` -- Direct file read 2026-02-26. Schema source of truth for all content file formats (brand profiles, writing samples, best-posts, hook templates, proven hooks).
- Phase 3 Research (`03-RESEARCH.md`) and Plans (`03-01-PLAN.md`, `03-02-PLAN.md`) -- Direct file read 2026-02-26. Defines hook template file structure (8 categories, 5-8 templates each, curly-brace placeholders), proven hook collection format, and hook taxonomy.
- Pitfalls Research (`.planning/research/PITFALLS.md`) -- Direct file read 2026-02-26. Pitfall 4 (Template-Dependent Output) directly informs anti-template strategy. Pitfall 2 (Brand Voice Cross-Contamination) informs voice loading strategy.
- Architecture Research (`.planning/research/ARCHITECTURE.md`) -- Direct file read 2026-02-26. Pattern 3 (Hook-First Content Creation) defines the data flow. Anti-Pattern 3 (Hardcoded Brand Logic) confirms brand-agnostic skill design. Anti-Pattern 4 (Deeply Nested References) confirms one-level-deep references for supporting files.

### Secondary (MEDIUM confidence)

- [LinkedIn Post Character Limits - RedactAI](https://redactai.io/blog/linkedin-post-character-limit) -- WebFetch 2026-02-26. Confirmed: 3,000-character limit, 210-character "See more" fold, optimal length 800-1,600 characters, mobile formatting considerations.
- [LinkedIn Post Character Limits Guide - SocialRails](https://socialrails.com/blog/linkedin-post-character-limits) -- WebSearch 2026-02-26. Corroborates: 3,000-character limit, ~140 characters visible on mobile (more conservative than RedactAI's 210 -- suggesting fold position varies by device).
- [LinkedIn Post Formatting - MagicPost](https://magicpost.in/blog/linkedin-post-formatting) -- WebSearch 2026-02-26. Corroborates: short paragraphs, blank lines between sections, emoji use, hashtag placement.
- [How to Use AI Writing Tools Without Losing Your Voice - River Editor](https://rivereditor.com/guides/how-to-use-ai-writing-tools-without-losing-voice-2026) -- WebSearch 2026-02-26. Anti-template research: sentence variation, personal framing, avoiding AI-tell phrases, specificity over abstraction.
- [How to Make AI Writing Sound Human - Medium](https://medium.com/@vaibhav.agarwal.iitd/how-to-make-ai-writing-sound-genuinely-human-and-beat-top-ai-detectors-in-2026-2ff888b8d5c5) -- WebSearch 2026-02-26. Corroborates: varied sentence structure, avoiding overused transitional phrases, personal details.
- [Newsletter Best Practices - Mailmodo](https://www.mailmodo.com/guides/newsletter-best-practices/) -- WebSearch 2026-02-26. Newsletter structure: header, intro, body sections, CTA, sign-off pattern.
- [Email Newsletter Format - Mailchimp](https://mailchimp.com/resources/email-newsletter-format/) -- WebSearch 2026-02-26. Corroborates: scannable sections, subheadings, single-column for text-heavy newsletters.

### Tertiary (LOW confidence)

- [AI Brand Voice Guidelines - Oxford College of Marketing](https://blog.oxfordcollegeofmarketing.com/2025/08/04/ai-brand-voice-guidelines-keep-your-content-on-brand-at-scale/) -- Referenced in Pitfalls research. General guidance on maintaining brand voice with AI tools.
- [Stop Bloating Your CLAUDE.md - alexop.dev](https://alexop.dev/posts/stop-bloating-your-claude-md-progressive-disclosure-ai-coding-tools/) -- WebSearch 2026-02-26. Community discussion of progressive disclosure for AI coding tools. Supports the supporting-files pattern but is not authoritative.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- Identical technology to Phases 1-3 (SKILL.md files, built-in tools, YAML frontmatter). New element is supporting files in skill directory, which is verified against official Anthropic documentation.
- Architecture: HIGH -- Write skill follows established workflow pattern. Supporting files follow official best practice. Hook selection designed for graceful degradation if Phase 3 hasn't executed. Platform guides based on verified LinkedIn/newsletter formatting data.
- Anti-template strategy: HIGH -- Based on Pitfalls research (Pitfall 4), Features research (differentiator: authentic voice), and multiple web sources on AI writing authenticity. The specific anti-template rules are a synthesis, but the individual techniques (sentence variation, avoiding AI phrases, golden sentence anchoring) are well-established.
- Platform formatting: MEDIUM -- LinkedIn limits verified across multiple sources (3,000 chars, 210 fold), but the exact "See more" fold position varies by device and source (140-210 characters). Newsletter formatting is based on established email marketing best practices but less platform-specific than LinkedIn.

**Research date:** 2026-02-26
**Valid until:** 2026-03-26 (30 days -- skill patterns and platform formatting rules are stable; LinkedIn may change character limits but rarely does)
