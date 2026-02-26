---
name: hook
description: "Browse, search, or generate hooks from the hook database. Use when the user wants hook inspiration, wants to find a specific hook type, or needs to generate new hooks."
argument-hint: "[brand]"
allowed-tools: [Read, Glob, Grep]
---

# Hook Browser and Generator

Browse, search, get random hooks, and generate new hooks from the hook template library and your brand's proven hooks.

This is a read-only exploration skill. It does NOT save hooks or start writing flows -- it suggests `/draft:add-proven-hook` and `/draft:write` as next steps.

**Data sources:**
- Hook templates: `content/hooks/templates/*.md` -- generic fill-in-the-blank formulas organized by framework category (one file per category)
- Proven hooks: `content/brands/{name}/proven-hooks/*.md` -- brand-specific hooks from top-performing content, each with source metadata and "why it worked" annotation
- Brand profiles: `content/brands/{name}/profile.md` -- voice context for generate mode (golden sentences, tone, vocabulary)

## Step 1: Resolve brand (optional)

Brand is OPTIONAL. Not all modes require brand context.

**If `$ARGUMENTS[0]` is provided:**
- Verify the brand exists: Glob `content/brands/$ARGUMENTS[0]/profile.md`
- If not found: warn user, suggest `/draft:new-brand`, but continue (templates still work without a brand)
- Check for proven hooks: Glob `content/brands/$ARGUMENTS[0]/proven-hooks/*.md`
- Note whether proven hooks exist (affects browse, search, random, and generate modes)
- Do NOT read the full profile yet -- only load it if generate mode is selected (saves context)

**If no argument provided:**
- Proceed with templates only
- When a mode needs proven hooks or voice context, ask: "Which brand? (or skip for generic)"
- Use Glob `content/brands/*/profile.md` to discover and show available brands if needed

## Step 2: Detect mode or present options

Parse the user's message for intent signals. If intent is already clear, skip the menu and go directly to the matching mode.

**Intent signals:**
- Browse / category / list / show / explore + optional category name --> Browse mode
- Search / find / look for / keyword + search term --> Search mode
- Random / surprise / inspire / pick one --> Random mode
- Generate / create / make / write hooks + topic --> Generate mode

**If no clear intent detected, present options:**

"What would you like to do?"
- a) **Browse** hooks by category
- b) **Search** hooks by keyword or topic
- c) **Random** hook for inspiration
- d) **Generate** new hooks for a topic

Do NOT show this menu when the user's intent is already clear. If the user says "random hook" they should get one immediately, not a menu first.

## Browse Mode

**1. List categories:**
- Glob `content/hooks/templates/*.md` to discover all template files
- For each file: Read the first 10 lines to extract the H1 title and introductory paragraph (first sentence only)
- Present as a numbered list: category name + one-line description
- Do NOT read full template files at this stage -- summaries only

**2. User selects a category:**
- Read the full template file for the selected category
- Display all templates under the `## Templates` heading
- Number the templates for easy reference

**3. Show proven hooks for this category (if brand provided):**
- If the brand has proven hooks: Grep `**Framework:**` followed by the selected category name in `content/brands/$ARGUMENTS[0]/proven-hooks/`
- Read matching H2 sections to get the full hook entries
- Display under a "Your proven hooks in this category:" subheading
- If no proven hooks for this brand or category: note "No proven hooks in this category yet. Add your own with `/draft:add-proven-hook $ARGUMENTS[0]`."

**4. Offer next actions** (see Shared: Next-Action Suggestions below)

**Category presentation format:**
```
1. **{H1 Title}** -- {first sentence of intro paragraph}
2. **{H1 Title}** -- {first sentence of intro paragraph}
...
```

## Search Mode

**1. Get the keyword** from the user's message or ask for one.

**2. Search hook templates:**
- Grep the keyword (case-insensitive) across `content/hooks/templates/` (all files)
- For each match: note which category file it came from
- Group matches by category

**3. Search proven hooks (if brand provided):**
- Grep the keyword (case-insensitive) across `content/brands/$ARGUMENTS[0]/proven-hooks/`
- Return matching hook entries with their framework labels

**4. Present results grouped by source:**
- **Template matches:** section with category labels
- **Your proven hooks:** section (if brand provided and matches found)

**5. If zero literal matches across both sources:**
- Do NOT just say "no results"
- Read the first 10 lines of each template file (Glob `content/hooks/templates/*.md` then Read)
- Suggest 2-3 categories that are conceptually relevant to the search topic
- Example: searching "hiring" might not match literally, but pain-point and social-proof categories are relevant to hiring content
- Offer: "No exact matches for '{keyword}'. These categories might be relevant: **{Category A}** ({why relevant}), **{Category B}** ({why relevant}). Want to browse one?"

**6. Offer next actions** (see Shared: Next-Action Suggestions below)

## Random Mode

**1. Determine source availability:**
- Templates: always available -- Glob `content/hooks/templates/*.md`
- Proven hooks: only if brand provided -- Glob `content/brands/$ARGUMENTS[0]/proven-hooks/*.md`

