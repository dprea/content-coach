---
name: edit-brand
description: "Edit an existing brand's profile. Use when the user wants to update voice, golden sentences, ICP, or platform preferences for a brand."
argument-hint: "[brand-name]"
allowed-tools: [Read, Edit, Glob, Grep]
---

# Edit Brand Profile

Interactively edit an existing brand's profile one section at a time.

## Step 1: Resolve brand

If `$ARGUMENTS[0]` is provided, use it as the brand name.

If no argument provided:
- Use Glob: `content/brands/*/profile.md` to discover available brands
- List them and ask the user which brand to edit

Verify the brand exists:
- Check that `content/brands/{name}/profile.md` exists
- If not found, tell the user and suggest /draft:new-brand or /draft:list-brands

## Step 2: Load current profile

Read `content/brands/{name}/profile.md` in full.

## Step 3: Present section menu

Show the user the profile's editable sections with their current status:

1. **Voice** (Tone, Personality, Dos, Don'ts) -- [filled / has N placeholders]
2. **Golden Sentences** -- [filled / has N placeholders]
3. **ICP** (Role, Pain Points, Goals, Awareness Level) -- [filled / has N placeholders]
4. **Platform Preferences** -- [filled / has N placeholders]
5. **Frontmatter** (tagline, platforms) -- [current tagline shown]

For each section, count `[PLACEHOLDER:` occurrences within that section to determine status. Section boundaries are defined by `##` headings -- count placeholders from one `##` heading to the next.

Ask: "Which section would you like to edit? (Enter number or section name)"

## Step 4: Edit the chosen section

Show the current content of the selected section (everything from its `##` heading to the next `##` heading).

For sections with [PLACEHOLDER: ...] markers, highlight what needs to be filled in.

Ask the user to provide the new content. Guide them conversationally:

**For Voice:** Ask about tone adjectives, personality description, then dos and don'ts one at a time.
**For Golden Sentences:** Ask for 3-5 example sentences that capture the brand voice. Explain these are used as voice anchors when generating content.
**For ICP:** Ask about target role, their pain points, their goals, and awareness level.
**For Platform Preferences:** For each platform in the profile, ask about post style, typical length, and content themes.
**For Frontmatter:** Ask what to change (tagline, add/remove platforms).

## Step 5: Apply the edit

Use the Edit tool to replace ONLY the section being edited in profile.md.

Strategy: Identify the section boundaries:
- Start: The `##` heading for the section (e.g., `## Voice`, `## Golden Sentences`)
- End: The next `##` heading (or end of file for the last section)

Replace the old section content with the new content from the user, preserving the heading and markdown structure.

CRITICAL: Use the Edit tool, not Write. Only replace the specific section. Do not touch other sections.

For frontmatter edits: Use Edit to replace specific frontmatter fields. Be precise -- only change the fields the user requested.

## Step 6: Offer to continue

After the edit is applied, ask:
- "Section updated. Would you like to edit another section?"
- If yes, return to Step 3 (show section menu again with updated status)
- If no, confirm: "Profile updated. Run `/draft:list-brands` to see the updated status."

## Important Notes

- Never generate content for the user. If they ask you to "fill in" a section, ask them to provide the content. You can offer examples or suggestions, but the user provides the final content.
- Exception: If the user explicitly asks you to draft content for a section based on information they've provided, you may do so -- but always show it for approval before writing to the file.
- Always preserve markdown structure (headings, lists, formatting) when editing sections.
