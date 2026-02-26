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

**If brand not provided:**
- Use Glob: `content/brands/*/profile.md` to discover available brands
- List them and ask the user which brand to write for

**Verify brand exists:**
- Check that `content/brands/{name}/profile.md` exists via Glob
- If not found, tell the user and suggest `/draft:new-brand` or `/draft:list-brands`

**If platform not provided:**
- Read the brand's `profile.md` frontmatter to find `platforms.primary`
- Suggest the primary platforms as options
- Ask the user which platform to target

**Valid platforms:** `linkedin`, `newsletter`

**If the user requests an unsupported platform** (twitter, video, blog, etc.):
Say: "Twitter and video formats are coming in a future update. Would you like to write for LinkedIn or newsletter instead? Your content can be adapted later."

## Step 2: Load brand context

Load everything needed for voice-matched content generation.

**Required -- always load:**
- Read `content/brands/{name}/profile.md` for voice rules, golden sentences, ICP, and platform preferences

**Check for placeholders:**
- Use Grep to scan the loaded profile for `[PLACEHOLDER:` markers
- If found, warn the user but do NOT block:
  "Your {brand} profile has unfilled sections. The draft may sound generic. Consider running `/draft:edit-brand {brand}` to fill in your voice and golden sentences first. Continuing with available context..."

**Conditional -- load if available:**

Writing samples:
- Glob `content/brands/{name}/samples/*.md`
- If files found: Read 2-3 of the most recent writing samples for voice reference
- If not found: Note this and continue. Say: "No writing samples found for {brand}. The draft will be based on your profile's voice and golden sentences. Add samples with `/draft:add-sample {brand}` for better voice matching."

Best-performing posts:
- Glob `content/brands/{name}/best-posts/*.md`
- If files found: Read 1-2 best-performing posts for structure and quality reference
- If not found: Continue without them. The profile and any writing samples provide enough guidance.

## Step 3: Select or generate a hook

Ask the user how they want to start this post:

"How would you like to start this post?"
1. **I have a hook** -- I'll use something I already have in mind
2. **Show me options** -- browse proven hooks and template categories
3. **Generate hooks for my topic** -- give me a topic and I'll create options

---

**Path 1: User provides their own hook**

Accept the hook text. Move to Step 4.

---

**Path 2: Browse hooks**

First, check for proven hooks:
- Glob `content/brands/{name}/proven-hooks/*.md`
- If files found: Read them and show up to 5 proven hooks with their framework tags
- If not found: "No proven hooks saved for {brand} yet. You can add them with `/draft:add-proven-hook {brand}`."

Then, list hook template categories:
- Glob `content/hooks/templates/*.md`
- If files found: For each file, read the first 10 lines to get the category name and one-line description. Present as a numbered list (e.g., "1. Contrarian -- challenges conventional wisdom")
- If not found: "No hook templates found. You can still provide your own hook or ask me to generate one."

When the user selects a template category:
- Read the full template file
- Show the templates with their placeholders
- Ask which template to use (or offer to generate a variation)
- Once selected, ask for the topic to fill in placeholders

---

**Path 3: Generate hooks for a topic**

- Ask for the topic if not already known
- Read 2-3 hook template files that match the brand's typical tone (check platform preferences in profile)
- Generate 3-5 original hooks for the topic, each using a different template structure as creative inspiration (NOT literal fill-in-the-blank -- use the structure as a launchpad)
- Present hooks as a numbered list for selection
- User picks one, or says "more" for additional options

Selected hook becomes the opening of the draft.

## Step 4: Collect topic context

If the topic was already collected during hook selection, skip this step.

Otherwise, ask:

"What's the core message or topic for this post? Give me the key idea, a story, or the point you want to make -- as much or as little context as you have."

Accept whatever the user provides. This can range from a single sentence to multiple paragraphs of context. Do not ask for more unless the input is genuinely too vague to draft from (e.g., a single word with no context).

