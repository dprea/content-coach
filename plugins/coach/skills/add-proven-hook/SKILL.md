---
name: add-proven-hook
description: "Add a proven hook from your top-performing content to a brand's hook collection. Use when the user wants to save a hook that worked well, add a proven hook, or build their hook library."
argument-hint: "[brand]"
allowed-tools: [Read, Write, Edit, Glob, Grep]
---

# Add Proven Hook

Save a proven hook from your top-performing content to a brand's hook collection for future remix and reference.

## Step 1: Resolve brand

If `$ARGUMENTS[0]` is provided, use it as the brand name.

If no argument provided:
- Use Glob: `content/brands/*/profile.md` to discover available brands
- List them and ask the user which brand this hook belongs to

Verify the brand exists:
- Check that `content/brands/{name}/profile.md` exists via Glob
- If not found, tell the user and suggest `/coach:new-brand` or `/coach:list-brands`

## Step 2: Collect the hook text

Ask the user to provide the hook text -- this is the opening line(s) that grabbed attention in their top-performing content.

Say: "Paste the hook text from your top-performing post. This is the opening line(s) that grabbed your audience's attention."

Accept 1-3 lines of text. The hook may be a single sentence or a short opening sequence.

CRITICAL: Save the hook text EXACTLY as the user provides it. This is their authentic voice -- do not improve, rephrase, or normalize.

## Step 3: Collect source metadata

After the user provides the hook text, ask for:

1. **Source** -- where and when was this hook used? (e.g., "LinkedIn post, 2026-01-15 (3x avg engagement, 47 comments)" or "Newsletter, Q1 2026 (highest open rate)")
   Accept natural language. Include platform, approximate date, and any performance metrics they have.

2. **Why it worked** -- what made this hook grab attention? Guide with prompts:
   - "Why do you think this hook worked? (e.g., challenged a belief, created curiosity, told a story, named a specific pain)"
   Accept a brief explanation (1-3 sentences). If the user skips, save with: "[TODO: Add annotation -- what made this hook work?]"

## Step 4: Auto-detect framework category

Automatically suggest which hook framework category this hook belongs to by comparing it against the template library.

Strategy:
- Glob hook templates from two locations (merge -- user file wins on same filename):
  1. Plugin-bundled: Glob `../../content/hooks/templates/*.md` relative to this skill's directory (use the Base Path to construct the absolute path)
  2. User extensions: Glob `content/hooks/templates/*.md` in the user's working directory
- Read the H1 heading and introductory paragraph from each template file (first ~10 lines)
- Compare the user's hook text against the category descriptions
- Suggest the best-fit category (e.g., "This looks like a **contrarian** hook -- it challenges a common belief. Sound right?")

Present the suggestion and let the user confirm or choose a different category. Show the available categories if they want to override.

Valid categories are the filenames (without .md) from both `../../content/hooks/templates/` (relative to this skill's directory, resolved via Base Path) and `content/hooks/templates/` (user's working directory). Current categories include: contrarian, curiosity-gap, story, pain-point, social-proof, value-promise, question. New categories may be added as template files -- always discover dynamically via dual-search Glob.

If the hook fits multiple categories, pick the PRIMARY trigger and note the secondary in the annotation.

## Step 5: Check for existing collection and near-duplicates

Check if a proven hooks collection file already exists:
- Use Glob: `content/brands/{name}/proven-hooks/hooks.md`

If the file exists:
- Read it to check for near-duplicate hooks (use Grep to search for key phrases from the new hook)
- If the user's hook is very similar to an existing one, flag it: "This looks similar to an existing hook: '{existing hook text}'. Still want to add it?"
- Count existing H2 headings to determine the current hook count

If the file does NOT exist:
- It will be created in Step 6 using the Write tool

## Step 6: Save the proven hook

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

**Source:** {source metadata from Step 3}
**Framework:** {framework category from Step 4}
**Why it worked:** {annotation from Step 3, or the TODO placeholder}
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

**Source:** {source metadata from Step 3}
**Framework:** {framework category from Step 4}
**Why it worked:** {annotation from Step 3, or the TODO placeholder}
```

The descriptive title should be a short phrase derived from the hook text (e.g., "Stop measuring developer productivity" from the hook "Stop measuring developer productivity by lines of code.").

## Step 7: Confirm save

After saving, display:
1. **File path:** The full path where the hook was saved
2. **Hook text:** The saved hook in blockquote format
3. **Framework:** The assigned category
4. **Annotation status:** "Annotated" or "TODO -- annotation pending"
5. **Hook count:** Total number of proven hooks for this brand (count H2 headings in the collection file)
6. **Next steps:**
   - "Add another hook: `/coach:add-proven-hook {brand}`"
   - "Add a best-performing post: `/coach:add-best-post {brand}`"
   - "Browse hook templates: `/coach:hook {brand}`"
   - "See all brands: `/coach:list-brands`"
