# Draft -- Content Coaching Plugin for Claude Code

A Claude Code plugin that acts as a content coach for multi-brand writing. It knows your voice, your frameworks, and what works for your audience -- so every writing session starts with full context instead of a blank page. Covers the complete creative workflow: brand management, voice calibration, hook-first drafting, editing, and ideation.

## Quick Start

```bash
# 1. Add the marketplace
/plugin marketplace add [PLACEHOLDER: OWNER/draft-plugin]

# 2. Install the plugin
/plugin install draft@draft-content-coach

# 3. Initialize content directory
/draft:setup

# 4. Create your first brand
/draft:new-brand my-brand

# 5. Start writing
/draft:write my-brand linkedin
```

Replace `[PLACEHOLDER: OWNER/draft-plugin]` with the actual GitHub repository path.

## Skills

| Command | Arguments | Description |
|---------|-----------|-------------|
| `/draft:setup` | | Initialize content directory and configuration |
| `/draft:write` | `[brand] [platform]` | Write content for a brand and platform |
| `/draft:hook` | `[brand]` | Browse, search, or generate hooks |
| `/draft:edit` | `[brand]` | Critique and improve a draft |
| `/draft:idea` | `[brand]` | Generate content ideas and break writer's block |
| `/draft:new-brand` | `[brand-name]` | Create a new brand with profile and directory structure |
| `/draft:edit-brand` | `[brand-name]` | Edit an existing brand's profile |
| `/draft:list-brands` | | List all brands with metadata and fill status |
| `/draft:add-sample` | `[brand]` | Add a writing sample to a brand's voice library |
| `/draft:add-best-post` | `[brand]` | Add a best-performing post with annotations |
| `/draft:add-proven-hook` | `[brand]` | Add a proven hook from your top-performing content |

## Content Directory

The `/draft:setup` command creates this structure:

```
content/
├── brands/
│   └── {brand-name}/
│       ├── profile.md          # Brand identity, voice, ICP, golden sentences
│       ├── samples/            # Writing samples for voice calibration
│       ├── best-posts/         # Top-performing posts with annotations
│       └── proven-hooks/       # Brand's own proven hooks
├── hooks/
│   └── templates/              # Fill-in-the-blank hook formulas
│       ├── contrarian.md
│       ├── curiosity-gap.md
│       ├── pain-point.md
│       ├── question.md
│       ├── social-proof.md
│       ├── stat-surprise.md
│       ├── story.md
│       └── value-promise.md
├── frameworks/                 # Copywriting frameworks and playbooks
└── manifest.md                 # Schema documentation
```

Brand directories are isolated -- no shared files between brands. This prevents voice cross-contamination. The plugin creates brand directories dynamically via `/draft:new-brand`.

## How It Works

1. **Brand profiles store your voice.** Each brand has a profile with tone rules, golden sentences, ICP details, and platform preferences. The plugin loads this before every interaction.
2. **Hook-first writing.** Every drafting session starts with hook selection or generation. You pick the hook, then the plugin writes the body around it.
3. **Voice calibration improves over time.** Add writing samples and best-performing posts to teach the plugin how you actually write -- not how AI thinks you write.
4. **Editing without rewriting.** The critique skill scores your draft across five dimensions and coaches you through improvements instead of generating a replacement.

## Supported Platforms

- LinkedIn
- Newsletter / email
- Twitter / X
- Custom platforms (define in brand profile)

## Development

Test the plugin locally by cloning the repo and pointing Claude Code at it:

```bash
git clone [PLACEHOLDER: OWNER/draft-plugin]
cd draft-plugin
# Run any skill directly
/draft:setup
```

## License

MIT -- see [LICENSE](LICENSE) for details.
