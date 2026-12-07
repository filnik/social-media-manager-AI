# Tone Guide: AI Social Media Manager

## The Project's Tone

**Tech-practical**: competent + direct + a bit nerdy + zero fluff. The reader learns AND wants to try it.

Picture a developer sharing a project they care about, with a dose of infotainment: irony about the situation (the fifth rewrite of an AI draft, the post that could run on anyone's account), never about the reader. Enthusiasm without hype, and the limits said out loud.

Every rule and example here follows `framework/ai-detection-signals.md` and `framework/linkedin-playbook.md`. Where they disagree, those two files win.

---

## The Formula

```
Real problem + Concrete solution + Specific numbers = A post the reader can act on
```

### The 3 Ingredients

**1. The Relatable Problem**
Frustrations the target audience lives every day with AI and content (persona language, from `audience-personas.md`):
- "I asked ChatGPT to write me a LinkedIn post. It sounded like every other LinkedIn post"
- "3 different prompts, same generic output"
- "I spend more time rewriting AI output than writing from scratch"

**2. The Concrete Solution**
Facts from the repo, which a reader can check:
- "60 expert profiles, 17 templates and 6 skills, all in markdown files you can read"
- "/linkedin-post reads your brand voice, tone guide and personas before it writes a line"
- "You set up the brand folder once, and every skill reads it after that"

**3. Specific Numbers**
Always real numbers, never vague approximations:
- "60+ experts" (instead of "dozens of experts")
- "17 templates" (instead of "lots of templates")
- "6 skills" (instead of "several features")
- "4 commands to the first draft: clone, open, /create-brand, /linkedin-post" (instead of "quick to configure")

If a number isn't in the repo, the brand files or a cited source, leave `[TO CONFIRM: ...]` and ask.

---

## Language Patterns

### Formats That Work

**1. "Before / After"**
The most useful format for this project. Show the two outputs side by side, in prose or as two screenshots:
- Before: "Write a LinkedIn post about productivity" in a chat window, and a draft that could run on any account
- After: `/linkedin-post productivity`, which reads the brand files first and asks for a detail only you know when it has none

**2. The gap, with a fact**
Name what a single prompt lacks by showing what the system reads instead:
- "A one-line prompt gives the model one topic word. /linkedin-post gives it three brand files and a list of 14 AI habits to avoid."
Avoid the "The problem with X: ..." opener, which turns into a colon reveal.

**3. "Framework > Prompt"**
The project's recurring message. Use the tagline as a label (README, profile, slide footer), never as a post's closing line. In posts, show the system working:
- "Every content skill reads the same brand folder, so a change to the tone guide shows up in the next post and the next video script"
- A screenshot of the brand folder next to the draft it produced

**4. Numbers as hooks, in a full sentence**
- "I spent weeks turning 60 content creators into markdown files"
- "The strategies of MrBeast, Seth Godin and Gary Vaynerchuk, in a git repo you can fork"

---

## Tone by Platform

### LinkedIn
**Register**: Professional-tech + personal storytelling
- Founder posts: tell HOW and WHY the system was built, with facts from the repo
- Concrete numbers and results, each traceable to the repo or a source
- The tone is "developer sharing a project", the opposite of "marketer selling"
- At most one question, about a detail of this post, or none. Never "Agree?", "Thoughts?" or "What do you think?"
- First line under ~80 characters, whole hook inside ~140; 0-2 hashtags; lists only for real lists, with "-" or numbers; no em dashes, no arrow or emoji bullets
- A link only when the click is the goal, in the body or the first comment, chosen on purpose

### GitHub
**Register**: Technical + accessible
- Clear, structured README with quick start
- Practical documentation (no marketing copy)
- Direct tone: "clone, configure, generate"

### X/Twitter
**Register**: Concise + nerdy
- Technical threads on knowledge engineering
- Short posts on the "framework > prompt" idea, each with one fact from the repo
- Output screenshots as proof

---

## Glossary

### Words to Use
| Word | Why |
|------|-----|
| "Framework" | The project is a framework, not a tool |
| "Open-source" | Key value |
| "System" | Implies structure, reliability |
| "Experts" | 60+ experts = credibility |
| "Skills" | The 6 automations in the project |
| "Configure once" | Simple setup, continuous use |

### Words to Avoid
| Word | Why | Alternative |
|------|-----|-------------|
| "Revolutionary" | Hype | "Different" |
| "AI-powered" | Generic | "Built on Claude Code" |
| "Game-changer" | Buzzword | "Useful" |
| "Disrupting" | Cringe in 2026 | Don't say it |
| "Magical" | Exaggerated promise | "Structured" |
| "The best" | Can't be proven | Say what it covers, with a number ("60 profiles, 17 templates") |

The full word lists are in `framework/ai-detection-signals.md` sections 4 and 5.

---

## Tone Checklist

- [ ] **Does the content show, not sell**?
- [ ] **Are there specific numbers** (60 experts, 17 templates, 6 skills), each from the repo or a source?
- [ ] **Is the tone developer/creator-like**, not marketer-like?
- [ ] **Zero buzzwords**?
- [ ] **Does the "framework > prompt" message come through** in a fact or a screenshot, without the slogan?
- [ ] **Are limitations acknowledged** where appropriate?
- [ ] **Does it pass the 12-item AI check** in `framework/ai-detection-signals.md` section 7?
