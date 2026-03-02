# COACH - The Multi-Brand Content Coaching Plugin for Claude Code

A Claude Code plugin that coaches you through content creation for multiple brands. It knows your voice, your frameworks, and what works for your audience, so every session starts with full context. You write; the coach helps you write better.

## The Problem

AI writing tools have a fundamental flaw: they write for you. The output is generic, pattern-recognizable, and it erodes your authentic voice over time. If you manage multiple brands, it gets worse. Each brand has its own voice, audience, frameworks, and hard-won knowledge about what works, but every AI session starts from zero with no memory of who you are or how you write. Creators end up in a lose-lose: either abandon AI tools entirely or accept increasingly homogenized content that their audience can spot immediately. This plugin exists because the answer is not a better AI writer. It is an AI coach that knows your brands deeply and helps you write better without ever writing for you.

## What Makes This Different

This is not another AI writing tool that drafts posts for you. The coach asks questions, makes observations, and suggests phrase-level improvements, but you write every word. It helps you think more clearly about what you want to say without putting words in your mouth.

Anti-AI-ism guardrails flag patterns that make writing sound machine-produced, so your content stays authentically yours. Ideas and drafts persist across sessions, letting you pick up where you left off. The coaching agent is the default mode: it starts with questions, not outputs.

## Quick Start

Make sure you have [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed, then start a session with `claude` before running these commands.

```bash
# 1. Add from the marketplace
/plugin marketplace add dprea/content-coach

# 2. Install the plugin
/plugin install coach@content-coach

# 3. Initialize content directory
/coach:setup

# 4. Create your first brand
/coach:brands my-brand

# 5. Start writing
/coach:write my-brand linkedin
```

## Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code/overview) (latest version recommended), see the [getting started guide](https://docs.anthropic.com/en/docs/claude-code/getting-started)
- The plugin uses Claude Code's plugin system, no additional dependencies required

## Skills

| Command | Description |
|---------|-------------|
| `/coach:write` | Guided writing loop: idea discovery, hook building, section-by-section writing, and coaching critique. Walks you through the full process or picks up where you left off |
| `/coach:brands` | Brand management hub: list all brands with status, create new brands, or edit existing profiles |
| `/coach:vault` | Content library hub: add writing samples, best-performing posts, or proven hooks to a brand's collection |
| `/coach:setup` | Initialize the content directory structure for the coach plugin |

## Coaching Agent

The plugin ships with a conversational coaching agent as its default behavior. When you start a session, the coach loads your brand context silently and begins with questions, not suggestions, not outlines, not draft text.

During conversation, the agent watches for "idea moments," when you articulate something concrete enough to become content, and offers to save it to your ideas bank. Ideas persist across sessions so nothing gets lost between conversations.

When you are ready to write, edit, or explore hooks, the coach suggests the right skill naturally in conversation. It bridges you to structured workflows when you are ready, not before. The coach never produces unsolicited content: no lists of ideas, no outlines, no draft text you did not write.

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

**Your content** (created by `/coach:setup` and `/coach:brands`):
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
3. **Voice calibration improves over time.** Add writing samples and best-performing posts to teach the plugin how you actually write, not how AI thinks you write.
4. **Editing without rewriting.** The critique stage evaluates your draft across five dimensions and coaches you through improvements with phrase-level suggestions; it does not rewrite your work.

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

Brand directories are isolated, no shared files between brands. This prevents voice cross-contamination.

## Supported Platforms

- LinkedIn
- Newsletter / email
- Twitter / X (coming soon)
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

MIT, see [LICENSE](LICENSE) for details.
