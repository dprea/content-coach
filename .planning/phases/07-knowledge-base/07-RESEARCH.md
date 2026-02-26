# Phase 7: Knowledge Base - Research

**Researched:** 2026-02-26
**Domain:** Copywriting framework reference cards and platform playbooks -- structured knowledge files that Claude loads on demand to enrich writing, editing, and ideation skills
**Confidence:** HIGH

## Summary

Phase 7 creates two categories of reference material stored as markdown files in `content/frameworks/` (which currently contains only a `.gitkeep`): (1) copywriting framework cards -- distilled principle cards under 20 lines each for copywriting formulas and content strategy frameworks, and (2) platform playbooks -- LinkedIn and newsletter playbooks with platform-specific best practices, formatting rules, and algorithmic considerations. These files exist to be loaded selectively by skills (`/draft:write`, `/draft:edit`, `/draft:idea`) rather than dumped wholesale into context.

The key design challenge is balancing completeness with context-window efficiency. The existing hook template pattern (27-30 lines per file, one file per category, no frontmatter, filename as identifier) is the established convention in this project. Framework cards and playbooks should follow a similar philosophy: small enough to load one at a time, self-contained enough to be useful without loading siblings, and consistently structured so skills can predict file layout without reading them first.

**Primary recommendation:** Create 8-10 framework cards (one markdown file per copywriting formula, under 20 lines each) plus 2 platform playbook files (LinkedIn and newsletter, larger but under 60 lines each). Follow the hook template convention: no frontmatter, filename as identifier, short descriptive header, then actionable content. Skills load specific files by name rather than globbing the entire directory.

## Standard Stack

Not applicable -- this is a content/knowledge management phase, not a code phase. The "stack" is markdown files organized by convention.

### Core
| Artifact | Format | Purpose | Convention Source |
|----------|--------|---------|-------------------|
| Framework cards | `.md` files, < 20 lines | Distilled copywriting formulas as quick-reference | Success criteria #1 |
| Platform playbooks | `.md` files, < 60 lines | Platform-specific formatting and strategy rules | Success criteria #2 |
| Manifest update | YAML + markdown in `manifest.md` | Schema documentation for new file types | Decision [01-01] |

### File Organization
| Path | Contains | Why This Location |
|------|----------|-------------------|
| `content/frameworks/formulas/` | Copywriting framework cards | Separates formulas from playbooks for selective loading |
| `content/frameworks/playbooks/` | Platform playbooks | Distinct from formulas -- different content type, different consumers |

**Note on directory structure:** The manifest already lists `content/frameworks/` as "Generic copywriting frameworks and playbooks" -- but using subdirectories (`formulas/` and `playbooks/`) enables skills to load one category without seeing the other. This mirrors how `content/hooks/templates/` is a subdirectory under `content/hooks/`.

## Architecture Patterns

### Recommended File Structure
```
content/frameworks/
  formulas/
    pas.md              # Problem-Agitate-Solution
    aida.md             # Attention-Interest-Desire-Action
    bab.md              # Before-After-Bridge
    fab.md              # Features-Advantages-Benefits
    4ps.md              # Picture-Promise-Prove-Push
    pastor.md           # Problem-Amplify-Story-Transformation-Offer-Response
    4cs.md              # Clear-Concise-Compelling-Credible
    awareness.md        # Schwartz's 5 Levels of Awareness
    storytelling.md     # Story-based content structure
    value-ladder.md     # TOFU/MOFU/BOFU content mapping
  playbooks/
    linkedin.md         # LinkedIn best practices and formatting
    newsletter.md       # Newsletter/email best practices and formatting
```

### Pattern 1: Framework Card Format (Under 20 Lines)
**What:** Each framework card is a self-contained reference that fits the success criteria of "under 20 lines." It follows the hook template convention: filename is the identifier, short header with one-line description, then actionable steps.
**When to use:** Every copywriting formula gets this treatment.
**Example:**
```markdown
# PAS: Problem-Agitate-Solution

Identify a pain point, intensify it, then present your solution. The most
versatile copywriting formula -- works for posts, emails, ads, and landing pages.

## Steps

1. **Problem** -- Name a specific pain your reader recognizes immediately
2. **Agitate** -- Amplify the consequences of not solving it (emotional weight)
3. **Solution** -- Present your answer as the natural resolution

## When to Use

- Educational content that solves a specific problem
- Posts where the reader needs to feel the pain before accepting the fix
- Best for problem-aware audiences (they know the pain, need the solution)

## Pairs With

- Pain-point hooks (content/hooks/templates/pain-point.md)
- Contrarian hooks when the "solution" challenges conventional wisdom
```

