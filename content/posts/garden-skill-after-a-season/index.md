---
title: "A season of gardening with a Claude skill, and what I rewrote"
description: "In March I published a gardening skill for Claude. Then I used it for a whole season in my own garden. The journal turned out to matter more than anything I built around it. Some features died early, and two invented test gardens showed what the March version got wrong."
date: 2026-12-07
draft: true
tags: ["claude-code", "claude-skills", "ai-agents", "gardening"]
categories: ["posts", "ai-agents"]
ShowToc: true
---

the most useful thing my gardening assistant did all season was write down why I decided something.

In March I published a [gardening skill for Claude](https://github.com/avlihachev/claude-skill-garden) as the worked example of a [free course](/courses/claude-code-garden/). It takes your frost dates and works out sowing, planting and pruning dates. It also keeps a plant list and a journal in plain markdown files. Around it I built an MCP server for weather and an agent that sent me a morning message on Telegram.

Then I used the whole thing in my own garden from April to November: clay soil, a short season, Kokkola, 64°N. This month I rewrote the skill. Below is what the season showed, with the numbers.

## What I actually used

The journal. It has 73 entries on 45 dates, from 19 April to 23 November. [confirm] I'd expected a log of sowing and harvesting. It wasn't that. Each entry carries one or more labels. 21 entries are marked "decided", 26 "observed" and 20 "planned". Sowings, plantings and harvests together come to 16.

A typical entry reads more like "don't buy that spray for the chillies, the label rules out plants you eat", with the reason attached. Next spring I won't remember the reason. The file will.

The second thing I used was a task list with windows. There are 171 tasks in the database. 161 have a first and a last sensible day instead of a single due date, and 45 repeat every year. The 29 tasks still open are all dated 2027, so next season's plan already exists, and nobody had to write it in January.

I didn't use the task list daily. The database only has completion dates from mid-August, and since then tasks were closed on 12 different days: seven of them in the last two weeks of August, at the harvest peak, then about once a month, and one big close at the end of the season. [confirm] I sat down when there was something to do and asked what was due.

## What I built and didn't need

**A morning digest.** The agent sent it at 08:00 every day. It went out 75 times, from 29 March to 20 June, and then I switched it off. [confirm] A garden doesn't change enough overnight to justify a message every morning. When I opened a conversation myself, I already knew what I wanted to ask.

**A per-plant event log.** In August I added a table of events per plant. It holds 116 events. 100 of them were written in its first two days, when the table was new and the agent was filling it in. After that came 16 more, and the last one is from 12 September. Everything that mattered was already in the journal, with its reason.

**Weather that wasn't there.** The agent checked frost risk every four hours through a free weather API. That check ran 1,362 times this season and failed 693 times, 509 of them with HTTP 503. A garden assistant that has no forecast and advises as if no frost is coming is worse than one with no weather at all. The new version says so plainly when it has no forecast.

## What the garden taught

None of these lessons is clever. Three of them cost something.

- **Garlic.** The plan said plant 1 to 10 October. October was warm, [confirm] I kept waiting for "a few weeks before the ground freezes", and the garlic went in on 16 November, straight under mulch. That rule hangs on a date nobody knows in advance. The new version uses soil temperature at planting depth as the signal, and it says what to do when the window has already been missed: plant deeper, mulch at once, and late autumn still beats spring.
- **Gooseberry.** In mid-August the bush stood almost bare. A task to check it for sawfly larvae had been open since 31 July and never ticked. Sawfly is the most likely cause, though leaf spot is still a candidate. Either way, the bush sets next year's flower buds with its leaves in August and September, so a bare August costs the next harvest too.
- **Tomatoes** flowered and set nothing for weeks. The days were fine. The nights were the problem: by the journal's count, 29 of 55 nights in June and July went below 13°C, and tomato pollen fails below that. The day forecast can look perfect while the night forecast decides the crop.
- **Potatoes in bags** gave about 3 kg per seed tuber, well above the usual garden figure. That one went right.

## What the March version got wrong

To see the old skill from the outside, I ran it against two invented gardens: a beginner in Duluth, Minnesota, with a short season, and a gardener in Bordeaux with a mild winter who writes in French. A subagent played Claude with only that skill installed, and the user's answers were scripted.

- **It answered the French gardener in Russian.** The onboarding questions were hard-coded in my language, and the skill only switched for English.
- **Onboarding was a questionnaire.** It took 12 answers in Duluth and 16 in Bordeaux before the first date came back, including seed suppliers and whether they wanted photo identification.
- **Stone fruit was "summer only, July–August" for both gardens, peach included.** For an established plum in a wet winter that matches the [RHS](https://www.rhs.org.uk/fruit/plums/pruning), which says to avoid winter pruning because of silver leaf. Peach is different: in a cold climate it is pruned in spring, before bloom, which is what [UMaine Extension](https://extension.umaine.edu/publications/2068e/) advises. In inland California, [UC IPM](https://ipm.ucanr.edu/PMG/GARDEN/FRUIT/DISEASE/eutypadieback.html) puts apricot and cherry in July and August for a different reason, a fungus called Eutypa. One rule written for my garden was presented as a rule for everyone.
- **It told both gardeners to seal cuts wider than 3 cm.** Current advice in both Europe and North America is to leave cuts unsealed, with a few named exceptions: some UK advice allows it on plum and cherry, US advice on oaks pruned in summer.
- **It wrote the user's profile, plant list and journal into the skill's own folder.** Delete and reinstall the skill, or install it as a plugin, where every version gets a fresh directory, and a season's journal stays behind or disappears.

All of these come from the same mistake. I wrote down what was true for one garden at 64°N and called it a skill.

## What the new version does

It's a rewrite of the March version, and nothing in it is specific to my garden.

- It asks three things: where you garden, your frost dates if you know them, and how you grow. The rest is picked up from conversation. It replies in the language you write in, in °C/cm or °F/in as you prefer.
- Every date is counted from your own last and first frost. Before giving one, it checks three cases where a formula misleads: a sowing date that lands in winter darkness without a grow light, a rule that waits for ground that never freezes, and a crop that doesn't fit a short season.
- Pruning is set out by fruit and by climate: cold winters, mild wet maritime, dry summer. The reasons are included, and the regional rules were checked against the RHS and US extension services.
- The journal has four kinds of entry: observed, planned, decided (with the reason) and done. Tasks have a window and an optional yearly repeat. Ask what is due and you get three lists: overdue, open now, opening this week. There is no daily digest.
- Your files live in a folder you choose, `~/garden` by default, outside the skill. Updating the skill never touches them.

It is for temperate gardens with a frost season in Europe and North America. In a frost-free climate the calendar doesn't apply, and the skill says so. In Claude Code it installs as a plugin:

```
/plugin marketplace add avlihachev/claude-skill-garden
/plugin install garden@garden
```

Or clone it into `~/.claude/skills/garden`. It's free and MIT-licensed. I tested it with Claude Code: a plugin install, and simulated conversations for the same two test gardens. It should work in Cowork, which also gives it a folder. On claude.ai I haven't checked whether files written by a skill survive between conversations.

Source: [github.com/avlihachev/claude-skill-garden](https://github.com/avlihachev/claude-skill-garden). How it was built, step by step: [Building an AI agent with Claude Code](/courses/claude-code-garden/).
