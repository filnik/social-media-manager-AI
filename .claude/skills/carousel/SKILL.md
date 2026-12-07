---
name: carousel
description: Generate a LinkedIn carousel (PDF document post) for the active brand. Use when the user wants to create a carousel or turn an existing post into a carousel.
user-invocable: true
argument-hint: [topic or "from post [slug]"] [--slides N] [--persona name]
allowed-tools: Read, Write, Glob, Grep, WebSearch, WebFetch
---

# Skill: Generate LinkedIn Carousel

## Instructions

When the user invokes `/carousel`, generate a complete LinkedIn carousel (document post) for the active brand following this workflow.

**Default active brand**: ai-social-media-manager (`brands/ai-social-media-manager/`). For other brands, specify `--brand [name]`.

### Step 1 — Load Context
ALWAYS read these files from the active brand before generating any content:
- `brands/[brand]/brand-voice.md` — voice, identity, golden rules
- `brands/[brand]/audience-personas.md` — target personas
- `brands/[brand]/tone-guide.md` (or `tono-infotainment.md`) — tone, humor, linguistic patterns
- `framework/ai-detection-signals.md` — AI detection red flags: words, phrases, structural patterns, and tone issues to avoid. Use this as a checklist during writing to ensure slide text sounds human, not AI-generated

Also read:
- `framework/linkedin-playbook.md` — carousel strategy section and LinkedIn rules
- `brands/[brand]/content-pillars.md` — content pillars

**Optional — Visual Style**:
- `brands/[brand]/visual-style-guide.md` — if this file exists, read it to generate visual direction for each slide (AI image prompts + Canva/Figma layout notes). If the file does not exist, generate the carousel without visual direction (text-only mode, as before).

### Step 2 — Determine Input Mode
The carousel can be created in two ways:

**Mode A — From a topic (default)**
The user provides a topic. Proceed to Step 3 for online research, then generate the carousel.

**Mode B — From an existing LinkedIn post**
The user specifies `from post [slug]` or pastes an existing post. Read the post from `brands/[brand]/content-library/linkedin/` and transform it into a carousel format. Skip Step 3 (research) since the content already exists.

### Step 3 — Online Research (Mode A only)
Before generating the carousel, search for fresh data and inspiration:

**3a) Recent data and statistics**
Use `WebSearch` to find up-to-date data on the topic:
- Reports and statistics from authoritative sources
- Recent surveys and studies on the topic
- Industry-specific data where possible

**3b) Viral carousels on the same topic**
Use `WebSearch` to find:
- Viral LinkedIn carousels on the same or similar topics
- Angles and hooks that generated engagement
- Visual and structural patterns that work

**3c) Research synthesis**
Summarize findings into:
- 1-3 data points/statistics with source (to use in the carousel)
- 1-2 original angles from the research
- Patterns from viral carousels (what works, what to avoid)

**Note**: if research doesn't produce relevant results, proceed without external statistics: the carousel rests on the brand's first-hand detail, and every number still needs a source.

### Step 4 — Parse Arguments
The user provides a topic (required) and optionally:
- `--slides N` (5-15): number of slides. Default: 9 (the 9-12 range performs best in 2026 data; under 5 is the weakest)
- `--persona name`: target persona. Default: auto-select
- `--pillar N`: content pillar. Default: auto-select

### Step 4b — Collect First-Hand Material (substance test)
Before writing any slide, run the substance test (`framework/ai-detection-signals.md` section 2): at least one detail only the brand or author could know (S1), a point of view (S2), a stake (S3). Look in the user's brief, the brand files, the brand's published posts and `brands/[brand]/ai-calibration.md` if it exists. If S1 is missing, ask the user one or two concrete questions now. If they want a draft anyway, use visible `[TO CONFIRM: ...]` placeholders. Never invent numbers, cases or quotes.

### Step 5 — Generate Carousel Content
Create the carousel following this structure:

**Slide 1 — Cover (The Hook)**
- Bold headline that stops the scroll (max 8-10 words)
- Subtitle with value promise (what the reader will learn)
- Author name/handle and brand logo
- Must work as a standalone image in the feed