## Step 5: Draft content

Generate the full draft using the hook as the opening, the topic as the core message, and the brand's voice as the style guide.

### Voice and anti-template rules

The draft must sound like the user, not like a template or a generic AI. Follow these rules during drafting -- they are not a post-hoc polish step:

**1. Anchor to golden sentences.** Re-read the brand's golden sentences before drafting. Match their rhythm, vocabulary level, and attitude. If the golden sentences are casual, the draft is casual. If they use short punchy sentences, the draft uses short punchy sentences.

**2. Mirror writing samples.** If the brand has writing samples loaded from Step 2, match the style of those samples -- sentence length distribution, paragraph patterns, how they open sections, how they transition between ideas.

**3. Vary sentence structure.** Never start consecutive sentences the same way. Mix short sentences (under 8 words) with medium ones. Use fragments occasionally. One-sentence paragraphs are powerful -- use them for emphasis.

**4. Break the formula.** If you notice a predictable pattern forming (intro, 3 points, conclusion), break it. Add an unexpected aside, a question to the reader, a personal detail, or a sudden pivot.

**5. Avoid these AI-tell phrases.** Do not use any of the following:
- "In today's"
- "It's important to note"
- "Let's dive in"
- "Here's the thing"
- "At the end of the day"
- "Game-changer"
- "Landscape"
- "Leverage"
- "Unlock"
- "Navigate"
- "Delve"
- "Embark"
- "Crucial"
- "Pivotal"
- "Realm"
- "Tapestry"
- "Moreover"
- "Furthermore"
- "In conclusion"
- "Revolutionize"

**6. Write for one reader.** Address the ICP as "you" (singular), not "readers" or "professionals." Write like you're talking to ONE specific person from the ICP description.

**7. Specificity over abstraction.** Replace vague claims with specific examples, numbers, or stories. "We saw results" becomes "engagement jumped 3x in two weeks." "Many companies struggle" becomes "Last quarter, three of my clients hit the same wall."

### Body structure

Structure the body using a clear flow: open with the hook's promise, build tension or evidence in the middle, resolve with a takeaway or action. This naturally follows problem-solution or story-resolution patterns. Do not force a rigid formula -- let the content dictate the shape.

## Step 6: Format for platform

Format the draft for the target platform. Load ONLY the relevant guide:

- **LinkedIn:** Read [linkedin-guide.md](linkedin-guide.md) and apply its formatting rules. Verify the hook is under 210 characters and the total post is under 3,000 characters.
- **Newsletter:** Read [newsletter-guide.md](newsletter-guide.md) and apply its formatting rules. Generate a subject line. Verify word count is 600-1,200 words.

Do NOT load both guides. Only load the one matching the target platform.

## Step 7: Present and iterate

Present the draft to the user with:

**1. The formatted draft** -- ready to copy-paste

**2. Platform metrics:**
- LinkedIn: character count, hook character count (with note if over 210)
- Newsletter: word count, subject line

**3. Ask for feedback:**
"How does this look? I can revise the hook, adjust the tone, expand a section, tighten the language, or make any other changes."

Iterate based on feedback. Each revision should re-apply the voice and anti-template rules from Step 5.

**When the user approves, suggest next steps:**
- "Save this as a writing sample: `/draft:add-sample {brand}`"
- "Write another post: `/draft:write {brand} {platform}`"
- "Critique and improve: `/draft:edit {brand}`"
- "Would you like me to save this draft to a file?"

**If the user wants to save the draft:**
- Write to `content/brands/{name}/drafts/{slug}.md` (create the `drafts/` directory if needed)
- Use the topic to generate the slug (lowercase, hyphens, no special characters, max 50 characters)
- Include frontmatter:

```yaml
---
brand: {name}
platform: {platform}
date: {YYYY-MM-DD}
topic: {topic}
status: draft
---
```

- Body is the final draft text