**2. Two-stage random selection (CRITICAL for fair representation):**
- If proven hooks exist: Stage 1 = randomly pick the SOURCE (template vs proven hook, 50/50 chance). Stage 2 = randomly pick an item from the chosen source.
- If no proven hooks (or no brand): pick randomly from templates only.
- For templates: pick a random template file, then pick a random template from within that file.
- For proven hooks: Read the brand's proven hooks collection, pick a random H2 section.

WHY two-stage: There are 54+ templates but maybe 0-5 proven hooks. Uniform random from a combined pool would almost never surface proven hooks. Two-stage selection gives proven hooks 50% representation when they exist.

**3. Present the random hook with context:**
- Show the hook text
- Show the category/framework it belongs to
- If it is a template: show it with placeholders and note it is a template formula
- If it is a proven hook: show the source and "why it worked" annotation

**4. Offer next actions:**
- "Another random hook?" (repeat random)
- "Browse the **{category}** category" (drill into the shown category)
- "Generate hooks for a topic based on this template" (if a template was shown)
- Plus shared next-actions below

## Generate Mode

**1. Get the topic** from the user's message or ask for one.

**2. Load brand voice context (if brand provided):**
- Read `content/brands/$ARGUMENTS[0]/profile.md`
- Focus on: golden sentences, tone descriptors, vocabulary, and sentence rhythm
- If no brand: generate in neutral professional tone, and suggest re-running with a brand for voice-customized output

**3. Select templates for scaffolding:**
- Glob `content/hooks/templates/*.md` to list available categories
- Read the first 10 lines of each category file to get intro paragraphs
- Auto-select 2-3 categories most relevant to the user's topic
- If the user requests specific categories, use those instead
- Read the full template files for the selected categories only

**4. Generate 3-5 hooks:**
- For each selected template: fill in `{placeholders}` with the user's topic
- Apply brand voice: match vocabulary level, sentence rhythm, and attitude from golden sentences
- Select templates from AT LEAST 3 different categories
- Do NOT generate more than 2 hooks from the same category
- Vary sentence length and structure across the generated set

**5. Present generated hooks:**
- Numbered list
- Each hook labeled with its framework category (e.g., "**Contrarian:** ...")
- Show the framework category label, NOT the raw template with placeholders
- Each hook should feel finished and ready to use -- not a fill-in-the-blank formula

**Presentation format:**
```
1. **{Category}:** {completed hook text}
2. **{Category}:** {completed hook text}
3. **{Category}:** {completed hook text}
```

**6. Offer next actions:**
- "Generate more hooks?" / "Generate more in a specific category?"
- "Save a hook you love: `/draft:add-proven-hook $ARGUMENTS[0]`"
- "Start writing with one: `/draft:write $ARGUMENTS[0]`"
- Plus shared next-actions below

## Shared: Next-Action Suggestions

After every mode interaction, offer contextual next actions. Always include:
- **Mode switching:** "Browse categories" / "Search by keyword" / "Random hook" / "Generate hooks"
- **Cross-skill:** "Save a hook: `/draft:add-proven-hook $ARGUMENTS[0]`" and "Write with a hook: `/draft:write $ARGUMENTS[0]`"

Adapt suggestions to what just happened:
- After browse: suggest generating hooks from the viewed category
- After search with results: suggest browsing the matched categories
- After random: suggest "another random" and browsing the shown category
- After generate: suggest saving favorites and writing with one

If no brand was provided, omit the brand argument from cross-skill suggestions and note the user can add one for brand-customized results.

## Graceful Degradation

When a brand has no proven hooks (common for new brands):
- **Browse mode:** Note "No proven hooks for this brand yet -- showing templates only." Suggest `/draft:add-proven-hook $ARGUMENTS[0]` to start building the collection.
- **Search mode:** Search templates only. Note proven hooks collection is empty.
- **Random mode:** Use templates only (skip the 50/50 source selection). Note the user can add proven hooks for richer random results.
- **Generate mode:** Generate from templates without proven hook reference. Suggest adding hooks over time for better results.

## Anti-Patterns -- DO NOT

- Do NOT load all template files upfront. List categories from summaries first (first 10 lines each). Load full files only when the user selects a category or when generating hooks.
- Do NOT require a brand argument for template-only operations (browse templates, search templates, random template). Brand is optional.
- Do NOT add "save this hook" logic. Saving is `/draft:add-proven-hook`'s job. Suggest it, do not duplicate it.
- Do NOT generate hooks without template scaffolding. Every generated hook must visibly derive from a template formula.
- Do NOT include "now write a post with this hook" workflow. Writing is `/draft:write`'s job. Suggest it, do not start it.
- Do NOT hardcode category names. Always discover categories via Glob `content/hooks/templates/*.md`. New template files must auto-appear.
- Do NOT hardcode brand names. Always discover brands via Glob `content/brands/*/profile.md`.
- Do NOT show the mode selection menu if the user has already stated their intent. Reread their message before presenting options.
- Do NOT read all proven hook files to count or summarize them during Step 1. Only access proven hooks when a specific mode needs them.
