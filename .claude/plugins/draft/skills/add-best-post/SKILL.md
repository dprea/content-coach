---
name: add-best-post
description: "Add a best-performing post with annotations to a brand's content library. Use when the user wants to save a top-performing post with notes on why it worked."
argument-hint: "[brand]"
allowed-tools: [Read, Write, Glob, Grep]
---

# Add Best-Performing Post

Save a best-performing post with annotations to a brand's content library for quality benchmarking.

## Step 1: Resolve brand

If `$ARGUMENTS[0]` is provided, use it as the brand name.

If no argument provided:
- Use Glob: `content/brands/*/profile.md` to discover available brands
- List them and ask the user which brand this post belongs to

Verify the brand exists:
- Check that `content/brands/{name}/profile.md` exists via Glob
- If not found, tell the user and suggest `/draft:new-brand` or `/draft:list-brands`

## Step 2: Collect the content

Ask the user to paste the full post text. Collect the content first, before metadata.

Say: "Paste the full text of your best-performing post below. I'll save it exactly as you provide it."

CRITICAL: Save the content EXACTLY as the user provides it. Do not modify, reformat, improve, or normalize the post text. This is a real performance artifact -- accuracy matters.

## Step 3: Collect metadata

After the user pastes the content, ask for:

1. **Platform** -- where was this published? (linkedin, twitter, newsletter, or other)
2. **Date** -- when was this published? (YYYY-MM-DD format preferred, but accept natural language and normalize. If unknown, use today's date.)
3. **Topic** -- brief topic descriptor (used for filename slug)
4. **Metrics note** -- why is this "best-performing"? Ask: "What made this post stand out? (e.g., '3x average engagement, 50+ comments', '200 newsletter replies', 'most-shared post of the quarter')"

## Step 4: Collect "Why It Worked" annotation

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

[TODO: Add annotation explaining what made this post perform well. Run `/draft:edit-brand` or manually edit this file to add your analysis.]
```

Warn: "Saving without annotation -- the best-post archive is most valuable when annotated. You can edit this file later to add your analysis."

## Step 5: Generate slug filename

Convert the topic string to a filename slug:
1. Convert to lowercase
2. Replace spaces with hyphens
3. Strip characters that are not lowercase letters, numbers, or hyphens
4. Truncate to 50 characters at the nearest word boundary (do not cut mid-word)

Check for duplicates:
- Use Glob: `content/brands/{name}/best-posts/{slug}.md`
- If a file with that slug already exists, append `-2` (or `-3`, `-4`, etc.) until unique

## Step 6: Write the file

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

## Step 7: Confirm save

After writing the file, display:
1. **File path:** The full path where the file was saved
2. **Frontmatter:** Show the YAML frontmatter that was written
3. **Annotation status:** "Annotated" or "TODO -- annotation pending"
4. **Word count:** Count the words in the post body (excluding the annotation)
5. **Next steps:**
   - "Add another best post: `/draft:add-best-post {brand}`"
   - "Add a writing sample: `/draft:add-sample {brand}`"
   - "See all brands: `/draft:list-brands`"
