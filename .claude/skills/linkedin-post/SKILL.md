---
name: linkedin-post
description: Generate a LinkedIn post for the active brand. Use when the user wants to create a LinkedIn post.
user-invocable: true
argument-hint: [topic] [--pillar N] [--framework LN] [--persona name]
allowed-tools: Read, Write, Glob, Grep, WebSearch, WebFetch
---

# Skill: Generate LinkedIn Post

## Instructions

When the user invokes `/linkedin-post`, generate a complete LinkedIn post for the active brand following this workflow.

**Default active brand**: ai-social-media-manager (`brands/ai-social-media-manager/`). For other brands, specify `--brand [name]`.

### Step 1 — Load Context
ALWAYS read these files from the active brand before generating any content:
- `brands/[brand]/brand-voice.md` — voice, identity, golden rules
- `brands/[brand]/audience-personas.md` — target personas
- `brands/[brand]/tone-guide.md` (or `tono-infotainment.md` for legacy brands) — tone, humor, linguistic patterns
- `framework/ai-detection-signals.md` — how to write posts that don't read as AI-generated: substance test, structural tells (English and Italian), vocabulary, humanization pass, pre-publish check. Read it in full before drafting
- `framework/linkedin-playbook.md` — 2026 platform rules, length, CTA rules, template rules and the pre-publishing checklist (the L1-L8 templates themselves are in `framework/content-frameworks.md`)
- 2-3 recent posts with `status: published` from `brands/[brand]/content-library/linkedin/`, to match the brand's real vocabulary and level of detail (not their devices: see section 8 of the AI guide). Skip drafts: they are model output, and imitating them feeds the model's own habits back into the next post
- `brands/[brand]/ai-calibration.md` if it exists: before/after pairs from the brand's own drafts

### Step 2 — Online Research on the Topic
If the inputs lack a first-hand detail, run Step 3c (ask the user) before this research: the answer decides what is worth researching. Then search for fresh data and inspiration:

**2a) Recent data and statistics**
Use `WebSearch` to find up-to-date data on the topic:
- Reports and statistics from authoritative sources (McKinsey, Gartner, LinkedIn Economic Graph, etc.)
- Recent academic research or surveys on the topic
- Market-specific data where possible

**2b) Viral content on the same topic**
Use `WebSearch` to find:
- Viral LinkedIn posts on the same subject
- Angles and hooks that generated engagement
- How other creators in the same niche approach the topic

**2c) Research synthesis**
Summarize findings into:
- 1-3 data points/statistics with source (to use in the post)
- 1-2 original angles from the research
- Patterns from viral content (what works, what to avoid). Take the angle and the format idea, not the sentence devices: many viral posts in 2026 are dense with the AI tells listed in the AI guide

**Note**: if research doesn't produce relevant results, proceed without external statistics: the post rests on the brand's first-hand detail, and every number still needs a source.

