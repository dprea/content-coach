# Feature Research: Milestone 2 -- Coaching Experience

**Domain:** AI Content Coaching UX (Coach vs Generate paradigm shift)
**Researched:** 2026-02-27
**Milestone:** 2 -- Coaching Experience
**Confidence:** MEDIUM-HIGH (coaching patterns well-documented across education/writing AI; ideas bank and brain dump patterns validated across second-brain ecosystem; hook calibration is novel and lower-confidence)

---

## The Core Distinction: Coaching vs Generation

This is the philosophical foundation for the entire milestone. Every feature decision flows from this.

### What Coaching Means (Concrete, Not Abstract)

Based on the Socratic AI framework (Jay Dixit / socraticai.co) and patterns across AI writing coaches, coaching means:

**The coach asks, the author answers.** The AI's primary output is questions, not prose. "What's the core tension in this idea?" not "Here's a paragraph about your idea."

**The coach shows, the author chooses.** When the AI does produce text, it's always presented as options or suggestions alongside explanation of why each works. "Here are three ways to open this -- the first uses a contrarian hook because your audience expects X, the second leads with a story because your best posts use narrative. Which direction feels right?"

**The coach challenges, the author defends.** The AI applies "productive struggle" -- it pushes back on weak choices. "This hook names the pain point but doesn't create an open loop. Your reader has no reason to click 'see more.' Can you add an element of surprise or unresolved tension?"

**The coach remembers, the author grows.** Context persistence means the coach can say "Last time you wrote about hiring, your contrarian hook outperformed the story hook. Want to try contrarian again or experiment with something different?"

### What Generation Looks Like (What to Eliminate)

The existing Milestone 1 skills have generation patterns that need reworking:

| Current Behavior | Coaching Replacement |
|------------------|---------------------|
| `/coach:write` Step 5 generates a full draft | Coach walks through each section: "Write your hook. Now write the first paragraph. Now close it." with feedback at each step. |
| `/coach:hook` generate mode produces 3-5 finished hooks | Coach asks "What's the core tension?" then shows 2-3 structural templates with explanation: "Fill this in with your idea" |
| `/coach:idea` Mode 1 generates 5-7 complete ideas with hooks | Coach asks "What kept you up last night? What did a client say that stuck? What do you disagree with?" then helps the author shape raw answers into ideas |
| `/coach:edit` Step 4a offers "revised version of the full draft" | Coach provides rewrite SUGGESTIONS for specific weak sections only. Never rewrites the whole piece. |

### The Boundary Rule

**The coach can produce text in exactly these situations:**
1. Rewrite suggestions for specific sections (not full drafts) -- always alongside "why this works better"
2. Structural templates with placeholders for the author to fill ("Try this structure: [your contrarian claim]. Most people think [common belief]. But [your evidence].")
3. Questions, prompts, and challenges (the primary output mode)
4. Examples from the author's own best-performing content ("Your best hook on this topic was: [quote]. What made that work?")

**The coach never produces:**
1. Full drafts or complete posts
2. Multiple paragraphs of original prose on the author's behalf
3. "Finished" anything -- output is always collaborative and in-progress

**Confidence:** HIGH -- This pattern is validated by Socratic AI, educational AI tutoring (Khanmigo), and the project's own stated philosophy.

---

## Table Stakes

Features users expect from a coaching experience. Missing these makes the tool feel like a downgraded version of Milestone 1 rather than an upgrade.

### TS-1: Coaching Rework of Existing Skills

**What:** Transform /coach:write, /coach:edit, /coach:hook, /coach:idea from generation mode to coaching mode per the boundary rules above.

**Why Expected:** This is the entire point of Milestone 2. If the skills still generate, the milestone failed.

**Complexity:** HIGH -- This is not additive; it's a rewrite of all four core skill SKILL.md files plus changes to the critique rubric.

**Dependencies:** All existing Milestone 1 skills, critique-rubric.md, hook templates, framework cards.

**How It Should Work:**

For `/coach:write`:
- Step 3 (hook): Instead of generating hooks, ask "What's your opening thought?" Then show 1-2 structural patterns from the hook library with an explanation of why each fits. The author writes their hook, the coach evaluates it.
- Step 5 (draft): Eliminate full draft generation. Replace with iterative section-by-section coaching: hook, body paragraphs (one at a time), CTA. Coach provides brief feedback after each section.
- Step 7 (iterate): Keep iteration but remove "see a revised version of the full draft." Coach suggests specific rewrites only.

