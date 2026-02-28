# Coach -- Content Coaching Plugin for Claude Code

A Claude Code plugin that coaches you through content creation for multiple brands. It knows your voice, your frameworks, and what works for your audience -- so every session starts with full context. You write; the coach helps you write better.

## What Makes This Different

This is not another AI writing tool that drafts posts for you. The coach asks questions, makes observations, and suggests phrase-level improvements -- but you write every word. It helps you think more clearly about what you want to say without putting words in your mouth.

Anti-AI-ism guardrails flag patterns that make writing sound machine-produced, so your content stays authentically yours. Ideas and drafts persist across sessions, letting you pick up where you left off. The coaching agent is the default mode -- it starts with questions, not outputs.

## Quick Start

```bash
# 1. Add the marketplace
plugin marketplace add dprea/content-coach

# 2. Install the plugin
/plugin install coach@content-coach

# 3. Initialize content directory
/coach:setup

# 4. Create your first brand
/coach:new-brand my-brand

# 5. Start writing
/coach:write my-brand linkedin
```

## Prerequisites

- Claude Code CLI (latest version recommended)
- The plugin uses Claude Code's plugin system -- no additional dependencies required

## Skills

**Core coaching skills**

| Command | Description |
|---------|-------------|
| `/coach:write` | Write content section-by-section with coaching -- evaluates hook, body, and CTA with phrase-level suggestions, engagement analysis, and ICP resonance checks. Drafts persist across sessions |
| `/coach:hook` | Browse, search, or build hooks collaboratively with coaching -- explores core tension and emotion, shows structural templates to fill in, and provides calibration feedback |
| `/coach:edit` | Coaching-first critique of existing drafts -- asks about intent before evaluating, provides phrase-level suggestions, and weaves engagement coaching into every observation |
| `/coach:idea` | Explore content ideas through coached discovery, mine transcripts for themes, or browse your ideas bank -- draws out YOUR ideas through questions |

**Brand and content management**

| Command | Description |
|---------|-------------|
| `/coach:setup` | Initialize the content directory structure for the coach plugin |
| `/coach:new-brand` | Create a new brand with profile, subdirectories, and content structure |
| `/coach:edit-brand` | Edit an existing brand's profile (voice, golden sentences, ICP, platform preferences) |
| `/coach:list-brands` | List all available brands with metadata and fill status |
| `/coach:add-sample` | Add a writing sample to a brand's content library for voice calibration |
| `/coach:add-best-post` | Add a best-performing post with annotations to a brand's content library |
| `/coach:add-proven-hook` | Add a proven hook from your top-performing content to a brand's hook collection |

## Coaching Agent

The plugin ships with a conversational coaching agent as its default behavior. When you start a session, the coach loads your brand context silently and begins with questions -- not suggestions, not outlines, not draft text.

During conversation, the agent watches for "idea moments" -- when you articulate something concrete enough to become content -- and offers to save it to your ideas bank. Ideas persist across sessions so nothing gets lost between conversations.

When you are ready to write, edit, or explore hooks, the coach suggests the right skill naturally in conversation. It bridges you to structured workflows when you are ready, not before. The coach never produces unsolicited content -- no lists of ideas, no outlines, no draft text you did not write.

## How It Works

### Storage Model

The plugin separates **plugin code** from **user data** so you get updates without losing your content.

| What | Where | Updates |
|------|-------|---------|
| Skills, templates, frameworks | `plugins/coach/` | Auto-updated with plugin |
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

Skills search **both** the plugin's own bundled content and your project directory for templates and frameworks:
1. Plugin-bundled: templates within the plugin's `content/hooks/templates/` directory
2. Your extensions: `content/hooks/templates/*.md` in your project

If you add a file with the same name as a plugin-bundled file, yours takes priority (override).

### Voice Calibration

1. **Brand profiles store your voice.** Each brand has a profile with tone rules, golden sentences, ICP details, and platform preferences. The plugin loads this before every interaction.
2. **Hook-first writing.** Every writing session starts with hook selection or collaborative hook building. You choose the hook, then the coach walks you through body and CTA section by section.
3. **Voice calibration improves over time.** Add writing samples and best-performing posts to teach the plugin how you actually write -- not how AI thinks you write.
4. **Editing without rewriting.** The critique skill evaluates your draft across five dimensions and coaches you through improvements with phrase-level suggestions -- it does not rewrite your work.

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
git clone https://github.com/dprea/content-coach
cd content-coach
# Run any skill directly
/coach:setup
```

## License

MIT -- see [LICENSE](LICENSE) for details.