### Pattern 2: Platform Playbook Format (Under 60 Lines)
**What:** Platform playbooks are longer than framework cards because they contain concrete formatting rules, character limits, and algorithmic considerations. They serve as platform-specific instruction sets that skills reference when formatting output.
**When to use:** One per platform (LinkedIn, newsletter).
**Example structure:**
```markdown
# LinkedIn Playbook

Quick-reference rules for LinkedIn content formatting, algorithm behavior,
and engagement optimization.

## Character Limits

- **Post body:** 3,000 characters maximum
- **"See more" fold:** ~210 characters on desktop before truncation
- **Hook zone:** First 210 characters must contain the hook and compel expansion
- **Sweet spot:** 800-1,600 characters (150-300 words) for engagement

## Formatting Rules

[concrete rules about line breaks, spacing, bold, hashtags, etc.]

## Algorithm Signals

[what gets boosted, what gets penalized, timing windows]

## Post Structure

[recommended structure for LinkedIn posts]
```

### Pattern 3: Selective Loading by Skills
**What:** Skills load specific framework or playbook files by name, not by globbing the directory. This prevents dumping the entire knowledge base into context.
**When to use:** Always -- this is how skills should reference knowledge base files.
**How it works:**
- `/draft:write [brand] linkedin` loads `content/frameworks/playbooks/linkedin.md` during formatting
- `/draft:write` loads a relevant formula card (e.g., `pas.md`) if the user selects a framework-driven structure
- `/draft:edit` loads the platform playbook matching the draft's platform to check formatting compliance
- `/draft:idea` can load `value-ladder.md` when suggesting funnel-stage content ideas
- Skills never run `Glob content/frameworks/**/*.md` and read everything

### Anti-Patterns to Avoid
- **Dumping all frameworks into context:** Loading 10+ cards at once wastes context window. Skills should load 1-2 relevant cards per session.
- **Embedding framework content directly in SKILL.md:** Skills should reference files, not duplicate knowledge. When frameworks update, only the card file changes.
- **Overlong playbook files:** If a playbook exceeds 60 lines, it should be split. A 200-line playbook defeats the purpose of selective loading.
- **Frontmatter on framework cards:** Hook templates have no frontmatter -- the filename is the identifier. Framework cards should follow this convention for consistency.

## Don't Hand-Roll

Problems that look simple but have existing patterns:

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Framework card content | Don't invent copywriting formulas | Distill from established frameworks (PAS, AIDA, BAB, etc.) | These are battle-tested over decades -- the value is in distillation, not invention |
| Platform rules | Don't guess at LinkedIn/newsletter rules | Research current platform documentation and creator community consensus | Algorithms change; documented rules are more reliable than assumptions |
| File organization | Don't create a single monolithic frameworks.md | One file per framework, subdirectories by type | Mirrors the hook template pattern and enables selective loading |
| Content structure templates | Don't create post templates in playbooks | Keep templates in hooks/templates/ and structures in playbooks | Separation of concerns: playbooks are rules, templates are scaffolding |

**Key insight:** The knowledge base is a reference library, not a content generator. Cards and playbooks inform Claude's writing behavior; they don't replace the writing skill's logic.

## Common Pitfalls

### Pitfall 1: Framework Cards That Are Too Abstract
**What goes wrong:** Cards describe the framework philosophy without giving actionable steps. Claude reads "PAS is about empathy and solution-orientation" but doesn't know how to apply it to a LinkedIn post.
**Why it happens:** Summarizing from educational material tends to preserve theory over practice.
**How to avoid:** Every card must have a numbered "Steps" section with concrete instructions. Test: can Claude follow these steps to write a post without any other context?
**Warning signs:** Cards that use words like "consider," "think about," "be mindful of" instead of action verbs.

### Pitfall 2: Platform Playbook Staleness
**What goes wrong:** LinkedIn algorithm changes quarterly. A playbook written today may have outdated rules in 3 months.
**Why it happens:** Platform rules are documented once and never updated.
**How to avoid:** Include a "Last verified" date in each playbook. Keep rules concrete and attributable so they can be individually verified and updated.
**Warning signs:** Rules that cite specific dates or algorithm versions without a verification date.

