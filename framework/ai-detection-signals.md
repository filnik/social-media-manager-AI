# AI Detection Signals: writing posts that don't read as AI-generated

> Operating guide for every skill that writes brand text: `/linkedin-post`, `/carousel`, `/video-script`, `/content-ideas`, `/viral-remix`, `/create-brand`.
> Run it in this order: substance test (section 2) before drafting, tells and vocabulary (sections 3 to 5) while drafting, humanization pass (section 6) and checklist (section 7) after the first draft.
>
> Last updated: 2026-12-02. Replaces the February 2026 version, whose LinkedIn statistics were wrong or stale.
> Evidence tags: **[data]** measured, **[expert]** editor or practitioner consensus, **[anecdote]** single creator or vendor claim, **[own]** inference by this project. **[unverified]** marks a figure whose source could not be read. Quoted examples of tells are the only place where this file breaks its own rules. Example posts, people and numbers in this file are fictional and illustrative unless a source is named.

**The aim is a post that sounds like one specific, competent person.** A post that dodges every item below and says nothing is still slop, and LinkedIn treats it as slop. Use the lists to clean a draft that already has substance; they cannot create it.

**Brand calibration**: if `brands/[brand]/ai-calibration.md` exists, read it: before/after pairs from that brand's own drafts.

---

## 1. Why it matters

### What LinkedIn does (2026)

| Date | What happened | Source class |
|---|---|---|
| 2026-03-12 | Newsroom: the feed will "reduce repetitive, low-substance posts and engagement bait" (example: "comment to agree") and favour "genuine insight, actionable ideas, and thoughtful perspectives". AI is not mentioned. | [data], primary |
| 2026-05-20 (Lorenzetti on LinkedIn; Newsroom 2026-06-04) | "Keeping conversations real on LinkedIn": AI-looking content without a clear perspective "is less likely to be widely distributed beyond a person's immediate network". AI help is allowed: "The ultimate value comes from the human behind the tool." LinkedIn says it identifies generic content correctly 94% of the time in initial testing; no false-positive rate published. | [data], primary |
| 2026-07-30 | "Seems like AI slop" report option. New classifiers cut slop from suggested recommendations outside the user's network. Creators whose content looks inauthentic from heavy AI use get a private dashboard warning. "Enhance your post" replaced by a proofreader that keeps the author's voice. CPO Hari Srinivasan at launch: "AI and slop are not the same thing" (as reported by The Register). | [data], TechCrunch; the quote [unverified], seen in a search snippet only |
| 2026-08-20 | Creator Product Lead Sam Corrao Clannon defines slop as "sophisticated or polished in its presentation, but lacks substance". Srinivasan: over 1 million people used the report option in its first two weeks, and content classified as slop gets 40% fewer views than a few weeks earlier. | Social Media Today; the 40% is a company claim, unaudited |
| 2026-11-15 | New classifiers mark suspected AI comments as lower value: they show less in the default "Most relevant" ranking, and creators are notified only of "high-quality comments". In LinkedIn's testing, views of slop comments fell by more than 20%; rollout "to everyone soon". | Social Media Today; the 20% is a company test figure |

**Consequence for the writer**: LinkedIn allows AI polishing of the author's own ideas. What it filters is a post with no information a reader could not have guessed. Information content decides, and a clean style cannot rescue an empty post. The same now holds for comments the brand leaves under other posts.

### Who can tell

| Reader | Accuracy | Source |
|---|---|---|
| Lay LinkedIn readers, AI-altered posts | 49%, i.e. chance; unsure readers default to "human"; AI alteration had no measurable effect on trust | Joos et al., arXiv 2611.06660, 2026, n=214 [data, preprint] |
| Expert annotators (people who use ChatGPT often), majority vote of five | 1 error in 300 articles; paraphrasing and humanizers barely changed it | Russell et al., arXiv 2501.15654, ACL 2025 [data, small n] |
| Pangram 4 classifier | Flags "humanized" text as AI 97.67% of the time; Italian false negatives 0.34%, false positives 0% (false negatives 1.24% across 18 languages) | arXiv 2607.27183 [data, vendor self-report] |

So the bar is "passes an editor and LinkedIn's classifier". A casual reader is the easy part. Italian text gets no protection from being Italian.

### How common AI posts are

- About 41% of LinkedIn long-form posts (over 250 words) classified as fully AI (Pangram, 2026-07-09; 1,002,627 posts across five platforms from users of its paid browser extension) [data, vendor, non-random sample].
- 53.7% of 3,368 posts from 99 influential profiles (Originality.ai, 2026-01-22). This figure covers top influencers only, at a 0.5 threshold; do not quote it as "half of LinkedIn" [data, vendor].
- Reach penalty: van der Blom's November 2026 report puts fully AI-written posts at 20-30% less reach and finds no penalty for AI-assisted posts (via Pettauer, 2026-11-19) [data, creator dataset, correlational]. A 30-40% figure attributed to him by Forbes (2026-11-26) could not be read [unverified]. Within the same author, a post rated 30 points more AI-like got about 9% fewer impressions than a comparable post (interval 6-12%) before 2026-07-27, with no extra cost detected since (MagicPost, AI-judged) [data, vendor].
- **Do not cite** "30% less reach / 55% less engagement": its origin is disputed. The hiring-manager CV statistics (80%, 57%) are about CVs and do not apply to posts.

---

## 2. The substance test (mandatory, before drafting)

A post passes only if it contains all three:

| # | Element | Counts | Doesn't count |
|---|---|---|---|
| S1 | **At least one detail only the author or brand could know** | A number with its context ("12 missed deliveries in March, 3 in April"), a proper name (tool, file, form, product, supplier), a date or period, a place, a failure with its cost, an internal artifact (log line, config value, ticket, dashboard figure, the clause a client struck out), something the author has *not* verified yet | "I've seen teams...", "Many companies...", "Ho visto studi legali perdere clienti" with no firm, case or year: unfalsifiable specificity is itself a tell [own] |
| S2 | **A point of view a competent peer could disagree with** | "A 15-minute slot is too short for a first visit", "For a team under ten people, a weekly retro costs more than it finds" | Statements nobody would argue with ("quality matters") |
| S3 | **A stake** | What it cost, what changes for the reader, what the author will do next, what is still open | A moral or a summary |

**Swap test**: could a competitor's account publish this post unchanged? If yes, it fails S1.

This is also the one lever with a measured effect on reach: posts with a concrete detail and lived experience ran above their authors' average, posts with neither well below it (section 6, "What works").

### Where the details come from

Every specific must trace to one of: the user's brief or answers, the brand files, the brand's `content-library/`, a cited public source. Nothing else.

- **Never fabricate** anecdotes, numbers, clients, quotes, dates or experiences, including "illustrative" ones. (This file's own examples are illustrative because they teach a pattern; a post's details must be real.)
- If the inputs lack an S1 detail, **ask before drafting**, with a concrete question: "What number did you see before and after?", "Which file, form or tool was it?", "What did it cost (hours, money, a client, a release)?", "What did you not manage to verify?"
- If the user wants a draft anyway, write it with visible placeholders such as `[TO CONFIRM: quanti giorni di attesa prima del cambio]` and say so in the delivery note. Never fill a placeholder with a plausible guess.
- For company brands at brand level 0, S1 can come from the brand's own data, a customer situation described in the brand files, or a cited study with its year **plus the brand's own reading of it** (what the brand sees in its own data or customers). A cited study alone fails the swap test, since any competitor can cite it. Checklist items 1 and 12 apply the same rule.