For `/coach:edit`:
- Critique mode: Keep the rubric evaluation. Remove the "full revised draft" offer. Coach provides targeted rewrite suggestions per dimension only.
- Guided mode: Already partially coaching-oriented. Strengthen it by removing any remaining generation patterns. Coach should never write a section for the author -- only suggest structure and provide feedback on what the author writes.

For `/coach:hook`:
- Generate mode: Transform to "build a hook together" mode. Ask what the topic is, what emotion the author wants to trigger, then show structural templates. Author fills in the template; coach evaluates and suggests refinements.
- Browse/search/random: These are already non-generative. Keep them.

For `/coach:idea`:
- Mode 1 (generate ideas): Transform to guided ideation. Ask discovery questions ("What frustrated you this week? What did a client misunderstand? What's something everyone in your space gets wrong?"). Help the author shape each raw answer into a content idea with hook and angle.
- Mode 2 (mine transcript): Keep this largely as-is. The transcript is the author's own material; extraction is coaching not generation.
- Mode 3/4: Keep as-is.

**Confidence:** HIGH

---

### TS-2: Saved Drafts with Session Resumption

**What:** Work-in-progress posts saved to the filesystem and resumable across Claude Code sessions.

**Why Expected:** The existing `/coach:write` already saves drafts to `content/brands/{name}/drafts/{slug}.md` at the end of a session. But there is no way to resume a draft mid-flow. In a coaching model where writing happens iteratively over potentially multiple sessions, persistence is critical.

**Complexity:** MEDIUM

**Dependencies:** Existing drafts directory pattern from /coach:write, manifest schema.

**How It Should Work:**

Draft lifecycle states:
```
stub -> in-progress -> review -> final
```

**Draft file format** (extend existing frontmatter):
```yaml
---
brand: {name}
platform: {platform}
date: {YYYY-MM-DD}
topic: {topic}
status: stub | in-progress | review | final
session_notes: |
  Coach feedback from last session.
  What the author planned to work on next.
sections:
  hook: {text or empty}
  body: {text or empty}
  cta: {text or empty}
---
```

**Session resumption flow:**
1. When `/coach:write` starts, check for existing drafts: Glob `content/brands/{name}/drafts/*.md`
2. If drafts with status `in-progress` or `stub` exist, offer: "You have drafts in progress: [list with topics and dates]. Want to continue one, or start fresh?"
3. If continuing, load the draft, read session_notes, and resume from where the author left off. "Last time you had a strong hook but were working on the body. Your hook was: [quote]. Let's pick up where you left off."
4. Auto-save after each section is completed (not just at the end).

**Why this matters for coaching:** Generation mode produces a finished draft in one session. Coaching mode produces a draft iteratively -- the author might write the hook today and come back to the body tomorrow. Without persistence, the coaching model breaks.

**Confidence:** HIGH -- This is a straightforward filesystem persistence pattern. The existing draft save mechanism provides the foundation.

---

### TS-3: Ideas Bank (Persistent Scratch Pad)

**What:** A persistent store for half-formed ideas, stubs, observations, and brain dumps that the author can return to later with full coaching context.

**Why Expected:** Every content creator tool has some form of idea capture (Notion, Kortex, Obsidian). The "second brain" pattern is table stakes for a content coaching tool. Without it, ideas that surface during coaching sessions disappear when the session ends.

**Complexity:** MEDIUM

**Dependencies:** Brand profiles (ideas are brand-scoped), manifest schema.

**How It Should Work:**

**Storage:** `content/brands/{name}/ideas/{slug}.md` or `content/ideas/{slug}.md` for unscoped ideas.

**Idea file format:**
```yaml
---
brand: {name} | null
date: {YYYY-MM-DD}
source: brain-dump | observation | reaction | transcript | coaching-session
tags: [content-pillars or freeform tags]
status: raw | shaped | promoted-to-draft
---

{freeform text -- the raw idea}
```

**Capture modes:**
1. **Quick capture:** During any coaching session, the author says "save this idea" or the coach says "That's a strong idea seed -- want me to save it to your ideas bank?" Save immediately, continue the current session.
2. **Dedicated ideation:** Author opens `/coach:idea` and works through discovery questions. Each shaped idea can be saved to the bank.
3. **Brain dump ingestion:** Author dumps a block of text, coach helps identify and split individual ideas (see TS-4).

**Retrieval:**
- `/coach:idea` should show ideas bank contents: "You have 7 ideas saved for {brand}. Want to develop one, or generate new ideas?"
- Ideas should be browsable by recency, source, and tag.
- When the author promotes an idea to a draft, it links to the original idea (updates status to `promoted-to-draft`).

