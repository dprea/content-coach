# Coach -- Content Coaching Plugin for Claude Code

A Claude Code plugin that acts as a content coach for multi-brand writing. It knows your voice, your frameworks, and what works for your audience -- so every writing session starts with full context instead of a blank page. Covers the complete creative workflow: brand management, voice calibration, hook-first drafting, editing, and ideation.

## Quick Start

```bash
# 1. Add the marketplace
/plugin marketplace add [PLACEHOLDER: OWNER/coach-plugin]

# 2. Install the plugin
/plugin install coach@content-coach

# 3. Initialize content directory
/coach:setup

# 4. Create your first brand
/coach:new-brand my-brand

# 5. Start writing
/coach:write my-brand linkedin
```

Replace `[PLACEHOLDER: OWNER/coach-plugin]` with the actual GitHub repository path.

## How It Works

### Storage Model

The plugin separates **plugin code** from **user data** so you get updates without losing your content.

| What | Where | Updates |
|------|-------|---------|
| Skills, templates, frameworks | `.claude/plugins/coach/` | Auto-updated with plugin |
| Your brands, samples, hooks, drafts | `content/` in your project | Untouched by updates |

**Plugin-bundled content** (always available):
- 8 hook template categories (contrarian, curiosity-gap, pain-point, question, social-proof, stat-surprise, story, value-promise)
- 10 copywriting frameworks (PAS, AIDA, FAB, BAB, 4Cs, 4Ps, Awareness, Pastor, Storytelling, Value Ladder)
- 2 platform playbooks (LinkedIn, Newsletter)

**Your content** (created by `/coach:setup` and `/coach:new-brand`):
- Brand profiles with voice rules, golden sentences, ICP
- Writing samples for voice calibration
- Best-performing posts with annotations
- Proven hooks from top content
- Custom templates and frameworks (extends plugin defaults)

### Dual-Search

Skills search **both** the plugin directory and your project directory for templates and frameworks:
1. Plugin-bundled: `.claude/plugins/coach/content/hooks/templates/*.md`
2. Your extensions: `content/hooks/templates/*.md`

If you add a file with the same name as a plugin-bundled file, yours takes priority (override).

### Voice Calibration

1. **Brand profiles store your voice.** Each brand has a profile with tone rules, golden sentences, ICP details, and platform preferences. The plugin loads this before every interaction.
2. **Hook-first writing.** Every drafting session starts with hook selection or generation. You pick the hook, then the plugin writes the body around it.
3. **Voice calibration improves over time.** Add writing samples and best-performing posts to teach the plugin how you actually write -- not how AI thinks you write.
4. **Editing without rewriting.** The critique skill scores your draft across five dimensions and coaches you through improvements instead of generating a replacement.

## Skills

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/coach:setup` | | Initialize content directory and configuration |
| `/coach:write` | `[brand] [platform]` | Write content for a brand and platform |
| `/coach:hook` | `[brand]` | Browse, search, or generate hooks |
| `/coach:edit` | `[brand]` | Critique and improve a draft |
| `/coach:idea` | `[brand]` | Generate content ideas and break writer's block |
| `/coach:new-brand` | `[brand-name]` | Create a new brand with profile and directory structure |
| `/coach:edit-brand` | `[brand-name]` | Edit an existing brand's profile |
| `/coach:list-brands` | | List all brands with metadata and fill status |
| `/coach:add-sample` | `[brand]` | Add a writing sample to a brand's voice library |
| `/coach:add-best-post` | `[brand]` | Add a best-performing post with annotations |
| `/coach:add-proven-hook` | `[brand]` | Add a proven hook from your top-performing content |

## Content Directory

After running `/coach:setup` and creating brands:

```
content/                              # Your project (git-tracked)
├── brands/
│   └── {brand-name}/
│       ├── profile.md                # Brand identity, voice, ICP, golden sentences
│       ├── samples/                  # Writing samples for voice calibration
│       ├── best-posts/               # Top-performing posts with annotations
│       ├── proven-hooks/             # Brand's own proven hooks
│       └── drafts/                   # Saved drafts
├── hooks/
│   └── templates/                    # Your custom hook templates (extends plugin)
└── frameworks/                       # Your custom frameworks (extends plugin)
```

Brand directories are isolated -- no shared files between brands. This prevents voice cross-contamination.

## Supported Platforms

- LinkedIn
- Newsletter / email
- Twitter / X
- Custom platforms (define in brand profile)

## Development

Test the plugin locally by cloning the repo and pointing Claude Code at it:

```bash
git clone [PLACEHOLDER: OWNER/coach-plugin]
cd coach-plugin
# Run any skill directly
/coach:setup
```

## License

MIT -- see [LICENSE](LICENSE) for details.
