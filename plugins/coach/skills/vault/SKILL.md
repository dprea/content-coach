---
name: coach:vault
description: "Content library hub: add writing samples, best-performing posts, or proven hooks to a brand's collection. Use when the user wants to save content for voice calibration, quality benchmarking, or hook reference."
argument-hint: "[brand]"
allowed-tools: [Read, Write, Edit, Glob, Grep]
---

# Content Vault

Add writing samples, best-performing posts, or proven hooks to a brand's content library -- all from one skill. This replaces the separate add-sample, add-best-post, and add-proven-hook skills.

## Step 1: Resolve brand

If `$ARGUMENTS[0]` is provided, use it as the brand name.

If no argument provided:
- Use Glob: `content/brands/*/profile.md` to discover available brands
- List them and ask the user which brand this content belongs to

Verify the brand exists:
- Check that `content/brands/{name}/profile.md` exists via Glob
- If not found, tell the user and suggest `/coach:brands`

## Step 2: Show library summary

Count content files for this brand using Glob:
- Samples: `content/brands/{name}/samples/*.md` (exclude .gitkeep)
- Best posts: `content/brands/{name}/best-posts/*.md` (exclude .gitkeep)
- Proven hooks: `content/brands/{name}/proven-hooks/*.md` (exclude .gitkeep)

For proven hooks, if `hooks.md` exists, count H2 headings to get the individual hook count.

Present:
```
Content library for {brand}: {N} writing samples, {N} best posts, {N} proven hooks.

What would you like to add?
1. Writing sample -- a voice reference for calibration
2. Best-performing post -- a top post with annotations on why it worked
3. Proven hook -- a hook from your top content for future remix
```

If the user's initial message already indicates what they want to add (e.g., "I want to add a sample", "save this hook"), skip the menu and proceed directly to the matching workflow.

---

## Workflow A: Writing Sample

### A1: Collect the content

Say: "Paste the full text of the writing sample below. I'll save it exactly as you provide it."

CRITICAL: Save the content EXACTLY as the user provides it. Do not modify, reformat, improve, or normalize the post text. The purpose of writing samples is to capture the user's authentic voice, including any informal language, formatting quirks, or stylistic choices.

### A2: Collect metadata

After the user pastes the content, ask for:

