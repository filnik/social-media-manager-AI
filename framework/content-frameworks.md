# Operational Frameworks — Content Frameworks

## Overview

This document contains generic frameworks for creating social media content. Each framework is a reusable template with `{{VARIABLE}}` placeholders. Frameworks are divided into 3 categories:
- **L1-L8**: LinkedIn Frameworks (text posts)
- **V1-V6**: Video Frameworks (Reels/TikTok)
- **S1-S3**: Strategic Frameworks (cross-platform)

For brand-specific examples, see `brands/[your-brand]/framework-examples.md`.

---

## Why Frameworks Work: The Self-Identification Engine

Every framework in this document works because of the same underlying mechanism: **self-identification**. Content spreads when the target audience sees themselves in it and feels approval or relief ("this is exactly my experience", "I'm not the only one", "finally someone says it").

The frameworks with the highest self-identification potential:

- **L8 (Shared Frustration)**: the audience lives the situation described. Self-ID is the entire premise
- **V1 (Professional's POV)**: "POV: you are [role] and [situation]", so the viewer self-identifies from frame 1
- **V6 (Daily Situation + Plot Twist)**: the frustrating setup is the viewer's daily life; the escalation reads as "yes, that happens to me too"
- **L7 (Contrarian Take)**: validates what the reader already thinks but hasn't said out loud
- **L4 (Uncomfortable Question)**: the reader recognizes the problem in themselves

When choosing a framework, ask: **how strongly will the target persona see themselves in this content?** A framework with high self-identification potential and average execution usually beats one with low self-identification and flawless execution.

Each framework below includes a `Self-ID potential` tag (High / Medium / Low) to help guide selection.

---

## LinkedIn Frameworks (L1-L8)

**Rules for every LinkedIn framework** (details and sources in `framework/linkedin-playbook.md`, updated December 2026):
- **`{{FIRST_HAND_DETAIL}}` is mandatory**: a number from the brand's own work, a named situation, a real quote or a screenshot. Take it from the brand files, the content library or the user; never invent it. If none is available, ask, or leave `[TO CONFIRM: what is missing]` in the draft. Since May 2026 LinkedIn shows AI-looking posts without a clear perspective to fewer people outside the author's network.
- **Point of view in the first two lines.** First line under ~80 characters (0-40 was the best bucket in the hook data), whole hook inside the first ~140. Text posts: aim for 1,000-1,800 characters. That is a target, not a gate: shorter is fine when the post is complete, and a post is never padded to reach the range.
- **Close with at most one specific question, or none.** Never "Thoughts?", "Agree?", "What do you think?", "Tag a colleague", "comment to agree" or "Comment KEYWORD": LinkedIn deprioritizes engagement bait.
- **Hashtags: 0-2**, taken from the brand's own files. They don't affect distribution.
- **Lists: 2-4 items of uneven length**, with "-" or numbers, never arrows. Use prose when it reads better. For 5 or more items, consider a carousel; a real list of 5-7 short steps or items can stay in a text post.
- **Vary openers and shapes.** Don't use the same framework or opener twice in a row.
- **Never end on the lesson.** If a template's optional closing slots stay empty, the last two lines must still be a fact, a decision, an open doubt or a post-specific question (item 9 in `framework/ai-detection-signals.md` section 7).
- Text in parentheses inside a template is an instruction for the writer; delete it before publishing. "e.g." text shows the kind of line wanted; write a new one for each post.
- Placeholders are slots to fill. Write the connecting words around them in the brand's voice.
- Example numbers in this file are illustrative; a real post never uses illustrative numbers (`framework/ai-detection-signals.md` section 2).
- **Worked examples show the kind of detail wanted, not a skeleton.** Don't reuse their opener shape, their counts, their time markers ("Last quarter", "Six months later") or their closing form. The four examples differ on purpose: different fields, lengths, closers and hashtag counts.
- The worked examples below are written to pass the 12-item check in `framework/ai-detection-signals.md` section 7.
- Before publishing, run the checklist in `framework/linkedin-playbook.md` and the voice checks in `framework/ai-detection-signals.md`.

### L1 — The Surprising Data Point
*(inspired by: Neil Patel, Luca La Mesa, Veronica Gentili)*

**When to use**: you have a statistic, ideally from your own data, that challenges your audience's expectations.
**Recommended pillars**: TOFU, education
**Brand level**: 0-1 (absent or implicit)
**Self-ID potential**: Medium. Works when the number describes the reader's own situation (the reader is part of the statistic)

**Template**:
```
{{SURPRISING_DATA}} ({{SOURCE}}, {{YEAR}}, or "our own data")

{{SIMPLE_TRANSLATION}} (what this means in the reader's week, 1-2 lines)

{{FIRST_HAND_DETAIL}} (where you saw this number play out)

{{CONTEXT}} (2-3 lines on why it matters, or 2-4 points of uneven length)

{{POINT_OF_VIEW}} (what you would change because of it)

{{OPTIONAL_SPECIFIC_QUESTION}}

{{HASHTAGS_0_2}}
```

**Example** (manufacturing, a stamping line; numbers illustrative; under 1,000 characters because it is complete; no hashtags):
```
Our night shift scraps fewer parts.

Over the past 12 months, scrap on the stamping line ran at 2.1% at night and 3.4% during the day. Same presses, same steel coils, and the day shift has the more experienced operators.

We expected the opposite, so we went through the shift logs. During the day the line stops for quality checks, visitor tours and the 10:30 planning call. Each restart scraps the first 15 to 20 parts while the die warms up again. At night the line runs for hours without a stop.

The tours were the easiest cut. In the spring that line hosted 23 of them, mostly for customers who could have watched the same presses on video.

From January, visitors watch from the mezzanine and the quality checks move to the scheduled tool changes. The 10:30 call stays for now because the planners want the operators on it, and in March we'll see whether the restart scrap is worth that call.
```

---

### L2 — The Before vs After
*(inspired by: Russell Brunson, Brendan Kane, Chiara Dosio)*

**When to use**: you want to show a transformation (product result or process change).
**Recommended pillars**: case study, BOFU
**Brand level**: 3 (case study)
**Self-ID potential**: Medium. High when the "before" mirrors the reader's current situation, low when it reads as someone else's success story

**Template**:
```
{{BEFORE_STATE_WITH_NUMBER}}. Now {{AFTER_STATE_WITH_NUMBER}}.

{{WHAT_CHANGED}} (1-2 lines: the one decision or tool, named plainly)

{{FIRST_HAND_DETAIL}} (the moment you noticed it worked, or what nearly broke)

{{DETAILS}} (2-4 points or a short paragraph; include one thing that got worse or is still hard)

{{WHAT_WE_DO_NOW}} (a decision or next step that follows from the case; not a moral)

{{SOFT_CTA}} (optional; a link only if the click is the goal)

{{HASHTAGS_0_2}}
```

**Example** (B2B software, customer support; numbers illustrative):
```
Our support team used to take 3 days to answer a ticket.

Last month the average was 2 hours, with the same eight people and roughly the same 200 tickets a week.

Before, every agent searched old emails for a fix someone else had already found. Now a shared knowledge base suggests a draft reply, and the agent edits it before sending. Satisfaction went from 45% to 92% over the same months.

We didn't expect the first month to be worse. Agents didn't trust the drafts and rewrote every one of them, so response time went up for a few weeks. It only dropped once we let the two most skeptical agents decide which articles went into the base.

They cut it from 340 articles to 60. Most of what we had written covered edge cases nobody asked about, and the questions customers actually send were missing.

If your team answers the same questions every week, start there. Write down the ten answers you give most often before you buy any tool.

I wrote up how we set up the knowledge base, link in the first comment.

#CustomerSupport
```

---

### L3 — The Practical List (How-To)
*(inspired by: Brian Dean, Ann Handley, Julia McCoy)*

**When to use**: you want to teach something the reader can apply right away.
**Recommended pillars**: education, MOFU
**Brand level**: 0-1 (absent or implicit)
**Self-ID potential**: Low. Useful but rarely "this is me". Raise it by framing the tips around a frustration the reader already has

**Template**:
```
{{NUMBER}} {{THINGS}} {{WE_OR_I}} use to {{GOAL}}, after {{FIRST_HAND_CONTEXT}}.

{{INTRO}} (1-2 lines: the problem that made you write this down)

1. {{TIP_1}}
{{EXPLANATION_1}}

2. {{TIP_2}}
{{EXPLANATION_2}}

3. {{TIP_3}}
{{EXPLANATION_3}}

(2-4 tips; for 5 or more, consider a carousel, though 5-7 short steps can stay in the post. Vary the length of the explanations; give at least one tip a real example with a number)

{{WHAT_DID_NOT_WORK}} (optional: one thing you tried and dropped)

{{OPTIONAL_SPECIFIC_QUESTION}} (a question that names something only this post contains, e.g. "Which of the 4 cache keys above would you drop first?")

{{HASHTAGS_0_2}}
```

---

### L4 — The Uncomfortable Question
*(inspired by: Gianluca Diegoli, Seth Godin, Riccardo Scandellari)*

**When to use**: you want to provoke reflection on a habit your audience rarely questions.
**Recommended pillars**: TOFU, thought leadership
**Brand level**: 0 (absent)
**Self-ID potential**: High. The reader recognizes the problem in themselves
**Note**: question hooks rank last in 2026 hook data, so the question must be specific (a number, a role, a habit). The hook is already a question: don't add a closing one.

**Template**:
```
{{UNCOMFORTABLE_QUESTION}} (specific, under 80 characters)

{{CONTEXT}} (why this question matters, 2-4 lines)

{{FIRST_HAND_DETAIL}} (where you saw the problem, with a number if you have one)

{{PROVOCATION}} (the answer nobody wants to hear)

{{WHAT_TO_DO_INSTEAD}} (one change the reader can try this week)

{{HASHTAGS_0_2}}
```

**Example** (a marketing team's newsletter; numbers illustrative; the first-hand detail is an artifact, the template file, and the post ends on an open doubt):
```
When did your team last change how the newsletter is written?

Our team had rebuilt its segments twice in five years and kept the template it set up in 2019, down to the "Hi {first name}" and the Tuesday 9 a.m. send.

Last quarter we finally looked at the numbers. Open rate had dropped from 31% to 19% in three years, while the list grew by half. We had blamed the list the whole time and never tested the template.

When we opened the template file, the last edit was by someone who left the company in 2021. The Tuesday send had never been tested either. It was Tuesday because the first campaign happened to go out on a Tuesday.

Once the automation was running, improving the email stopped being anyone's job.

This week, try sending the next issue as plain text, signed by a named person, to half the list. We did that in September and the plain-text half opened 9 points higher. We still don't know whether the plain text or the named sender did it, and the next test splits the two.

#EmailMarketing
```

---

### L5 — The Narrative Case Study
*(inspired by: Donald Miller, Luca La Mesa, Chris Walker)*

**When to use**: you have a real case (client or situation) to tell as a story.
**Recommended pillars**: BOFU, case study
**Brand level**: 3 (case study)
**Self-ID potential**: Medium. Depends on how closely the case mirrors the reader's situation. Anonymized cases ("a company with 200 employees...") help the reader project themselves into the story
**Note**: only real cases, anonymized if needed. Never invent a client or a result.

**Template**:
```
{{ANONYMOUS_NAME}} {{PROBLEM_AS_A_SCENE_WITH_NUMBER}}. (e.g. "A 200-person logistics firm was missing 3 delivery windows a week.")

{{COMPANY_CONTEXT}} (size, industry, situation; 2-3 lines)

They had tried {{PREVIOUS_SOLUTIONS}}. It didn't work because {{REASON}}.

Then {{WHAT_CHANGED}}.

{{RESULTS}} (1-3 measured results with a time frame; include the one that disappointed, if any)

{{FIRST_HAND_DETAIL}} (a client quote, or the moment the team noticed the change)

{{WHAT_WE_DO_NOW}} (a decision or next step that follows from the case; not a moral)

{{CTA_OR_QUESTION}} (optional, one at most)

{{HASHTAGS_0_2}}
```

---

### L6 — Personal Storytelling (Founders)
*(inspired by: Gary Vaynerchuk, Marco Montemagno, Mark Schaefer)*

**When to use**: founders share a personal experience, a lesson learned, a startup moment.
**Recommended pillars**: brand, behind the scenes
**Brand level**: 2 (mention)
**Self-ID potential**: Low-Medium. The reader may think "nice story" rather than "this is me". Higher when the story mirrors something the reader has also lived

**Template**:
```
{{PERSONAL_OPENING}} (a specific moment: a date, a place, a number)

{{CONTEXT}} (what was happening, 2-3 lines)

{{DEVELOPMENT}} (what you did, what went wrong, what you realized)

{{LESSON}} (one sentence, in your own words; never the last line of the post)

{{WHAT_CHANGED_SINCE}} (what you or the team do differently now, with one detail; may name the brand in one line, not promotional)

{{OPTIONAL_SPECIFIC_QUESTION}} (about the reader's version of the exact moment in the opening, e.g. "What did your first customer ask for that you hadn't built yet?")

{{HASHTAGS_0_2}}
```

---

### L7 — The Contrarian Take
*(inspired by: Rand Fishkin, Gianluca Diegoli, Rudy Bandiera)*

**When to use**: you hold an opinion that goes against industry consensus and can back it up.
**Recommended pillars**: thought leadership, TOFU
**Brand level**: 0-1 (absent or implicit)
**Self-ID potential**: High. Validates what the reader already thinks but hasn't said out loud, and sharing it signals their identity

**Template**:
```
{{CONTRARIAN_OPINION}} (a plain statement of what you believe; no "Unpopular opinion:" label)

{{WHY_EVERYONE_THINKS_OTHERWISE}} (2-3 lines, stated fairly)

{{FIRST_HAND_DETAIL}} (what you saw that changed your mind)

{{DATA_OR_EVIDENCE}} (1-2 data points with source, or one concrete case)

{{LIMITS}} (where your opinion does not hold; name the case)

{{OPTIONAL_SPECIFIC_QUESTION}} (name the evidence that would change your mind, e.g. "If you have a team where weekly status meetings cut delays, with numbers, I'd like to see it.")

{{HASHTAGS_0_2}}
```

---

### L8 — The Shared Frustration (INFOTAINMENT)
*(infotainment framework, inspired by: Mirko Pallera, Rudy Bandiera, Dario Vignali)*

**When to use**: you want engagement through identification with a daily frustration your audience lives.
**Recommended pillars**: infotainment, MOFU
**Brand level**: 1 (implicit)
**Self-ID potential**: **Highest**. Self-identification is the framework: the reader lives the situation described. Open with the scene itself; "Raise your hand if..." is a worn opener, use it at most once a month

**Template**:
```
{{RELATABLE_SITUATION}} (one concrete scene, under ~80 characters, in the reader's words)

{{IRONIC_EXPANSION}} (2-3 lines amplifying the absurdity; humor about the situation, never the person)

{{FIRST_HAND_DETAIL}} (the detail so specific that only someone who lived it would know it)

{{LINE_YOUR_AUDIENCE_HATES_HEARING}} (a real quote, framed in your own words; only if the tone guide allows irony)

{{POINT_OF_VIEW}} (what actually causes this, in 1-2 sentences)

{{OPTIONAL_SPECIFIC_QUESTION}} (a question about the exact scene in the hook, e.g. "Who in your team writes the follow-up after a no-show: sales or the SDR?")

{{HASHTAGS_0_2}}
```

**Example** (B2B sales; quote and details illustrative; the first-hand detail is a real reply, and the post ends on a decision and an open doubt):
```
They wrote "Can't wait!" on Monday and skipped the demo on Tuesday.

You'd rebuilt the slides around their use case and joined 15 minutes early. At 10:07 you're still alone on the call, rereading their LinkedIn page to check you booked the right company.

At 10:30 your manager walks past: "How did the demo go?" You say "fine", because explaining a no-show takes longer than the demo would have.

Then you write the follow-up and read it twice before sending: "Hi! Just checking everything's okay, happy to find another slot!"

Two weeks after my last no-show, the prospect finally replied. "Sorry, I only booked it to find out the price."

After that I went through our booking form. It asks for name, company and team size, and the price only comes up on the demo, so anyone who just wants a number has to book a call to get one.

On Monday the price range goes on the booking page, next to the calendar. I expect fewer bookings, and I don't know yet whether the people we lose were ever going to buy.

#Sales
```

---

## Video Frameworks (V1-V6)

### V1 — The Professional's POV
*(inspired by: Gary Vaynerchuk, Rudy Bandiera, Chiara Dosio)*

**When to use**: you want to create a Reel/TikTok where the audience identifies immediately.
**Recommended pillars**: infotainment
**Duration**: 15-30 seconds
**Self-ID potential**: **Highest** — "POV: you are [role]" puts the viewer directly in the situation from frame 1

**Template**:
```
[0-2s] ON-SCREEN TEXT: "POV: {{SITUATION}}"
        VISUAL: {{SPEAKER}} with {{INITIAL_EMOTION}} expression
        AUDIO: (silence or trending sound)

[2-5s] AUDIO: "{{SETUP_LINE}}"
        VISUAL: {{SETUP_ACTION}}

[5-12s] AUDIO: "{{IRONIC_DEVELOPMENT}}"
         VISUAL: {{REACTION}} (facial expressions, gestures)
         ON-SCREEN TEXT: {{IRONIC_DETAIL}}

[12-20s] AUDIO: "{{PUNCHLINE}}"
          VISUAL: {{FINAL_REACTION}}
          ON-SCREEN TEXT: {{KEY_MESSAGE}}

[20-25s] ON-SCREEN TEXT: "{{CTA}}" + [your brand] logo (small, at the bottom)
          AUDIO: (trending music fade out)
```

---

### V2 — The Comparison (Split Screen)
*(inspired by: Brendan Kane, Neil Patel, Russell Brunson)*

**When to use**: you want to show the contrast between the old way and the new way.
**Recommended pillars**: education, case study
**Duration**: 20-30 seconds
**Self-ID potential**: Medium — the viewer identifies with the "old way" frustration, but the comparison format is more educational than emotional

**Template**:
```
[0-2s] ON-SCREEN TEXT: "{{COMPARISON_TITLE}}"
        VISUAL: split screen
        AUDIO: sound hook

[2-10s] LEFT SIDE: "{{OLD_METHOD}}"
         VISUAL: {{SPEAKER}} frustrated, slow action
         ON-SCREEN TEXT: {{NEGATIVE_DETAIL_1}}, {{NEGATIVE_DETAIL_2}}

[10-18s] RIGHT SIDE: "{{NEW_METHOD}}"
          VISUAL: {{SPEAKER}} calm, fast action
          ON-SCREEN TEXT: {{POSITIVE_DETAIL_1}}, {{POSITIVE_DETAIL_2}}

[18-25s] FULL SCREEN: "{{FINAL_MESSAGE}}"
          VISUAL: {{SPEAKER}} smiles at the camera
          ON-SCREEN TEXT: {{KEY_DATA_POINT}}

[25-30s] LOGO: [your brand] — "{{TAGLINE}}"
```

---

### V3 — The Data with Reaction
*(inspired by: Luca La Mesa, Veronica Gentili, Michael Stelzner)*

**When to use**: you have a surprising data point and want to create a short, effective video.
**Recommended pillars**: TOFU, education
**Duration**: 15-20 seconds
**Self-ID potential**: Low-Medium — data-driven, informational. Self-ID increases when the data describes the viewer's own situation

**Template**:
```
[0-2s] ON-SCREEN TEXT: "{{DATA_IN_LARGE_TEXT}}"
        VISUAL: {{SPEAKER}} looks at the data with a surprised expression
        AUDIO: (impact sound)

[2-8s] AUDIO: "{{DATA_EXPLANATION}}" (2-3 sentences)
        VISUAL: {{SPEAKER}} talks to camera
        ON-SCREEN TEXT: data keyword

[8-15s] AUDIO: "{{IMPLICATION}}" — what this means for you
         VISUAL: {{SPEAKER}} serious, direct
         ON-SCREEN TEXT: "{{TAKEAWAY}}"

[15-20s] AUDIO: "{{CTA_OR_QUESTION}}"
          ON-SCREEN TEXT: "Follow us for more [industry] data"
```

---

### V4 — The Mini-Lesson (Quick How-To)
*(inspired by: Ann Handley, Brian Dean, Amy Porterfield)*

**When to use**: you want to teach something practical in under 30 seconds.
**Recommended pillars**: education, MOFU
**Duration**: 20-30 seconds
**Self-ID potential**: Low — purely educational. The viewer learns but doesn't think "this is me"

**Template**:
```
[0-3s] AUDIO: "{{QUICK_HOOK}}" (question or strong statement)
        VISUAL: {{SPEAKER}} in close-up
        ON-SCREEN TEXT: "{{LESSON_TITLE}}"

[3-8s] AUDIO: "Point 1: {{TIP_1}}"
        VISUAL: hand gesture showing "1" + graphic
        ON-SCREEN TEXT: "1. {{KEYWORD_1}}"

[8-13s] AUDIO: "Point 2: {{TIP_2}}"
         VISUAL: gesture "2" + graphic
         ON-SCREEN TEXT: "2. {{KEYWORD_2}}"

[13-18s] AUDIO: "Point 3: {{TIP_3}}"
          VISUAL: gesture "3" + graphic
          ON-SCREEN TEXT: "3. {{KEYWORD_3}}"

[18-25s] AUDIO: "{{CLOSING}}" — the result if you apply all 3
          VISUAL: {{SPEAKER}} smiles
          ON-SCREEN TEXT: "{{RESULT}}"

[25-30s] AUDIO: "Save this for later"
          ON-SCREEN TEXT: "Save" + [your brand] logo
```

---

### V5 — The Comedy Sketch (Daily Situation)
*(inspired by: Marco Montemagno, Dario Vignali, Mirko Pallera)*

**When to use**: you want to make people laugh AND inform with an acted-out scene.
**Recommended pillars**: infotainment
**Duration**: 20-45 seconds
**Self-ID potential**: High — comedy sketches work when the viewer recognizes the situation from their own work life

**Template**:
```
[0-2s] VISUAL SETUP: {{SETTING}} (office, desk, meeting room)
        ON-SCREEN TEXT: "{{SITUATION_TITLE}}"

[2-10s] SCENE 1: {{COMEDY_SETUP}}
         CHARACTER 1 ({{ROLE}}): "{{SETUP_LINE}}"
         CHARACTER 2 ({{ROLE}}): "{{REACTION_1}}"

[10-20s] SCENE 2: {{ESCALATION}}
          The absurdity grows. The situation gets worse.
          {{COMEDY_DETAILS}}

[20-30s] SCENE 3: {{PUNCHLINE/PLOT TWIST}}
          The situation resolves in an unexpected way.
          AUDIO: "{{FINAL_LINE}}"
          ON-SCREEN TEXT: "{{IMPLICIT_MESSAGE}}"

[30-35s] CLOSING: {{SPEAKER}} looks at the camera
          ON-SCREEN TEXT: "{{CTA}}" + [your brand] logo
          MUSIC: trending audio / comedy sound
```

---

### V6 — The Daily Situation + Plot Twist (INFOTAINMENT)
*(infotainment framework — the signature format)*

**When to use**: the primary format for Reels/TikTok. Frustrating setup → escalation → twist with implicit solution.
**Recommended pillars**: infotainment, case study
**Duration**: 15-30 seconds
**Self-ID potential**: **Highest** — the daily frustration IS the viewer's life. The escalation amplifies recognition ("yes, and THEN this happens too!")

**Template**:
```
[0-2s] VISUAL HOOK: {{PATTERN_INTERRUPT}}
        (strong expression, unexpected movement, out-of-context object)
        ON-SCREEN TEXT: "{{HOOK_TEXT}}"

[2-8s] SETUP: the daily frustration
        AUDIO: "{{SITUATION_DESCRIPTION}}"
        VISUAL: {{SPEAKER}} experiences the frustration
        TONE: serious, relatable

[8-15s] ESCALATION: the situation gets worse
         AUDIO: "{{DETAIL_THAT_MAKES_IT_WORSE}}"
         VISUAL: exasperated expressions, gestures
         ON-SCREEN TEXT: {{IRONIC_DETAIL}}

[15-22s] PLOT TWIST: the reversal
          AUDIO: "{{TWIST_LINE}}"
          VISUAL: expression change — from frustration to smile/surprise
          ON-SCREEN TEXT: "{{TWIST_MESSAGE}}"
          MUSIC: tempo change (from slow to upbeat)

[22-28s] CLOSING: the message
          AUDIO: "{{FINAL_LINE_OR_CTA}}"
          ON-SCREEN TEXT: "{{TAKEAWAY}}" + [your brand] logo
```

---

## Strategic Frameworks (S1-S3)

### S1 — The TOFU-MOFU-BOFU Weekly Framework
*(from Joe Pulizzi, Chris Walker, Russell Brunson)*

**Rule**: cover the full funnel over a cycle of posts. At the default of 3 posts a week (LinkedIn recommends 2-5 a week; in van der Blom's November 2026 data each post did slightly better at 2-3 a week than at 4-5; see `framework/linkedin-playbook.md`), not every week can hold every stage: balance the mix over 2-3 weeks instead.

| Funnel | % of content | Goal | Content type |
|--------|-------------|------|--------------|
| **TOFU** | 30% | Attract new followers, awareness | Data, trends, opinions |
| **MOFU** | 40% | Educate, build trust, engagement | How-to, lists, infotainment |
| **BOFU** | 20% | Convert, demo, trial | Case studies, before/after |
| **BRAND** | 10% | Humanize, build loyalty | Storytelling, behind the scenes |

These shares are a planning choice, not a measured optimum. When a post's metadata names a funnel stage, BRAND is a valid value alongside TOFU, MOFU and BOFU.

### S2 — The Content Distribution Framework
*(from Gary Vaynerchuk, Marco Montemagno, Alessio Beltrami)*

**Rule**: 1 pillar piece of content becomes many micro-contents.

```
1 LONG-FORM VIDEO (5-10 min, YouTube/LinkedIn)
    ↓
3-5 SHORT CLIPS (15-30s, Reels/TikTok)
    ↓
1 LINKEDIN POST (text, reworked from the topic)
    ↓
3-5 GRAPHICS (data, quotes, for LinkedIn/Instagram)
    ↓
1 NEWSLETTER (deep dive for subscribers)
```

One weekly theme feeds 10+ pieces of content across platforms.

**LinkedIn notes**:
- Rewrite each piece for its platform. LinkedIn deprioritizes recycled posts, so a LinkedIn post is a new text with its own hook and first-hand detail, not a transcript of the video.
- Start a LinkedIn newsletter only if the brand can publish it every month.

### S3 — The Zero-Click Framework
*(from Rand Fishkin)*

**Rule**: every piece of content delivers its full value on the platform. No teasers, no "learn more on our website".

| Click-bait | Zero-Click |
|---|---|
| "5 common mistakes: read the article on our blog" | "5 common mistakes: 1. ... 2. ... 3. ... 4. ... 5. ..." (all in the post) |
| "How does [feature] work? Find out on our site" | "How [feature] works: [full explanation in the post]" |
| "Incredible results, link in bio" | "The actual results: [data and explanation in the post]" |

Complete content builds trust, trust generates organic leads, and organic leads convert better.

**On LinkedIn**: in 2026 vendor datasets a link in the body costs about 19-26% of median reach, mostly on Company Pages (one vendor finds almost no penalty on personal profiles), and a link in the first comment about 11% (not confirmed by LinkedIn; sources in `framework/linkedin-playbook.md`). LinkedIn says a link post is fine when the post itself carries value. Default to zero-click; add a link only when the click is the goal, and make the post worth reading without it.