### Step 3 — Parse Arguments
The user provides a topic (required) and optionally:
- `--pillar N` (1-N, per the brand's `content-pillars.md`): select the content pillar. If omitted, choose the most appropriate
- `--framework LN` (L1-L8): select the LinkedIn framework. If omitted, choose the best fit
- `--persona name`: target persona. Default: auto-select based on topic

If needed, also read:
- `brands/[brand]/content-pillars.md` — for the pillar
- `framework/content-frameworks.md` — for the framework
- `brands/[brand]/framework-examples.md` — for brand-specific examples

### Step 3b — Detect Language
Determine the language for the post:
1. Read the language from the brand's `brand-voice.md` (a `Language:` field or a `Language` heading)
2. If specified, use that language without asking
3. If not specified, detect the language of the conversation
4. If the user is speaking a language different from English and no brand language is set, ask: "I notice you're speaking [language]. Should I generate this post in [language]?"

### Step 3c — Collect First-Hand Material (substance test)
LinkedIn filters posts that are "polished but lack substance" (see `framework/ai-detection-signals.md` section 1). Research data alone does not make a post un-fakeable. Before drafting, run the substance test (section 2 of that file) on what you have:
- **S1 — author/brand-only detail**: a number with its context, a name (tool, file, client type, version), a date, a place, a failure and its cost, an internal artifact, or something not yet verified. Look in the user's brief, the brand files and the brand's `content-library/`.
- **S2 — a point of view** a competent peer could disagree with.
- **S3 — a stake**: what it cost, what changes for the reader, what happens next.

If S1 is missing, ask the user one or two concrete questions before writing ("Which number did you see before and after?", "Which tool or file was it?", "What did it cost?"). If they want a draft anyway, write it with visible placeholders like `[TO CONFIRM: ...]` and list them in the Notes. **Never invent anecdotes, numbers, clients, quotes or experiences**, including "illustrative" ones.

### Step 4 — Generate the Post
Fill in the selected framework template with the provided topic. The template is a skeleton: rewrite its connecting words in the brand's voice. The post must:
1. Open with a first line under ~80 characters (0-40 did best in the playbook's data), with the whole hook inside the first ~140 characters (what shows before "see more")
2. Put the author's point of view or action (what they think or did) in the first two lines. Place the first-hand detail (Step 3c) where the template puts it, or in the hook when the detail is the hook
3. Provide genuine value even without mentioning the brand
4. Use the brand's tone as defined in the tone guide, and the brand's real vocabulary from `content-library/`
5. Have the brand as an implicit solution (not the subject)
6. Close with at most one question that only this post could ask, or no question. Never "Thoughts?", "Agree?", "E tu? Cosa ne pensi?", "comment KEYWORD", "tag a colleague", "DM me": LinkedIn deprioritizes engagement bait since March 2026
7. Have 0-2 hashtags at the end (they don't affect distribution)
8. Aim for 1,000-1,800 characters; shorter is fine when the content is complete. Never pad
9. Be written in the language determined in Step 3b (technical terms in English where natural)
10. Use data from the research (Step 2) only with source and year; the post rests on the first-hand detail, not on the statistic
11. The target persona must see themselves in this content: the post should trigger "this is exactly my experience". If the reader thinks "cool" but not "this is me", rewrite from the reader's perspective
12. A link only if the click is the goal, in the body or in the first comment, chosen on purpose (both cost some reach; see the playbook)

### Step 5 — Humanization Pass, AI Check, Playbook Checklist
Run these in order.

**5a) Humanization pass and AI check** (`framework/ai-detection-signals.md`):
1. Run the humanization pass (section 6) on the draft, step by step. It edits the draft; it never adds invented material.
2. Then answer all 12 items of the Pre-publish AI check (section 7) with yes/no, quoting the line that fails for any "no". Fix and re-run until every item is "yes". Item 1 may stay "pending" while `[TO CONFIRM: ...]` placeholders remain: deliver the draft marked not ready to publish, with the placeholders listed. Never turn "pending" into "yes" by guessing.
3. The items that most often fail in this system's drafts: negation pivots ("Il problema non è X. Il problema è Y"), question-then-reveal ("Il risultato?"), colon reveals ("Risultato:"), arrow bullets, aphorism closers and generic closing questions. Check these first.

When a brand file (rule or example) or a template conflicts with the guide or the playbook on devices or format, the framework files win (section 8 of the guide).

**5b) Playbook checklist**: answer every item of the Pre-Publishing Quality Checklist in `framework/linkedin-playbook.md`. Its voice item is the AI check you just ran. Quote the failing line for any "no" and rewrite.

### Step 6 — Present the Post
Present the finished post with these metadata:

```
## LinkedIn Post — [Brand]

**Pillar**: [number and name]
**Framework**: [code and name]
**Target persona**: [name]
**Brand level**: [0-4]
**Funnel**: [TOFU/MOFU/BOFU/BRAND]
**Research sources**: [list of sources used]

---

[COMPLETE POST]

---

**Characters**: [count] · **First line**: [count]
**First-hand detail**: [the S1 detail and where it came from: brief, brand file, content-library, or "user to confirm"]
**To confirm**: [every `[TO CONFIRM: ...]` placeholder left in the post, or "none"]
**Notes**: [any notes on timing, context, variants]
```

Also suggest the first comment if useful (a link, the source of a statistic, or context that didn't fit). Replies to comments are written by the author, never drafted in bulk.

### Step 7 — Save to Archive
Save the post to `brands/[brand]/content-library/linkedin/YYYY-MM/YYYY-MM-DD-slug.md` with frontmatter:

```yaml
---
date: YYYY-MM-DD
pillar: N
framework: LN
persona: name
brand_level: N
funnel: TOFU|MOFU|BOFU|BRAND
topic: "short description"
sources: []
status: draft
---
```

Tell the user to set `status: published` (and paste the final text) once the post is live: only published posts are used as the brand's voice reference in Step 1.

### Step 8 — Offer Variations
After presentation, offer:
1. "Want a version with a different hook?"
2. "Want a video companion for this post? Use `/video-script`"
3. "Want a carousel version? Use `/carousel`"
4. "Want a version for a different persona?"

## Invocation Examples
- `/linkedin-post "why single prompts produce generic posts"` — generate a post on the topic with automatic pillar, framework, and persona
- `/linkedin-post "rewriting the same AI draft for the third time" --pillar 3 --framework L8` — infotainment post with Shared Frustration
- `/linkedin-post "LinkedIn's 2026 rules on AI-written posts" --pillar 1 --persona marco` — TOFU post for a founder persona
- `/linkedin-post "setting up a brand in one afternoon" --framework L5` — narrative case study
