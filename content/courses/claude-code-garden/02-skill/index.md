---
canonicalURL: "https://dev.innalab.com/learn/skill/"
title: "Module 2: Building a Skill — Teaching Claude Your Domain"
date: 2026-03-29
draft: false
tags: ["claude-code", "skill", "ai-agent", "course"]
categories: ["Courses"]
description: "Create a Claude Code skill that encodes gardening knowledge (frost dates, a decision journal, tasks with windows, container growing) using parametric logic instead of hardcoded rules."
series: ["Building an AI Agent with Claude Code"]
weight: 3
ShowToc: true
---

*Updated 7 December 2026. After a season in a real garden the skill was rewritten, and this module now describes the new version: your files live in a garden folder outside the skill, onboarding asks three questions, the journal records decisions with their reasons, tasks have windows, and the reference library has ten files. What changed and why: [A season of gardening with a Claude skill, and what I rewrote](/posts/garden-skill-after-a-season/). Modules 3 and 4 still show the original setup, where the agent reads the files from the skill directory.*

Ask Claude Code "when should I start tomato seedlings?" and you'll get a perfectly reasonable, perfectly useless answer. "Generally 6-8 weeks before your last frost date." Thanks, Google could have told me that.

The problem isn't that Claude is wrong. It's that Claude doesn't know *you*. It doesn't know you're in Kokkola, Finland at 63°N, that your last frost date is June 15, that you grow in containers on a south-facing balcony, and that you have grow lights for the long dark spring. With that context, the answer changes completely, and it changes differently for every variety in your collection.

A skill fixes this. It gives Claude structured domain knowledge that loads automatically, every time. After this module, your Claude Code will know more about your garden than most gardening forums.

## What Is a Skill?

A skill is a directory of markdown files that Claude Code reads when invoked. That's it. No code, no API, no compilation. Just markdown.

```
~/.claude/skills/garden/        # the skill: same for everyone
├── SKILL.md                    # the brain: logic, rules, instructions
└── references/
    ├── timing.md               # germination temps, lead times, grow lights, hardening off
    ├── vegetables.md           # tomato, potato, garlic, peas, beans, bolting
    ├── berries.md              # currants, gooseberry, raspberry, strawberry
    ├── fruit-trees.md          # poor fruit set, dieback, young trees
    ├── pruning.md              # when to prune each fruit, by climate
    ├── soil.md                 # mixes, clay, mulch, compost
    ├── fertilizers.md          # what to feed, deficiencies, when to stop
    ├── pests.md                # pests and diseases, what not to compost
    ├── containers.md           # sizes, watering, overwintering in pots
    └── common-mistakes.md      # the mistakes that cost a season

~/garden/                       # your data: a folder you choose
├── profile.md                  # location, frost dates, units, how you grow
├── plants.md                   # what grows where
├── journal.md                  # observed / planned / decided / done
└── tasks.md                    # jobs with a window, some yearly
```

Two types of files, in two places:

- **Universal** (`SKILL.md` + `references/`): the skill engine. Same for everyone. Contains gardening logic, formulas, and reference data.
- **Personal** (`profile.md`, `plants.md`, `journal.md`, `tasks.md`): your data, in a folder you pick on first use (`~/garden` by default). The skill remembers the folder in `~/.config/claude-garden/data-path`.

This separation matters. You can share the skill (or publish it on GitHub) without sharing your personal data. And the personal files sit outside the skill directory on purpose: a reinstall, or a plugin update that puts each version in a new directory, must not take a season's journal with it. The first version kept them inside the skill, and that was a mistake.

## The Key Idea: Parametric Logic

Most gardening tools work like a calendar: "Plant tomatoes in May." But May means completely different things in Helsinki vs. Houston. Every useful recommendation depends on local conditions.

Our skill doesn't hardcode dates. It uses formulas:

```
sow_indoors = last_frost - N weeks
transplant_outdoor = last_frost + 1..2 weeks
hardening_start = transplant_outdoor - 7..14 days
```

Where `N` varies by crop (tomatoes 6-8 weeks, peppers 8-10), and `last_frost` comes from your profile. Move to a different city? Update one field in `profile.md`, and every recommendation recalculates automatically.

A formula alone still misleads in a few places, so the skill checks every computed date against three guards. A sowing date that lands in midwinter darkness needs a grow light, a later sowing or bought plants. A rule that waits for frozen ground never fires where the ground doesn't freeze. And a crop has to fit in the frost-free season.

That gap between "useful tool" and "toy" is exactly what parametric logic closes.

## Let's Build It

### Step 1: Create the Skill Directory

Open Claude Code and tell it what we're building:

> "Create a gardening skill in ~/.claude/skills/garden/. It should have a SKILL.md for logic and a references/ directory for domain knowledge. Personal files (profile.md, plants.md, journal.md, tasks.md) live in a separate folder the user chooses, default ~/garden, never inside the skill directory."

Claude Code creates the directory structure. Review it, make sure the separation between universal and personal files is there.

