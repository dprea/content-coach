# Feature Landscape: v5.0 Saved Posts

**Domain:** Content coaching plugin -- draft-to-published-post lifecycle and dual-purpose content archive
**Researched:** 2026-03-05
**Confidence:** HIGH (this is an internal refactoring of an existing, well-understood system with clear boundaries)

---

## Context

The coach plugin already has three content types per brand:

1. **Writing samples** (`samples/`) -- verbatim posts used for voice calibration during coaching sessions
2. **Best-performing posts** (`best-posts/`) -- top posts with "Why It Worked" annotations used as quality benchmarks
3. **Saved drafts** (`drafts/`) -- WIP posts with lifecycle states (stub, in-progress, review, final) and coaching history

The v5.0 milestone renames "writing samples" to "saved posts" and connects the draft lifecycle to the saved post archive. When a draft reaches `final`, the coach offers to save it as a published post -- creating a clean copy without coaching history. The saved posts directory then serves dual purpose: publishing record (what I posted, when, where) AND voice calibration reference (coach reads these for voice/style).

This is NOT a new content type. It is a rename plus a new transition path into an existing content type. The feature surface is small but the edge cases matter.

---

## Table Stakes (Must Have for Saved Posts to Work)

Features the user expects to work correctly. Missing any of these makes the rename feel broken or incomplete.

### TS-1: Directory Rename -- `samples/` to `saved-posts/`

| Aspect | Detail |
|--------|--------|
| What | Rename all `content/brands/{name}/samples/` directories to `content/brands/{name}/saved-posts/` |
| Why Expected | The word "sample" implies external content pasted in. "Saved post" correctly describes both pasted historical posts AND auto-transitioned drafts. The directory name must match the concept. |
| Complexity | LOW |
| Dependencies | Every file that references `samples/` must be updated: vault SKILL.md (Workflow A paths, glob patterns, library count), write SKILL.md (voice calibration loading), agent coach.md (if referenced), content manifest.md (schema and directory table), setup SKILL.md (directory creation), brands SKILL.md (if referenced) |
| Notes | User data directories are gitignored. Existing users must rename their own `samples/` directories manually or be told to do so. The plugin code changes; user migration is a documentation/messaging concern. |

### TS-2: Vault Workflow A Relabeling -- "Writing Sample" to "Saved Post"

| Aspect | Detail |
|--------|--------|
| What | Update vault SKILL.md Workflow A: menu text, prompts, confirmation messages, and file paths all change from "writing sample" to "saved post" |
| Why Expected | If the directory is `saved-posts/` but the vault UI still says "Writing Sample," the experience is incoherent. Labels must match the concept everywhere the user sees them. |
| Complexity | LOW |
| Dependencies | TS-1 (directory rename must happen first or simultaneously) |
| Notes | The vault menu becomes: "1. Saved post -- a published post for your voice library" (was: "1. Writing sample -- a voice reference for calibration"). The actual workflow (paste text, collect metadata, save file) is identical -- only labels change. |

### TS-3: Schema Update -- `saved-posts/` in Content Manifest

| Aspect | Detail |
|--------|--------|
| What | Update manifest.md "Writing Sample Schema" to "Saved Post Schema." Update the directory structure table to show `saved-posts/` instead of `samples/`. |
| Why Expected | The manifest is the single source of truth for content schemas. If it still says "samples/" while the code says "saved-posts/", any skill reading the manifest for schema guidance will produce inconsistent behavior. |
| Complexity | LOW |
| Dependencies | TS-1 |
| Notes | The schema itself (frontmatter fields: brand, platform, date, topic) does not change. Only the directory name and section heading change. |

### TS-4: Voice Calibration -- Read from `saved-posts/`

| Aspect | Detail |
|--------|--------|
| What | Update write SKILL.md Step 2 Part A to Glob `content/brands/{name}/saved-posts/*.md` instead of `content/brands/{name}/samples/*.md` when loading voice reference files |
| Why Expected | Voice calibration is the reason saved posts exist. If the write skill still looks in `samples/` after the rename, it will find nothing and report "No writing samples found" even when saved posts exist. This is a functional break, not a cosmetic issue. |
| Complexity | LOW |
| Dependencies | TS-1 |
| Notes | The messaging should also update: "No saved posts found for {brand}. Coaching will be based on your profile's voice and golden sentences. Add saved posts with `/coach:vault {brand}` for better voice matching." |

