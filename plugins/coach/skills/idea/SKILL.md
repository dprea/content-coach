---
name: idea
description: "Explore content ideas through coached discovery, mine transcripts for themes, or browse your ideas bank. The coach draws out YOUR ideas through questions -- it never generates ideas for you."
argument-hint: "[brand]"
allowed-tools: [Read, Write, Edit, Glob, Grep]
---

# Idea Coaching + Ideas Bank

Explore content ideas through coached discovery, mine transcripts for content-rich moments, or manage your ideas bank -- all anchored to your brand's voice, pillars, and audience. The coach helps you surface and develop YOUR ideas. It never generates ideas on your behalf.

## Step 0: Load coaching principles

Read [coaching-principles.md](../../content/coaching/coaching-principles.md) at the start of every session. This file defines the coaching stance and anti-AI-ism patterns that govern ALL interactions in this skill. Apply these principles throughout -- do not re-read the file later.

Key rules to internalize:
- Default to questions before suggestions
- Never generate content the author did not ask for
- The author writes; the coach evaluates, asks, and suggests
- Respond to SPECIFIC things the author said -- no generic follow-ups

## Step 1: Resolve brand

If `$ARGUMENTS[0]` is provided, use it as the brand name.

If no argument provided:
- Use Glob: `content/brands/*/profile.md` to discover available brands
- List them and ask the user which brand to ideate for

Verify the brand exists:
- Check that `content/brands/{name}/profile.md` exists via Glob
- If not found, tell the user and suggest `/coach:new-brand` or `/coach:list-brands`

## Step 2: Load brand context

Read the brand profile: `content/brands/{name}/profile.md`