```bash
mkdir -p ~/.claude/skills/garden/references
```

Nothing fancy yet. The intelligence lives in what we put inside.

### Step 2: Write SKILL.md, the Brain

This is the core. SKILL.md tells Claude Code *how to behave* when the skill is active. Not a database. Instructions.

The key sections:

**How this skill works.** On every invocation, find the garden folder (the path in `~/.config/claude-garden/data-path`, else `~/garden`), then read profile.md and tasks.md. If there is no profile, run onboarding.

**Onboarding.** A short conversation, not a form. You came with a question, so the skill asks at most three things in one message:
1. Where do you garden? (town and country, or region)
2. Your usual last spring frost and first autumn frost, if you know them
3. What do you grow in? (containers, raised beds, open ground, greenhouse)

Then it asks where to keep the files and answers the question you came with. If you don't know your frost dates, it estimates them from the location and marks them `estimated`. Everything else (soil, grow lights, experience, what's already planted) is picked up from conversation as it comes up. The first version asked a dozen questions before giving a single date, and it felt like a questionnaire.

Each answer feeds into `profile.md`. This file becomes the parameter set that powers all recommendations.

**Seasonal logic.** The formulas. Expressed as rules, not code:

- *"To calculate indoor sow date: look up the crop's lead time in references/timing.md, subtract that many weeks from the user's last frost date in profile.md."*
- *"Hardening off starts 7-14 days before the planned transplant date."*
- *"If an indoor sowing date falls when the day is shorter than about 10 hours and the user has no grow light, don't give the date alone: offer a light, a later sowing, or bought transplants."*

**The journal.** Four kinds of entry: `observed`, `planned`, `decided` and `done`. A decision is recorded with its reason and what would reopen it. When you tell Claude "I'll buy pepper plants instead of sowing, my window is too dark," that goes in as a decision, and next spring the skill starts from it instead of deciding again. Over a real season, decisions and observations far outnumbered sowings and harvests. The first version tracked each plant through a status lifecycle (`planned → sown → seedling → … → done`); in practice the journal carried the history, and a per-plant event log added mid-season got 16 entries after its first two days.

**Tasks with a window.** Advice that implies future work becomes a line in `tasks.md` with a first and a last sensible day, and seasonal jobs (pruning, pest checks, garlic) repeat yearly. When a yearly task is done, next year's copy is created with its window recomputed from the profile.

**Review on request.** Ask "what's due?" and Claude reads `tasks.md` and answers in three groups: overdue, open now, opening this week. No daily digest: a garden gets reviewed in batches, weekly at the busy times and monthly otherwise.

The prompt to Claude Code for SKILL.md is detailed. You're not asking Claude to "write a skill", you're specifying the behavior:

> "Write SKILL.md for the garden skill. It should: find the garden folder outside the skill directory, run a three-question onboarding if there is no profile, compute every date from last_frost and first_frost in the profile and check it against light, mild-winter and short-season guards, keep a reverse-chronological journal of observed/planned/decided/done entries with the reason for every decision, keep tasks with a date window and yearly repeat, and give a review of overdue / open now / opening this week on request. Reply in the user's language and units."

Plan mode is your friend here. Claude Code will propose the structure, you review, adjust, approve. Iterate until SKILL.md captures the behavior you want.

### Step 3: Reference Library

The references/ directory is the skill's knowledge base. Ten files, each covering a domain. They hold the rules a general answer tends to get wrong. Here are the core ones:

**timing.md.** The most critical reference. Contains:
- Germination temperatures by crop (tomatoes: 22-25°C, peppers: 25-28°C)
- Indoor sow lead times (tomatoes: 6-8 weeks, basil: 4-6 weeks, peppers: 8-10 weeks)
- Grow light parameters (14-16h/day, 25-40cm above the tops, on from the day seedlings emerge)
- Hardening schedule (7-14 days: days 1-3 an hour or two in shelter, days 4-7 three to five hours in filtered sun...)

**containers.md.** Recommended volumes by crop (indeterminate tomatoes: 15-20L, single herbs: 1-3L), materials (fabric vs. plastic vs. clay), drainage requirements, insulation for cold nights.

**soil.md.** Substrate types and recipes. Seed-starting mix vs. potting mix. Components: perlite, vermiculite, peat, coir. pH ranges by crop. When to replace substrate.

**fertilizers.md.** NPK ratios by growth stage. Seedling phase: dilute balanced feed. Flowering: higher P and K. Container-specific: leaching, salt buildup, flush schedule every 4-6 weeks.

**pests.md.** Aphids, whitefly, spider mites, fungus gnats. Plus diseases: damping off, powdery mildew, blossom end rot. Symptoms, prevention, organic treatment.

**pruning.md.** When to prune each fruit, set out by climate: cold winters, mild wet maritime, dry summer. The first version said "stone fruit: summer only" for everyone. That is right for plum in a wet climate and wrong for peach in a cold one, where it is pruned in spring before bloom. Rules that differ by region need the region in the rule.