Calibration [own]: in this system's drafts, posts without a first-hand detail carried about ten structural tells in 1,500 characters; posts with dates, counts and exact identifiers still carried leftover scaffolding (negation pivots, colon reveals, arrow bullets, aphorism closers). The specifics did the humanizing. Section 3 removes the scaffolding. A brand's own pairs, when they exist, are in `brands/[brand]/ai-calibration.md`.

---

## 3. Structural tells, ranked by evidence

Structure outlives vocabulary: model word habits change every few months, sentence shapes persist [expert]. Each tell is a density signal; one occurrence proves nothing, a cluster gives the post away.

### 3.1 Rules at a glance

| # | Tell | Evidence | Rule |
|---|---|---|---|
| T1 | Negation pivot ("not X, it's Y") | [data] | **Ban**: 0 per post |
| T2 | Em dash "—" | [data], weakening; detection tell, no reach cost measured | **Ban** in Claude output |
| T3 | Rule of three, symmetrical lists | [expert] | Device budget for rhetorical triplets; a real list of three items is exempt |
| T4 | Antithesis couplet, perfect parallels | [expert] | Device budget |
| T5 | Aphorism or moral closer | [expert] | **Ban** in the last two lines |
| T6 | Generic closing question, engagement bait | [expert] + LinkedIn policy; bait [data] | **Ban** the generic question and bait; one question specific to the post is allowed |
| T7 | Arrow, emoji, checkmark bullets; bold mini-headers | [expert] | **Ban** |
| T8 | Copula avoidance, significance tails | [expert] | Replace every one |
| T9 | Signposting and false suspense | [anecdote]; Italian [expert]; "Here's how" [data] | **Ban** |
| T10 | Empty confession or permission openers | [anecdote]; candor itself [data] | **Ban** the empty opener; candor that names the mistake stays |
| T11 | Question then reveal | [anecdote]; "The result?" [data] | Stock reveal words banned; others count in the device budget |
| T12 | Colon reveal | [anecdote]; Italian [expert] | Device budget |
| T13 | Staccato fragments, anaphora | [anecdote] / [own] | Device budget |
| T14 | One-line-paragraph cadence ("broetry"), uniform sentence length | [anecdote] | Paragraph rule below |
| T15 | Relentless positivity | [expert] | At least one cost, setback or open doubt per post (S3) |

**Device budget**: the devices T3, T4, T11, T12, T13 (plus a one- to three-word punch line on its own) count together. At most **1** per post up to 1,300 characters, at most **2** in longer posts, never two of the same kind, never in the last two lines. A rhetorical triplet counts; a real list of three items (three steps, three versions, three failures that each happened) does not.

Bans are where evidence is strong or the cost of avoiding is zero. Budgets are where a total ban would make the writing stiff: a real list of three, one colon, one short line are things people write.

**How much the phrase tells cost in reach** [data, vendor]: in English posts compared with the same author's other posts (MagicPost, December 2024 to May 2026), "Stop X. Start Y." cost about 6.7%, "It's not X, it's Y" 4.9%, "The result?" 4.8% and "Here's how / Here's what" 4.3%, with no extra cost detected after 2026-07-27. A lone em dash showed no measurable cost. In French the cost of formula phrasing ran two to three times higher (MagicPost, 287,120 English and French posts); no Italian reach study exists that this project found. So the bans on these phrases are mainly about detection and editors; substance (section 2) is the reach lever.

### 3.2 The tells

In the rewrites in this file, square brackets ("[N]", "[month]", "[cliente]") stand for facts the author must supply. In a real draft they are `[TO CONFIRM: ...]` placeholders (section 2).

**T1. Negation pivot, "not just X but Y"** [data] · Ban
- Looks like: EN "It's not X, it's Y." · "X isn't the problem. Y is." · "Not just X, but Y." · "No X. No Y. Just Z." IT "Non è X, è Y." · "Non si tratta di X, ma di Y." · "Non solo X, ma anche Y." · "Il problema non è X. Il problema è Y."
- Why: the best-documented structural tell. Pew counted "negative parallelism" rising from 0.87 to 2.36 per 10,000 words on the web, January 2023 to January 2026. Pangram estimates about 3x the human rate across ChatGPT, Claude, Gemini and open models (secondhand, via The Atlantic). Pillitteri and Munich list it first among Italian signs; Il Post lists it among nine. Reach cost about 4.9% within author (section 3.1). It also invents a strawman X that nobody claimed.
- Fix: say Y directly. If the contrast carries the point, show the case where X happened and what it cost.
- Allowed: plain factual negation ("The courier never called"). The ban covers the frame where X exists only to be knocked down.
- Rewrite: "The problem with our waiting list isn't the number of doctors. It's the no-shows." → "About one booked slot in [N] goes to a patient who doesn't show up, and another doctor would leave those slots just as empty."

**T2. Em dash** [data, weakening] · Ban in output
- Looks like: "The truck left on time — and arrived two days late."
- Why: web-wide use doubled 2023 to 2026 (Pew, 5.79 to 11.19 per 10,000 words). Newer GPT models now sit below the human baseline and Wikipedia moved "em-dash overuse (2022-September 2026)" to its historical indicators, but Claude is reported to remain above professional writers [anecdote, unverified]. It is a detection tell: MagicPost found no measurable reach cost for a lone em dash. Its absence never proves a human wrote the text.
- Fix: EN comma, parentheses or a full stop. IT see section 5.4. Do not swap every dash for a semicolon: that creates a new repeated tell.
- Rewrite: "The truck left on time — and arrived two days late." → "The truck left on time. It arrived two days late."

**T3. Rule of three, symmetrical lists** [expert] · Device budget
- Looks like: EN "Fast, reliable, secure." · "True for the front desk, for the warehouse, for the sales team." IT "Veloce, affidabile, sicuro." · "Ascolto, empatia, competenza." · synonym strings "Autentico, vero, genuino, reale."
- Why: Wikipedia, Pillitteri and Munich name it; Il Post's first sign is a bullet list of three, and linkedinforbusiness.it's first signal is three items with the same structure. The widening triplet ("for X, for Y, for Z") stretches a claim beyond what the author checked.
- Fix: count the real items. Two is fine, four is fine, and items can have different lengths. Cut the generalization the author did not verify.
- Rewrite: "True for the front desk, for the warehouse, for the sales team." → "I checked this at the front desk only. The warehouse may have the same gap, and I haven't looked yet." (only if true)

**T4. Antithesis couplet, over-perfect parallels** [expert] · Device budget
- Looks like: EN "Perfect contracts nobody signs. Sloppy emails everyone answers." IT "Contratti perfetti che nessuno firma. / Email sciatte a cui tutti rispondono."
- Why: mirrored syntax built to be quoted; Munich lists "parallelismi simmetrici troppo perfetti". Often a negation pivot in disguise.
- Fix: keep the content and break the mirror: different subjects, different lengths, one concrete noun.
- Rewrite: → "Our standard contract runs to [N] pages, and [N] of the last [M] clients asked for a shorter one. The one-paragraph summary we send by email gets an answer the same day."

