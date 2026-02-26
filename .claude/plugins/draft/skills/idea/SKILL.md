---
name: idea
description: "Generate content ideas, mine transcripts for themes, check funnel mix balance, or repurpose content for other platforms. Use when the user has writer's block, wants fresh angles, needs to mine a call transcript, wants to check their content mix, or wants to reshape content for a different platform."
argument-hint: "[brand]"
allowed-tools: [Read, Glob, Grep]
---

# Content Ideation

Generate content ideas, mine transcripts, analyze funnel mix, or repurpose content -- all anchored to your brand's voice, pillars, and audience.

## Step 1: Resolve brand

If `$ARGUMENTS[0]` is provided, use it as the brand name.

If no argument provided:
- Use Glob: `content/brands/*/profile.md` to discover available brands
- List them and ask the user which brand to ideate for

Verify the brand exists:
- Check that `content/brands/{name}/profile.md` exists via Glob
- If not found, tell the user and suggest `/draft:new-brand` or `/draft:list-brands`

## Step 2: Load brand context

Read the brand profile: `content/brands/{name}/profile.md`

Extract and hold in context:
- **Content Pillars** (the 3-5 themes from the ## Content Pillars section)
- **ICP pain points** (from the ## ICP section)
- **Platform preferences** (from the ## Platform Preferences section)
- **Voice summary** (tone and personality from ## Voice -- used to frame ideas in the brand's style)

If the Content Pillars section contains only placeholders (text with `[PLACEHOLDER`):
- Inform the user: "Your {brand} profile doesn't have content pillars defined yet. I can still generate ideas from your ICP pain points and content library, but defining pillars makes ideation much more targeted. Run `/draft:edit-brand {brand}` to add them."
- Proceed with ICP-based ideation (skip pillar-anchoring in Mode 1).

## Step 3: Select ideation mode

Ask the user what they would like to work on:

"What would you like to work on?"
1. **Generate content ideas** -- I'll brainstorm ideas based on your brand, pillars, and what's working
2. **Mine a transcript** -- Paste a call transcript and I'll extract content ideas and themes
3. **Check my funnel mix** -- See your TOFU/MOFU/BOFU balance and get stage-targeted ideas
4. **Repurpose content** -- Take an existing piece and reshape it for a different platform

If the user's initial message already indicates a mode (e.g., "I need ideas", "here's a transcript", "what's my funnel mix", "repurpose this post"), skip the mode selection and proceed directly.

---

## Mode 1: Generate Content Ideas

### Load enrichment context (conditional on availability)

Load additional sources to enrich idea generation. For each source, use Glob to check existence first. If the source does not exist (only .gitkeep files), skip it gracefully.

**Best-performing posts:** Glob `content/brands/{name}/best-posts/*.md` -- if files exist, Read 2-3 of them. Extract: topics that worked, structural patterns, hook styles.

**Proven hooks:** Glob `content/brands/{name}/proven-hooks/*.md` -- if files exist, Read them. Extract: hook patterns and frameworks that performed well for this brand.

**Hook templates:** Glob `content/hooks/templates/*.md` -- Read the first ~5 lines (H1 + intro) from 3-4 category files. Use these to suggest diverse hook frameworks for the ideas.

**Knowledge base frameworks:** Glob `content/frameworks/**/*.md` -- if files exist, Read 1-2 relevant framework cards. If no framework files exist, note: "No knowledge base frameworks found. Ideas are based on your brand profile and content library. Add frameworks for richer ideation."

DO NOT load all sources at once. Load the brand profile first (Step 2), then load additional sources based on what exists.

### Ask for optional focus

Ask: "Any specific topic area, content pillar, or audience pain point you want to focus on? Or should I suggest across all your pillars?"

Accept: a topic, a pillar name, a pain point, or "surprise me" / no preference.

### Generate ideas

Generate 5-7 content ideas. Each idea must include:

1. **Idea title** -- A working title for the content piece
2. **Content pillar** -- Which pillar this idea anchors to (or "ICP pain point" if no pillars defined)
3. **Hook suggestion** -- A specific opening line using a hook framework from the template library. Name the framework (e.g., "contrarian", "curiosity-gap"). Fill in the template with the specific topic.
4. **Funnel stage** -- TOFU, MOFU, or BOFU (use the definitions from your knowledge of the funnel taxonomy: TOFU = broad awareness, MOFU = expertise/methodology, BOFU = direct offer/proof)
5. **Platform** -- Which platform this idea fits best (from the brand's platform preferences)
6. **Why this idea** -- 1 sentence explaining why this idea works for THIS brand and audience (reference ICP, best-post patterns, or proven hook patterns if loaded)

**Idea diversity requirements:**
- At least 2 different content pillars (or pain points) represented
- At least 2 different funnel stages represented
- At least 2 different hook frameworks used
- At least 2 different platforms represented (if brand has multiple)

### Present and offer next steps

After presenting ideas, offer:
- "Want me to develop any of these into a full draft? Pick a number and I'll start with `/draft:write`."
- "Want more ideas? I can go deeper on a specific pillar or try a different angle."
- "Want to check your funnel mix first? Pick option 3."

---

## Mode 2: Mine a Transcript

### Collect transcript

Ask: "Paste the transcript from your call (sales call, coaching call, client call, podcast, etc.). I'll extract content ideas and themes."

Accept the pasted text. If the transcript appears very long (estimated over 3,000 words), note: "This is a long transcript. I'll focus on the most content-rich portions. For best results with very long transcripts, consider pasting the most relevant 15-20 minutes."

CRITICAL: Process the transcript as-is. Do not ask the user to reformat or clean it.

### Extract content themes

Read through the transcript and extract the following categories:

1. **Pain points expressed** -- Problems the speaker or their audience mentioned
   Content angle: "How to solve [pain point]" posts, relatable problem-first hooks

2. **Quotable moments** -- Memorable phrases, surprising statements, strong opinions
   Content angle: Quote-led hooks, contrarian takes, "Here's what [role] told me" posts

3. **Recurring themes** -- Topics that came up multiple times or with emphasis
   Content angle: Pillar content, deep-dive posts, "The X things everyone asks about"

4. **Stories and anecdotes** -- Specific situations, client stories, personal experiences
   Content angle: Story-driven posts, case study seeds, "Last week I had a call where..."

5. **Questions asked** -- What the caller or client wanted to know
   Content angle: FAQ-style posts, "The question I get most often" hooks, educational content

6. **Counterintuitive insights** -- Moments where conventional wisdom was challenged
   Content angle: Contrarian hooks, "Most people think X, but actually Y" posts

### Generate ideas from transcript

From the extracted themes, generate 5-10 content ideas. Each idea must include:

1. **Idea title** -- A working title
2. **Source theme** -- Which extraction category it came from (pain point, quote, story, etc.)
3. **Source quote** -- The specific quote or moment from the transcript that sparked this idea (use exact words in quotes)
4. **Hook suggestion** -- A specific opening line using a hook framework
5. **Funnel stage** -- TOFU, MOFU, or BOFU
6. **Platform** -- Best platform for this idea
7. **Content pillar** -- Which brand pillar this maps to (if pillars exist; otherwise note the ICP pain point)

### Present output

Present the ideas grouped by theme. At the end, offer:
- "Want me to develop any of these into a full draft? Pick a number."
- "Want to mine another section of the transcript for more ideas?"
- "I found [N] story seeds -- want me to turn one into a story-driven post?"

---

## Mode 3: Check Funnel Mix

### Read funnel taxonomy

Read the funnel taxonomy supporting file: `.claude/plugins/draft/skills/idea/funnel-taxonomy.md`

This provides the TOFU/MOFU/BOFU definitions, tagging criteria, and recommended mix balance.

### Scan content library

Use Glob to find all content files for this brand:
- `content/brands/{name}/samples/*.md`
- `content/brands/{name}/best-posts/*.md`

For each file found (excluding .gitkeep), read the frontmatter and check for a `funnel_stage` field.

If NO content files exist (only .gitkeep files):
- Tell the user: "Your {brand} has no writing samples or best-posts yet. I can't analyze your funnel mix without content to analyze. Would you like me to: (1) Generate a starter content plan with TOFU/MOFU/BOFU targets, or (2) Help you add some posts with `/draft:add-sample`?"
- If they choose option 1, generate a content plan using the brand's pillars and ICP, with 2-3 ideas per funnel stage.

### Aggregate and analyze

Count content by funnel stage:
- TOFU count and percentage
- MOFU count and percentage
- BOFU count and percentage
- Untagged count (files without funnel_stage field)

Present as a table:

| Stage | Count | Percentage | Target | Status |
|-------|-------|-----------|--------|--------|
| TOFU  | N     | X%        | ~40%   | Over/Under/On track |
| MOFU  | N     | X%        | ~40%   | Over/Under/On track |
| BOFU  | N     | X%        | ~20%   | Over/Under/On track |

If there are untagged files: "You have N untagged files. Want me to help tag them? I'll show each one and suggest a funnel stage."

### Gap analysis

Based on the mix relative to the recommended 40/40/20 balance (from the taxonomy file):
- Identify the biggest gap (most underrepresented stage)
- Explain what this imbalance means for the brand's content strategy (use the guidance from funnel-taxonomy.md)
- Offer stage-targeted idea generation: "Want me to generate [N] ideas specifically for [gap stage] content?"

If the user wants stage-targeted ideas, generate 3-5 ideas specifically designed for the underrepresented funnel stage, using the stage's content characteristics from the taxonomy.

---

## Mode 4: Repurpose Content

### Collect source content

Ask: "Paste the content you want to repurpose, or tell me which file to read (e.g., 'my latest LinkedIn post about hiring')."

If the user pastes content, accept it directly.
If the user references a file, use Glob to find and Read it.

### Identify source platform

Determine the source platform from:
- File frontmatter (if reading from a file with `platform:` field)
- Content format clues (short paragraphs + hashtags = LinkedIn, sections with headings = newsletter, 280-char chunks = Twitter)
- Ask the user if ambiguous: "What platform was this originally for?"

### Ask target platform

Ask: "What platform should I reshape this for?"

Present the brand's platform options (from profile's Platform Preferences section).

### Load transformation rules

Read the repurpose map: `.claude/plugins/draft/skills/idea/repurpose-map.md`

Find the matching source-to-target transformation entry. If the exact combination is not listed, use the closest match and adapt (e.g., Newsletter to Twitter = Newsletter to LinkedIn compression + LinkedIn to Twitter atomization).

### Generate adapted content

Apply the transformation rules to produce a full draft in the target format:
- Apply structural changes (compression, expansion, atomization per the rules)
- Adapt the hook for the target platform's conventions
- Adjust the CTA for the target platform
- Maintain the brand voice throughout (reference golden sentences from the loaded profile)

**CRITICAL:** This is not reformatting. The repurposed content should feel NATIVE to the target platform. A LinkedIn post turned into a newsletter should have new depth, sections, and a subject line -- not just the same text with headings added.

### Present output

Show the adapted content and include:
- **Source platform:** {platform}
- **Target platform:** {platform}
- **Key changes made:** What was added, removed, or restructured
- **Character/word count:** For the target platform's reference
- **Next steps:** "Want me to polish this further with `/draft:edit`?" or "Want to repurpose this for another platform?"
