# Framework Examples: AI Social Media Manager

Every number in these examples comes from the repo itself (60 expert profiles, 17 templates, 6 skills, the 14 tells in `framework/ai-detection-signals.md`) or from a cited source. Each post passes the 12-item AI check in section 7 of that file.

## Example 1: LinkedIn Post L6 (Personal Storytelling, Founder)

**Pillar**: Behind the Scenes
**Target persona**: Marco (Founder), Sara (Marketer)
**Brand level**: Direct (the post talks about the project)

---

I spent weeks turning 60 content creators into markdown files.

Each file holds one creator's frameworks and hook techniques, from MrBeast on retention to Seth Godin on positioning. Around them the repo has 17 templates and 6 Claude Code skills that put them to work.

The folder that does the most work is the one about you. Before /linkedin-post writes a line, it reads your brand voice, your tone guide and the personas you write for. Then it checks the draft against 14 habits that make a post sound machine-written, from the em dash to the closing "Agree?".

If you want to try it:
1. Clone the repo
2. Open it in Claude Code
3. Run /create-brand with your brand's name. It builds the brand folder from your repo, your slides or a short interview
4. Run /linkedin-post with a topic

I think that brand folder does more for the output than any prompt I could write.

It writes and saves drafts. Publishing them, and answering the comments, stays with you.

The repo link is in the first comment.

#ClaudeCode #OpenSource

---

**Analysis**: The hook states what the author did, with a real count (60). Every specific is checkable in the repo: 17 templates, 6 skills, the three brand files the skill reads, the 14 tells. The steps are a real list, numbered, with uneven lengths. The point of view ("the brand folder does more than any prompt") is one a peer could dispute. The post ends on a limitation and the link placement, with no question. The link is there because the click is the goal of a launch post. 2 hashtags.

---

## Example 2: LinkedIn Post L3 (Practical List)

**Pillar**: Framework > Prompt
**Target persona**: Sara (Marketer), Alex (Developer)
**Brand level**: Implicit (the project is not mentioned directly)

---

A one-line prompt gives you the post it gave everyone else.

"Write a LinkedIn post about productivity" leaves the model one word to work with, so it fills the rest with the average of every productivity post it has read. Then you spend longer fixing the draft than writing it would have taken.

Before I ask for a post, I give the model four things. Each sits in its own file, so I write it once:

1. Who the post is for, with one frustration in their words. "I spend more time editing than writing" tells the model more than "marketers aged 28-45".

2. A few sentences you have actually published. "Friendly but professional" gives it nothing to copy.

3. One detail only you know: a number from your own work, the tool you used, what broke and what it cost. Without it, a competitor could post the same text unchanged.

4. A list of what the model must never write. Mine has 14 sentence patterns and a word list, starting with the em dash and the closing "Agree?".

One thing I'd skip is asking the model to "sound human". A September 2026 preprint (HALO) found that instruction made no meaningful difference to AI detectors.

Point 3 changes with every post, so it can't live in a file. When a draft lacks one, my setup stops and asks for it instead of making one up.

#ContentMarketing #AI

---

**Analysis**: The hook is a claim a peer could dispute, in 59 characters. The list is real (four inputs, uneven lengths, numbered), and each item gives the reader something to do today. The first-hand details are the author's own setup: the ban list of 14 patterns and the rule that the system asks instead of inventing. The one outside claim names its source. The project is never named. No closing question: the post ends on how the setup behaves.

---

## Example 3: Carousel (Educational)

**Pillar**: 60 Experts in a Repo
**Target persona**: Sara (Marketer)
**Format**: 9-slide carousel (the playbook default is 9-12)

---

**Slide 1 (Cover)**:
"5 content rules I took from 5 creators"
One rule per slide, and how to use it in your next post

**Slide 2**:
I wrote a profile for each of 60 content creators, and my post generator reads them before it writes. These five rules are picked for LinkedIn.

**Slide 3**:
Gary Vaynerchuk: document your work
Post what you did this week, with the numbers. A record of real work is material nobody else has.

**Slide 4**:
Donald Miller: the customer is the hero
In StoryBrand the brand plays the guide who hands the hero a plan. Write about the reader's problem and let your product show up as the plan.

**Slide 5**:
Brendan Kane: the 3-second decision
Kane says people decide in about 3 seconds whether to stay. On LinkedIn those seconds go to your first line, so keep it under about 80 characters.

**Slide 6**:
Justin Welsh: content compounds
His line: "The first 6 months feel like nothing. The next 6 months change everything." Pick 2-3 topics and give them a year before you judge.

**Slide 7**:
Jasmin Alic: hook, then re-hook
The first line earns attention. The second answers "why keep reading?" before the "see more" cut, which on mobile falls around 140 characters.

**Slide 8**:
Bonus: Richard van der Blom's 2026 data
Documents like this one reached 1.39x the median post, text posts 1.07x (1.3M posts, reported secondhand). Under 1,000 followers, documents reached only 0.86x.

**Slide 9 (Close)**:
All 60 profiles are in an open-source repo that runs in Claude Code. The link is in the first comment.

---

**Caption**:

Five rules I took from content creators, one per slide.

Each comes with the version I apply on LinkedIn in 2026, down to the hook length and the format data. The full set of 60 profiles is open source; the link is in the first comment.

#ContentStrategy

---

**Analysis**: One expert per slide, each rule followed by what to do with it. The first-hand detail is the project's own (60 profiles the generator reads). The format statistic is van der Blom's 2026 figure with its caveat for small accounts, replacing the outdated "2-3x the reach" claim. No emoji at line starts, no em dashes, one CTA (the link), 1 hashtag.
