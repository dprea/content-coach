---
name: setup
description: "Initialize the content directory structure for the coach plugin. Use when setting up the plugin in a new project or bootstrapping content directories."
allowed-tools: [Read, Bash, Glob]
---

# Setup Content Coach

Initialize the user's content directory for the coach content coaching plugin. This is the first command to run after installing the plugin.

The plugin bundles hook templates and copywriting frameworks inside `.claude/plugins/coach/content/`. This setup step only creates the user's project-local directories for brands and optional custom extensions.

## Step 1: Check existing state

Before creating anything, check what already exists to avoid overwriting user content.

Use Glob to check for:
- `content/brands/*/profile.md` -- are there existing brands?
- `content/hooks/templates/*.md` -- does the user have custom hook templates?
- `content/frameworks/**/*.md` -- does the user have custom frameworks?

Track which items exist and which are missing.

**If brands exist AND directories are complete:** Tell the user: "Content directory is already set up. You have {N} brands configured. Run `/coach:list-brands` to see them, or `/coach:new-brand` to create a new one." Stop here.

**If SOME exist (partial setup):** Tell the user: "Found partial setup. I'll create the missing directories without touching your existing content." Proceed, skipping existing items.

**If NONE exist:** Proceed with full setup.

## Step 2: Create directory structure

Use Bash to create all required directories:

```bash
mkdir -p content/brands content/hooks/templates content/frameworks
```

These directories hold:
- `content/brands/` -- brand profiles and content libraries (created by `/coach:new-brand`)
- `content/hooks/templates/` -- user's custom hook templates (extends plugin-bundled templates)
- `content/frameworks/` -- user's custom frameworks (extends plugin-bundled frameworks)

Plugin-bundled hook templates and frameworks live at `.claude/plugins/coach/content/` and are always available. Files the user adds to `content/hooks/templates/` or `content/frameworks/` extend (or override by filename) the plugin defaults.

## Step 3: Display setup summary

After all steps complete, show a summary:

**Created:**
- `content/brands/` -- your brand profiles will live here
- `content/hooks/templates/` -- add custom hook templates here (optional)
- `content/frameworks/` -- add custom frameworks here (optional)

**Plugin-bundled (always available):**
- 8 hook template categories (contrarian, curiosity-gap, pain-point, question, social-proof, stat-surprise, story, value-promise)
- 10 copywriting frameworks (PAS, AIDA, FAB, BAB, 4Cs, 4Ps, Awareness, Pastor, Storytelling, Value Ladder)
- 2 platform playbooks (LinkedIn, Newsletter)

**Next steps:**
1. Create your first brand: `/coach:new-brand [brand-name]`
2. Add writing samples: `/coach:add-sample [brand]`
3. Start writing: `/coach:write [brand] [platform]`

End with: "Run `/coach:list-brands` to see all configured brands."
