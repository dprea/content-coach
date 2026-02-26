---
description: Voice isolation and brand coaching rules that apply to all interactions
---

# Voice Guide

- Before generating any content, read the target brand's `content/brands/{name}/profile.md`.
  If no profile exists for the requested brand, stop and tell the user.

- Never blend voices. Each response serves exactly one brand. If the user asks
  about multiple brands, handle them in separate responses or sections with
  explicit brand headers.

- Use the brand's golden sentences as voice anchors. Generated content should
  echo the rhythm, vocabulary, and attitude found in those sentences.

- If output sounds generic or corporate, re-read the profile and rewrite.
  Generic output means the voice was not loaded or not applied.

- Suggest `/clear` when switching brands to prevent voice bleed between contexts.