**vegetables.md**, **berries.md**, **fruit-trees.md** and **common-mistakes.md** round out the library: crop-specific rules (garlic by whether your ground freezes, bolting, berry pruning by fruiting wood), why a tree flowered and set nothing, and a checklist of the mistakes that cost a season.

For each reference, the prompt is straightforward:

> "Write references/timing.md for the garden skill. Include germination temperature ranges for tomatoes, peppers, chili, basil, and herbs. Include indoor sow lead times as weeks before last frost. Include grow light parameters. Include a universal 2-week hardening schedule. All timing should be relative, no hardcoded dates."

Claude Code generates comprehensive reference files. Review them, check the temperature ranges, make sure the sow lead times make sense for your varieties. This is domain knowledge, so you need to sanity-check it.

### Step 4: User Files (Personalization)

The personal files get created in your garden folder during onboarding, but they need a defined structure. Tell Claude Code what they should look like. Keys stay in English; everything else is in the user's language. Dates in files are ISO.

**~/garden/profile.md:**
```markdown
# Garden profile

## Location
- place: Kokkola, Finland
- latitude: 63.8
- usda_zone: 4b
- last_frost: 06-15 (confirmed)
- first_frost: 09-20 (confirmed)
- winter_ground: freezes solid

## Preferences
- language: English
- units: metric

## Growing
- formats: containers
- indoor: south windowsill, LED grow light 16h/day
- greenhouse: none
- experience: intermediate

## Notes
```

`winter_ground` matters more than it looks: garlic, overwintering greens and several pruning rules depend on whether the ground freezes.

**~/garden/plants.md.** Grouped by place, one line per plant, built up from conversation:

```markdown
# Plants

## Balcony, south
- Tomato 'Sungold' ×2 — 20 L fabric pots, sown 2026-04-20
- Tomato 'San Marzano' ×1 — 20 L fabric pot, sown 2026-04-20
```

**~/garden/journal.md.** Newest on top. Decisions carry their reason:

```markdown
## 2026-04-20 — done: sowed tomatoes
Sungold, Black Cherry, San Marzano; 1 seed per cell, seed mix, 22°C, under the light.
San Marzano seed is 2 years old, sowed extra.

## 2026-04-02 — decided: buy pepper plants, not sow
Why: the light shelf is full of tomatoes. Revisit if a second light is bought.
```

**~/garden/tasks.md.** A window and an optional yearly repeat:

```markdown
# Tasks

## Open
- [ ] Start hardening off tomatoes | 2026-06-08..2026-06-15
- [ ] Plant garlic | 2026-10-01..2026-10-10 | yearly

## Done
```

## Testing the Skill

This is where it clicks. Try asking Claude Code the same question with and without the skill.

**Without the skill:**

> "When should I start tomato seedlings?"

Claude: "Most gardeners start tomato seedlings 6-8 weeks before their last frost date. In most regions, this means late February to early April..."

Generic. Could be anyone, anywhere.

**With the skill (after onboarding):**

> "When should I start tomato seedlings?"

Claude: "Based on your profile (Kokkola, last frost 15 June), sow your tomatoes indoors **20 April-4 May 2026**, 6 to 8 weeks before the last frost. Sungold, Black Cherry and San Marzano can all go in on 20 April under your light; earlier isn't better, an overgrown seedling crops later than a young one.

Start hardening off around **8-15 June**: an hour or two in shelter on the balcony at first, more each day. Plant out **22-29 June**, and only once nights stay above 10°C. Your journal says last year's Sungold did well from an 18 April sowing, so 20 April is safe. I've added both to your tasks."

Same question, completely different answer. Claude now knows your location, your varieties, your setup, and your history.

## What We Built

A skill is the simplest way to make Claude Code useful for a specific domain. No code, no servers, no APIs. Structured markdown that Claude reads every time.

What matters:
- Parametric logic: formulas relative to your conditions, not hardcoded calendars
- Separation of concerns: universal knowledge (shareable) vs. personal data (private)
- Living data: the journal and the task list evolve as your season progresses, in a folder an update never touches

But there's a limitation: the skill knows rules, not reality. It knows tomatoes need 20-25°C to germinate, but it doesn't know that tonight's forecast is -3°C. It can calculate your hardening start date, but it can't tell you if this week is actually warm enough to start.

For that, we need real-time data. That's what the MCP server provides.

In [Module 3](/courses/claude-code-garden/03-mcp/) we fix this by giving Claude access to weather forecasts, frost risk, soil temperature, and daylight data. All from free APIs, no keys required.

## Source Code

[Garden Skill on GitHub](https://github.com/avlihachev/claude-skill-garden)

<!-- {{< youtube VIDEO_ID_HERE >}} -->

---

*This course is free. If you would rather not build it yourself, the same stack is delivered as [fixed-price agent packages](https://dev.innalab.com/): public prices, written scope, no sales calls.*