### Pitfall 3: Knowledge Base Files Too Large for Context
**What goes wrong:** A "comprehensive" playbook grows to 200+ lines, negating the selective loading benefit.
**Why it happens:** Desire for completeness overwhelms the constraint.
**How to avoid:** Hard cap: framework cards under 20 lines (per success criteria), playbooks under 60 lines. If a playbook needs more, split into sub-playbooks (e.g., `linkedin-formatting.md`, `linkedin-algorithm.md`).
**Warning signs:** Any single file exceeding the line budget.

### Pitfall 4: Duplicating Hook Template Content
**What goes wrong:** Framework cards repeat hook formulas that already exist in `content/hooks/templates/`. PAS card has hook examples that duplicate `pain-point.md`.
**Why it happens:** PAS is both a copywriting formula and a hook category.
**How to avoid:** Framework cards describe the full-post structure (hook through CTA). They reference hook templates by path rather than duplicating them. Include a "Pairs With" section pointing to relevant hook template files.
**Warning signs:** Any hook examples appearing in framework cards that mirror content in `hooks/templates/`.

### Pitfall 5: Manifest Not Updated
**What goes wrong:** New file types (framework cards, playbooks) are created but `manifest.md` doesn't document their schema. Future skills don't know the expected format.
**Why it happens:** Manifest update is easy to forget when the main deliverable is content files.
**How to avoid:** Manifest update should be a separate, explicit task in the plan.
**Warning signs:** Files exist in `content/frameworks/` but `manifest.md` still shows only the `.gitkeep` entry.

## Content Inventory: What Frameworks to Include

### Tier 1: Essential Copywriting Formulas (include in Phase 7)
These are the most widely used, most relevant to social/newsletter content creation:

| Framework | Acronym | Why Essential |
|-----------|---------|---------------|
| Problem-Agitate-Solution | PAS | Most versatile for short-form content; already has a hook template category |
| Attention-Interest-Desire-Action | AIDA | Classic funnel-aligned formula; maps to post structure |
| Before-After-Bridge | BAB | Transformation storytelling; strong for case studies and testimonials |
| Features-Advantages-Benefits | FAB | Product-focused; essential for the freelance-dev brand |
| Picture-Promise-Prove-Push | 4Ps | Visual-first persuasion; good for LinkedIn engagement |
| Clear-Concise-Compelling-Credible | 4Cs | Quality checklist; useful for the /draft:edit skill |
| Schwartz's 5 Levels of Awareness | awareness | Strategic framework for matching content to audience state |
| TOFU/MOFU/BOFU Content Mapping | value-ladder | Funnel stage guide; directly supports Phase 8's funnel tagging |

### Tier 2: Useful but Optional (include if under budget)
| Framework | Acronym | Why Useful |
|-----------|---------|------------|
| PASTOR | pastor | Extended PAS for longer content; good for newsletter |
| Story-based structure | storytelling | Narrative arc for personal brand content |

### Recommendation: Include All Tier 1 (8 cards) Plus Both Tier 2 (10 total)
At under 20 lines each, 10 cards total approximately 200 lines -- trivially small. Including all 10 provides comprehensive coverage without bloat. This matches the hook template convention of 8 categories (with room for 2 more).

## Platform Playbook Content

### LinkedIn Playbook -- Key Rules to Include
Source: Multiple 2025-2026 creator community guides and platform documentation.

**Character limits and formatting:**
- Post body: 3,000 characters max
- "See more" fold: ~210 characters on desktop
- Sweet spot: 800-1,600 characters (150-300 words)
- Line breaks count toward character limit
- Hashtags: 2-5 relevant, specific (not generic)
- Mentions: max 5 per post, only tag people likely to respond

**Algorithm signals (as of early 2026):**
- First 60-90 minutes are critical ("golden hour" for engagement)
- Comments over 15 words carry 2.5x more weight than short reactions
- Document/carousel posts: ~6.6% engagement (highest format)
- External links reduce reach by ~60%; "link in first comment" also penalized
- Content that drives genuine conversation > content that farms reactions
- Emoji/reaction polls and chain-letter engagement bait are penalized

