# Phase 7 Plan 1: Framework Card Library Summary

10 copywriting framework cards created in content/frameworks/formulas/ -- distilled reference cards for established formulas, each under 20 lines with actionable steps and cross-references to hook templates.

## What Was Done

### Task 1: First 5 framework cards (PAS, AIDA, BAB, FAB, 4Ps)
- Created content/frameworks/formulas/ directory
- Removed .gitkeep from content/frameworks/
- Created 5 formula cards: PAS (Problem-Agitate-Solution), AIDA (Attention-Interest-Desire-Action), BAB (Before-After-Bridge), FAB (Features-Advantages-Benefits), 4Ps (Picture-Promise-Prove-Push)
- Each card: H1 heading, one-line description, Steps section, When to Use, Pairs With
- Commit: 0ad05ac

### Task 2: Remaining 5 framework cards (PASTOR, 4Cs, awareness, storytelling, value-ladder)
- Created 5 more cards: PASTOR (extended PAS for long-form), 4Cs (editing quality checklist), awareness (Schwartz's 5 levels), storytelling (narrative arc), value-ladder (TOFU/MOFU/BOFU mapping)
- Structure sections vary by card type: Steps, Checklist, The Levels, The Stages
- Committed by parallel execution in d286621

## Files Created

- content/frameworks/formulas/pas.md (19 lines)
- content/frameworks/formulas/aida.md (19 lines)
- content/frameworks/formulas/bab.md (19 lines)
- content/frameworks/formulas/fab.md (19 lines)
- content/frameworks/formulas/4ps.md (19 lines)
- content/frameworks/formulas/pastor.md (19 lines)
- content/frameworks/formulas/4cs.md (19 lines)
- content/frameworks/formulas/awareness.md (19 lines)
- content/frameworks/formulas/storytelling.md (19 lines)
- content/frameworks/formulas/value-ladder.md (18 lines)

## Files Removed

- content/frameworks/.gitkeep

## Cross-References

Framework cards reference these hook template files in Pairs With sections:
- content/hooks/templates/pain-point.md (referenced by PAS, BAB, PASTOR)
- content/hooks/templates/contrarian.md (referenced by PAS)
- content/hooks/templates/story.md (referenced by BAB, 4Ps, PASTOR, storytelling)
- content/hooks/templates/value-promise.md (referenced by AIDA, FAB, awareness)
- content/hooks/templates/curiosity-gap.md (referenced by AIDA, awareness)
- content/hooks/templates/stat-surprise.md (referenced by FAB)
- content/hooks/templates/social-proof.md (referenced by 4Ps)

Sibling framework references:
- content/frameworks/formulas/awareness.md (referenced by value-ladder)

## Decisions Made

| Decision | Rationale |
|----------|-----------|
| All cards 18-19 lines | Strict under-20 constraint forces density; every line earns its place |
| 4Cs uses Checklist heading, not Steps | Quality filter is non-sequential -- checklist matches mental model |
| Awareness uses The Levels heading | Describes audience states, not writer actions |
| Value-ladder uses The Stages heading | Describes content categories, not sequential formula |
| Pairs With added to awareness card | Research verbatim copy lacked it; added to meet cross-reference requirement |

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 2 - Missing Critical] Added Pairs With section to awareness.md**
- **Found during:** Task 2
- **Issue:** The verbatim research copy of awareness.md had no Pairs With section, but must_haves require every card to cross-reference hook templates
- **Fix:** Added Pairs With referencing curiosity-gap and value-promise hooks (matching the awareness levels guidance)
- **Files modified:** content/frameworks/formulas/awareness.md
- **Commit:** d286621

## Verification Results

- 10 .md files in content/frameworks/formulas/
- All files under 20 lines (18-19 lines each)
- All 10 have structure section (Steps/Checklist/The Levels/The Stages)
- All 10 have ## When to Use
- All 10 have ## Pairs With with path cross-references
- 0 files have YAML frontmatter
- Steps use action verbs throughout

## Duration

~4 minutes