**Why the "raw" status matters:** Half-formed ideas must not be pressured into structure. The ideas bank accepts anything -- a sentence fragment, a screenshot description, a quote from a conversation. The coaching model helps the author shape these later, not at capture time.

**Confidence:** HIGH -- Second brain patterns (C.O.D.E., PARA) are well-established. Filesystem implementation is straightforward.

---

### TS-4: Brain Dump Parsing and Topic Splitting

**What:** When the author dumps a large block of unstructured text, the coach identifies separate topics and proposes splitting them into distinct ideas or draft stubs.

**Why Expected:** Brain dumps are a natural starting point for content creators. The AI brain-dump-to-strategy workflow is documented across multiple tools (NotebookLM, ChatGPT workflows, Kortex). For a coaching tool, the ability to organize messy thinking into actionable pieces is fundamental.

**Complexity:** MEDIUM

**Dependencies:** Ideas bank (TS-3) for storing split ideas.

**How It Should Work:**

**Step 1: Accept the dump**
"Paste your brain dump -- any length, any format. Bullet points, paragraphs, scattered notes, stream of consciousness. Don't self-edit."

**Step 2: Identify themes**
Coach reads the dump and identifies 3-6 distinct topics/themes. Presents them:
"I see several threads in here:
1. **[Theme A]** -- [1-sentence summary, quoting specific phrases from the dump]
2. **[Theme B]** -- [1-sentence summary]
3. **[Theme C]** -- [1-sentence summary]
Does this feel right? Any themes I missed or split wrong?"

**Step 3: Author confirms/adjusts**
The author can merge themes, split further, or rename. This is coaching -- the author decides the structure, the coach proposes.

**Step 4: Shape each theme**
For each confirmed theme, the coach asks:
- "Who is this for? (Which brand and audience?)"
- "What's the one thing you want them to take away?"
- "Is there a hook buried in your notes?" (Quote back specific phrases that could be hooks)

**Step 5: Save**
Each shaped theme gets saved to the ideas bank as a separate idea with `source: brain-dump` tag. If the author wants to develop one immediately, promote it to a draft stub.

**What the coach does NOT do:** The coach does not rewrite the brain dump into polished ideas. It identifies boundaries, quotes the author's own words back, and helps the author decide which threads are worth developing.

**Confidence:** HIGH -- Brain dump workflows are well-documented. The parsing/splitting itself is LLM-native (Claude excels at thematic analysis).

---

### TS-5: Writer's Block Prompt System

**What:** Actionable prompts that spark ideas from friction, disagreement, or observation -- not AI-generated topic lists.

**Why Expected:** Writer's block assistance is table stakes (per Milestone 1 research). But the coaching model demands a different approach: prompts that get the author DOING something (scrolling social media, recalling conversations, mining frustrations) rather than prompts that produce AI-generated ideas.

**Complexity:** LOW-MEDIUM