**Post structure best practices:**
- Hook in first line (before the fold at 210 chars)
- Single-sentence opener: data point, provocative question, or contrarian claim
- Short paragraphs (1-3 lines) with whitespace between
- End with a clear question or CTA to drive comments
- Bold key insights for scannability

### Newsletter Playbook -- Key Rules to Include
Source: Multiple 2025-2026 newsletter creator guides.

**Subject line:**
- Under 70 characters
- 43% of readers open based on subject line alone
- Treat as the "hook" -- same principles as LinkedIn first line

**Content structure:**
- One main idea per issue (focused, not a digest)
- Open with a personal anecdote or hook that connects to the main topic
- Use headings to signal section transitions
- Short paragraphs (1-4 sentences)
- Balance text and visual whitespace

**Format and length:**
- Sweet spot: 800-1,500 words for thought leadership
- Single primary CTA (not multiple competing actions)
- Responsive design assumed (platform handles this)

**Engagement:**
- Conversational, first-person tone
- Reader can reply -- treat email as two-way medium
- Consistency matters more than frequency (weekly > sporadic)

## Code Examples

Since this phase produces content files (not code), "code examples" are file format examples.

### Framework Card: Complete Example (PAS)
```markdown
# PAS: Problem-Agitate-Solution

Identify a pain point, intensify it, then present your solution. The most
versatile copywriting formula for short-form social and email content.

## Steps

1. **Problem** -- Name a specific pain your reader recognizes immediately
2. **Agitate** -- Amplify the consequences; make inaction feel costly
3. **Solution** -- Present your answer as the natural, inevitable resolution

## When to Use

- Educational content solving a specific, recognized problem
- Problem-aware audiences (they feel the pain, need the fix)
- Posts, emails, landing pages -- works everywhere

## Pairs With

- Pain-point hooks (content/hooks/templates/pain-point.md)
- Contrarian hooks when the solution challenges conventional wisdom
```
(18 lines -- under the 20-line budget)

### Framework Card: Complete Example (Awareness Levels)
```markdown
# Schwartz's 5 Levels of Awareness

Match your message intensity to your reader's current awareness state.
More aware audiences need less convincing; less aware need more education.

## The Levels

1. **Unaware** -- Does not know they have a problem (lead with story/emotion)
2. **Problem Aware** -- Knows the pain, not the solution (agitate, then educate)
3. **Solution Aware** -- Knows solutions exist, not yours (differentiate)
4. **Product Aware** -- Knows your offer, not ready to act (overcome objections)
5. **Most Aware** -- Ready to act, needs a nudge (direct CTA, social proof)

## When to Use

- Content strategy planning: match post type to audience awareness
- Hook selection: unaware audiences need curiosity/story hooks; aware audiences respond to direct value promises
- Funnel mapping: TOFU = unaware/problem-aware, MOFU = solution-aware, BOFU = product/most-aware
```
(17 lines -- under budget)

### Platform Playbook: LinkedIn (Partial Example)
```markdown
# LinkedIn Playbook

Quick-reference rules for LinkedIn content. Load when writing or editing
LinkedIn posts to ensure formatting and strategy compliance.

**Last verified:** 2026-02

## Character Limits

| Element | Limit | Note |
|---------|-------|------|
| Post body | 3,000 chars | Includes spaces, line breaks, emojis |
| "See more" fold | ~210 chars | Hook must land before this cutoff |
| Engagement sweet spot | 800-1,600 chars | 150-300 words for optimal engagement |
| Hashtags | 2-5 per post | Specific > generic (#contentwriting > #content) |
| Mentions | Max 5 per post | Only tag people likely to respond |

## Formatting

- One idea per line; short paragraphs (1-3 sentences)
- Whitespace between paragraphs (visual breathing room)
- Bold sparingly for key insights (not every other word)
- No external links in post body (60% reach penalty)
- No "link in first comment" workaround (also penalized as of 2026)

## Algorithm Behavior

- **Golden hour:** First 60-90 minutes determine reach expansion
- **Comment quality:** Comments > 15 words carry 2.5x weight
- **Best formats:** Document/carousel (6.6% engagement) > text > video
- **Penalized:** Engagement bait, reaction polls, chain letters, link dumps
- **Boosted:** Expert-led insights, frameworks, genuine conversation starters

## Post Structure

1. **Hook** (line 1) -- Data point, question, or contrarian claim (before fold)
2. **Context** (lines 2-4) -- Why this matters to the reader
3. **Body** (bulk) -- Short paragraphs, one idea each, scannable
4. **CTA** (last line) -- Question or invitation that drives quality comments
```
(~38 lines -- well under the 60-line budget, room for expansion)

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Link-in-post for LinkedIn | No external links in body or first comment | Early 2026 | Both link-in-post and link-in-comment penalized ~60% |
| Single copywriting formula | Hybrid frameworks | 2024-2025 | Elite creators combine PAS hook + FAB body + AIDA close |
| Generic newsletter blast | Personal, conversational newsletter | 2024-2025 | One-to-one tone outperforms corporate broadcast style |
| LinkedIn video priority | Document/carousel priority | 2025 | Video reach dropped; carousels at 6.6% engagement rate |