**Slide 2 — The Problem / Context**
- State the problem, frustration, or situation the audience recognizes. **The audience must think "this is exactly what happens to me"** — self-identification on slide 2 is what drives swiping. If the reader doesn't recognize themselves in the problem, they won't swipe to slide 3
- Use a specific data point if available
- Create the "open loop" that makes people keep swiping

**Slides 3-N-1 — The Content (Key Points)**
Each content slide should have:
- **Tagline**: short label at top (e.g., "Mistake #1", "Step 2", "The Data")
- **Title**: one clear idea per slide (max 6-8 words)
- **Body**: 2-3 short sentences explaining the point
- **Visual note**: suggested icon, graphic, or visual element

Rules for content slides:
- ONE idea per slide — no exceptions
- Short, scannable text (max 40 words per slide)
- Build logically: each slide flows into the next
- Use numbers, data, and specifics over vague claims
- Alternate between data slides, insight slides, and actionable slides

**Slide N — CTA (The Close)**
- End on the most useful fact, decision or next step from the slides (not a moral or a recap slogan)
- One CTA only: save, follow, or one question specific to this carousel. Never "comment KEYWORD to get the PDF", "tag a colleague" or "Agree?" (LinkedIn deprioritizes engagement bait since March 2026)
- Author name/handle and brand logo
- Optional: teaser for related content

**Visual Direction (only if visual-style-guide.md exists)**
For each slide, add two visual options after the text content:
- **AI Prompt**: a ready-to-use prompt for Midjourney/DALL-E/Flux to generate the slide's background image or illustration. The prompt must reference the brand's color palette, mood, and style from the visual-style-guide
- **Canva/Figma**: layout instructions referencing the brand's template style — specify background color/gradient, text placement, font weight, accent colors for highlights, icons or graphic elements to use

### Step 6 — Write the Companion Caption
Write the LinkedIn caption that accompanies the carousel:
- 2-4 sentences that complement (not repeat) the carousel content, with the hook in the first ~140 characters
- At most one question, specific to this carousel, or none
- A link only if the click is the goal, in the caption or the first comment, chosen on purpose
- 0-2 hashtags at the end

### Step 7 — Verify Quality
Check every point:
- [ ] Does the cover title fit in 10 words and name the reader's situation?
- [ ] One clear idea per slide?
- [ ] Max 40 words per slide?
- [ ] Logical flow from slide to slide?
- [ ] Data/statistics are accurate with source?
- [ ] Brand voice is consistent?
- [ ] At most one CTA, free of engagement bait?
- [ ] 9-12 slides (or a stated reason for fewer; never under 5)?
- [ ] At least one slide with a first-hand detail from the brand or the user?
- [ ] Proofread: the PDF can't be edited after posting?
- [ ] Caption is ready?
- [ ] Self-identification: does the target persona see themselves in slide 2's problem?
- [ ] The hero is the reader, not the brand?

**AI Check** (`framework/ai-detection-signals.md`, sections 6-7):
- Run the humanization pass (section 6) on slide text and caption.
- Apply the Pre-publish AI check (section 7) as the per-format table says for `/carousel`: items 1, 2, 3, 5, 6, 7, 9, 12 on slides and caption, item 10 on Italian slides and caption; items 4 and 8 on the caption only. Quote the failing line for any "no" and fix it.
- At least one slide carries a detail only the brand or author could know (substance test, section 2). Never invent numbers or cases to fill a slide; use a visible `[TO CONFIRM: ...]` placeholder and ask.
- Slide titles in sentence case (no Title Case in Italian), no arrow or emoji bullets, no "—".

### Step 8 — Present the Carousel
Present the finished carousel with these metadata:

```
## LinkedIn Carousel — [Brand]

**Topic**: [topic]
**Slides**: [count]
**Pillar**: [number and name]
**Persona target**: [name]
**Brand level**: [0-4]
**Funnel**: [TOFU/MOFU/BOFU/BRAND]
**Research sources**: [list of sources used]

---

### Slide 1 — Cover
**Headline**: [headline text]
**Subtitle**: [subtitle text]
**Visual**: [description of visual elements]
**AI Prompt**: [image generation prompt — only if visual-style-guide exists]
**Canva/Figma**: [layout instructions — only if visual-style-guide exists]

### Slide 2 — [Tagline]
**Title**: [title]
**Body**: [body text]
**Visual**: [description]
**AI Prompt**: [prompt]
**Canva/Figma**: [instructions]

### Slide 3 — [Tagline]
...

### Slide N — CTA
**Headline**: [key takeaway]
**CTA**: [call to action]
**Visual**: [description]
**AI Prompt**: [prompt]
**Canva/Figma**: [instructions]

---

## Caption

[Caption text with hashtags]

---

**Total slides**: [count]
**Notes**: [production notes, timing, variants]
```