**T5. Aphorism or moral closer** [expert] · Ban in the last two lines
- Looks like: EN "A clean audit says one thing: nobody looked hard enough. The rest is trust." · "Progress over perfection." · "And that's the point." IT "Il futuro è adesso." · "Non ci resta che abbracciare il cambiamento."
- Why: the line sounds meaningful and restates what the post already said (Sam Kriss, Substack 2026-05-25, following his 2025 NYT Magazine piece). Munich calls these "chiusure da comunicato stampa"; linkedinforbusiness.it lists the motivational closing paragraph. It is exactly "polished but lacks substance".
- Fix: end on a fact, a decision, the next action or what is still unknown.
- Rewrite: → "Next month we'll compare the audit with the [N] complaints we received and see which ones it missed."

**T6. Generic closing question, engagement bait** [expert] + LinkedIn policy · Ban the generic question and bait
- Looks like: EN "Thoughts?" · "Agree?" · "What do you think?" · "Comment YES" · "Like for Part 2" · "Read that again." · "Nobody talks about this." IT "E tu? Cosa ne pensi?" · "Parliamone." · "Ti è mai successo? Raccontamelo nei commenti!"
- Why: LinkedIn's 2026-03-12 announcement names engagement bait as a target. Il Post (2026-08-11) lists "un finale con una domanda che crei engagement" among the traits Italian users attribute to chatbots. Bait has a measured cost: asking for a keyword comment went from +9% to -52% after 2026-07-27 (MagicPost, 684k posts) [data, vendor]. A closing question as such is not penalized: about +3% in 2025 and flat since (MagicPost) [data, vendor].
- Fix: one question that only this post could ask and that the author wants answered, or no question. Sincerity markers ("mi interessa davvero", "genuinely curious") add nothing.
- Rewrite: "Have you ever changed suppliers mid-year? How did it go?" → "We're deciding whether to switch couriers before [month]. If you switched mid-year, how many weeks did the handover take?"

**T7. Arrow, emoji, checkmark bullets; bold mini-headers** [expert] · Ban
- Looks like: lines starting with "→", "✅", "🚀", "👉", "💡"; "**Cost:** lower up front"; IT "→ **Costi:** più bassi".
- Why: Wikipedia lists emoji at line starts, overused bold and inline-header lists; Il Post lists bullet lists. No source names the arrow specifically [own]; in this system's AI drafts it is the default bullet.
- Fix: prose. For a real list (ordered steps, versions, failures) use "1." or "-", one list per post at most, items of different lengths. No Unicode bold either.
- Rewrite: "→ **Cost:** lower up front → **Risk:** hidden" → "The cheaper supplier saves [N] euros a month. The risk shows up in month three, when the first late delivery lands on a client deadline."

**T8. Copula avoidance, significance tails** [expert] · Replace every one
- Looks like: EN "serves as", "stands as", "boasts", "represents a turning point", "..., highlighting the importance of X", vague links ("connected to", "associated with"). IT "si configura come", "rappresenta un punto di svolta", "costituisce", "..., sottolineando l'importanza di".
- Why: Wikipedia calls the "-ing" tail and vague connection words some of the most common current signs.
- Fix: use "is" / "has" ("è" / "ha"); delete the tail or replace it with the consequence.
- Rewrite: "The intake checklist serves as a safety net, highlighting the importance of process." → "The intake checklist is our safety net. In [month] it caught [N] missing signatures."

**T9. Signposting and false suspense** [anecdote]; Italian [expert] · Ban
- Looks like: EN "Here's the thing", "Here's why", "Here's the kicker", "Let's dive in", "But there's a catch", "Let that sink in". IT "Ecco perché", "Ecco il punto", "Spoiler:", "Ma c'è di più", "Ma c'è un problema...", "Succede sempre questo:".
- Why: an announcement of content in place of content. Munich and Pillitteri list Italian false suspense; "permission words" appeared in a third of a self-selected AI sample (Vega). "Here's how / Here's what" cost about 4.3% within author (section 3.1).
- Fix: delete the phrase; the next sentence starts the content.
- Rewrite: "Here's the thing: the reminder SMS only goes to patients who gave a mobile number." → "The reminder SMS only reaches patients who gave a mobile number."

**T10. Empty confession or permission openers** [anecdote] · Ban the empty opener
- Looks like: EN "I'll be honest:", "I have a confession.", "I almost didn't post this.", "Unpopular opinion:" followed by nothing specific. IT "Ti dico la verità:", "Lo ammetto:", "Confesso che...", "Opinione impopolare:".
- Why: confession and contrarian hooks dominated a 500-post AI sample (Vega, self-selected, author sells a competing product). Weak evidence. Candor itself costs nothing: posts with an "Honestly..." aside ran about 4% above their author's average in 2025, and the same vendor warns against stripping candor "to sound human" (MagicPost) [data, vendor]. What gives the post away is the frame with no admission behind it.
- Fix: state the mistake and its cost in the first line. A candid line that names what went wrong stays.
- Rewrite: "I'll be honest: I got this wrong." → "I got the staffing plan wrong twice. The first time cost us [N] overtime shifts."

**T11. Question then reveal (hypophora)** [anecdote] · Stock reveal words banned, others in the device budget
- Looks like: EN "Does a bigger warehouse fix late orders? No. It makes them worse." · "The result?" · "The catch?" · "The truth?" IT "Un gestionale nuovo risolve tutto? No. Sposta il problema." · "Il risultato?" · "La verità?" · "Il motivo?"
- Why: "The result?" and similar reveal bridges cost about 4.8% within author (section 3.1); the rest of the family is [anecdote].
- Fix: state the answer as a sentence with its number. The one-word reveal questions ("The result?", "Il risultato?") are banned outright.
- Rewrite: → "The bigger warehouse added [N] minutes to every pick, so late orders went from [N] to [M] a week."

**T12. Colon reveal** [anecdote]; Italian [expert] · Device budget
- Looks like: EN "The result: ...", "One word: ...", "The lesson: ..." IT "Risultato: ...", "Morale: ...", "La regola è semplice: ...", "Il motivo è uno solo: ..."
- Why: a colon used for suspense. Munich names the suspense announcement ("Succede sempre questo:"); linkedinforbusiness.it lists over-clean punctuation, long dashes and colons included.
- Fix: link with "so" / "così", "quindi", or split into two sentences. Colons that introduce a list, a quote or a code value are fine.
- Rewrite: "Result: the only clinic open on Saturdays had the shortest booking window." → "So the only clinic open on Saturdays had the shortest booking window."

**T13. Staccato fragments and anaphora** [anecdote] / [own] · Device budget
- Looks like: EN "Every late invoice. Every missed call. Every client who left without a word." · "Never again." IT "Ogni fattura in ritardo. Ogni chiamata persa. Ogni cliente andato via senza dirlo." · "Mai più." · "Falso."
- Fix: replace the catalogue with one specific instance.
- Rewrite: → "The client we lost in [month] had waited [N] days for an answer to one question about an invoice."