**Dependencies:** Brand profiles (prompts should be contextualized to the brand's pillars and ICP).

**How It Should Work:**

**Prompt categories (stored as a reference file, not generated per session):**

1. **Friction prompts:** "Scroll your LinkedIn feed until you find a post you disagree with. Paste the link or the claim. We'll build a reaction post from your disagreement."

2. **Conversation mining:** "What's the last thing a client or colleague said that stuck with you? Not something you agreed with -- something that made you think."

3. **Pattern recognition:** "Look at your last 5 posts for {brand}. What topic haven't you touched in a while from your content pillars?"

4. **Hot take generator:** "What's something everyone in {ICP's industry} believes that you think is wrong? Don't explain why yet -- just state the belief."

5. **Experience mining:** "Describe a specific moment from this week at work. Not a lesson, not a takeaway -- just the moment. We'll find the content angle together."

6. **Audience pain:** "What question does your {ICP role} ask you most often? Not the sophisticated question -- the embarrassingly basic one."

7. **Steal the structure:** "Here's a hook structure from your best-performing posts: [quote actual proven hook pattern]. What's a DIFFERENT topic you could run through this same structure?"

**The critical difference from generic writer's block tools:** These prompts send the author OUT of the tool (to their feed, their memory, their experience) and bring raw material BACK IN. Generic tools generate ideas internally. Coaching prompts mine the author's real life for authentic material.

**Confidence:** HIGH -- The prompt categories are based on established content creator coaching practices. The specific prompts are novel to this tool but the pattern is well-validated.

---

## Differentiators

Features that set this apart from both generic AI writing tools and Milestone 1's generation-based approach.

### DF-1: Engagement Coaching (Open Loops, Tension, CTAs)

**What:** The coach actively pushes for engagement-driving techniques during writing -- open loops, unresolved tension, comment-driving hooks, and effective CTAs. This is not a post-hoc critique dimension; it's woven into the coaching flow.

**Why Differentiating:** Most AI writing tools either generate "engaging" content (which tends to be engagement-bait) or critique it after the fact. No tool coaches the author in real-time on HOW to create engagement through structural techniques. This is teaching the author to fish, not generating fish.

**Complexity:** MEDIUM-HIGH

**Dependencies:** Critique rubric (extends existing Dimensions 1, 3), hook templates, platform playbooks.

**How It Should Work:**

**During hook coaching (in /coach:write and /coach:edit guided mode):**
- After the author writes a hook, evaluate for open loop presence: "Your hook states a fact but doesn't create an open loop. The reader has no unanswered question pulling them forward. What if you hinted at the result without revealing it?"
- Reference the Zeigarnik Effect in simple terms: "People remember incomplete things. Your hook should open a question your post answers."

**During body coaching:**
- Check for tension maintenance: "Your second paragraph resolves the tension from the hook too early. The reader has no reason to keep going. Can you add a complication or a 'but' before the resolution?"
- Identify "dead spots" -- paragraphs that neither build tension nor provide value: "This paragraph restates what you already said. Either add a new angle or cut it."

**During CTA coaching:**
- Evaluate CTA specificity: "'Thoughts?' is a weak CTA because it asks nothing specific. What's the ONE question your reader could answer from their own experience? 'What's the worst hiring advice you've ever received?' gives them something concrete to react to."
- Comment-driving analysis: "Will this CTA make someone stop scrolling and type a response? Test: can you imagine a specific comment someone would write?"

**Open loop types to coach on** (from Ship30for30's framework and Jay Acunzo's taxonomy):
| Loop Type | Description | Example Coaching Prompt |
|-----------|-------------|----------------------|
| Macro loop | Overarching question for the whole post | "What question does your post answer? State it. Now make sure your hook hints at the answer without giving it away." |
| Story loop | Narrative that opens and closes within the post | "You mentioned a client story. Open the loop early: 'Last quarter, three clients hit the same wall.' Then close it later with the resolution." |
| Moment loop | Micro-level: sentence-to-sentence pull | "End this paragraph with a question or a 'but.' Give the reader a reason to read the next sentence." |

**Confidence:** MEDIUM-HIGH -- Open loops and tension are well-documented techniques. The coaching application (teaching vs applying) is novel but sound.

---

### DF-2: Hook Calibration (Controversy Gauge + Emotional Driver Analysis)

**What:** When the author writes or selects a hook, the coach analyzes it for controversy level and emotional driver, then confirms it matches the author's intent.

**Why Differentiating:** No tool does this. TubeBuddy scores title SEO. Hootsuite analyzes sentiment. But nobody says "This hook is a 7/10 on controversy and driven by fear -- is that what you want for your audience?" This is meta-coaching: helping the author understand the emotional register of their own writing.

**Complexity:** MEDIUM

**Dependencies:** Hook templates (for structural analysis), brand profiles (for audience calibration).

**How It Should Work:**

**Controversy gauge (1-5 scale):**
| Level | Label | Description | Example |
|-------|-------|-------------|---------|
| 1 | Safe | Broadly agreeable, low risk | "5 tips for better meetings" |
| 2 | Mild | Takes a gentle position | "Most meetings are too long. Here's why." |
| 3 | Moderate | Clear opinion, some will disagree | "Cancel your recurring meetings. All of them." |
| 4 | Strong | Challenges industry norms | "Meetings are a symptom of bad leadership." |
| 5 | Provocative | Will generate strong reactions (both positive and negative) | "If you need meetings to get alignment, you've already failed as a leader." |

**Emotional driver analysis (primary emotion categories):**
Based on research across emotional hook frameworks:
| Driver | Signal Words/Patterns | Engagement Style |
|--------|----------------------|------------------|
| Curiosity | "What if," open questions, surprising claims | Drives clicks, "see more" |
| Fear/Loss | "Stop doing," "You're losing," risk language | Drives shares, saves |
| Anger/Frustration | "I'm tired of," "The problem with," contrarian | Drives comments, debate |
| Aspiration | "How to," "The path to," achievement | Drives saves, follows |
| Recognition | "Sound familiar?", "You've been there" | Drives likes, relatability |
| Surprise | Unexpected stats, counterintuitive claims | Drives shares, "see more" |

**Calibration flow:**
1. Author writes or selects a hook
2. Coach analyzes: "This hook is **Level 3 controversy** (moderate -- you're challenging a common practice) and driven by **anger/frustration** (your reader will feel the frustration you're naming)."
3. Coach asks: "Is that the register you want? For {brand}'s audience of {ICP}, this will generate debate. If you want something safer, try softening to 'Most people find that...' If you want to push harder, try 'Everyone who does X is wasting their time.'"
4. Author decides. Coach does not change the hook without consent.

**Why this is coaching, not generation:** The coach ANALYZES and EXPLAINS. It does not optimize. The author might deliberately choose a provocative hook. The coach's job is to make that a conscious choice, not an accident.

**Confidence:** MEDIUM -- The controversy scale and emotional drivers are synthesized from multiple sources (not an established standard). The specific calibration values will need tuning through use. The concept is sound; the exact thresholds are hypothesis.

---

### DF-3: Post + Comment Pairing

**What:** When the author writes a reaction to someone else's post, the coach helps craft both the standalone post AND a comment to leave on the original. Content + distribution in one session.

**Why Differentiating:** LinkedIn's 2026 algorithm heavily rewards meaningful comments. Strategic commenting exposes you to the original poster's entire audience. No writing tool connects post creation to comment strategy. This bridges content creation and distribution in a way that's unique.

**Complexity:** MEDIUM

**Dependencies:** Platform playbooks (LinkedIn comment best practices), engagement coaching (DF-1).

**How It Should Work:**

**Trigger:** Author starts with "I saw a post about X and disagree" or "I want to react to [topic/post]."

**Phase 1: Capture the reaction**
- "What's the original claim or post about? Paste it or summarize it."
- "What's your reaction? Do you agree and want to add nuance? Disagree entirely? Have a different experience?"

**Phase 2: Build the standalone post**
- Coach guides the author through hook + body + CTA using the coaching workflow, but anchored to the reaction.
- "Your reaction is strong enough for a standalone post. Let's shape it. What's the hook? You could lead with the original claim and then pivot: 'Everyone says [claim]. Here's what they're missing.'"

**Phase 3: Craft the comment**
- "Now let's write a comment for the original post. Good LinkedIn comments in 2026 are substantive -- 3-4 sentences that add value, not just 'Great post!'"
- Coach helps author write a comment that: (a) acknowledges the original post, (b) adds the author's unique perspective, (c) creates curiosity to visit the author's profile where the full reaction post lives.
- "Your comment should make the original poster's audience think 'I want to hear more from this person.' End with a cliffhanger: 'I wrote about why I think differently -- the short version is [teaser].'"

**Phase 4: Timing coaching**
- "Post your comment on the original within the first hour if possible (LinkedIn's 'golden hour' for comment visibility). Then publish your reaction post the same day."

**Why both pieces matter:** The comment gets you IN FRONT of the original poster's audience. The standalone post gives them something to find when they click your profile. It's a content + distribution flywheel.

**Confidence:** MEDIUM -- The LinkedIn comment strategy is well-documented. The pairing concept (write both together) is novel but follows naturally from the content creator's actual workflow.

---

### DF-4: Conversational Coaching Mode

**What:** Natural language interaction for open-ended creative work beyond structured slash commands. The author can just talk to the coach without entering a specific workflow.

**Why Differentiating:** Structured commands (/coach:write, /coach:edit) are great for focused tasks. But creative work is often messy -- the author wants to think out loud, explore half-formed ideas, debate an angle, or get feedback on something that doesn't fit neatly into "write" or "edit." The Socratic AI approach emphasizes that the best AI coaching happens in unstructured conversation.

**Complexity:** LOW-MEDIUM (this is largely about system prompt design, not new tooling)

**Dependencies:** All existing brand context, ideas bank (TS-3) for saving insights from conversation.

**How It Should Work:**

This is NOT a new slash command. It's a mode that the existing CLAUDE.md system prompt enables when the author interacts conversationally rather than invoking a specific skill.

**Behavioral rules for conversational mode:**
1. **Default to questions.** When the author shares a half-formed idea, the coach's first response should be a question: "What makes this interesting to you?" not "Here's how to turn this into a post."
2. **Never generate unsolicited.** If the author is thinking out loud, do not produce a draft, outline, or structured content unless asked.
3. **Offer to save.** When a conversation surfaces a good idea, offer: "That sounds like an idea worth saving. Want me to add it to your ideas bank for {brand}?"
4. **Bridge to structured skills.** When the conversation reaches a natural action point, suggest the appropriate skill: "This is shaping up into a strong contrarian take. Want to run `/coach:write` and build it out?"
5. **Remember conversation context.** If the author says "I've been thinking about X" and then later invokes `/coach:write`, the coach should connect: "Is this related to what we were discussing about X?"

**Conversation patterns to support:**
- "I have a half-baked idea about..." (respond with questions, help shape)
- "What do you think about this angle..." (evaluate honestly, suggest alternatives)
- "I'm stuck on..." (diagnose the block, offer specific writer's block prompts)
- "How would you say this differently..." (offer 2-3 phrasings WITH explanation of the tradeoffs)
- "Read this and tell me what's missing..." (lightweight critique without invoking /coach:edit)

**Confidence:** HIGH -- This is native to Claude Code's conversational model. The differentiation is in the system prompt rules that keep the coach in coaching mode (questions first, never generate unsolicited) rather than defaulting to generation.

---

## Anti-Features

Features to deliberately NOT build. These are tempting but would undermine the coaching philosophy.

### AF-1: Auto-Generate Full Posts

**What NOT to build:** Any mode, button, or flow that produces a complete post from topic input.

**Why It's Tempting:** It's the fastest path to "output." Users might ask for it. Milestone 1 did it.

**Why It Undermines Coaching:** The moment the tool generates a full post, the author stops thinking. The writing becomes the AI's, not the author's. Authenticity dies. The tool becomes Jasper with a CLI interface.

**What to Do Instead:** Coach through each section iteratively. The author writes; the coach evaluates and suggests. The final post is 100% the author's words, refined with coaching feedback.

---

### AF-2: Automatic Hook Optimization

**What NOT to build:** A feature that "optimizes" the author's hook by rewriting it for maximum engagement.

**Why It's Tempting:** You could run the hook through engagement models and produce a "better" version. Taplio and AuthoredUp imply this kind of optimization.

**Why It Undermines Coaching:** Optimized hooks converge on the same patterns -- the same engagement-bait formulas that LinkedIn's 2026 algorithm now actively suppresses. More importantly, the author's voice disappears. A hook optimized for engagement is no longer the author's hook.

**What to Do Instead:** Hook calibration (DF-2). Tell the author WHAT their hook does (controversy level, emotional driver) and let THEM decide if that's what they want. Suggest structural alternatives ("try leading with the statistic instead of the question") but never rewrite the hook for them.

---

### AF-3: AI-Written Comments

**What NOT to build:** Automated generation of comments to post on other people's content.

**Why It's Tempting:** LinkedIn rewards commenting. AI could generate "thoughtful" comments at scale.

**Why It Undermines Coaching:** LinkedIn's 2026 algorithm detects and penalizes inauthentic engagement patterns. AI-written comments converge on detectable patterns. More fundamentally, the value of commenting is in the author's AUTHENTIC perspective -- the thing that makes someone click through to the author's profile.

**What to Do Instead:** Post + comment pairing (DF-3). Coach the author through writing their OWN comment that adds their genuine perspective. The comment should be as authentically authored as the post itself.

---

### AF-4: Engagement Score Predictions

**What NOT to build:** A feature that predicts how well a post will perform (likes, comments, shares).

**Why It's Tempting:** Feels like valuable coaching feedback. "This post will get ~50 likes based on your historical patterns."

**Why It Undermines Coaching:** Engagement prediction optimizes for metrics rather than authentic expression. It creates anxiety ("this post scored low, should I change it?") and encourages the author to chase numbers rather than write what they believe. Additionally, engagement prediction is unreliable -- platform algorithms change constantly, and a post's performance depends on timing, network effects, and randomness.

**What to Do Instead:** Engagement coaching (DF-1) teaches the TECHNIQUES of engagement (open loops, tension, CTAs) and lets the author apply them based on their own judgment. "Your CTA is weak" is coaching. "This post will get 23 likes" is fortune-telling.

---

### AF-5: Template-Based Writing (Fill-and-Publish)

**What NOT to build:** Pre-written post templates where the author fills in a few blanks and publishes.

**Why It's Tempting:** Reduces friction. LinkedIn is full of templated posts that get engagement.

**Why It Undermines Coaching:** Template-based content is the antithesis of authentic writing. Every fill-in-the-blank post reads like every other fill-in-the-blank post. The coaching model exists specifically because the author wants to STOP sounding like a template.

**What to Do Instead:** Hook templates exist in the database as STRUCTURAL INSPIRATION, not fill-and-publish tools. The coach shows the template structure, explains why it works, and asks the author to express their idea using that structure in their own words.

---

## Feature Dependencies (Milestone 2 Internal)

```
[TS-1: Coaching Rework] (foundation -- all other features depend on the coaching paradigm)
    |
    +--required-by--> [DF-1: Engagement Coaching] (can't coach engagement if skills still generate)
    |
    +--required-by--> [DF-2: Hook Calibration] (calibration is a coaching interaction, not a generation feature)
    |
    +--enables--> [DF-4: Conversational Coaching] (CLAUDE.md prompt rules depend on coaching-mode skills)

[TS-3: Ideas Bank]
    |
    +--required-by--> [TS-4: Brain Dump Parsing] (split ideas need somewhere to be saved)
    |
    +--enhanced-by--> [TS-5: Writer's Block Prompts] (prompts generate raw material that goes into ideas bank)
    |
    +--enhanced-by--> [DF-4: Conversational Coaching] (conversation can capture ideas to bank)

[TS-2: Saved Drafts]
    |
    +--enhanced-by--> [TS-3: Ideas Bank] (promote idea to draft stub)
    |
    +--required-for--> [TS-1: Coaching Rework] (coaching model needs multi-session persistence)

[DF-3: Post + Comment Pairing]
    |
    +--requires--> [TS-1: Coaching Rework] (the pairing flow IS a coaching flow)
    |
    +--enhanced-by--> [DF-1: Engagement Coaching] (comment coaching uses engagement techniques)
```

### Dependency Summary

**Build order implications:**
1. **TS-2 (Saved Drafts) and TS-3 (Ideas Bank) first** -- these are the persistence layer that coaching requires.
2. **TS-1 (Coaching Rework) next** -- this is the paradigm shift that everything else depends on.
3. **TS-4 (Brain Dump) and TS-5 (Writer's Block)** -- these feed ideas into the bank and the coaching flow.
4. **DF-1 (Engagement Coaching) and DF-2 (Hook Calibration)** -- these enhance the coaching interactions.
5. **DF-3 (Post + Comment) and DF-4 (Conversational Coaching)** -- these are extensions of the coaching model.

**Critical path:** TS-2/TS-3 -> TS-1 -> everything else.

Actually -- on reflection, TS-2/TS-3 can be built in parallel with TS-1. The schema for drafts and ideas is additive (new directories and file formats) and doesn't require the coaching rework to be complete. The coaching rework's /coach:write flow will need to reference draft persistence, but the filesystem schema can be defined independently.

**Revised critical path:** TS-2 + TS-3 + TS-1 (parallel) -> TS-4, TS-5, DF-1, DF-2 -> DF-3, DF-4.

---

## Manifest Schema Extensions Required

The content manifest (`content/manifest.md`) needs these additions:

### Ideas Bank Schema
```
| content/ideas/ | Brand-unscoped idea stubs | One .md file per idea |
| content/brands/{name}/ideas/ | Brand-scoped idea stubs | One .md file per idea |
```

### Draft Schema Extension
The existing draft pattern (in /coach:write) needs formalization:
```
| content/brands/{name}/drafts/ | Work-in-progress posts | One .md file per draft |
```

With extended frontmatter adding `status`, `session_notes`, and `sections` fields.

### Writer's Block Prompts
A new reference file:
```
| .claude/plugins/coach/content/coaching/block-prompts.md | Writer's block prompt categories | Single reference file |
```

### Engagement Coaching Reference
A new reference file:
```
| .claude/plugins/coach/content/coaching/engagement-guide.md | Open loops, tension, CTA coaching reference | Single reference file |
```

### Hook Calibration Reference
A new reference file:
```
| .claude/plugins/coach/content/coaching/hook-calibration.md | Controversy scale, emotional driver taxonomy | Single reference file |
```

---

## Feature Prioritization Matrix (Milestone 2)

| Feature | User Value | Implementation Cost | Priority | Rationale |
|---------|------------|---------------------|----------|-----------|
| TS-1: Coaching Rework | CRITICAL | HIGH | P0 | The entire milestone. Without this, nothing else makes sense. |
| TS-2: Saved Drafts | HIGH | MEDIUM | P1 | Coaching model requires multi-session persistence. |
| TS-3: Ideas Bank | HIGH | MEDIUM | P1 | Central to the coaching workflow -- ideas need a home. |
| TS-4: Brain Dump Parsing | MEDIUM-HIGH | MEDIUM | P1 | Natural extension of ideas bank. |
| TS-5: Writer's Block Prompts | MEDIUM | LOW | P1 | Low cost, high value for coaching UX. Reference file + integration. |
| DF-1: Engagement Coaching | HIGH | MEDIUM-HIGH | P2 | Significant value but requires coaching rework to be complete first. |
| DF-2: Hook Calibration | MEDIUM-HIGH | MEDIUM | P2 | Novel feature, needs coaching mode to land properly. |
| DF-3: Post + Comment Pairing | MEDIUM | MEDIUM | P2 | Valuable but not blocking. Can be added after core coaching works. |
| DF-4: Conversational Coaching | MEDIUM | LOW-MEDIUM | P2 | Mostly system prompt work. Depends on coaching mode being stable. |

**Priority key:**
- P0: The milestone IS this feature
- P1: Required for the coaching experience to feel complete
- P2: Enhances the coaching experience, can follow core work

---

## Sources

### Coaching vs Generation Patterns
- [Socratic AI -- Ethical AI to amplify human creativity](https://socraticai.co/) -- Core framework for coaching philosophy [MEDIUM confidence -- single authoritative source]
- [Socratic AI: The debate-based Writing Method -- Sean Shadmand](https://seanshadmand.com/2025/08/21/socratic-ai-the-debate-based-writing-method-to-create-better-content/) -- Practical application of Socratic method for writing [MEDIUM confidence]
- [Princeton NLP -- Socratic Method for Self-Discovery in LLMs](https://princeton-nlp.github.io/SocraticAI/) -- Academic validation of Socratic coaching in LLMs [MEDIUM confidence]
- [Ryan P Smith -- Socratic Coach prompt for ChatGPT](https://thatryanp.medium.com/my-go-to-prompt-for-chatgpt-socratic-coach-7bf0dd2c01ec) -- Practical prompt patterns [LOW confidence -- single blog post]

### Ideas Bank and Brain Dump
- [How to Turn a Brain Dump into Strategy Using AI -- Anchor Change](https://anchorchange.substack.com/p/how-to-turn-a-brain-dump-into-a-strategy) -- 5-step brain dump workflow [MEDIUM confidence]
- [Second Brain Systems for Content Creators](https://www.automateed.com/second-brain-systems-for-content-creators) -- C.O.D.E. framework and idea capture patterns [MEDIUM confidence]
- [Kortex AI -- Second Brain Platform](https://aidigitalbox.com/2025/05/16/kortex-ai-second-brain-platform-for-content-creators/) -- Idea capture and correlation features [LOW confidence]

### Engagement and Open Loops
- [Jay Acunzo -- Open Loops: A Tiny Technique](https://jayacunzo.com/blog/open-loops-a-simple-technique-to-make-your-stories-more-gripping) -- 6-type open loop taxonomy [MEDIUM confidence]
- [Ship30for30 -- 85 Open Loop Methods](https://www.ship30for30.com/post/85-open-loop-methods-to-hook-your-reader-and-keep-their-attention) -- 12-category open loop framework [MEDIUM confidence]
- [LinkedIn Algorithm 2026 -- River Editor Blog](https://rivereditor.com/blogs/2026-linkedin-algorithm-what-works-300-posts-tested) -- Current LinkedIn algorithm behavior [MEDIUM confidence]
- [LinkedIn 2026: Engagement Bait Era is Over -- Future](https://future.forem.com/synergistdigitalmedia/linkedins-2026-algorithm-the-engagement-bait-era-is-finally-over-68) -- Algorithm penalty for engagement bait [MEDIUM confidence]

### Hook Emotional Drivers
- [9 Emotional Hooks -- Search Engine Journal](https://www.searchenginejournal.com/emotional-hooks-content/237469/) -- 9 emotional hook categories [MEDIUM confidence]
- [Science of Hooks -- Better Content Club](https://thebettercontentclub.com/the-science-of-hooks-creating-content-that-stops-the-scroll) -- Pattern interruption, loss aversion, relevance [MEDIUM confidence]
- [10 Psychological Hooks -- Cognition Today](https://cognitiontoday.com/write-10x-better-with-these-10-psychological-hooks-how-to/) -- Cognitive ease, emotional resonance, intellectual engagement framework [MEDIUM confidence]

### LinkedIn Comment Strategy
- [LinkedIn Commenting Tips -- Octopus CRM](https://octopuscrm.io/blog/linkedin-commenting/) -- Comment-first approach [LOW confidence]
- [LinkedIn Comment Strategy 2025 -- Louise Brogan](https://louisebrogan.com/linkedin-comments/) -- Golden hour, strategic commenting [MEDIUM confidence]
- [LinkedIn Content Strategy 2026 -- Supergrow](https://www.supergrow.ai/blog/linkedin-content-strategy) -- Algorithm rewards for meaningful comments [MEDIUM confidence]

---
*Feature research for: Milestone 2 -- Coaching Experience*
*Researched: 2026-02-27*
*Supersedes: 2026-02-26 Milestone 1 feature research (retained below the fold for reference)*