### TS-5: Auto-Transition Prompt -- Coach Asks to Save When Draft Reaches `final`

| Aspect | Detail |
|--------|--------|
| What | When the write skill updates a draft's status to `final` (Step 7), the coach asks: "Save as a published post? I'll create a clean copy in your saved posts library and remove this draft." If yes, execute the transition. If no, leave the draft as `final` in drafts/. |
| Why Expected | This is the core new behavior. The current write skill says "Save as a writing sample: `/coach:vault {brand}`" at Step 7 -- a manual handoff that requires the user to run a separate command, re-paste their text, and re-enter metadata. Auto-transition eliminates that friction. The user already wrote the post, the metadata already exists in the draft frontmatter, and the coach has all the information needed to create the saved post file. |
| Complexity | MEDIUM |
| Dependencies | TS-1 (saved-posts directory), TS-3 (schema) |
| Notes | The prompt must happen AFTER the draft is saved as `final`, not before. The draft must be in a stable state before the transition is offered. See edge cases in TS-7. |

### TS-6: Clean Copy Creation -- Draft Content Without Coaching History

| Aspect | Detail |
|--------|--------|
| What | When auto-transitioning, the saved post file contains ONLY the clean post content (Hook + Body + CTA assembled as continuous text) with the saved post frontmatter (brand, platform, date, topic). No coaching history. No section headers (## Hook, ## Body, ## CTA). No draft metadata (status, emotion, goal, source_idea). |
| Why Expected | Saved posts are voice calibration references. The coach reads them during future sessions to understand the author's style. Coaching history, status fields, and section scaffolding are noise that pollute voice calibration. The saved post should look exactly like what was published -- clean, continuous text, as if the author had pasted it via /coach:vault. |
| Complexity | MEDIUM |
| Dependencies | TS-5 (auto-transition prompt) |
| Notes | The assembly logic: read the draft file, extract content from ## Hook, ## Body, and ## CTA sections (stripping the H2 headers themselves), join with appropriate whitespace, and save as the body of the new saved post file. The "Comment on Original" section (from reaction posts) should NOT be included -- it is not part of the published post. However, it could optionally be preserved as a note. See DF-3. |

### TS-7: Draft Removal After Transition

| Aspect | Detail |
|--------|--------|
| What | After successfully creating the saved post file, delete the draft file from `drafts/`. |
| Why Expected | If both files persist, the system has duplicate content: a draft at `final` status and a saved post with the same text. The draft served its purpose (coaching scaffold). Now that the content has graduated to the publishing record, the draft should be removed to avoid confusion and duplicate voice calibration reads. |
| Complexity | LOW |
| Dependencies | TS-6 (clean copy must exist before draft is removed) |
| Notes | The operation order is critical: (1) create saved post, (2) verify saved post exists and is correct, (3) delete draft. Never delete first. If the saved post creation fails for any reason, the draft must remain intact. This is a "create then delete" pattern, not a "move" pattern. |

### TS-8: Slug Generation for Auto-Transitioned Posts

| Aspect | Detail |
|--------|--------|
| What | When auto-transitioning, generate the saved post filename slug from the draft's `topic` frontmatter field, using the same slug rules as vault Workflow A (lowercase, hyphens, strip non-alphanumeric, truncate to 50 chars, deduplicate). |
| Why Expected | The saved post needs a filename. The draft already has a topic. Using the same slug logic ensures consistency between manually vaulted posts and auto-transitioned posts. |
| Complexity | LOW |
| Dependencies | TS-5 |
| Notes | The draft slug and the saved post slug will often be identical or very similar (both derived from the topic). This is fine -- they live in different directories. However, if a saved post with the same slug already exists (unlikely but possible if the user previously vaulted a post on the same topic), the deduplication suffix (-2, -3) must apply. |

### TS-9: Idea Backlink Preservation

| Aspect | Detail |
|--------|--------|
| What | When a draft is removed after auto-transition, any idea file that has `promoted_to: {draft-filename}` still points at a file that no longer exists. The link becomes stale. |
| Why Expected | The ideas bank uses bidirectional linking: ideas link forward to drafts via `promoted_to`, and drafts link back to ideas via `source_idea`. If the draft is deleted, the forward link from the idea is broken. |
| Complexity | LOW |
| Dependencies | TS-7 (draft removal) |
| Notes | Two reasonable approaches: (A) Update the idea's `promoted_to` field to point at the saved post file instead. This preserves the chain: idea -> saved post. (B) Leave the stale link. The idea is already `promoted-to-draft` status; the author can see their idea became a post by checking their saved posts library. Recommend approach (A) -- updating the backlink is a single Edit call and maintains data integrity. Also update the idea status from `promoted-to-draft` to something like `published` or leave as-is (since "promoted-to-draft" already means "this idea became content"). Recommend leaving status as `promoted-to-draft` since adding a new status value has ripple effects. Just update the `promoted_to` field to the new saved post filename. |

---

## Differentiators (Nice to Have, Adds Value)

Features that are not required for the core rename and auto-transition to work, but add polish and address the dual-purpose nature of saved posts.

### DF-1: Source Tracking -- `source` Field on Saved Posts

| Aspect | Detail |
|--------|--------|
| What | Add an optional `source` field to the saved post schema. Values: `vault` (manually added via /coach:vault), `draft` (auto-transitioned from a coached draft). |
| Value | Distinguishes posts the author pasted in from external sources vs. posts that went through the full coaching pipeline. Enables future features like "show me all my coached posts" or "what percentage of my saved posts were coached vs. imported?" |
| Complexity | LOW |
| Dependencies | TS-3 (schema update) |
| Notes | For manually vaulted posts, set `source: vault`. For auto-transitioned posts, set `source: draft`. Existing saved posts without a `source` field are implicitly `vault` (backward compatible). This is a pure metadata addition -- no behavior changes. |

### DF-2: Confirmation Summary Before Transition

| Aspect | Detail |
|--------|--------|
| What | Before executing the auto-transition, show the user a preview: the saved post frontmatter that will be written, the first few lines of the clean post content, and the file path where it will be saved. Ask for explicit confirmation. |
| Value | Prevents surprise. The user sees exactly what will be archived and can catch errors (wrong date, wrong platform) before the draft is removed. Aligns with the coaching philosophy: the coach presents, the author decides. |
| Complexity | LOW |
| Dependencies | TS-5, TS-6 |
| Notes | Keep the preview brief -- frontmatter + first ~3 lines of post content + file path. Do not show the entire post (they just wrote it; they know what it says). |

### DF-3: Reaction Post Comment Handling

| Aspect | Detail |
|--------|--------|
| What | When auto-transitioning a reaction post draft (one that has a "## Comment on Original" section), offer to save the comment text alongside the post in the saved post file, or discard it. |
| Value | Reaction posts include both a standalone post and a comment on the original. The standalone post is the published content; the comment is supplementary context. Some users may want the comment preserved as a note; others will not care. |
| Complexity | LOW |
| Dependencies | TS-6 |
| Notes | If preserved, format as a brief note at the end of the saved post body, separated by a horizontal rule. Something like: `---` followed by `*Comment on {author}'s post: {comment text}*`. If discarded, just save the standalone post content. Default to discarding (simpler), but ask if a "Comment on Original" section is detected. |

### DF-4: Draft Count Update After Transition

| Aspect | Detail |
|--------|--------|
| What | After auto-transition, the write skill's next-steps message should reflect the updated counts: "Saved to your library ({N} saved posts for {brand}). No active drafts remaining." or "Saved to your library. You still have {N} drafts in progress." |
| Value | Closure. The user knows the transition completed and has a sense of their current state. |
| Complexity | LOW |
| Dependencies | TS-5, TS-7 |
| Notes | This is a messaging enhancement, not a feature. Count saved posts via Glob after saving; count remaining drafts via Glob after deletion. |

### DF-5: Date Override on Transition

| Aspect | Detail |
|--------|--------|
| What | When auto-transitioning, the saved post's `date` field defaults to the draft's `date` from frontmatter. But the coach asks: "Published today ({today's date}), or a different date?" since the draft date reflects when writing started, not necessarily when the post was published. |
| Value | The saved post's date should reflect the publication date for the publishing record purpose, not the draft creation date. A post started two weeks ago but published today should be dated today. |
| Complexity | LOW |
| Dependencies | TS-5 |
| Notes | Keep it lightweight. Present the date with a simple question, accept "yes" or a new date. Do not make this a blocking form field. If the user says nothing or confirms, use today's date. This matches the vault Workflow A behavior where the user provides the publication date. |

### DF-6: Bulk Vault of Existing `final` Drafts

| Aspect | Detail |
|--------|--------|
| What | A one-time utility flow: if the user has existing drafts with `final` status from before v5.0, the vault skill could offer to transition them to saved posts in bulk. |
| Value | Addresses the migration gap. Users who have been using the coach pre-v5.0 may have accumulated final drafts that were never vaulted. Rather than manually running /coach:vault for each, a batch option processes them all. |
| Complexity | MEDIUM |
| Dependencies | TS-5, TS-6, TS-7 |
| Notes | This is a migration convenience, not a core feature. It could be a one-time prompt during the first session after the v5.0 update: "I found {N} final drafts that haven't been saved to your library. Want to save them now?" Process each one using the same auto-transition logic. Defer this if the user has zero final drafts (likely, since the plugin is new). |

---

## Anti-Features (Things to Deliberately NOT Build)

Patterns that seem helpful but would violate the coaching philosophy, add unnecessary complexity, or create maintenance burden.

### AF-1: Automatic Transition Without Asking

| What to Avoid | Automatically creating a saved post the moment a draft reaches `final` without asking the user. |
| Why It Seems Good | "Less friction! The user doesn't have to confirm." |
| Why It Hurts | The coaching philosophy is that the author makes all decisions. The coach suggests, the author decides. Auto-transitioning without consent removes agency. Some drafts marked `final` may not be intended for publishing (practice exercises, test posts, abandoned ideas). The user must explicitly say "yes, save this." |
| What to Do Instead | TS-5: the coach asks, the user confirms, then the transition happens. One question, one answer. Minimal friction but full control. |

### AF-2: Publishing Integration (Post to LinkedIn/Newsletter)

| What to Avoid | Adding actual publishing capability -- posting to LinkedIn API, sending newsletters, etc. |
| Why It Seems Good | "The user just finished a post; why not publish it right now?" |
| Why It Hurts | Publishing is explicitly out of scope (see PROJECT.md: "Post scheduling -- handled by existing scheduler tool"). Adding API integrations introduces credentials, OAuth flows, rate limits, error handling, and platform-specific formatting that fundamentally change the plugin's complexity. The plugin is a coaching tool, not a scheduling tool. |
| What to Do Instead | The saved post is the handoff point. The user copies the clean text from the saved post and publishes it through their existing workflow (Buffer, LinkedIn directly, newsletter tool, etc.). |

### AF-3: Analytics or Performance Tracking on Saved Posts

| What to Avoid | Adding fields like `impressions`, `engagement_rate`, `comments_count` to the saved post schema, or prompting the user to enter metrics after publishing. |
| Why It Seems Good | "Track which posts performed well over time! Build a performance dashboard!" |
| Why It Hurts | Analytics ingestion is explicitly out of scope (PROJECT.md: "Analytics/metrics ingestion -- user identifies 'best performing' posts manually"). The best-performing posts archive already handles this: when a post performs well, the user saves it to `best-posts/` with a metrics_note and "Why It Worked" annotation. Adding metrics to saved posts duplicates the purpose of best-posts and creates confusion about which archive to check for performance data. |
| What to Do Instead | Saved posts are the complete publishing record. Best-performing posts are the curated highlight reel with annotations. Keep them distinct. When a saved post later proves to be a top performer, the user promotes it to best-posts with /coach:vault Workflow B. |

### AF-4: Draft Archival Instead of Deletion

| What to Avoid | Moving the draft to an `archive/` directory instead of deleting it after auto-transition. |
| Why It Seems Good | "Never lose data! Keep the coaching history forever!" |
| Why It Hurts | The coaching history served its purpose during the writing process. After the post is published, the coaching history has no consumer -- nothing reads it, no skill references it, and the user will never look at it again. Archiving creates an ever-growing `archive/` directory of stale files that the user will feel guilty about not organizing but will never use. Worse, any skill that searches for drafts (write SKILL.md Step 2 Part B) now needs to understand which directory is "active" and which is "archived." |
| What to Do Instead | TS-7: delete the draft after successful saved post creation. If the user wants to preserve coaching history, they can choose not to auto-transition and keep the draft at `final` status indefinitely. The choice is theirs. |

### AF-5: Status Field on Saved Posts (draft, published, archived)

| What to Avoid | Adding a `status` field to the saved post schema with values like `draft`, `published`, `archived`. |
| Why It Seems Good | "Track the lifecycle of saved posts!" |
| Why It Hurts | Saved posts are already published by definition -- they represent content that has been posted or is ready to be posted. Adding a status lifecycle to saved posts duplicates the draft lifecycle and creates a confusing layered state machine (drafts have 4 states, then saved posts have 3 more states). The simplicity of saved posts is their strength: they are static records of published content. They do not change state. |
| What to Do Instead | A saved post is a saved post. If the user wants to track draft progress, that is what `drafts/` is for. Saved posts are the destination, not another pipeline. |

### AF-6: Coaching History Transfer to Saved Posts

| What to Avoid | Carrying the coaching history from the draft into the saved post as a collapsed or hidden section. |
| Why It Seems Good | "Preserve the creative process! Users might want to see how a post evolved." |
| Why It Hurts | Coaching history pollutes voice calibration. The coach reads 2-3 saved posts during write sessions (Step 2 Part A) to calibrate voice. If those files contain coaching metadata ("Hook coaching: controversy gauge at level 2"), the coach's voice calibration is contaminated with coaching artifacts rather than pure author voice. The whole point of TS-6 (clean copy) is to strip this noise. |
| What to Do Instead | TS-6: the saved post is clean text only. If the user genuinely wants to review how a post was coached, they can choose not to auto-transition and keep the draft. Or they can read the coaching history before confirming the transition. |

### AF-7: Versioning or Edit History on Saved Posts

| What to Avoid | Tracking revisions to saved posts (version 1, version 2, etc.) or maintaining edit history. |
| Why It Seems Good | "What if the user edits a saved post later?" |
| Why It Hurts | Saved posts are snapshots. They capture what was published at a point in time. If the user significantly revises a post and republishes it, that is a new saved post. Version tracking adds complexity (diffing, merge conflicts, version selection for voice calibration) without clear value. The filesystem already provides version history via git if the user wants it. |
| What to Do Instead | Each saved post is immutable after creation. If the user edits a post and republishes, they save the new version as a new saved post. |

---

## Feature Dependencies

```
TS-1: Directory Rename (samples/ -> saved-posts/)
  |
  +-- TS-2: Vault Workflow A Relabeling (depends on TS-1)
  +-- TS-3: Schema Update in Manifest (depends on TS-1)
  +-- TS-4: Voice Calibration Path Update (depends on TS-1)
  |
  +-- TS-5: Auto-Transition Prompt (depends on TS-1, TS-3)
       |
       +-- TS-6: Clean Copy Creation (depends on TS-5)
       |    |
       |    +-- TS-7: Draft Removal (depends on TS-6)
       |    |    |
       |    |    +-- TS-9: Idea Backlink Update (depends on TS-7)
       |    |
       |    +-- DF-3: Reaction Post Comment Handling (depends on TS-6)
       |
       +-- TS-8: Slug Generation (depends on TS-5)
       +-- DF-1: Source Tracking (depends on TS-3)
       +-- DF-2: Confirmation Preview (depends on TS-5, TS-6)
       +-- DF-5: Date Override (depends on TS-5)

Independent of auto-transition:
  DF-4: Draft Count Update (depends on TS-5, TS-7)
  DF-6: Bulk Vault of Existing Finals (depends on TS-5, TS-6, TS-7)
```

### Dependency Summary

The rename (TS-1) is the foundation -- everything depends on it. The auto-transition chain (TS-5 through TS-9) is a linear dependency: prompt -> create clean copy -> remove draft -> update backlinks. The differentiators are independent enhancements that attach to specific points in the chain.

---

## Edge Cases for Auto-Transition

These edge cases must be handled explicitly in the implementation.

### EC-1: User Declines to Save

**Trigger:** Coach asks "Save as a published post?" and user says no.
**Behavior:** Draft stays at `final` status in `drafts/`. No saved post created. No draft deleted. The next-steps message changes to the current behavior: "Save as a saved post later: `/coach:vault {brand}`" and "Write another post: `/coach:write {brand}`".
**Notes:** Do not nag. Do not re-ask next session. The user made a choice. If they resume this draft later (it's at `final`), the coach should re-offer the transition since the user may have changed their mind, but only once per session.

### EC-2: Reaction Post with Comment Section

**Trigger:** A draft with a "## Comment on Original" section reaches `final` and the user confirms auto-transition.
**Behavior:** The standalone post content (Hook + Body + CTA) becomes the saved post. The comment section is either discarded (default) or preserved as a note (if DF-3 is implemented). The coach should mention: "I'll save the standalone post. The comment on {author}'s post won't be included in the saved version." If DF-3 is built, add: "Want me to include the comment as a note?"
**Notes:** The reaction comment is ephemeral context -- it was written for a specific moment on someone else's post. It is not part of the author's publishable content and should not pollute voice calibration.

### EC-3: Draft with Missing Sections

**Trigger:** A draft is marked `final` but one or more sections still contain the placeholder text "[Author has not written this section yet]".
**Behavior:** This should not happen in normal flow (the write skill coaches through all sections before reaching `final`). But if it does: the coach should warn before offering auto-transition. "This draft has unwritten sections. Are you sure you want to save it as a published post?" If the user confirms, save what exists (excluding placeholder sections). If placeholder text would result in an empty body, do not offer auto-transition -- just leave it as a final draft.
**Notes:** Defensive handling. Do not block the transition, but do flag the anomaly.

### EC-4: Saved Post Already Exists with Same Slug

**Trigger:** The auto-generated slug from the draft topic matches an existing file in `saved-posts/`.
**Behavior:** Apply the standard deduplication: append `-2` (or `-3`, etc.) to the slug. This is the same behavior as vault Workflow A step A3. No user interaction needed for deduplication -- just tell the user the final filename.
**Notes:** This could happen if the user previously vaulted a post on the same topic, or if they have two drafts with similar topics.

### EC-5: Draft Created from an Idea (Has source_idea)

**Trigger:** A draft with `source_idea: {filename}` reaches `final` and the user confirms auto-transition.
**Behavior:** After creating the saved post and removing the draft, update the source idea's `promoted_to` field to point at the saved post file instead of the now-deleted draft file. This preserves the traceability chain: idea -> saved post.
**Notes:** See TS-9 for full detail. The idea's status remains `promoted-to-draft` (renaming this status to `promoted-to-post` would be a schema change with ripple effects -- defer unless it causes confusion).

### EC-6: User Wants to Edit After Saying "Final"

**Trigger:** User says the draft is final, coach offers auto-transition, but then the user says "actually, I want to change something."
**Behavior:** If the auto-transition has not yet executed (the user is still in the confirmation prompt), simply return to the edit flow. Change the draft status back to `in-progress` or `review`. If the auto-transition has already executed (saved post created, draft deleted), this is more complex -- but unlikely since the confirmation step (DF-2) happens before execution. If it somehow happens: the user would need to create a new draft or edit the saved post file directly.
**Notes:** The confirmation preview (DF-2) serves as a natural pause point where the user can bail out. This edge case is further reason to include DF-2.

### EC-7: File System Error During Transition

**Trigger:** The saved post file creation succeeds but the draft deletion fails (permission error, filesystem issue).
**Behavior:** Warn the user: "Saved post created at {path}, but I couldn't remove the draft file at {path}. You may want to delete it manually to avoid duplicates." Do not retry. Do not crash. The important thing (saved post creation) succeeded; the cleanup (draft deletion) is secondary.
**Notes:** The "create then delete" order (TS-7) ensures the important operation happens first. A stale draft is annoying; a lost post is unacceptable.

---

## MVP Recommendation

For the v5.0 milestone, prioritize:

### Must Ship (Table Stakes)

1. **TS-1: Directory rename** -- Foundation for everything else
2. **TS-2: Vault Workflow A relabeling** -- Coherent user experience
3. **TS-3: Schema update** -- Manifest accuracy
4. **TS-4: Voice calibration path update** -- Prevents functional break
5. **TS-5: Auto-transition prompt** -- The headline feature
6. **TS-6: Clean copy creation** -- Makes the transition meaningful
7. **TS-7: Draft removal** -- Prevents duplicate content
8. **TS-8: Slug generation** -- Files need names
9. **TS-9: Idea backlink update** -- Data integrity

### Should Ship (Low-Cost Polish)

10. **DF-1: Source tracking** -- One field, zero behavior change, enables future queries
11. **DF-2: Confirmation preview** -- Natural pause point, prevents edge case EC-6
12. **DF-5: Date override** -- One question, meaningful for publishing record accuracy

### Defer

13. **DF-3: Reaction post comment handling** -- Edge case within an edge case (reaction posts are a minority of drafts; reaction posts that reach `final` are even rarer). Ship the simple behavior (discard comment) and add the option later if users ask.
14. **DF-4: Draft count update** -- Nice messaging but not critical. Can be added later.
15. **DF-6: Bulk vault of finals** -- Migration convenience for a plugin with few users. Not worth building unless the user has accumulated a backlog of final drafts.

---

## Files That Must Change

A complete inventory of files that reference `samples/` or "writing sample," confirmed by grep across all plugin files.

| File | What Changes | References |
|------|-------------|------------|
| `plugins/coach/skills/vault/SKILL.md` | Workflow A title, menu text, prompts, Glob paths (`samples/` -> `saved-posts/`), file write paths, confirmation messages, description frontmatter | ~12 |
| `plugins/coach/skills/write/SKILL.md` | Step 2 Part A voice calibration Glob path, "No writing samples found" message, "writing samples" in voice rules, Step 7 next-steps: replace manual vault suggestion with auto-transition prompt and flow | ~5 |
| `plugins/coach/content/manifest.md` | Directory structure table, "Writing Sample Schema" heading and description, path references, "Adding a New Brand" section step 3 | ~4 |
| `plugins/coach/agents/coach.md` | Vault skill bridging suggestion: "writing samples, best-performing posts, or proven hooks" | 1 |
| `plugins/coach/skills/brands/SKILL.md` | Brand listing content counts: `samples/*.md` Glob path, `.gitkeep` touch path in brand creation, "Add writing samples" next-step text | 3 |
| `plugins/coach/skills/write/edit-coaching.md` | Step 5 close: "Save as a writing sample: `/coach:vault {brand}`" | 1 |
| `plugins/coach/skills/write/critique-rubric.md` | "Compare sentence length patterns against writing samples" | 1 |
| `plugins/coach/skills/setup/SKILL.md` | Next-steps: "Add writing samples: `/coach:vault [brand]`" | 1 |
| `README.md` | Any mention of "writing samples" in feature descriptions or content directory tree | Check needed |

**Total confirmed references:** ~28 across 8 plugin files, plus README.

---

## Confidence Assessment

| Area | Confidence | Reason |
|------|------------|--------|
| Directory rename scope | HIGH | Grep for `samples/` and "writing sample" across all plugin files gives a complete, confirmed change list |
| Schema change | HIGH | Adding one optional field (source) and renaming the directory -- no structural changes |
| Auto-transition logic | HIGH | The draft schema, saved post schema, and file operations (Read, Write, Edit, Glob) are all well-understood from existing vault and write skill implementations |
| Edge cases | HIGH | All edge cases derive from existing system behavior (reaction posts, idea linking, slug deduplication) -- no novel territory |
| Anti-features | HIGH | Clear alignment with PROJECT.md out-of-scope decisions (no publishing, no analytics, no generation) |

---

## Sources

### Primary (system files -- definitive)
- `plugins/coach/skills/vault/SKILL.md` -- current vault workflow, schema compliance, file save patterns
- `plugins/coach/skills/write/SKILL.md` -- current draft lifecycle, voice calibration loading, Step 7 next-steps
- `plugins/coach/content/manifest.md` -- content schemas, directory structure, field definitions
- `plugins/coach/agents/coach.md` -- agent behavior, skill bridging suggestions
- `plugins/coach/skills/brands/SKILL.md` -- brand listing, content counts, brand creation
- `plugins/coach/skills/setup/SKILL.md` -- setup flow, next-steps messaging
- `plugins/coach/skills/write/edit-coaching.md` -- edit stage close, vault suggestion
- `plugins/coach/skills/write/critique-rubric.md` -- voice evaluation criteria
- `.planning/PROJECT.md` -- out-of-scope decisions, key decisions, milestone definition

### Secondary (domain patterns)
- [CMS state transitions and edge cases -- Veeva Vault](https://platform.veevavault.help/en/gr/2357/) -- lifecycle state patterns, cancel/decline flows
- [Content moderation states -- Drupal](https://www.drupal.org/project/drupal/issues/1123696) -- draft vs published semantics, saving behavior
- [Colorado CMS -- Published vs Draft vs Archived](https://cms.colorado.gov/saving-as-published-vs-draft-vs-archived) -- status transition terminology

---
*Feature research for: v5.0 Saved Posts*
*Researched: 2026-03-05*
*Supersedes: v3.0 FEATURES.md (2026-02-27, distribution documentation features)*