## Open Questions

1. **How many framework cards is enough?**
   - What we know: Success criteria says "under 20 lines each" but does not specify count. 8-10 covers all major formulas.
   - What's unclear: Whether the user has specific course material they want distilled (PROJECT.md mentions "course material comes in mixed formats")
   - Recommendation: Ship 8-10 generic framework cards now. If the user has specific course content to add, create an ingestion skill in a later phase or handle it ad-hoc.

2. **Should playbooks be updatable by the user?**
   - What we know: Platform rules change frequently. Cards are authored by the system (like hook templates).
   - What's unclear: Whether there should be a skill to update playbooks, or if manual editing is sufficient.
   - Recommendation: No dedicated update skill needed. Playbooks include a "Last verified" date; the user or Claude can update them manually. Keep it simple.

3. **Will Phase 8 need additional knowledge base files?**
   - What we know: Phase 8 depends on Phase 7. The `value-ladder.md` framework card (TOFU/MOFU/BOFU) directly supports Phase 8's funnel tagging requirement.
   - What's unclear: Whether Phase 8 will need additional playbooks or frameworks beyond what Phase 7 creates.
   - Recommendation: Include the value-ladder card in Phase 7 to pre-support Phase 8. Additional files can be added during Phase 8 planning if needed.

## Sources

### Primary (HIGH confidence)
- Existing project files: `content/manifest.md`, `content/hooks/templates/*.md`, brand profiles, SKILL.md files -- established patterns and conventions
- Project decisions in STATE.md and ROADMAP.md -- constraints and success criteria

### Secondary (MEDIUM confidence)
- Sprout Social LinkedIn Algorithm Guide 2026 (https://sproutsocial.com/insights/linkedin-algorithm/) -- algorithm signals and formatting rules
- Agorapulse LinkedIn Algorithm 2026 (https://www.agorapulse.com/blog/linkedin/linkedin-algorithm-2025/) -- engagement timing and content format performance
- Digitaloft Copywriting Frameworks (https://digitaloft.co.uk/copywriting-frameworks/) -- comprehensive framework inventory
- Mailmodo Newsletter Best Practices 2026 (https://www.mailmodo.com/guides/newsletter-best-practices/) -- email formatting and engagement rules
- Multiple LinkedIn character limit guides (tryordinal.com, ligosocial.com, redactai.io) -- consistent confirmation of 3,000 char / 210 char fold

### Tertiary (LOW confidence)
- Dataslayer.ai LinkedIn Algorithm Feb 2026 (https://www.dataslayer.ai/blog/linkedin-algorithm-february-2026-whats-working-now) -- document post 6.6% engagement claim (single source, needs validation)
- Medium article on 2025 copywriting frameworks (https://medium.com/@drishtisethi8/) -- framework comparison claims

## Metadata

**Confidence breakdown:**
- Framework card selection: HIGH -- based on decades-established copywriting formulas cross-referenced across multiple sources
- Framework card format: HIGH -- directly follows established hook template convention in this project
- LinkedIn playbook content: MEDIUM -- algorithm rules change frequently; rules are current as of Feb 2026 but may shift
- Newsletter playbook content: MEDIUM -- best practices are more stable than LinkedIn algorithm but still evolving
- File organization: HIGH -- follows existing project conventions (manifest patterns, subdirectory structure)

**Research date:** 2026-02-26
**Valid until:** LinkedIn playbook should be re-verified monthly; framework cards are stable indefinitely
