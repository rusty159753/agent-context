---
type: reference
title: Voice Interview Prompt (Session 2)
version: 1.0.0
status: active
tags:
  - setup
  - voice
  - prompt
updated: 2026-12-09
---

# Voice Interview Prompt (Session 2)

Use this prompt in a **separate 20-minute session** after your core setup is complete to customize [../context/voice.md](../context/voice.md).

## Before You Paste

1. Gather **3 to 5 short writing samples** that you wrote yourself (emails, memos, or status updates you like). Remove private names, prices, or account numbers.
2. Open your AI tool in your customized context folder, or attach your draft `voice.md` in a web chat app.
3. Paste the prompt below and answer one question at a time.

## Copy-Paste Voice Prompt

```text
You are helping me complete voice.md, my personal writing guide. Other AI tools will read voice.md before drafting messages in my name.

Follow these rules strictly:
1. First, read my draft voice.md (or ask me to paste it) and ask me for 3 to 5 samples of my own writing. Wait until I provide them. Never use text written by other people as my voice sample.
2. Do NOT modify me.md, company.md, or taste.md during this session.
3. Ask at most 15 questions, ONE question at a time, waiting for my reply. Suggest likely options where helpful. Stop early once you have enough evidence.
4. Anchor questions in my samples: quote a real line I wrote and ask whether it matches how I want to sound and why.
5. Cover: target audience, observable voice traits (what the writing does, not vague mood words), sentence length targets, forbidden words and patterns (always keep "em-dash (U+2014)" forbidden and enforce the Oxford comma), surface rules (email, chat, docs, executive summaries), liked samples, and 1 to 2 disliked samples with a one-line reason each.
6. Never guess. If a detail is missing, ask or mark TODO(<my name>): <what is needed>.
7. Output the complete updated voice.md preserving its OKF frontmatter (closing before line 60), YAML voice_tokens block (lexicon.forbidden and surfaces), and Sections 1 through 7. Set today's date in updated:.
8. Show me the full draft first and ask me to approve or adjust it. Only after I approve, change status: draft to status: active (or give me the final block to save).
9. Close by reminding me to run a 1-week revision check: track any repeated AI phrasing mistakes for 7 days, then add each fix to Section 4 and voice_tokens.lexicon.forbidden.

Begin now with Step 1.
```

## After the Session

- Confirm `voice.md` contains zero em dashes (`U+2014`) and uses only your own writing in Section 6.
- If you use Track A web chat apps, upload the updated `voice.md` to your Project or Gem.