**T14. One-line-paragraph cadence ("broetry"), uniform sentence length** [anecdote]
- Looks like: every paragraph is one sentence followed by a blank line, for the whole post; every sentence about the same length.
- Why: 91% one sentence per line in a self-selected AI sample (Vega); Wikipedia's mid-2026 era note mentions shorter sentences held to a strict 8-20 word range and more full stops. The format predates LLMs; the tell is the uniformity.
- Rule: short paragraphs of 1-3 lines are fine for mobile (see `linkedin-playbook.md`). At least a third of paragraphs have two or more sentences, and never more than three one-sentence paragraphs in a row. Vary sentence length too, not only paragraph length.
- Rewrite: "We changed the rota. / Overtime dropped. / Nobody complained." → "We moved the night shift an hour earlier, and overtime dropped from [N] to [M] hours a month without a single complaint."

**T15. Relentless positivity** [expert] · At least one cost, setback or open doubt
- Looks like: every outcome is a win or an "opportunity"; no cost, no criticism, no joke at the author's expense.
- Why: linkedinforbusiness.it counts the absence of verifiable details, errors included, among its seven signals and advises signing a post with the author's own experiences and doubts; Il Post (2026-08-11) lists an assertive, high-flown tone. Togliani (practitioner, writing about Facebook posts) argues for keeping imperfections.
- Fix: keep one thing that went worse, cost more than planned or is still open (S3). Humor about the situation is fine, including about the author.

---

## 4. Vocabulary: English

Vocabulary is the least durable signal: each model has its own idiolect and the lists shift every few months (Wikipedia, "Signs of AI writing", read 2026-12-02). Expert annotators still cite it first (53% of their stated reasons, Russell et al.), and Pew measured a 27-word "AI vocabulary" list rising from 11.94 to 26.02 per 10,000 words on the web, 2023 to 2026 [data].

Each word sits in one tier only. **Literal and technical uses are exempt from both tiers** and do not count toward any limit: "robust estimator", "landscape orientation", "navigate to the settings page", "leverage ratio".

### Tier 1: replace every time

| Type | Words |
|---|---|
| Verbs | delve, underscore, showcase / showcasing, foster / fostering, navigate (figurative), leverage, elevate, embark, harness, unlock, unleash, streamline, bolster, revolutionize, reimagine, empower, utilize, supercharge, elucidate, garner, boast |
| Adjectives | robust, comprehensive, pivotal, seamless, multifaceted, intricate, meticulous, commendable, groundbreaking, cutting-edge, transformative, invaluable, vibrant, holistic, paramount, unwavering, enduring, ever-evolving, state-of-the-art, best-in-class, future-proof |
| Nouns | landscape, tapestry, realm, beacon, testament, paradigm, synergy, interplay, journey (figurative), endeavor, game-changer |
| Connectors | furthermore, moreover, additionally, notably, crucially, profoundly, indeed |

Wikipedia's mid-2026 era list also contains "leverage" and "multifaceted"; they stay in Tier 1 only.

### Tier 2: density watch (at most two in a post, in total)

These are normal words. They become a signal when they cluster, and they count only in the flagged sense. Dated by Wikipedia's model eras:

| Era | Words |
|---|---|
| Mid-2024 to mid-2025 | align with, enhance, highlighting |
| Mid-2025 to mid-2026 | emphasizing (enhance and highlighting continue) |
| Mid-2026 onward | quietly, steady, practical, clearer, dependable, matters ("what matters", "this matters"), prioritize, challenge, echoed, universally |
| Unmeasured, widely flagged | genuinely, honestly, "the real X is Y", crucial, data-driven |

### Phrases to drop

| Family | Examples |
|---|---|
| Openers | "In today's fast-paced world", "In a world where", "As [industry] continues to evolve", "Now more than ever", "Let's face it", "It's no secret that", "I am pleased to announce that" |
| Hedging boilerplate | "It's important to note that", "It's worth noting", "That being said", "One thing is clear", "It remains to be seen" |
| Closers | "In conclusion", "The bottom line", "Ultimately", "The implications are profound", "What sets this apart" |
| Hype | "Unlock the power of", "Take it to the next level", "Stay ahead of the curve", "That's where [X] comes in", "[Problem]? Meet [solution].", "plays a crucial role in" |
| Advice frame | "Stop X. Start Y.", "The key is..." (about 6.7% reach cost, section 3.1) |

Natural qualifiers ("perhaps", "tends to", "I think"), wordy phrases ("in order to") and definite superlatives are signs of *human* writing according to Wikipedia; AI editing tends to strip them. Remove the boilerplate, keep the real hedges.

**Profile text** [own]: the same tells show up in profile headlines and About sections: generic superlatives ("Visionary Leader | Global Innovator") and keyword cramming ("AI | Growth | Leadership | Innovation"). A headline that names what the person does and for whom reads as written by them.

### Substitutions

| AI says | Write instead |
|---|---|
| utilize, leverage | use |
| facilitate | help |
| commence | start |
| endeavor | try |
| demonstrate, showcase | show |
| comprehensive | full, complete |
| robust | solid; or say what it survives |
| seamless | smooth; or say what no longer breaks |
| pivotal, crucial | say what fails without it |
| innovative, transformative | say what changed, with a number |
| navigate | handle, deal with |
| streamline | simplify, cut [step] |
| furthermore, moreover, additionally | also, and, or nothing |
| notably | delete |
| ultimately | in the end, or delete |
| quietly | delete, or say what happened and when |
| steady | give the rate |
| matters | say what breaks if it's missing |
| practical | show the step |
| serves as, stands as | is |
| "..., highlighting the importance of X" | delete the tail, or state the consequence |

Contractions, the Oxford comma and "perfect grammar" are not reliable signals (Wikipedia lists perfect grammar and transition words among "ineffective indicators") and none of them transfer to Italian. Use contractions in English where the speaker would; do not use them as a disguise.

---

## 5. Italian

Italian has its own tells and its own calques from English. Detectors handle it: Pangram 4 reports 0.34% false negatives and 0% false positives on Italian in its own benchmark [data, vendor-reported]. The nearest reach data is French, where formula phrasing cost two to three times more than in English and "it's not X, it's Y" appeared in about one post in six (MagicPost); no Italian reach study exists that this project found.

**Sourcing honesty**: no peer-reviewed Italian frequency study exists that this project found. Items marked **[S]** are named by at least one Italian practitioner or editorial source. What each source covers: Il Post 2026-03-30 (nine signs, starting with bullet lists of three; negation pivot; em dash "more typical of English"; sycophantic replies; leftover chatbot offers), Il Post 2026-08-11 (strong hooks, assertive and high-flown tone, bullet lists, engagement closing question), Pillitteri (negation pivot first, triplets, false suspense, hedges, "cruciale, fondamentale, nell'ambito di", generic closers), Munich (13 patterns: forced contrast first, suspense announcement, triplets, "con consapevolezza", "non è una scusa", "chiusure da comunicato stampa", "Proprio per questo", "Ti suona familiare?", "sorprendentemente", over-perfect parallels, synonym lists, "ma c'è di più"), linkedinforbusiness.it 2026-09-15 (seven signals: same-structure triplets, sentence-initial connectives, motivational closer, over-clean punctuation, uniform block heights, neutral vocabulary such as "cruciale, sfruttare, approfondire, panorama, ecosistema, leva", no verifiable details; the negation pivot is not among them), Montanari (only "delineare, approfondire, navigare il panorama", Title Case, English quotes, trattino lungo), Pangram's Italian blog (2024, mostly calques of English tells: "approfondire" as "delve", "arazzo", "vivace", "orientarsi", "una testimonianza di"), Ricciai (2026-02-27: "dinamico, efficiente, innovativo, stimolante, agevolare, massimizzare", "Spero che questo possa esserti utile"). Items marked **[own]** are this project's inference and unsourced.