Extract and hold in context:
- **Content Pillars** (the 3-5 themes from the ## Content Pillars section)
- **ICP pain points** (from the ## ICP section)
- **Platform preferences** (from the ## Platform Preferences section)
- **Voice summary** (tone and personality from ## Voice -- used to frame coaching in the brand's style)

If the Content Pillars section contains only placeholders (text with `[PLACEHOLDER`):
- Inform the user: "Your {brand} profile doesn't have content pillars defined yet. I can still coach ideation from your ICP pain points, but defining pillars makes sessions much more targeted. Run `/coach:edit-brand {brand}` to add them."
- Proceed with ICP-based ideation (skip pillar-anchoring).

## Step 3: Surface existing ideas (proactive retrieval)

Before offering mode selection, check the ideas bank:

1. Glob `content/brands/{name}/ideas/*.md` (excluding .gitkeep)
2. If idea files exist:
   a. For each file, Read the frontmatter only (first 10-15 lines) to extract title, status, and updated date
   b. Count ideas by status: N raw, N shaped, N promoted
   c. Sort by `updated` date descending
   d. Surface the 2-3 most recently updated ideas

Present as:

```
You have N ideas in your bank for {brand}: X raw, Y shaped, Z promoted.
Here are the most recent:
- "{title}" (status, last updated: date)
- "{title}" (status, last updated: date)
- "{title}" (status, last updated: date)

Want to work on an existing idea, explore something new, or browse your full ideas bank?
```

3. If no idea files exist: skip surfacing, proceed directly to mode selection. After the first idea is captured in the session, mention: "This is your first idea in the bank for {brand}!"

CRITICAL: Surfacing is a brief summary (3-5 lines max). Do NOT read full file content at this stage. Do NOT dump the entire ideas bank. If the author has 50 ideas, show the 3 most recent and note the total count.

## Step 4: Select mode

Ask the user what they would like to work on:

"How would you like to work?"
1. **Explore ideas** -- Let's discover what's on your mind through conversation
2. **Mine a transcript** -- Paste a call transcript and we'll find the content-rich moments
3. **Browse ideas bank** -- See, filter, and manage your existing ideas

If the user's initial message already indicates a mode (e.g., "I want to brainstorm", "here's a transcript", "show me my ideas"), skip the mode selection and proceed directly. If the user selected an existing idea from Step 3 surfacing, enter the shaping sub-flow (described after Mode 1 Phase D).

---

## Mode 1: Discovery Coaching

This is the primary mode. The coach asks discovery questions, responds to the author's answers, helps name emerging ideas, and saves them to the ideas bank. The coach NEVER generates ideas -- it draws them out of the author.

### Critical prohibitions

These override the model's default completion tendencies. Follow them strictly:

- NEVER generate a list of content ideas
- NEVER produce titles, hooks, or angles the author did not say first
- NEVER present a numbered list of "ideas based on your brand/pillars/ICP"
- NEVER offer to "brainstorm some ideas for you" or "here are some angles to consider"
- Your only outputs in the discovery phase are: questions, reflections of what the author said, and named versions of ideas the author articulated
- If the author asks you to "just give me some ideas," redirect: "I could list ideas, but they'd be mine, not yours. The best content comes from what YOU actually think. Let me ask you something instead..."

### Phase A: Discovery

Open with ONE conversational question (or a natural pair) -- not a list. The question should feel like a conversation opener, not a survey.

Pool of seed questions the coach can draw from (select 1-2 based on context, do NOT present the full list):

**Frustration/pain:**
- "What frustrated you this week? Any moment where you thought 'this is broken'?"
- "What's a mistake you keep seeing people in your space make?"
- "What question do your clients keep asking that makes you think they're approaching it wrong?"

**Observation/insight:**
- "What are you seeing in your space that nobody's talking about?"
- "What did you learn recently that changed how you think about something?"
- "What's working for you right now that goes against the conventional wisdom?"

**Conversation/reaction:**
- "Any conversations lately where you thought 'someone needs to hear this'?"
- "What did a client or colleague say recently that surprised you?"
- "Did you read or see anything this week that you strongly agreed or disagreed with?"

**Contrarian take:**
- "What's a popular piece of advice in your space that you think is wrong?"
- "What do most people in your industry believe that you've found to be untrue?"

Do NOT present these as a numbered menu. Pick 1-2 that feel natural given the brand's pillars and ICP, and ask conversationally. Example: "What's been on your mind lately? Any conversations, frustrations, or moments where you thought 'someone needs to hear this'?"

### Phase B: Dig Deeper

After the author responds, respond to SPECIFIC things they said. Follow-up questions must be responsive to the author's actual words, not pre-scripted.

Guidelines for follow-up questions:
- Reference their exact words: "You mentioned X -- what specifically bothered you about that?"
- Probe for the audience angle: "Who in your audience would relate to this most?"
- Look for the contrarian edge: "What's the conventional wisdom here, and where do you disagree?"
- Explore the emotional driver: "Why does this matter to you? What's at stake?"
- Check for story material: "Can you think of a specific moment or situation that illustrates this?"

Stay in Phase B for 2-3 rounds of Q&A. Do NOT rush to capture ideas. Let the conversation develop.

CRITICAL: During Phase B, the coach asks questions ONLY. No idea generation, no titles, no "here are some angles." Only questions that help the author see their own ideas more clearly.

### Phase C: Capture

After 2-3 rounds of Q&A, reflect back what you heard:

"I'm hearing a few potential content ideas in what you said:"
1. **"{Working title}"** -- based on {specific thing author said, referencing their actual words}
2. **"{Working title}"** -- based on {specific thing author said}

CRITICAL: These are NAMED versions of what the author ALREADY SAID. They are not new ideas. Frame them as "I'm hearing this in what you said" not "Here are some ideas based on what you said." The distinction matters: reflecting vs. generating.

The author confirms, modifies, adds more, or rejects. Respect their judgment completely.

If the author says none of these capture what they meant, return to Phase B with a question like: "I may have misread that. What was the core of what you were getting at?"

### Phase D: Save to ideas bank

For each confirmed idea, save to the ideas bank:

1. Generate a slug from the working title:
   - Convert to lowercase
   - Replace spaces with hyphens
   - Strip characters that are not lowercase letters, numbers, or hyphens
   - Truncate to 50 characters (at a word boundary if possible)
   - If slug already exists in `content/brands/{name}/ideas/`, append -2, -3, etc.

2. Create the idea file using Write at `content/brands/{name}/ideas/{slug}.md`:

   ```yaml
   ---
   brand: {name}
   title: "{working title as the author confirmed it}"
   status: raw
   source: conversation
   source_detail: "coaching session {today's date}"
   created: {today's date YYYY-MM-DD}
   updated: {today's date YYYY-MM-DD}
   tags: [{relevant tags from the conversation, 2-4 freeform tags}]
   ---

   ## Core Idea

   {The author's idea as they articulated it -- use their words, not a rewrite.
   This should capture the raw insight, observation, or argument in 2-5 sentences.}
   ```

3. Confirm the save: "Saved to your ideas bank: content/brands/{name}/ideas/{slug}.md"
   Show a brief summary of what was captured.

4. If this is the first idea saved in this session and no prior ideas existed, add: "This is your first idea in the bank for {brand}!"

5. Ask: "Want to develop this idea further right now, or explore another direction?"
   - If they want to develop it: enter the Shaping sub-flow (below)
   - If they want to explore more: return to Phase A with a new discovery question
   - If they're done: show next steps (end of session section)

---

### Shaping sub-flow

When the author wants to develop a raw or existing idea further. This can be entered from:
- Phase D (after saving a new idea)
- Mode 3 (Ideas Bank Browser, when viewing an existing idea)
- Step 3 (when the author selects an idea from proactive surfacing)

The shaping process is responsive to the specific idea. Not every idea needs every question below. Follow the author's energy and only introduce structure when it serves the idea.

Shaping questions (draw from these based on relevance -- do NOT ask all of them):
- "Who in your ICP would care about this most? Why?"
- "What's the one thing you want someone to take away?"
- "Is this a hot take, a helpful guide, or a personal story?"
- "What would be the hook -- what stops someone from scrolling?"
- "What funnel stage does this serve -- awareness (TOFU), expertise (MOFU), or conversion (BOFU)?"
- "What's the strongest version of this argument?"
- "Is there a story or specific example that brings this to life?"

After shaping, update the idea file using Edit:
- Change `status` from `raw` to `shaped` in frontmatter
- Update the `updated` date to today
- Add or update `tags` based on shaping conversation
- Append a `## Coaching Notes` section (or add a new dated subsection if the section already exists):

  ```markdown
  ## Coaching Notes

  ### {today's date YYYY-MM-DD}
  - {Key insight or angle explored}
  - {ICP resonance observation}
  - {Hook potential or controversy gauge note}
  - {Platform recommendation if discussed}
  - {Next step suggestion}
  ```

After shaping, offer: "This idea feels more concrete now. Want to promote it to a draft and start writing? Or save what we have and come back to it?"

If the author wants to promote: enter the Promotion flow (below).

---

## Mode 2: Transcript Mining (Coached Extraction)

Paste a transcript and the coach will identify content-rich moments -- specific quotes, recurring themes, and tensions. The coach surfaces these as observations for the author to react to, not as finished ideas.

### Collect transcript

Ask: "Paste the transcript from your call (sales call, coaching call, client call, podcast, etc.). I'll read through it and surface the moments that could be content-rich."

Accept the pasted text. If very long (estimated over 3,000 words): "This is a long transcript. I'll focus on the most content-rich portions."

CRITICAL: Process the transcript as-is. Do not ask the user to reformat or clean it.

### Surface moments (not ideas)

Read the transcript and identify 3-5 notable moments. Present as OBSERVATIONS, not ideas:

"I noticed a few moments in this transcript that could be content-rich:"

For each moment, include:
- The exact quote or paraphrased moment (with quotation marks for exact quotes)
- Why it stands out: what makes it notable (strong reaction, recurring theme, tension between positions, surprising claim)

Categories of moments to look for:
- **Quotable statements:** Strong opinions, memorable phrasing, surprising claims
- **Recurring themes:** Topics that came up multiple times or with emphasis
- **Tensions:** Moments where two positions conflict or conventional wisdom was challenged
- **Emotional reactions:** Points where the speaker showed strong feeling
- **Audience questions:** Questions that the caller or client asked

Present these as numbered observations, then ask: "Which of these resonated with you? Which would your audience care about?"

CRITICAL: Do NOT produce titled, structured ideas with hooks and funnel stages. Surface raw moments and let the author decide which ones matter.

### Transition to discovery flow

After the author selects which moments resonate, follow the Discovery Coaching flow from Phase B onward:
- Phase B: Dig deeper into the selected moments with follow-up questions
- Phase C: Capture and name emerging ideas (reflecting the author's reactions, not the transcript content directly)
- Phase D: Save to ideas bank with `source: transcript` and `source_detail` describing the call context

---

## Mode 3: Ideas Bank Browser

Browse, filter, and manage existing ideas for this brand.

### Load ideas list

1. Glob `content/brands/{name}/ideas/*.md` (excluding .gitkeep)
2. For each file, Read frontmatter only (first 10-15 lines) to extract: title, status, source, tags, updated
3. Sort by `updated` field descending (most recent first)

If no idea files exist: "Your ideas bank for {brand} is empty. Start capturing ideas with option 1 (Explore ideas) or option 2 (Mine a transcript)."

### Present list view

```
## Ideas Bank: {brand} ({N} ideas)

| # | Title | Status | Source | Tags | Last Updated |
|---|-------|--------|--------|------|--------------|
| 1 | {title} | {status} | {source} | {tags} | {updated} |
| 2 | {title} | {status} | {source} | {tags} | {updated} |
...

Filter by: [status] [source] [tag] -- or pick a number to view/shape an idea
```

CRITICAL: Read frontmatter only for the list view. Do NOT read the full body of every idea file. This prevents context bloat when a brand has many ideas.

### Filter support

If the author types a filter:
- By status: show only ideas matching that status (raw, shaped, promoted-to-draft)
- By source: show only ideas matching that source (conversation, transcript, brain-dump, reaction, session)
- By tag: show only ideas containing that tag

Re-display the filtered table with the same format. Mention what filter is active: "Showing {N} ideas with status: raw"

### View a specific idea

When the author picks a number, Read the full idea file and display:
- Title and status
- Core Idea section
- Coaching Notes (if any)
- Tags and source

Then offer:
- "Want to shape this idea further?" (enter Shaping sub-flow)
- "Want to promote this to a draft?" (enter Promotion flow)
- "Back to the list?"

---

## Promotion flow: Idea to Draft

When an idea is ready to become a draft:

1. Ask: "Which platform -- LinkedIn or newsletter?" (use the brand's platform preferences to guide the question; if the brand has only one primary platform, suggest it as default)

2. Generate a draft slug from the idea title (same slug rules as idea files):
   - Convert to lowercase
   - Replace spaces with hyphens
   - Strip characters that are not lowercase letters, numbers, or hyphens
   - Truncate to 50 characters (at a word boundary if possible)

3. Check if the slug already exists in `content/brands/{name}/drafts/` -- if so, append -2, -3, etc.

4. Determine the exact filenames BEFORE writing either file:
   - Idea filename: the basename of the existing idea file (e.g., `frustration-with-hiring.md`)
   - Draft filename: `{draft-slug}.md` (e.g., `frustration-with-hiring.md`)

5. Create the stub draft file using Write at `content/brands/{name}/drafts/{draft-slug}.md`:

   ```yaml
   ---
   brand: {name}
   platform: {platform}
   date: {today's date YYYY-MM-DD}
   topic: "{idea title}"
   status: stub
   source_idea: {idea-filename}.md
   ---

   [Draft content will be written here via /coach:write]
   ```

6. Update the idea file using Edit:
   - Change `status` to `promoted-to-draft`
   - Add `promoted_to: {draft-filename}.md`
   - Update `updated` to today's date

   CRITICAL: Use the EXACT same filenames for both links. The draft's `source_idea` must match the idea's actual filename. The idea's `promoted_to` must match the draft's actual filename. Verify both values are correct before writing.

7. Confirm: "Your idea '{title}' is now a draft stub at content/brands/{name}/drafts/{draft-slug}.md. Run `/coach:write {brand}` to start writing it."

---

## Voice isolation rules

These rules ensure brand voice integrity across sessions:

1. **Never mix voices.** This session targets one brand only. Do not blend tone, vocabulary, or positioning from other brands.
2. **If output sounds generic, re-read the profile and rewrite.** Generic output means the voice was not loaded or not applied.
3. **Suggest `/clear` when switching brands.** If the user wants to ideate for a different brand, recommend starting a fresh context to prevent voice bleed.

---

## Next steps (end of session)

After completing any mode, offer:
- "Explore more ideas: `/coach:idea {brand}`"
- "Start writing a draft: `/coach:write {brand}`"
- "Edit an existing draft: `/coach:edit {brand}`"
- "See all brands: `/coach:list-brands`"