1. **Platform** -- where was this published? (linkedin, twitter, newsletter, or other)
2. **Date** -- when was this published? (YYYY-MM-DD format preferred, but accept natural language like "January 2026" or "last week" and normalize to YYYY-MM-DD. If unknown, use today's date.)
3. **Topic** -- brief topic descriptor (e.g., "developer productivity metrics", "hiring senior engineers"). This will be used for the filename slug.

### A3: Generate slug filename

Convert the topic string to a filename slug:
1. Convert to lowercase
2. Replace spaces with hyphens
3. Strip characters that are not lowercase letters, numbers, or hyphens
4. Truncate to 50 characters at the nearest word boundary (do not cut mid-word)

Check for duplicates:
- Use Glob: `content/brands/{name}/samples/{slug}.md`
- If a file with that slug already exists, append `-2` (or `-3`, `-4`, etc.) until unique

### A4: Write the file

Use the Write tool to create `content/brands/{name}/samples/{slug}.md` with:

```markdown
---
brand: {brand-name}
platform: {platform}
date: {YYYY-MM-DD}
topic: {topic as provided by user}
---

{exact content as pasted by user, unmodified}
```

The frontmatter follows the Writing Sample Schema from the manifest. The body is the raw post text with no modifications.

### A5: Confirm save

After writing the file, display:
1. **File path:** The full path where the file was saved
2. **Frontmatter:** Show the YAML frontmatter that was written
3. **Word count:** Count the words in the post body

Jump to **Step 3: Offer to continue**.

---

## Workflow B: Best-Performing Post

### B1: Collect the content

Say: "Paste the full text of your best-performing post below. I'll save it exactly as you provide it."

CRITICAL: Save the content EXACTLY as the user provides it. Do not modify, reformat, improve, or normalize the post text. This is a real performance artifact -- accuracy matters.

### B2: Collect metadata

After the user pastes the content, ask for:

1. **Platform** -- where was this published? (linkedin, twitter, newsletter, or other)
2. **Date** -- when was this published? (YYYY-MM-DD format preferred, but accept natural language and normalize. If unknown, use today's date.)
3. **Topic** -- brief topic descriptor (used for filename slug)
4. **Metrics note** -- why is this "best-performing"? Ask: "What made this post stand out? (e.g., '3x average engagement, 50+ comments', '200 newsletter replies', 'most-shared post of the quarter')"

### B3: Collect "Why It Worked" annotation

This is the key differentiator from regular writing samples. Prompt the user to reflect on what made this post successful.

Say: "Let's annotate why this post performed well. This helps future writing sessions learn from your wins."

Guide with specific questions:
- **Hook:** "What was the hook strategy? (e.g., contrarian take, surprising stat, story opening)"
- **Structure:** "What structural choices contributed? (e.g., numbered list, short paragraphs, storytelling arc)"
- **Topic resonance:** "Why did this topic hit? (e.g., challenged common belief, addressed acute pain point, timely relevance)"
- **CTA:** "How did the call-to-action drive engagement? (e.g., specific question, poll, controversial stance)"
- **Timing/context:** "Any timing or contextual factors? (e.g., posted during industry event, followed trending topic)"

The user does NOT need to answer all questions. Build the annotation from whatever they provide. Format as a bulleted list with bold category labels.

If the user says they'll annotate later or skips this step: Save with a placeholder annotation:
```markdown
## Why It Worked

[TODO: Add annotation explaining what made this post perform well. Edit this file to add your analysis.]
```

Warn: "Saving without annotation -- the best-post archive is most valuable when annotated. You can edit this file later to add your analysis."

### B4: Generate slug filename

Convert the topic string to a filename slug (same rules as A3).

Check for duplicates:
- Use Glob: `content/brands/{name}/best-posts/{slug}.md`
- If a file with that slug already exists, append `-2` (or `-3`, `-4`, etc.) until unique

### B5: Write the file

Use the Write tool to create `content/brands/{name}/best-posts/{slug}.md` with:

```markdown
---
brand: {brand-name}
platform: {platform}
date: {YYYY-MM-DD}
topic: {topic as provided by user}
metrics_note: "{metrics note as provided by user}"
---

## Why It Worked

{annotation content -- bulleted list with bold category labels, OR the TODO placeholder}

---

{exact post content as pasted by user, unmodified}
```

The frontmatter follows the Best-Performing Post Schema from the manifest. The "Why It Worked" section comes BEFORE the post text, separated by a horizontal rule.

### B6: Confirm save

After writing the file, display:
1. **File path:** The full path where the file was saved
2. **Frontmatter:** Show the YAML frontmatter that was written
3. **Annotation status:** "Annotated" or "TODO -- annotation pending"
4. **Word count:** Count the words in the post body (excluding the annotation)

Jump to **Step 3: Offer to continue**.

---

## Workflow C: Proven Hook

### C1: Collect the hook text

Ask the user to provide the hook text -- the opening line(s) that grabbed attention in their top-performing content.

Say: "Paste the hook text from your top-performing post. This is the opening line(s) that grabbed your audience's attention."

Accept 1-3 lines of text. The hook may be a single sentence or a short opening sequence.

CRITICAL: Save the hook text EXACTLY as the user provides it. This is their authentic voice -- do not improve, rephrase, or normalize.

### C2: Collect source metadata

After the user provides the hook text, ask for:

1. **Source** -- where and when was this hook used? (e.g., "LinkedIn post, 2026-01-15 (3x avg engagement, 47 comments)" or "Newsletter, Q1 2026 (highest open rate)")
   Accept natural language. Include platform, approximate date, and any performance metrics they have.

2. **Why it worked** -- what made this hook grab attention? Guide with prompts:
   - "Why do you think this hook worked? (e.g., challenged a belief, created curiosity, told a story, named a specific pain)"
   Accept a brief explanation (1-3 sentences). If the user skips, save with: "[TODO: Add annotation -- what made this hook work?]"

### C3: Auto-detect framework category

Automatically suggest which hook framework category this hook belongs to by comparing it against the template library.

Strategy:
- Glob hook templates from two locations (merge -- user file wins on same filename):
  1. Plugin-bundled: Glob `../../content/hooks/templates/*.md` relative to this skill's directory (use the Base Path to construct the absolute path)
  2. User extensions: Glob `content/hooks/templates/*.md` in the user's working directory
- Read the H1 heading and introductory paragraph from each template file (first ~10 lines)
- Compare the user's hook text against the category descriptions
- Suggest the best-fit category (e.g., "This looks like a **contrarian** hook -- it challenges a common belief. Sound right?")

Present the suggestion and let the user confirm or choose a different category. Show the available categories if they want to override.

Valid categories are the filenames (without .md) from both template directories. Categories are always discovered dynamically via dual-search Glob -- never hardcoded.

If the hook fits multiple categories, pick the PRIMARY trigger and note the secondary in the annotation.

### C4: Check for existing collection and near-duplicates

Check if a proven hooks collection file already exists:
- Use Glob: `content/brands/{name}/proven-hooks/hooks.md`

If the file exists:
- Read it to check for near-duplicate hooks (use Grep to search for key phrases from the new hook)
- If the user's hook is very similar to an existing one, flag it: "This looks similar to an existing hook: '{existing hook text}'. Still want to add it?"
- Count existing H2 headings to determine the current hook count

If the file does NOT exist:
- It will be created in Step C5 using the Write tool

### C5: Save the proven hook

**If creating a new collection file (no existing hooks.md):**

Use the Write tool to create `content/brands/{name}/proven-hooks/hooks.md` with:

```markdown
---
brand: {brand-name}
---

# Proven Hooks: {Brand Name (title case)}

Hooks extracted from the {brand-name} brand's top-performing content. Each hook
includes the original text, source context, and analysis of why it worked.

Use these as inspiration for new content. Remix the patterns but adapt to the
current topic and audience context.

## {descriptive title derived from hook text}

**Hook text:**
> {exact hook text as provided by user}

**Source:** {source metadata from Step C2}
**Framework:** {framework category from Step C3}
**Why it worked:** {annotation from Step C2, or the TODO placeholder}
```

**If appending to an existing collection file:**

Use the Edit tool to append after the last hook entry. Strategy:
- Read the file to find the last "**Why it worked:**" line and its content
- Use Edit to replace that last annotation line with itself plus the new hook entry appended after it

The new hook entry format:

```markdown

## {descriptive title derived from hook text}

**Hook text:**
> {exact hook text as provided by user}

**Source:** {source metadata from Step C2}
**Framework:** {framework category from Step C3}
**Why it worked:** {annotation from Step C2, or the TODO placeholder}
```

The descriptive title should be a short phrase derived from the hook text (e.g., "Stop measuring developer productivity" from the hook "Stop measuring developer productivity by lines of code.").

### C6: Confirm save

After saving, display:
1. **File path:** The full path where the hook was saved
2. **Hook text:** The saved hook in blockquote format
3. **Framework:** The assigned category
4. **Annotation status:** "Annotated" or "TODO -- annotation pending"
5. **Hook count:** Total number of proven hooks for this brand (count H2 headings in the collection file)

Jump to **Step 3: Offer to continue**.

---

## Step 3: Offer to continue

After completing any workflow, ask:

"Add another? Writing sample, best-performing post, or proven hook -- or are you done for now?"

If the user wants to add more, return to the selected workflow. Brand is already resolved, so skip Step 1.

If the user is done, suggest next steps:
- "Start writing: `/coach:write {brand}`"
- "Manage brands: `/coach:brands`"