### 5.1 Vocabulary

Each word sits in one list only. **Literal and technical uses are exempt from both lists** and don't count toward any limit: "l'ecosistema Android", "la leva del cambio", "sfruttare la cache", "approfondiamo nel prossimo post", "massimizzare il carico del camion".

**Ban: replace every time.** These are the figurative or empty uses.

| Type | Words | Tag |
|---|---|---|
| Adjectives and adverbs | cruciale, fondamentale as emphasis ("è fondamentale che", "un passaggio fondamentale"), innovativo, stimolante, vivace, sorprendentemente | [S] |
| Adjectives | imprescindibile | [own] |
| Verbs | delineare, agevolare, navigare / orientarsi (figurative), fare leva su | [S] |
| Verbs | sbloccare il potenziale, elevare | [own], calques of "unlock", "elevate" |
| Nouns and set expressions | panorama (figurative: "il panorama attuale"), ecosistema (figurative: "un ecosistema di opportunità"), arazzo, nell'ambito di, a 360 gradi, con consapevolezza, una testimonianza di | [S] |
| Set expressions | fare la differenza | [own] |

**Density watch.** Normal words that become a signal when they cluster; they count only in the flagged sense.

| Type | Words | Tag |
|---|---|---|
| Verbs | approfondire (the "delve" calque: "approfondiamo il tema"), sfruttare ("sfruttare le opportunità"), massimizzare ("massimizzare il potenziale") | [S] |
| Praise words | efficiente, dinamico used as praise ("un team dinamico", "un processo efficiente") | [S] |
| Sentence-initial connectives | "Inoltre,", "Tuttavia,", "Di conseguenza,", "In definitiva," | [S] for the cluster, [own] for the limit |
| Intensifiers | letteralmente, semplicemente, davvero | [own] |

All density-watch words, Italian and English Tier 2, share one limit: at most two per post in total (checklist item 6).

### 5.2 Set phrases

| Family | Examples | Tag |
|---|---|---|
| Openers | "In un mondo sempre più...", "Nell'era digitale", "Nel mondo di oggi", "Nel panorama attuale", "Ti sei mai chiesto...?", "Ti suona familiare?", "Immergiti in / Tuffati in", "Quando si tratta di", "Che tu sia X o Y" | [S] |
| Hedging and bridges | "È importante sottolineare che", "Vale la pena sottolineare", "È fondamentale considerare", "Proprio per questo" (sentence-initial "Inoltre", "Tuttavia", "Di conseguenza", "In definitiva" are density watch, see 5.1) | [S] |
| False suspense | "Ma c'è un problema...", "Ma c'è di più", "Succede sempre questo:", "Il punto è un altro" | [S] |
| False suspense | "Ecco perché", "Spoiler:", "Il risultato?", "La verità?" | [own], same family as Munich's suspense openers |
| Preventive defence | "Non è una scusa", "Non fraintendermi" | [S] for the first, [own] for the second |
| Closers | "In sintesi", "In conclusione", "Non ci resta che abbracciare il cambiamento", "In un panorama sempre più competitivo, chi saprà cogliere questa opportunità...", "Spero che questo ti sia utile" | [S] |
| Engagement closers | "E tu? Cosa ne pensi?", "Parliamone", "Fammelo sapere nei commenti" | pattern [S] (Il Post), exact wording [own] |
| Chatbot leftovers | "Hai perfettamente ragione", "Vuoi che lo trasformi in un post?" | [S] (Il Post) |

Tone signals with no fixed wording [S]: an assertive, high-flown tone throughout (Il Post 2026-08-11); a neutral tone that never takes a position, and paragraph blocks all the same height (linkedinforbusiness.it).

### 5.3 Calques from English

They read as translated, which is what they are.

| Calque | Natural Italian | Tag |
|---|---|---|
| navigare le complessità | affrontare, capire | [S] |
| elevare il tuo business | migliorare, far crescere (meglio: dire di quanto) | [own] |
| sbloccare il potenziale | dire cosa diventa possibile | [own] |
| ho realizzato che (I realized) | mi sono reso conto che | [own] |
| eventualmente, nel senso di "alla fine" (eventually) | alla fine, prima o poi | [own] |
| applicare per un ruolo (apply for) | candidarsi | [own] |
| giocare un ruolo chiave | contare, servire a; o dire cosa fa | [own] |
| fa senso (makes sense) | ha senso | [own] |
| alla fine della giornata (at the end of the day) | alla fine, in pratica | [own] |
| "Il report è stato analizzato" (passive, nominal) | "Ho analizzato il report" | [S] |

### 5.4 Punctuation and typography

| Tell | Fix | Tag |
|---|---|---|
| Trattino lungo "—" | Virgola, parentesi, due punti. Per un inciso vero, trattino medio spaziato " – ", al massimo uno per post | [S] for the tell (Montanari; Il Post calls it more typical of English); the fix is [own] (Italian sources disagree on whether "—" is legitimate in incisi) |
| Title Case in hooks, carousel titles, headings ("Come Ottimizzare la SEO") | Sentence case: "Come ottimizzare la SEO" | [S] |
| Virgolette curve inglesi “...” mixed into Italian text | «caporali» or plain straight quotes "..." | [S] |
| Due punti di suspense | See T12 | [S] |
| Emoji a inizio riga | See T7 | [own] for Italian; Wikipedia for English |

### 5.5 Substitution table

| AI-sounding Italian | Natural alternative |
|---|---|
| In un mondo sempre più digitalizzato / In un mondo in cui... | Start with the fact, the scene or the number |
| Nell'era digitale / Nel panorama attuale | Cut it, or name the year and the thing |
| Non si tratta di X, ma di Y / Non è X, è Y | Say Y directly; if the contrast matters, give a case where X failed |
| Non solo X, ma anche Y | X e Y, or two sentences |
| È fondamentale / cruciale / imprescindibile | Say why: "senza questo la consegna salta" |
| È importante sottolineare che / vale la pena notare | Cut the frame, keep the content |
| fare la differenza / a 360 gradi | A concrete result or number |
| navigare il panorama / orientarsi / sbloccare il potenziale / elevare | affrontare, capire, usare, migliorare, or the specific verb |
| sfruttare / approfondire / massimizzare (figurative) | usare / guardare da vicino, studiare / dire di quanto |
| si configura come / rappresenta un punto di svolta / costituisce | è / è stato; give the date of the change |
| Il risultato? / La verità? / Il punto è un altro... | The result as a normal sentence with its number |
| Ma c'è di più / Spoiler: | Cut; announce nothing |
| Ecco perché... / Ecco N cose | Only when the list is real, and N is the real count |
| E tu? Cosa ne pensi? / Parliamone | One question specific to the post that the author wants answered |
| In sintesi / In conclusione / Non ci resta che abbracciare il cambiamento | End on a fact, a decision or an open doubt |
| Veloce, affidabile, sicuro | One precise adjective, or two, or four |
| letteralmente / semplicemente / davvero | Density watch (5.1): delete when it only adds emphasis; keep it where the speaker would say it [own] |

