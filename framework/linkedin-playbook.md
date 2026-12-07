# 04 - LinkedIn Playbook

Last updated: December 2026. Every number carries a source tag like [S5]; the list is in "Sources" at the end. Numbers without a LinkedIn source come from vendors or practitioners and are directional.

## Platform Rules

### LinkedIn Algorithm (2026): what LinkedIn has published

In March 2026 LinkedIn described its feed in two parts [S1]:
- **Retrieval**: one LLM-embedding model picks candidate posts from across the platform (it replaced the old mix of trending, collaborative and chronological sources).
- **Ranking**: a "Generative Recommender", a transformer that reads a member's last 1,000+ interactions and predicts whether they will click, skip, read for a long time (long dwell), like, comment or share. Inputs include the author's headline, company and industry, the post text, its format and its engagement counts. No demographic attributes.

LinkedIn publishes no weights for these signals. What it has said, and what a writer should do about it:

1. **Relevance beats popularity.** The feed should be "relevant to your interests, not a popularity contest" [S2]. LLMs read what a post is about and match it to the reader's interests and to the author's profile (headline, skills, experience, industry), also to choose posts for people outside the author's network [S2][S9]. *Do*: keep each post inside the brand's 2-3 content pillars and make sure the author's headline names the same topics.
2. **Skip is the failure mode.** Skip and long dwell are both predicted outcomes [S1]. *Do*: put the most interesting part at the top [S11] and make the body worth reading once the reader clicks "see more".
3. **Comments from the right people count.** Buffer's summary of LinkedIn's guidance says comments from people who usually engage with the topic matter most (Buffer's wording, not a LinkedIn quote) [S11]. Since August 2026 the comments under a post are ordered for each viewer by relevance to that viewer: work interests, network links, past engagement [S8]. Since mid-November 2026 classifiers mark suspected AI comments as lower value and show them less in "Most relevant" [S34]. *Do*: write for the target persona, so the people who comment are the ones LinkedIn treats as topic-relevant.
4. **Engagement bait is deprioritized.** LinkedIn's March 2026 feed update aims to "reduce repetitive, low-substance posts and engagement bait, such as 'comment to agree' prompts", and speaks of "reducing recycled and click-driven posts" [S2]. *Do*: follow the CTA rules in "Engagement Strategy".
5. **Pods and automated comments are banned.** Pod groups were removed and Top Voices were warned; comments posted by extensions, scripts or third-party tools may be hidden from "Most relevant" and sometimes shown only inside the commenter's network [S3][S4]. *Do*: never automate comments or replies.
6. **AI-looking posts without a point of view travel less.** See "AI-written content on LinkedIn (2026)" below [S5][S6].
7. **Hashtags don't affect distribution** (LinkedIn VP of Product) [S10].
8. **Post 2-5 times a week** (LinkedIn VP of Product) [S10]. See "Posting Frequency".

**Not published by LinkedIn anywhere** [S27]: relative weights of saves, comments and likes; any early-engagement window; a numeric link, edit or frequency penalty; a dwell-time threshold; any statement that "360Brew" ranks the feed. The 360Brew research paper (a 150B-parameter model) exists, but all four versions are withdrawn (arXiv gives a licensing reason, not a retraction of results) and LinkedIn's own feed description does not mention it [S12][S13]. Do not cite 360Brew as the mechanism.

### Creator and vendor claims (unconfirmed)

These circulate in LinkedIn advice. None has a LinkedIn source. Use the "what to do" column, not the number.

| Claim | Evidence | What to do |
|---|---|---|
| "A save is worth 5x a like and 2x a comment" | Vendor estimate, method not public; another vendor dataset says comment ~2x like [S15] | Make reference content easy to save; don't bend every post into a list |
| "Expert comments weigh 5-7x" | No source found | Write for the persona whose comments you want |
| "The first 60-90 minutes (or 3-8 hours) decide reach" | No primary source. A typical post has ~8% of its final views after 1 h, ~23% after 4 h, ~72% after 3 days [S31] | Judge a post after 7 days; keep replying over 2-3 days |
| "Delayed engagement performs 4-6x better" | No source found | Ignore |
| "Dwell time is the #1 signal; 30 s threshold" | Long dwell is one predicted outcome; weight and threshold unknown [S1] | Write a body worth reading to the end |
| "External links cut reach ~60%" | Body links: -26.5% median impressions in Ordinal's data (2023 to 2026), about -19% in van der Blom's as reported by Ordinal; one correlational study -36% [S23]. Ordinal finds the penalty mostly on Company Pages, with almost none on personal profiles, and Ordinal sells a tool that moves links into comments [S23]. LinkedIn has not confirmed a penalty and says the value of the post matters [S11] | Add a link only when the click is the goal of the post |
| "A link in the first comment is free" | About -11% reach [S18], plus fewer clicks | Same rule: link only when the click is the goal |
| "Editing in the first hour kills reach" | No LinkedIn statement either way; vendor figures conflict and publish no method | Fix typos when you see them |
| "Topic DNA over 90 days" | Direction supported by the official topic and profile matching [S9]. The practitioner reach figures quoted for it could not be traced to a source | Keep about 80% of posts in one main lane with subtopics |
| "Tagging people hurts reach" | No evidence of a penalty for relevant tags; LinkedIn says tag people when it is relevant [S11] | Tag only people who are part of the story |

### What changed in 2026

| Date | Change | Source |
|---|---|---|
| 2026-02-16 | Detected automated comments removed from "Most relevant", may be limited to the commenter's network | [S4] |
| 2026-03-12 | New feed: LLM-embedding retrieval + Generative Recommender ranking; engagement bait, recycled and click-driven posts deprioritized | [S1][S2] |
| 2026-03-13 | Engagement pods not allowed; pod groups removed; automated comments not allowed | [S3] |
| 2026-05-20 | AI-looking content without a clear perspective gets less distribution beyond the poster's network | [S5] |
| 2026-07-30 | "Seems like AI slop" report button; classifiers cut slop from suggestions outside the user's network; AI post writer replaced by a proofreader; private "inauthentic or heavy AI" flag in author analytics | [S6] |
| ~2026-08-09 | Comments ordered per viewer by relevance | [S8] |
| 2026-09 to 2026-10 (test) | A "Network" tab beside a "For You" feed, under test. Watch item, unconfirmed: earlier alternative-feed tests ended without shipping. If it ships, engagement from first-degree connections matters more | [S36], secondary |
| 2026-11-03 | Creator insights: Post Performance Table, saves and sends, in-network vs out-of-network views, followers gained from each post | [S35] |
| 2026-11-09 | "Profile Relevance": profile embeddings matched to posts to pick content from non-connections; a post picked this way needs one like, comment or share from a member outside the author's network first | [S9] |
| 2026-11-15 | Classifiers mark suspected AI comments as lower value: shown less in "Most relevant", and creators are notified only of "high-quality comments". LinkedIn reports views of such comments fell by more than 20% in testing; rollout "to everyone soon" | [S34] |

### AI-written content on LinkedIn (2026)

**What LinkedIn said**
- **May 20, 2026**: AI-looking content without a clear perspective "is less likely to be widely distributed beyond a person's immediate network". LinkedIn says it identifies generic content correctly 94% of the time in initial testing. AI assistance itself is allowed: "the ultimate value comes from the human behind the tool" [S5].
- **July 30, 2026**: a "Seems like AI slop" option in the post and comment menu feeds the classifiers, which also cut slop from suggestions outside the user's network. The "enhance your post" AI writer became a proofreader. Authors may see a private flag when a post "may have come off as inauthentic or heavy use of AI" [S6].
- **August 2026**: Creator Product Lead Sam Corrao Clannon described slop as content "sophisticated or polished in its presentation, but lacks substance". CPO Hari Srinivasan said over 1 million people used the report option in its first two weeks and that content classified as slop gets 40% fewer views than a few weeks earlier (company claim, not independently verified) [S7].
- **November 15, 2026**: suspected AI comments are demoted in "Most relevant" (see "What changed in 2026") [S34].
- Third-party datasets (correlational): van der Blom's November 2026 report puts fully AI-written posts at about 20-30% less reach and finds no penalty for AI-assisted posts [S22]. A 30-40% figure attributed to him by Forbes could not be read [S30, unverified]. Within the same author, a post rated 30 points more AI-like got about 9% fewer impressions than a comparable post before 2026-07-27, with no extra cost detected since; the AI-likeness score was set by AI models, not by human readers [S32].
- **Substance is the lever with a measured size.** In 40,937 posts by 660 creators, each compared with the same creator's other posts, posts with neither a concrete detail nor lived experience ran 23% below the creator's average after 2026-07-27, and posts with both ran 15% above it (vendor data, AI-judged, observational) [S32]. The full table is in `framework/ai-detection-signals.md` section 6.

**What it means for every post this framework generates**
1. **One first-hand detail per post**: a number from the brand's own work, a named situation, a real quote, a screenshot. It must come from the brand files, the content library or the user. Never invent one. If none is available, ask the user, or leave `[TO CONFIRM: what is missing]` visible in the draft.
2. **A point of view in the first two lines.** Say what the author thinks or did. A post that only summarizes a topic is what the classifier targets.
3. **No template fingerprints.** Don't reuse an opener ("Unpopular opinion:", "Raise your hand if") or the same post skeleton within a week. Vary paragraph and list shapes between posts.
4. **Voice check**: run the word, phrase and structure checks in `framework/ai-detection-signals.md` (the lists live there, not here).
5. **Visuals**: real screenshots, photos or diagrams over generic AI images.
6. **Comments and replies are written by a person.** Never draft them in bulk. Since November 2026 suspected AI comments are shown less and don't reach the creator's notifications [S34].

### Format Performance (2026)

Choose the format by what the content is (steps or reference: document; proof: screenshot image; story or opinion: text), then use these tables to break ties.

**Company Pages**, engagement rate by impressions [S14]. The 2025 column covers 2.45M posts from about 26,000 pages; the Q3 2026 column is a single quarter from the same benchmark page, whose stated date range is inconsistent, so read it as a direction:

| Format | 2025 | Q3 2026 |
|---|---|---|
| Document (PDF carousel) | 7.0% | 6.40% |
| Multi-image | 6.45% | 6.40% |
| Video | 6.0% | 5.25% |
| Single image | 5.3% | 4.70% |
| Text only | 4.5% | 3.50% |
| Poll | 4.2% | 3.60% |
| Link | 3.25% | 2.50% |

**Personal profiles**, van der Blom 2026 (1.3M posts), multipliers vs the median post, reported secondhand [S15]:

| Format | Reach | Engagement |
|---|---|---|
| Document | x1.39 | x1.30 |
| Image | x1.20 | x1.33 |
| Text only | x1.07 | x0.78 |
| Video | x0.86 | x0.93 |
| Poll | x1.78 | x0.37 |

Notes:
- **Video** on personal profiles fell below baseline in 2026 for the first time in three years [S15]. Among 36,946 personal videos, 30-60 s did worst and 3 min+ did best by median impressions [S15]. Use video when the brand has a speaker and a real scene, not as a reach tactic.
- **Polls** bring reach, not conversation [S15]. Against photo posts by the same authors, polls went from +9% to -22% in mid-May 2026 [S31]. Use them rarely and only with a real question.
- **Link cards** went from -39% to -19% against photo posts in the same dataset [S31]; see the link rows in "Creator and vendor claims".
- **Multi-image** (up to 20 images) is a different format from a PDF document. On Company Pages, posts with 5+ images did x1.75 [S22].
- **Reposts** without your own words do little; add a few sentences of your own.
- **Newsletters**: van der Blom says newsletters beat long-form LinkedIn articles and that about 80% of his own conversions come from newsletters (his experience, not a dataset) [S21]. Start one only if the brand can publish monthly.
- **AI search**: LinkedIn is the #2 cited source in AI answers, behind YouTube; 75% of those citations are personal profiles and 72% of cited LinkedIn content is text posts [S26]. Clear, specific text posts from personal profiles also help here.

### Optimal Posting Times (in your audience's timezone)

The data conflicts. Treat time as a minor lever.

| Source | Best slots found |
|---|---|
| Buffer, 4.8M posts [S24] | Wed 16:00, Fri 15:00 and 16:00; 15:00-20:00 on weekdays is the peak window; mornings worse; Monday weakest, Tuesday close behind |
| Sprout Social [S25] | Tue 11-17, Wed 11-16, Thu 13-17 |
| MagicPost, 687k posts [S31] | The posting hour moves final reach by 2% or less |

**Rule**: post on a weekday afternoon in the audience's time zone, and avoid weekends and Monday morning. Time is a minor lever, so don't hold a ready post for a slot. A brand that wants to test can compare one early-afternoon slot with one late-afternoon slot for four weeks each and keep the better one.

### Optimal Length

- **Text post: aim for 1,000-1,800 characters. This is a target, not a gate**: a shorter post is fine when it is complete, and a post is never padded to reach the range. On 372,126 personal posts, 1,301-2,500 characters had the best median engagement and under 400 the worst; measured against each author's own baseline (709,195 posts) the best range was ~1,200-1,500 and under 400 was ~-14%, with gaps of a few percent [S16]. Length is a nudge, not a lever. LinkedIn's limit is 3,000 characters.
- **Hook: first line under ~80 characters, complete hook inside the first ~140.** Shorter first lines score higher, and 0-40 characters was the best bucket: 2.61% median engagement vs 2.08% for 200+ [S17]. Mobile shows about 140 characters before "see more", desktop about 210 (third-party measurements, no official figure).
- **How length and "see more" interact**: everything after the fold is read only by people the hook convinced. So the hook must be complete before the fold, and the paragraph right after the fold must pay off fast. Don't spend the visible lines on a one-word line followed by a blank line (some tools count blank lines toward the cutoff). A 1,000-1,800 character body only works if every paragraph earns the next one; cut rather than pad.
- **Paragraphs**: 1-3 lines (at most ~300 characters), blank line between them, lengths varied. A paragraph is a block between blank lines.
- **Carousel caption**: 2-4 sentences; the slides carry the content.

### Hashtag Strategy

- **0-2 hashtags, optional.** LinkedIn's VP of Product says hashtags don't affect distribution [S10]; LinkedIn's Lorenzetti calls them "a nice to have, not a need to have" [S11]. Vendor data finds no effect for 1-3 hashtags [S31], or posts without hashtags 5-10% ahead [S15].
- Placement doesn't matter (end of post or first comment).
- Use them as topic labels. Some practitioners note the first hashtags appear in the post URL, which may help search engines (unverified).
- Take hashtags from the brand's own files (`brands/[brand]/content-pillars.md` or `brand-voice.md`). This playbook holds no hashtag list because it serves every brand.

---

## LinkedIn Post Structure

### Anatomy of a Post

```
[HOOK: first line under ~80 characters; whole hook inside ~140 characters]
States the situation, claim or result. Contains or sets up the point of view.

[BLANK LINE]

[BODY: aim for 1,000-1,800 characters in total; shorter when complete, never padded]
Short paragraphs (1-3 lines), varied lengths
At least one first-hand detail
Specific numbers with source
A list only if the content is a list (2-4 items, "-" or numbers)

[BLANK LINE]

[CLOSE: optional]
One specific question, OR a pointer to the link if the click is the goal,
OR simply end on the point of view

[HASHTAGS: 0-2]
```

### Hook Types (first line)

Ranked by median engagement on 309,614 personal posts: story 2.60%, contrarian 2.31%, statement 2.27%, results 2.19%, question 2.16% [S17]. Another dataset (1.2M posts) also puts question openers last: 19 vs 29 median likes [S19]. Lead with a situation or a story; use questions only when they are very specific.

| Type | Pattern | Example |
|---|---|---|
| **Story / situation** | {{SPECIFIC_MOMENT}} + {{WHAT_HAPPENED}} | "Our biggest client asked us to delete a feature last Tuesday." |
| **Contrarian** | {{CLAIM_AGAINST_CONSENSUS}}, stated plainly | "Weekly status meetings are the most expensive habit in our team." |
| **Statement** | {{OBSERVATION_THE_READER_RECOGNIZES}} | "Most onboarding checklists are written for the auditor." |
| **Results / data** | {{NUMBER}} + {{CHANGE}} + {{TIME_FRAME}} | "We cut release time from 9 days to 2 in one quarter." |
| **Question** (use sparingly) | {{SPECIFIC_QUESTION_WITH_A_NUMBER_OR_ROLE}} | "When did your team last delete a recurring meeting?" |

Examples are illustrations from different industries. A real hook uses the brand's own numbers and situations.

### Virality Principle: Self-Identification

> **The Self-Identification Principle (Virality Engine)**
> Content spreads when the target audience sees themselves in it and feels approval or relief ("this is exactly my experience", "I'm not the only one", "finally someone says it"). The reader's like, comment or share becomes self-expression. Every piece of content must pass this test: **"Does the target persona read this and immediately think 'this is me'?"**

**The mechanism**: self-identification, then approval, then a share that says "this is who I am" or "this is what I go through". This is a working principle, not something public data can measure. It agrees with the data above: story and situation hooks, which describe the reader's own day, beat question hooks [S17].

**Connection to hook types**:
- **Story / situation hook** = highest self-identification when the scene is the reader's, not the author's.
- **Contrarian / statement hook** = high when it says out loud what the reader already thinks.
- **Results / data hook** = medium; works when the number describes the reader's situation.
- **Question hook** = medium, and ranks last in the data; keep it specific.

**Hooks that trigger self-identification**:
| Hook | Why it works |
|------|-------------|
| "Twelve patients booked for 9:00, and reception just called in sick." | A clinic manager has lived this morning. Exact numbers, exact pressure |
| "The demo starts at 3 and staging has been down since lunch." | A scene every engineer or salesperson has lived, told in one breath |
| "When did your team last delete a recurring meeting?" | Specific enough that the reader answers it in their head |

**Hooks that DON'T trigger self-identification**:
| Hook | Why it fails |
|------|-------------|
| "Our software plans 400 delivery routes in 10 minutes." | The brand is the hero. The reader thinks "good for you" |
| "AI is transforming the future of work." | Generic. Nobody identifies with a trend |
| "Last quarter we achieved 3x the productivity." | No link to the reader's situation |

**The litmus test**: after writing a hook, ask "does the target persona read this and think 'this is my life'?" If not, rewrite it from the reader's side.

**Exception**: launch posts (see "Launch Post Strategy") and L6 founder stories open on what the author built or did. They pass when the persona recognizes the problem behind that action.

### Formatting

**Do**:
- Blank lines between ideas
- Lists with "-" or numbers, only when the content is a list; 2-4 items of uneven length
- Specific numbers ("200", not "many")
- Real quotes in quotation marks
- At most 2 emoji, each with a function (a data marker, a warning). Emoji neither help nor hurt much

**Don't**:
- Walls of text
- Arrow bullets ("→") or decorative emoji
- Unicode "bold" or "italic" letters: LinkedIn's composer has no native bold, and these characters break screen readers and search
- ALL CAPS
- Hashtags inside sentences
- External links, unless the click is the goal of the post

---

## Fill-in Templates

The fill-in templates for L1-L8, with worked examples for L1, L2, L4 and L8, live in `framework/content-frameworks.md`; brand examples are in `brands/[brand]/framework-examples.md`. This file keeps only the rules they share. Worked examples show the kind of detail wanted, not a skeleton to copy (see the rules in `framework/content-frameworks.md`).

**Rules for every template**
- `{{FIRST_HAND_DETAIL}}` is mandatory. Take it from the brand files, the content library or the user; never invent it. If missing, ask or leave `[TO CONFIRM: what is missing]` in the draft.
- Text in parentheses is an instruction for the writer. Delete it before publishing. "e.g." text shows the kind of line wanted; write a new one for each post.
- Placeholders are slots to fill. Write the connecting words around them in the brand's voice.
- Lists: 2-4 items, uneven lengths, "-" or numbers. Turn a list into prose when it reads better. For 5 or more items, consider a carousel; a real list of 5-7 short steps or items can stay in a text post.
- If a template's optional closing slots stay empty, the last two lines must still be a fact, a decision, an open doubt or a post-specific question (item 9 of the AI check). A lesson or moral never closes the post.
- Close: at most one question, about a detail only this post contains. Ending on the point of view is fine. No bait CTAs (see "Calls to Action").
- Hashtags: 0-2, from the brand's files.
- Don't use the same template, or the same opener, twice in a row.

---

## Engagement Strategy

### Calls to Action
- **At most one CTA.** A closing question has a tiny or neutral effect on reach: about +3% in one MagicPost analysis of 2025 posts [S33], flat (-2% to 0%) in its 687k-post study [S31]. Van der Blom's data finds closed questions draw 2.7x more comments than open ones, which measures comment count, not reach [S15]. Add a question only when you want the answers.
- **Allowed**: one question tied to a detail of this post (see T6 in `framework/ai-detection-signals.md`); "link in comments" or a link in the body when the click is the goal; "save this for {{SITUATION}}" when the post is genuinely reference material (no tested effect).
- **Never**:
  - "Comment {{KEYWORD}} and I'll send it": about -50% impressions since LinkedIn's July 27, 2026 change (from +9% to -52% in one MagicPost study [S18], from +10% to -47% in another [S31])
  - "Tag a colleague who...", "comment to agree", "Agree?", "Thoughts?", "What do you think?", "Like if you also..."
  - "DM me for...": -26% impressions [S18]
  - Plain "please comment / repost" requests: about -20% [S18]

### Responding to Comments
- The author replies personally, with substance: a data point, an example or a follow-up question. Not "thanks!".
- Reply in the first hours and keep replying over the next 2-3 days. Reach is a multi-day tail [S31].
- Whether fast replies raise reach is disputed: threaded conversations went with up to 2.4x reach in one dataset [S15], replying within the hour had no measurable effect in another [S31]. The quality of the thread is what to aim for.
- Never use automated or AI-drafted replies [S3][S4]. Since November 2026 suspected AI comments are demoted in "Most relevant" [S34].

### Commenting on Other People's Posts
- 3-5 comments a day on posts inside the brand's topics, written by a person (a planning choice, not a measured optimum).
- Add an insight or an example; "great post!" adds nothing. A comment that reads as AI-written is now shown less [S34].
- Off-topic commenting may blur the author's topic profile (creator claim).

### Tagging
- Tag people who are part of the story (a co-author, the colleague in the anecdote). No evidence of a penalty for relevant tags [S11].
- Never tag people to pull them into the comments.

### Company Page vs Personal Profiles
- The same text posted by a person reached 2.74x what the Company Page reached, on average over 700+ cases (per follower the Page did better) [S22].
- Employee posts in their own words earned 7.7x the engagement of an unchanged company post [S22].
- **Rule**: about 80% of content from personal profiles (founders, team), 20% from the Company Page (news, product, jobs, reposts with a line in the employee's own words). This split is a strategy choice, not a measured optimum.

### After Publishing
- After 7 days, check the post's in-network vs out-of-network views, saves, sends and followers gained in LinkedIn's creator insights [S35]. A post that travels outside the network, or brings followers, has a topic worth repeating.
- Compare each post with the author's own median of the last 20 posts, not with other accounts.

### Monthly review
- Count last month's published posts by brand level: about 65% should name no brand and at most 10% should sell directly (project rule in `CLAUDE.md`).
- Check the pillar and funnel mix against the brand's `content-pillars.md` and S1 in `framework/content-frameworks.md`.

---

## Pre-Publishing Quality Checklist

Each item is yes/no, answered from the post, its metadata and the brand's files. Any "no" means rewrite before publishing. "Pending" placeholders mean the draft is not publishable yet. Run the AI check (`framework/ai-detection-signals.md` section 7) first; item 7 below is its result.

### Content
- [ ] Does the post contain at least one first-hand detail (own number, named situation, real quote, screenshot) taken from the brand files, the content library or the user? If it is still a `[TO CONFIRM: ...]` placeholder, the answer is "pending"; never turn it into "yes" by guessing.
- [ ] Do the first two lines (the first ~140 characters, before "see more" on mobile) state the author's point of view or action?
- [ ] Can the target persona place themselves in the first two lines, either because they describe the persona's situation or because the author's action is told so the persona recognizes the problem behind it? Launch posts and L6 founder posts may open on the author's action. (This is the checkable part of the "this is me" test in "Virality Principle".)
- [ ] Does every number have a named source and year, or come from the brand's own data?
- [ ] Is the topic inside one of the pillars in `brands/[brand]/content-pillars.md`?

### Voice
- [ ] Does it use the vocabulary, stance and language of `brand-voice.md` and the brand's tone guide? Devices and format follow `framework/ai-detection-signals.md` section 8.
- [ ] Is every item of the AI check in `framework/ai-detection-signals.md` section 7 "yes" (or "pending" for its item 1)?

### Format
- [ ] Is the first line under ~80 characters, with the whole hook inside the first ~140?
- [ ] Is every paragraph needed, with nothing added only to reach a length? (Text post target: 1,000-1,800 characters, shorter when complete; carousel caption: 2-4 sentences.)
- [ ] Is every paragraph at most ~300 characters (about 3 lines on desktop), with a blank line between paragraphs?
- [ ] Are there 0-2 hashtags?
- [ ] Are there at most 2 emoji, each with a function, and no Unicode bold or italic?
- [ ] Is there no external link, or is the click the actual goal of the post?

### CTA
- [ ] Is there at most one CTA?
- [ ] If the post ends on a question, does it name a detail only this post contains?
- [ ] Is it free of "comment KEYWORD", "tag a colleague", "comment to agree", "Agree?/Thoughts?", "DM me" and "like if"?

### Against the brand's files
- [ ] Does the opener differ from the openers of the last 3 published posts in `brands/[brand]/content-library/`?
- [ ] Does the post's metadata name the target persona, the pillar and the funnel stage (TOFU, MOFU, BOFU or BRAND)?

Two checks need more than one post, so they live elsewhere: the brand-level mix in "Monthly review" under "After Publishing", and the headline match in "Profile Alignment".

---

## Posting Frequency

**Minimum**: 2 posts/week
**Default**: 3 posts/week
**Maximum**: 4-5 posts/week

LinkedIn's VP of Product recommends 2-5 posts a week [S10]. In van der Blom's November 2026 data, posts scored 0.95 per post at 2-3 posts a week and 0.92 at 4-5, and a week with 2-3 posts had 2.28x the impressions of a week with one [S22]. So more posts add total reach while each post does slightly worse. In a podcast interview the host summed up van der Blom's view as the optimum falling from 5-6 to 2-4 posts a week [S21].

- Leave about a day between posts: posts published close together compete with each other [S10].
- A pause is not fatal: the first post after a break of 2+ weeks got +19% impressions in one dataset [S31].
- Consistency matters more than volume (Buffer's reading of its 4.8M posts) [S24]: pick a rhythm the brand can keep for months.

---

## Reach Expectations (2026)

- **Median post**: about 840 impressions (476,465 posts) [S15].
- **Trend, personal profiles**: -6.6% median impressions from March 2025 to February 2026 [S15]; -14.9% over the six months to November 2026 [S22]. In a van der Blom interview the host put the loss for active creators at about 60% over two years (spoken, no dataset shown) [S21].
- **Trend, Company Pages**: data conflicts, from +33% [S15] to -7.3% [S22].
- **Engagement mix**: likes -13%, comments -17%, shares -10% year on year, while overall engagement rose 14% through clicks, swipes and views [S20].

| Account size | Rough reach per post (planning guide, no published source) |
|--------------|-------------------|
| 1K-5K followers | 500-1,000 views |
| 5K-10K followers | 1,000+ views |
| 10K-50K followers | 2,000-5,000 views |
| 50K+ followers | 5,000-15,000 views |

**What this means for strategy**:
- Set the baseline from the author's own last 20 posts; recalibrate every quarter.
- Judge a post by comments from the target persona, saves, sends and out-of-network reach, more than by raw views.
- A drop in views across the platform is not a verdict on one post.

---

## Profile Alignment

LinkedIn's ranking model reads the author's headline, company and industry [S1]. Since November 2026 it also matches embeddings of the public profile (headline, summary, skills, work history and education; names and gender are left out) to post content when picking posts for people outside the author's network [S9]. A post found this way reaches non-connections only after one member outside the author's network has liked, commented on or shared it [S9], so the first comment or reshare from outside the network is what opens this source. LinkedIn's Lorenzetti put it as: they'll match your name and headline to what you're saying [S11].

**Best practices**:
- Headline and About section name the topics the author posts about. Check this when a post opens a new topic, since the per-post checklist can't see the profile
- Skills list includes the 2-3 content pillars
- When the content strategy shifts, update the profile first
- Verification is useful for the verified-only comment filter; there is no evidence it boosts reach

**Example**: a headline that says "Marketing Manager" on an author who posts about warehouse automation sends mixed signals; "Operations lead, warehouse automation for mid-size retailers" matches.

---

## Content Saveability

Saves and sends now appear in creator analytics [S35]. LinkedIn has not published how much they weigh in ranking; "a save is worth 5x a like" is a vendor estimate. Treat saves as the best available sign that a post is reference material, and design for them only when the content really is reference material.

**High-save content types**:
- **Frameworks and models**: structured thinking tools
- **Numbered lists**: tips, mistakes, lessons people return to
- **Step-by-step how-tos**: processes the reader will repeat
- **Templates and checklists**: ready to use
- **Key data**: numbers with a source people will quote

**CTA for saves**: "Save this for your next {{SITUATION}}" is allowed when the post is reference material. It has no tested effect, so don't add it to stories or opinions.

**Connection to carousels**: documents have the highest engagement rate on Company Pages and the best reach multiplier on personal profiles [S14][S15], and reference content suits them. Small accounts get no document reach premium (see "Carousel Strategy").

---

## Launch Post Strategy (Promoting a Project/Product)

Practices for launching open-source projects, AI tools, products and side projects. Updated December 2026.

### Key Principles

**1. Build in public, then announce**
Tell why and how you built it. "I spent six weeks studying how 60 creators write" draws more interest than "Launching my new tool". Practitioner advice, not tested in data.

**2. Personal hook with a specific number**
Put the "what" and a concrete number in the first line. Story-style first lines beat question hooks on the largest hook dataset [S17].

**3. Proof over claims**
Show the real work: screenshots, repo structure, real names, your own numbers. This is also the first-hand detail LinkedIn's 2026 AI rules reward.

**4. Announcements are not penalized as such**
Promotional and announcement posts had 2.75% median engagement vs 2.33% for other posts (376,423 posts; about 4% of posts are promotional) [S15]. A good launch post doesn't need to hide that it is a launch.

**5. One open question as the CTA**

Weak CTAs (bait or generic):
- "Agree or disagree?"
- "Like if you also..."
- "Comment LAUNCH and I'll send you the link"

Strong CTA (invites a real answer): a question about the exact problem this launch solves, written new for each launch, e.g. "How do you handle {{PROBLEM}} today, and what does it cost you each week?"

**6. Stay around for days**
Be available to reply in the first hours and over the next 2-3 days. Reach keeps growing for days [S31].

**7. Visual proof over AI images**
Real screenshots (single or multi-image) or a document of 9-12 slides. Accounts under 1K followers get no document reach premium [S15], so screenshots are often the better choice for a small account.

**8. The link is the goal, so accept its cost**
A launch exists to get clicks. In vendor datasets a link in the body costs about 19-26% of reach, mostly on Company Pages (Ordinal finds almost no penalty on personal profiles), and a link in the first comment about 11% [S18][S23]. Pick one placement on purpose and make the post worth reading without clicking.

### Optimal Launch Post Structure

```
[HOOK: what you built or did + a specific number, under ~80 characters]
{{FIRST_PERSON_ACTION}} {{NUMBER}} {{THING}} in {{TIME_PERIOD}}.

[BLANK LINE]

[CONTEXT: why you did it, 2-3 lines]
{{REAL_MOTIVATION}} (the problem you had, in your own words)

[BLANK LINE]

[WHAT IT IS: concrete, with numbers]
- {{NUMBER}} {{THING}}
- {{NUMBER}} {{THING}}
- {{SETUP_COST_OR_TIME}}
(2-4 items of uneven length)

[BLANK LINE]

[PROOF: FIRST_HAND_DETAIL]
{{WHAT_HAPPENED_THE_FIRST_TIME_YOU_USED_IT}} (include what broke)

[BLANK LINE]

[INSIGHT: what you learned building it, as your own opinion]
{{LESSON}}

[BLANK LINE]

[ACCESS: who it is for and what it costs]
{{WHO_CAN_USE_IT}}, {{COST_OR_LICENSE}}.

[BLANK LINE]

[CTA: one specific question, or none]
{{QUESTION}} (about a detail only this launch has)

[LINK: in the body or the first comment, chosen on purpose]
[HASHTAGS: 0-2]
```

### Winning Hook Patterns for Launch Posts

| Pattern | Example | Why it works |
|---------|---------|-------------|
| **Number + unexpected action** | "I studied 60 world-class experts, then coded them into a git repo" | Specific, and the second half is unexpected |
| **Time invested + result** | "{{TIME}} of research turned into 17 templates anyone can use for free" | Shows effort; "free" surprises |
| **Personal before/after** | "A year ago I wrote every post from scratch. Today I type /linkedin-post" | A concrete change the reader can picture |
| **Contrarian + evidence** | "I don't believe in the perfect prompt, and I have the test results to show why" | Challenges a common belief and promises proof |

### What NOT to Do in a Launch Post

| Mistake | Why | Alternative |
|---------|-----|-------------|
| Delaying the announcement | The reader can't tell what the post is about | Put the "what" in the hook, the "why" in the body |
| Listing features | Nobody reads a feature list | Show what the user gets, with one real example |
| No proof | Without proof, it's an opinion | Screenshots, numbers, real names |
| Vague CTA | "Learn more" drives nothing | One specific question, plus the link |
| Generic AI images | Readers spot them and scroll; they also look like slop | Real screenshots, diagrams, a document |
| Comment-keyword CTA | Lost about half its impressions after July 2026 [S18] | Post the link directly |

### Launch Post Timing

- Use the brand's best-tested weekday slot (see "Optimal Posting Times"). No data supports Monday as a special launch day.
- Avoid weekends.
- If you have several posts about the launch, leave at least a day between them (for example Tuesday, Wednesday, Friday).
- Block time to reply on launch day and the two days after.

---

## Carousel Strategy (Document Posts)

LinkedIn carousels are PDF (or PPT, DOC) documents uploaded as native posts; readers swipe through the pages in the feed. Native multi-image posts (up to 20 images) are a separate format.

### Why Carousels Work

- **Engagement rate (Company Pages)**: documents 7.0% vs single images 5.3% in 2025, 6.40% vs 4.70% in Q3 2026 [S14]
- **The lead is shrinking**: against photo posts by the same authors, carousels went from +21% to +9% in March 2026 [S31]
- **Reach (personal profiles, 2026)**: documents x1.39 vs the median post, images x1.20 (secondhand) [S15]
- **Swipes count**: swipes and clicks are part of the "invisible" interactions that drove engagement up in 2026 [S20]
- **Small-account caveat**: documents reached x0.86 for accounts under 1K followers, x1.05 at 5-20K and x1.49 at 50K+ (sample not stated) [S15]. Under 1K followers, use a carousel when the content needs slides, not for reach

### Optimal Number of Slides

| Slides | When |
|--------|------|
| **Under 5** | Avoid: the weakest range (about -35% reach) [S15] |
| **5-8** | A single short idea; acceptable, below the data's best range (6-8 slides: median 26 likes) [S29] |
| **9-12** | Default. 9-12 slides had a median of 49 likes vs 26 for 6-8 slides (67,765 carousels) [S29] |
| **13+** | Fine if every slide earns its place; median likes kept rising past 12 in the same dataset (58 at 13-20, 60 at 21+) [S29] |

### Structure of an Effective Carousel

```
SLIDE 1 - COVER (the hook)
  Title that stops the scroll (max 8-10 words)
  Subtitle with what the reader will get
  Author name + brand logo

SLIDE 2 - THE PROBLEM / CONTEXT
  The situation the persona recognizes, or a sourced number
  Opens the question the next slides answer

SLIDE 3 to N-1 - THE CONTENT
  One idea per slide
  Title + short paragraph (max 40 words)
  Each slide builds on the previous one
  At least one slide carries the first-hand detail (screenshot, real number, quote)

SLIDE N - CLOSE
  The most useful fact, decision or next step from the slides (a recap moral fails item 9 of the AI check)
  One CTA at most (follow, save, or one question); no bait
  Author name + brand logo
```

### Design Rules

1. **One idea per slide**: if the title doesn't fit in 6-8 words, split the slide
2. **Max 40 words per slide**
3. **Visual consistency**: same fonts, colors and layout on every slide
4. **Readable fonts**: at least 24pt body, 36pt+ titles
5. **White space**: an extra slide is better than a crowded one
6. **Swipe cues**: a visual hint on slide 1 that there is more
7. **The cover does the work**: only slide 1 shows in the feed, so it must stand alone
8. **Check before posting**: documents cannot be edited after publishing; upload a new post to fix an error

### Technical Specs

| Aspect | Value |
|--------|-------|
| **Format** | PDF (also PPT, PPTX, DOC, DOCX) |
| **Max size** | 100 MB, 300 pages |
| **Recommended ratio** | 4:5 (1080x1350px). Portrait images had 2.83% median engagement vs 2.14% for horizontal (image posts, 368,489) [S15]; for documents this is a reasonable assumption, not tested |
| **Alternative ratio** | 1:1 (1080x1080px) |
| **Tools to create** | aicarousels.com, Canva, Figma, Google Slides |

### Effective Carousel Types

| Type | Structure | Example |
|------|-----------|---------|
| **Numbered list** | "N mistakes/tips/lessons", one per slide | "{{N}} {{TOPIC}} mistakes we made in our first year" |
| **Step-by-step how-to** | A process with numbered steps | "How we set up {{PROCESS}} in {{N}} steps" |
| **Data + analysis** | Sourced number, explanation, implications | "{{SOURCED_NUMBER}}: what it means for {{PERSONA}}" |
| **Myth vs reality** | Common belief, why it fails, what works | "{{N}} {{TOPIC}} beliefs that slowed us down" |
| **Before/After** | Old way, change, result | "{{PROCESS}} in {{YEAR_A}} vs {{YEAR_B}}" |
| **Framework/Model** | A model explained slide by slide | "The {{FRAMEWORK_NAME}} we use for {{DECISION}}" |
| **Screenshot walkthrough** | Real screens with one annotation each | "What our {{TOOL}} looks like after {{N}} months" |

### Carousel Caption

The text above the carousel:
- **Complementary**: adds context, doesn't repeat the slides
- 2-4 sentences, with the hook in the first ~140 characters
- One specific question at most
- A link only if the click is the goal
- 0-2 hashtags

### Carousel Check
- [ ] 9-12 slides (or a reason for fewer)?
- [ ] Does the cover work alone in the feed?
- [ ] One idea per slide, max 40 words?
- [ ] At least one slide with a first-hand detail?
- [ ] 4:5 PDF, proofread (it can't be edited later)?

---

## Sources

Tags: LinkedIn = official statement; others are vendor or practitioner data (directional). Sources were re-read on 2026-12-02; "via search snippet" means the page itself was not opened.

- [S1] LinkedIn Engineering, "Engineering the next generation of LinkedIn's feed", 2026-03-12. https://www.linkedin.com/blog/engineering/feed/engineering-the-next-generation-of-linkedins-feed
- [S2] LinkedIn Newsroom, "How LinkedIn is improving the feed", 2026-03-12. https://news.linkedin.com/2026/ImprovingTheFeed
- [S3] LinkedIn Newsroom, "Authentic content and conversations", 2026-03-13. https://news.linkedin.com/2026/authentic-content-and-conversations
- [S4] Social Media Today, LinkedIn measures against engagement pods, 2026-02-16. https://www.socialmediatoday.com/news/linkedin-outlines-more-measures-to-combat-engagement-pods/812290/
- [S5] LinkedIn Newsroom, "Keeping conversations real on LinkedIn", Laura Lorenzetti, first posted on LinkedIn 2026-05-20, Newsroom 2026-06-04, primary page read 2026-12-02. https://news.linkedin.com/2026/keeping-conversations-real-on-linkedin
- [S6] TechCrunch, LinkedIn adds a button to report AI slop, 2026-07-30. https://techcrunch.com/2026/07/30/linkedin-adds-a-button-to-report-ai-generated-slop/
- [S7] Social Media Today, 1M slop reports, slop definition (Sam Corrao Clannon) and the "40% fewer views" claim (Hari Srinivasan), 2026-08-20. https://socialmediatoday.com/news/linkedin-says-1m-people-have-reported-ai-slop/828465 ; also Moneywise. https://moneywise.com/news/top-stories/linkedin-ai-slop-button-views-drop
- [S8] Social Media Today, per-viewer comment ranking, ~2026-08-09. https://www.socialmediatoday.com/news/linkedin-updates-feed-display-to-drive-more-post-replies-and-comments/827394/
- [S9] LinkedIn Engineering, "Profile Relevance: boosting feed relevance with LLMs at LinkedIn", 2026-11-09. https://www.linkedin.com/blog/engineering/feed/profile-relevance-boosting-feed-relevance-with-llms-at-linkedin ; summary by Social Media Today (which wrongly lists posting history as an input). https://www.socialmediatoday.com/news/linkedin-explains-its-improved-content-recommendation-system/874206/
- [S10] Social Media Today, LinkedIn VP G. Sachdeva's tips for 2026, 2025-12-21. https://www.socialmediatoday.com/news/linkedin-shares-tips-on-how-to-boost-your-in-app-performance-in-2026/808448/
- [S11] Buffer, LinkedIn algorithm guide with quotes from LinkedIn's Laura Lorenzetti, 2025-12-19. https://buffer.com/resources/linkedin-algorithm/
- [S12] arXiv 2501.16450, 360Brew paper, all versions withdrawn, checked 2026-12. https://arxiv.org/abs/2501.16450
- [S13] All In, "LinkedIn 360Brew explained", 2026-06-13. https://media-all.in/en/blog/linkedin-360brew-ai-algorithm-explained/
- [S14] Socialinsider, LinkedIn benchmarks (2025 annual data and Q3 2026), read 2026-12-02. https://www.socialinsider.io/social-media-benchmarks/linkedin
- [S15] AuthoredUp, LinkedIn post statistics (incl. van der Blom 2026 multipliers, video, images, promo posts, carousels by follower size), 2026. https://authoredup.com/blog/linkedin-post-statistics
- [S16] AuthoredUp, post length study, 2026-04-02 (updated 2026-11-05). https://authoredup.com/blog/linkedin-character-limit
- [S17] AuthoredUp, hook study (309,614 posts), 2026. https://authoredup.com/blog/linkedin-hook-examples
- [S18] MagicPost, comment-bait study (684k posts, within-author): comment keywords, "DM me", comment and repost requests, link in the first comment, 2026-09. https://magicpost.in/studies/linkedin-comment-bait
- [S19] MagicPost, hook study (1.2M posts), 2026. https://magicpost.in/blog/linkedin-hooks
- [S20] Metricool, LinkedIn study 2026 (673,658 posts), 2026-04-14. https://metricool.com/press-release-linkedin-study-2026/
- [S21] Creator Science podcast ep. 307 with Richard van der Blom, 2026-06-02. https://creatorscience.com/podcast/richard-van-der-blom-2/
- [S22] Pettauer on van der Blom's November 2026 report (800k+ posts, mostly Company Pages), published 2026-11-19. https://pettauer.net/en/linkedin-company-pages-in-2026-what-the-november-algorithm-update-shows/
- [S23] Ordinal, LinkedIn link penalty study (also cites LinkPost and van der Blom), 2026-08-08. Ordinal sells a tool that posts links in comments. https://www.tryordinal.com/blog/linkedin-link-penalty-study
- [S24] Buffer, best time to post on LinkedIn (4.8M posts), 2026-09-09. https://buffer.com/resources/best-time-to-post-on-linkedin/
- [S25] Sprout Social, best times to post on LinkedIn, updated 2026-03. https://sproutsocial.com/insights/best-times-to-post-on-linkedin/
- [S26] Meltwater, LinkedIn AI visibility study (9.5M AI citations), 2026-05. https://www.meltwater.com/en/blog/linkedin-ai-visibility-study
- [S27] RecurPost, review of LinkedIn's feed engineering posts, 2026. https://blog.recurpost.com/linkedin-feed-engineering-explained/
- [S28] Not used: the summary once cited here could not be located on 2026-12-02, and the figures it supported were removed.
- [S29] MagicPost, how many slides in a LinkedIn carousel (67,765 carousels), 2026, via search snippet. https://magicpost.in/blog/how-many-slides-in-a-linkedin-carousel
- [S30] Forbes, van der Blom data on AI-written posts, 2026-11-26, blocked (403), not read: unverified. https://www.forbes.com/sites/jodiecook/2026/11/26/7-linkedin-algorithm-secrets-uncovered-by-studying-13-million-posts/
- [S31] MagicPost, LinkedIn algorithm changes (687k posts, within-author): views over time, breaks, posting hour, early replies, hashtags, comment requests, polls, carousels and link cards against photo posts, closing questions, 2026. https://magicpost.in/studies/linkedin-algorithm-changes
- [S32] MagicPost, AI slop and reach (40,937 posts, 660 creators; AI-likeness and substance judged by AI models), 2026-10-05. https://magicpost.in/studies/linkedin-ai-slop
- [S33] MagicPost, AI writing on LinkedIn, state of play (closing question and phrase formulas vs reach). https://magicpost.in/blog/ai-writing-on-linkedin-state-of-play
- [S34] Social Media Today, LinkedIn classifiers for AI-generated comments, 2026-11-15. https://www.socialmediatoday.com/news/linkedin-cracks-down-on-ai-generated-comments/874707/
- [S35] Social Media Today, new creator insights options, 2026-11-03. https://www.socialmediatoday.com/news/linkedin-details-new-creator-insights-options/873675/
- [S36] Avocado Social, LinkedIn tests a Network tab (secondary report of a test announced by LinkedIn's CPO, 2026-09-18 to 2026-10-05). https://avocadosocial.com/linkedin-tests-a-new-network-tab/
