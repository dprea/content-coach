---
name: add-sample
description: "Add a writing sample to a brand's content library for voice calibration. Use when the user wants to save an example post, article, or newsletter as a voice reference."
argument-hint: "[brand]"
allowed-tools: [Read, Write, Glob, Grep]
---

# Add Writing Sample

Save a writing sample to a brand's content library for voice calibration.

## Step 1: Resolve brand

If `$ARGUMENTS[0]` is provided, use it as the brand name.

If no argument provided:
- Use Glob: `content/brands/*/profile.md` to discover available brands
- List them and ask the user which brand this sample belongs to

Verify the brand exists:
- Check that `content/brands/{name}/profile.md` exists via Glob
- If not found, tell the user and suggest `/draft:new-brand` or `/draft:list-brands`

## Step 2: Collect the content

Ask the user to paste the full post text. This is the most important part -- collect it first, before metadata.

Say: "Paste the full text of the writing sample below. I'll save it exactly as you provide it."

CRITICAL: Save the content EXACTLY as the user provides it. Do not modify, reformat, improve, or normalize the post text. The purpose of writing samples is to capture the user's authentic voice, including any informal language, formatting quirks, or stylistic choices.

## Step 3: Collect metadata

After the user pastes the content, ask for:

1. **Platform** -- where was this published? (linkedin, twitter, newsletter, or other)
2. **Date** -- when was this published? (YYYY-MM-DD format preferred, but accept natural language like "January 2026" or "last week" and normalize to YYYY-MM-DD. If unknown, use today's date.)
3. **Topic** -- brief topic descriptor (e.g., "developer productivity metrics", "hiring senior engineers"). This will be used for the filename slug.

## Step 4: Generate slug filename

Convert the topic string to a filename slug:
1. Convert to lowercase
2. Replace spaces with hyphens
3. Strip characters that are not lowercase letters, numbers, or hyphens
4. Truncate to 50 characters at the nearest word boundary (do not cut mid-word)

Check for duplicates:
- Use Glob: `content/brands/{name}/samples/{slug}.md`
- If a file with that slug already exists, append `-2` (or `-3`, `-4`, etc.) until unique

## Step 5: Write the file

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

## Step 6: Confirm save

After writing the file, display:
1. **File path:** The full path where the file was saved
2. **Frontmatter:** Show the YAML frontmatter that was written
3. **Word count:** Count the words in the post body
4. **Next steps:**
   - "Add another sample: `/draft:add-sample {brand}`"
   - "Add a best-performing post: `/draft:add-best-post {brand}`"
   - "See all brands: `/draft:list-brands`"