Do not port the English-only advice: contractions, Oxford comma and the "delve" family mean nothing in Italian.

### 5.6 Before and after (illustrative)

Fictional lines written for this guide, from different fields. Square brackets mark facts the author must supply; in a real draft, write each one as a `[TO CONFIRM: ...]` placeholder. If `brands/[brand]/ai-calibration.md` exists, read it: before/after pairs from that brand's own drafts.

| Field | Before | Tell | After |
|---|---|---|---|
| Clinic | "Ridurre le liste d'attesa con la prenotazione online. Sembra la soluzione, vero?" | Tag-question hook | "A [mese] abbiamo aperto le prenotazioni online. L'attesa è scesa da [N] a [M] giorni, e i pazienti che non si presentano sono raddoppiati." |
| Logistics | "Un magazzino più grande risolve i ritardi? / No. Li moltiplica." | T11, "Li" with a loose antecedent | "Col magazzino nuovo ogni prelievo richiede [N] minuti in più, e gli ordini in ritardo sono passati da [N] a [M] a settimana." |
| Law office | "Il problema non è il numero di pratiche. Il problema è come le assegniamo." | T1 | "Le pratiche nuove vanno a chi risponde per primo alla mail: a [mese] un collega ne aveva [N], un altro [M]." |
| Dev team | "Ogni ticket urgente. Ogni riunione saltata. Ogni weekend perso." | T13 + T3 | "Il ticket urgente di venerdì [data] ci è costato il rilascio del lunedì dopo." |
| Any | "Ho visto aziende perdere metà dei clienti per un CRM sbagliato." | Unfalsifiable specific (S1 fails) | Ask the author: which company, which CRM, which year, who counted the clients. Without answers, cut the claim. |
| Hiring | "Assumere in fretta? Stai solo rimandando il problema." | T11 + T5 | "Oggi assumeremmo in fretta solo per [ruolo stagionale]. Per gli altri ruoli, due colloqui e una prova pratica." (only if the author holds that view) |
| Logistics | "E tu? Ti è mai successo? Raccontamelo nei commenti!" | T6 | "Stiamo decidendo se cambiare corriere prima di [mese]. Se l'hai fatto a metà anno, quante settimane è durato il passaggio?" |
| Clinic | "Risultato: l'unico ambulatorio aperto il sabato aveva gli orari più corti." | T12 | "Così l'unico ambulatorio aperto il sabato aveva gli orari più corti." |
| Law office | "Contratti perfetti che nessuno firma. / Email sciatte a cui tutti rispondono." | T4 | "Il nostro contratto standard è di [N] pagine. Il riassunto di un paragrafo che mandiamo per email riceve risposta in giornata." |
| Purchasing | "→ **Costi:** più bassi / → **Tempi:** più lunghi" | T7 | "Il fornitore nuovo costa [N] euro in meno al mese e consegna in [N] giorni invece di [M]." |
| Quality | "Un audit pulito dice una cosa sola: nessuno ha cercato bene. / Il resto è fiducia." | T12 + T5 | "Il mese prossimo confrontiamo l'audit con i [N] reclami ricevuti e vediamo quali ha mancato." |
| Retail | "Vale per il negozio, per l'e-commerce, per il servizio clienti." | T3, widening | Cut, or: "L'ho verificato solo in negozio." |
| Startup | "Tutto è andato alla grande e ogni sfida è stata un'opportunità." | T15 | "Il lancio ha portato [N] iscritti. Il form di pagamento è rimasto rotto per [N] ore e non sappiamo ancora quanti ne abbiamo persi." |

What to keep and imitate in any draft: an exact date range, a count with its outcome ("[N] reclami, [M] chiusi"), an exact identifier (form, file, product code, clause), and a plain line saying what the author has not verified yet. Lines like these pass S1 to S3 on their own.

---

## 6. Humanization pass

Run after the first draft, in this order. Each step edits the draft; none of them adds invented material.

| Step | Do | Stop or loop if |
|---|---|---|
| 1. Substance | Run section 2 on the draft: point to the S1 detail, the S2 claim, the S3 stake | Any of the three is missing: ask the user or insert a visible placeholder. Do not polish an empty draft |
| 2. Author's raw material | Put back the author's own wording from the brief, notes, transcript or earlier published posts. Keep their phrases verbatim where they work | The draft paraphrases a line the author already wrote well |
| 3. Strip devices | Go through T1 to T15. Remove every banned tell; cut devices down to the budget. Rewrite by stating the fact plainly | A fix replaced one device with another (pivot turned into a colon reveal, em dash into a semicolon) |
| 4. Vocabulary | Tier 1 and the Italian bans (5.1 to 5.3) to zero; density-watch words (English Tier 2, Italian density watch in 5.1) to two at most in total; calques out | |
| 5. Vary structure | Let one point stay short and one doubt stay open. Mix paragraph lengths per T14, and vary sentence length too. Lists only for real lists | Every section has the same weight and length |
| 6. Read aloud | Read the post in the speaker's voice. Any sentence the speaker would not say to a colleague over coffee goes ("test del caffè", linkedinforbusiness.it) | |
| 7. Brand comparison | Compare with two or three real phrases from the brand's `content-library/` or `brand-voice.md`. Match their vocabulary, stance and level of detail. If `brands/[brand]/ai-calibration.md` exists, read it: before/after pairs from that brand's own drafts | The draft is more polished than anything the person has actually published |
| 8. Closer | The last two lines are a fact, a decision, an open doubt or a post-specific question | |
| 9. Checklist | Section 7. Fix and re-run until every item is "yes", or "pending" for item 1 only | Item 1 is "pending": deliver the draft marked not ready to publish and list the open `[TO CONFIRM: ...]` placeholders. Never turn "pending" into "yes" by guessing |

### What works

The one lever with a measured size is substance. In 40,937 posts by 660 creators, each compared with the same creator's other posts (MagicPost, published 2026-10-05), reach since 2026-07-27 was:

| Post content | Impressions vs the creator's average (before 2026-07-27 in brackets) |
|---|---|
| No concrete detail, no lived experience | -23% (-13%) |
| Concrete detail only | -9% (-5%) |
| Lived experience only | -5% (0%) |
| Both | +15% (+10%) |

[data, vendor: an AI model judged detail and experience, a second model agreed in direction; observational, so association rather than proof.] "Concrete detail" means a fact a reader could check; "lived experience" means something that happened to the author, their team or their clients. That is S1 and S3 of section 2.