### Step 9 — Visual Generation Instructions
After presenting the content, provide instructions for visual generation.

**If the brand has a visual-style-guide.md** (visual direction mode):

1. **Using AI image generation**: Copy each slide's `AI Prompt` into Midjourney, DALL-E, or Flux. Use the generated images as slide backgrounds or hero visuals. Adjust parameters (aspect ratio 4:5 or 1080x1350px) to match LinkedIn carousel format
2. **Using Canva/Figma**: Follow each slide's `Canva/Figma` instructions. Start from the templates referenced in the brand's visual-style-guide, then customize colors, fonts, and layout as indicated
3. **Hybrid approach (recommended)**: Generate AI backgrounds for cover and key slides (1, 2, N), use template-based layouts for content slides (3 to N-1) for readability
4. **Brand consistency checklist**:
   - All colors match the brand's visual-style-guide palette
   - Typography follows the guide (title font, body font, accent sizes)
   - Image style matches the guide (e.g., dark overlay photos vs flat icons)
   - Brand bar/logo placement is consistent across all slides
   - Accent colors are used consistently for highlights, data, and CTAs

**If the brand does NOT have a visual-style-guide.md** (text-only mode):

1. **Using aicarousels.com**: Go to https://www.aicarousels.com, paste the slide content, select a template matching the brand style, and download as PDF
2. **Manual PDF creation**: Use Canva, Figma, or Google Slides with 1080x1350px slides (4:5 ratio for LinkedIn), export as PDF
3. **Key visual guidelines**:
   - Consistent color scheme across all slides
   - Large, readable fonts (min 24pt for body, 36pt+ for titles)
   - Plenty of white space
   - Brand colors and logo on first and last slide
   - Use icons/illustrations sparingly — clarity over decoration

### Step 10 — Save to Archive
Save the carousel in `brands/[brand]/content-library/linkedin/YYYY-MM/YYYY-MM-DD-carousel-slug.md` with frontmatter:

```yaml
---
date: YYYY-MM-DD
type: carousel
slides: N
pillar: N
persona: name
brand_level: N
funnel: TOFU|MOFU|BOFU|BRAND
topic: "short description"
sources: []
status: draft
---
```

### Step 11 — Offer Variations
After presentation, offer:
1. "Want a version with a different hook?"
2. "Want a LinkedIn text post on the same topic? Use `/linkedin-post`"
3. "Want a video companion? Use `/video-script`"
4. "Want to adjust the number of slides?"

## Language Behavior
- Read the language from the brand's `brand-voice.md` (a `Language:` field or a `Language` heading)
- If not specified, use the language of the conversation
- Generate all carousel content in the detected/specified language
- If the user is speaking a language different from the brand's configured language, ask for confirmation before switching

## Invocation Examples
- `/carousel "5 mistakes in content marketing"` — generate a 9-slide carousel on the topic (default)
- `/carousel "AI trends 2026" --slides 8` — generate an 8-slide carousel
- `/carousel from post 2026-03-30-ai-marketing-paradox` — transform existing post into carousel
- `/carousel "lead generation" --persona marco --pillar 2` — targeted carousel

## Important Notes
- LinkedIn carousels are uploaded as PDF documents (document posts)
- Optimal ratio: 4:5 (1080x1350px) or 1:1 (1080x1080px). 4:5 takes more feed space
- Document posts had the highest engagement rate of any format in 2025 Company Page data (about 7%); see the format table in `framework/linkedin-playbook.md`. Small accounts get little or no carousel reach premium
- Slide count: 9-12 is the best-performing range in 2026 data; under 5 is the weakest; 13+ is fine if every slide earns its place
- The first slide IS the thumbnail in the feed — it must hook on its own
- Each slide must be self-contained enough to make sense if screenshotted
- LinkedIn's ranker predicts whether a member will read for a long time or skip; a carousel that earns every swipe works with that (weights are not published)