Ranked by evidence: (1) information the model could not have produced, with a lived experience behind it (measured above), (2) the author's own raw wording kept in the text, (3) a bank of the author's real phrases used as reference, (4) the structural edit above, (5) leaving one thought unresolved. Items 2 to 5 are [expert]. Few-shot imitation of everyday authors matched their style only 60% to 83% of the time depending on genre, best on blogs and worst on news-wire authors (arXiv 2509.14543, EMNLP Findings 2025), so the author's actual words must stay in the post.

### What does not work

| Tactic | Why not |
|---|---|
| Typos and deliberate errors | No evidence they help. In Pangram's red-team test, translation rounds and voice imitation did not get past the classifier; the only bypass reported was terse dictated bullet notes [vendor]. Typos make the author look careless |
| "Humanizer" tools | Pangram 4 flags humanized text 97.67% of the time [vendor]. In HumanizerEval (2026-10, 11 tools on 50 texts each) the average tool passed Pangram on 17.8% of texts and the best on 88%, but the organizer is tied to that top tool and changed detector weights after seeing results [vendor, read via search summary]. A pass adds no first-hand detail, and the post is still slop to a reader |
| Synonym swaps | Expert readers are unaffected (Russell et al.); swaps also change meaning |
| Telling the model to "sound human" | No meaningful evasion (HALO preprint, arXiv 2609.31876). The same paper's agent, which stitches samples from a base model, cut Pangram 4 detection from 77% to 24% at up to 30 times the cost: evasion takes an engineered pipeline, and it still adds nothing the author knows |
| Editing against a ban list only | "Ban lists can alter surface words without changing judgments" (review of verbal tics in frontier models, arXiv 2604.19139; about model behaviour, applied here by analogy [own]). A post with no tells and no information is still slop |
| Semicolons in place of em dashes | Creates a new repeated tell |
| Forced slang, forced informality, random fragments | Off-voice for most brands and a new pattern of its own |
| Stripping every candid aside and every question | Candor and a specific closing question did not cost reach (T6, T10); removing them "to sound human" flattens the voice |

### Don't over-correct

- Normal words at normal density are fine. Words outside the lists ("important", "clear") don't count; up to two density-watch words per post are allowed (item 6).
- A real list of three things stays a list of three.
- A factual negation stays ("The courier never called").
- A short sentence for emphasis is allowed within the budget.
- Hedges the author would say ("forse", "credo", "probably") stay.
- If a sentence is specific, true and sounds like the person, keep it even if it brushes a pattern. The checklist exists to catch clusters.

---

## 7. Pre-publish AI check

Each item is a yes/no question about the post text alone; item 1 can also be "pending". Publish only when every item is "yes". Skills copy this list or reference it by section number.

Definitions used below:
- **Characters**: the post text with spaces, without the hashtag line.
- **Paragraph**: a block of text between blank lines. The hashtag line, a list and a block that holds only a placeholder don't count as paragraphs.
- **Last two lines**: the last two sentences before the hashtags and before a "link in the first comment" line.
- **Device**: see the device budget in 3.1. A real list of three items is not a device; a rhetorical triplet is.

1. **Author detail**: the post contains at least one number, name, date, place, failure or artifact that only the author or brand could know, and every specific traces to the inputs (nothing invented)? For a company brand at brand level 0, a cited study with its year counts when the post adds the brand's own reading of it (section 2). If the draft still holds `[TO CONFIRM: ...]` placeholders, the answer is "pending": deliver the draft marked not ready to publish, with the placeholders listed. Never turn "pending" into "yes" by guessing.
2. **Stance and stake**: there is one claim a competent peer could disagree with, and one cost, setback, consequence or next action (T15)?
3. **Negation pivot**: zero "not X, it's Y" / "non è X, è Y" / "non solo X, ma anche Y" / "il problema non è X. Il problema è Y"?
4. **Device budget**: at most one device (two above 1,300 characters, of different kinds), and none in the last two lines, from this set: question then answer, colon reveal, rhetorical tricolon, antithesis couplet, anaphora or staccato fragments, a one- to three-word punch line?
5. **Openers and signposts**: no empty confession or permission opener, no signposting or suspense phrase ("Here's the thing", "Ecco perché", "Il risultato?", "Ma c'è di più", "Spoiler:")?
6. **Vocabulary**: zero Tier 1 words, zero items from the Italian bans (5.1 ban list, 5.2, 5.3), and at most two density-watch words in total (English Tier 2 plus the Italian density watch in 5.1)? Literal and technical uses don't count (sections 4 and 5.1).
7. **Typography**: no "—", no arrow, emoji or checkmark bullets, no bold mini-headers, no Title Case headings in Italian?
8. **Paragraph rhythm**: at least a third of paragraphs have two or more sentences, and at most three one-sentence paragraphs come in a row?
9. **Closer**: the last two lines are a fact, a decision, an open doubt or a question only this post could ask (no aphorism, no "Cosa ne pensi?", no engagement bait)?
10. **Calques**: every Italian phrase is something an Italian speaker would say aloud (no "fa senso", "ho realizzato che", "giocare un ruolo")?
11. **Read-aloud**: every sentence is something the named speaker would say to a colleague?
12. **Swap test**: a competitor's account could not publish this post unchanged? (A cited study alone fails; the brand's own reading of it passes.)

### Applying it per format

| Skill | How |
|---|---|
| `/linkedin-post` | Whole guide and all 12 items |
| `/carousel` | Slide headlines are short by nature, so items 4 and 8 apply to the caption only. Items 1, 2, 3, 5, 6, 7, 9 and 12 apply to slides and caption, and item 10 to Italian slides and caption. For item 9, the last slide ends on the most useful fact, decision or next step from the slides; a recap moral fails |
| `/video-script` | Spoken lines may use fragments, fillers and contractions as speech does. Items 1, 2, 3, 5, 6, 9, 10, 11 apply to voiceover and dialogue; on-screen text follows the carousel rule |
| `/content-ideas` | Hooks and concept descriptions pass items 3, 5, 6, 7. Each idea names the author-only detail it needs, or flags it as missing |
| `/viral-remix` | Viral source posts are often dense with devices. Keep the format idea and rebuild the surface; S1 must come from the active brand |
| `/create-brand` | Examples written into `tone-guide.md` and `framework-examples.md` must pass items 3 to 10, because later drafts will imitate them |

---

## 8. Precedence

This section covers brand rules as well as brand examples.

- **Devices**: when a brand file (`brands/*/tone-guide.md`, `brand-voice.md`, `framework-examples.md`, `content-library/`) or a framework template uses or prescribes a pattern this guide flags (negation pivot, arrow bullets, em dashes, aphorism closer, generic or engagement question, one-line-paragraph cadence), **this guide wins**.
- **Format**: when a brand file gives a format rule that conflicts with `framework/linkedin-playbook.md` (hashtag count, hook length, link placement, list markers, CTA), **the playbook wins**.
- Both apply whether the brand file states the pattern as a rule ("Frecce per elenchi", "3-5 hashtag", "domanda aperta per engagement") or shows it in an example.
- What the brand files keep: vocabulary, stance, topics, personas, level of detail and language. Imitate those and drop the devices.
- **Brand calibration**: if `brands/[brand]/ai-calibration.md` exists, read it: before/after pairs from that brand's own drafts. Its "after" lines show this guide applied to that brand's voice and take precedence over the illustrative examples here; its "before" lines are what to avoid.

Many brand examples and archived posts were written before this version and still carry these patterns.

---

## 9. Sources

LinkedIn and platform
- LinkedIn Newsroom, "Improving the Feed", 2026-03-12: https://news.linkedin.com/2026/ImprovingTheFeed
- LinkedIn Newsroom, "Keeping conversations real on LinkedIn", by Laura Lorenzetti, first posted on LinkedIn 2026-05-20, Newsroom 2026-06-04 (read 2026-12-02): https://news.linkedin.com/2026/keeping-conversations-real-on-linkedin
- Secondhand report of the same post: https://humanscreativity.substack.com/p/linkedin-is-deprioritizing-ai-generated
- TechCrunch, LinkedIn report button for AI slop, 2026-07-30: https://techcrunch.com/2026/07/30/linkedin-adds-a-button-to-report-ai-generated-slop/
- The Register, 2026-07-30, Srinivasan's "AI and slop are not the same thing" (seen in a search result only; not read)
- Social Media Today, 1M slop reports and slop definition (Sam Corrao Clannon), 2026-08-20: https://socialmediatoday.com/news/linkedin-says-1m-people-have-reported-ai-slop/828465
- Social Media Today, AI-comment classifiers, 2026-11-15: https://www.socialmediatoday.com/news/linkedin-cracks-down-on-ai-generated-comments/874707/
- Il Post, LinkedIn and AI posts, 2026-08-11: https://www.ilpost.it/2026/08/11/linkedin-ai-intelligenza-artificiale-tasto/

Prevalence and performance
- Pangram "AI in Your Feed", 2026-07-09, via Tech Times 2026-07-15: https://www.techtimes.com/articles/320534/20260715/linkedin-leads-all-platforms-ai-written-posts-study-million-feeds-confirms.htm and Gizmodo 2026-07-12: https://gizmodo.com/a-study-tried-to-quantify-how-many-linkedin-posts-are-100-ai-its-a-lot-2000784412
- Originality.ai influencer study, 2026-01-22, via PPC Land: https://ppc.land/over-half-of-linkedin-posts-are-now-likely-ai-but-authenticity-still-wins/
- Pettauer on van der Blom's November 2026 report, 2026-11-19: https://pettauer.net/en/linkedin-company-pages-in-2026-what-the-november-algorithm-update-shows/
- Forbes (van der Blom data), 2026-11-26, blocked (403), not read: https://www.forbes.com/sites/jodiecook/2026/11/26/7-linkedin-algorithm-secrets-uncovered-by-studying-13-million-posts/
- MagicPost, substance and AI-likeness vs reach, 40,937 posts, 2026-10-05: https://magicpost.in/studies/linkedin-ai-slop
- MagicPost, phrase formulas, em dash, candor and closing question vs reach: https://magicpost.in/blog/ai-writing-on-linkedin-state-of-play
- MagicPost, English vs French, 287,120 posts: https://magicpost.in/resources/linkedin-ai-writing-study
- MagicPost, comment bait, 684k posts: https://magicpost.in/studies/linkedin-comment-bait

Detection and perception
- Joos et al., AI-altered vs human LinkedIn posts, arXiv 2611.06660, 2026: https://arxiv.org/abs/2611.06660
- Russell et al., expert detection of AI text, arXiv 2501.15654, ACL 2025: https://arxiv.org/html/2501.15654v2
- Pangram 4 technical report, arXiv 2607.27183, 2026: https://arxiv.org/html/2607.27183v1
- Pangram classifier, arXiv 2402.14873: https://arxiv.org/pdf/2402.14873
- HALO preprint, Dhingra and Pruthi, arXiv 2609.31876, 2026: https://arxiv.org/html/2609.31876
- HumanizerEval, 2026-10 (search summary only): https://www.humanizereval.com/
- Verbal tics in frontier models, arXiv 2604.19139, April 2026: https://www.alphaxiv.org/abs/2604.19139.md
- Style imitation limits, "LLMs still struggle to imitate the implicit writing styles of everyday authors", arXiv 2509.14543: https://arxiv.org/html/2509.14543 ; PersonalBench arXiv 2608.19746

Tells
- Wikipedia, "Signs of AI writing" (read 2026-12-02, page refers to October and November 2026): https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
- Pew Research Center, "How much of the internet is written with AI?", 2026-08-20: https://www.pewresearch.org/data-labs/2026/08/20/how-much-of-the-internet-is-written-with-ai/ ; Register.it summary 2026-09-03: https://blog.register.it/come-scrive-lai-i-tic-linguistici-che-svelano-i-bot/
- Negation pivot (Pangram estimate via The Atlantic, July 2026, secondhand): https://brandonlazovic.dev/articles/llm-negative-parallelism-tic/
- Boston Globe on ChatGPT style clues, 2025-11-13: https://www.bostonglobe.com/2025/11/13/business/chatgpt-writing-style-clues/
- Em dash rates (vendor blogs, unverified): https://humansounding.com/why-does-ai-use-em-dashes.html and https://halfaccessible.com/em-dash-ai-writing/
- Reuters Institute, how AI prose diverges, 2025-12-09: https://reutersinstitute.politics.ox.ac.uk/news/how-ai-generated-prose-diverges-human-writing-and-why-it-matters
- Sam Kriss, "If you let AI do your writing", Substack 2026-05-25 (follows his 2025 NYT Magazine piece): https://samkriss.substack.com/p/if-you-let-ai-do-your-writing-i-will
- Vega, 500 hand-picked AI LinkedIn posts (self-selected sample, author sells a competing product; no URL recorded, unverifiable)

Italian
- Il Post, 2026-03-30: https://www.ilpost.it/2026/03/30/scoprire-chi-scrive-con-chatgpt/
- Pillitteri, 2026-03-18: https://pasqualepillitteri.it/news/402/riconoscere-testo-scritto-ai-detector-checker
- Munich, updated 2026-01-28: https://marcomunich.com/13-pattern-che-rivelano-ia-e-come-evitarli-con-un-prompt/
- linkedinforbusiness.it, 2026-09-15: https://linkedinforbusiness.it/linkedin-generative-ai/si-capisce-post-scritto-ai-sette-segnali/
- linkedinforbusiness.it (Leonardo Bellini), 2026-10-05: https://linkedinforbusiness.it/linkedin-content-marketing/scrivere-con-lai-senza-perdere-la-voce/
- Montanari, updated July 2026: https://mariomontanari.it/italiano-scrittura-anti-ai
- Pangram Italian blog, 2024-06-17 (mostly calques of English tells): https://www.pangram.com/it/blog/how-to-detect-ai-writing
- Ricciai, 2026-02-27 (no URL recorded, unverifiable)
- Togliani, 2026-05-07 (about Facebook posts, practitioner opinion): https://sergiotogliani.substack.com/p/i-tuoi-post-li-scrive-chatgpt-e-si

Not read in full: The Atlantic (blocked), The Register (search result only), HumanizerEval (search summary only), Washington Post (secondhand), Forbes (403), Originality.ai primary post.
