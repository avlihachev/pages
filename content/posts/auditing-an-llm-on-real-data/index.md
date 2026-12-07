---
title: "Auditing an LLM feature on real data"
description: "Six months of measuring a language-correction model on production data. Rewriting the prompt barely moved the error rates. Prompt placement, parser guards and a stronger model tier did. The loop, the gates, and the results that came back negative."
date: 2026-12-07
draft: false
tags: ["llm-engineering", "evals", "claude", "mening", "ai-agents"]
categories: ["posts", "ai-agents"]
ShowToc: true
---

a careful rewrite of the prompt moved the error rate by less than the noise. finding that out is most of what an audit loop is for.

The feature is the core of [Mening](https://mening.app), a daily writing practice app. A learner writes a few sentences in the language they are learning, and a model corrects them. For each change it returns the edit, a category, and a short explanation in the learner's own interface language. Recurring mistakes get stored and come back as patterns. The product promises that it remembers what you keep getting wrong.

That promise makes a wrong correction worse than it looks. It isn't a one-off miss. It gets stored, and later the app tells the learner they keep making a mistake they never made. There are three ways a correction goes bad:

- the edit is wrong: the original was fine, or the replacement isn't correct in that language;
- the edit is right, but the explanation cites a grammar rule that doesn't exist;
- the explanation comes back in the wrong language, usually the one the learner is still struggling to read.

The second is the hardest to see. An invented rule reads exactly like a real one. And I can't check it myself in most of the languages the app corrects, so the judging has to be done by a model. Everything below follows from that.

## Three instruments and a ledger

**An on-demand audit.** `/llm-audit` is a Claude Code skill. It pulls production corrections read-only and drops identity in the query itself: the submission id, the language, the text and the edits go downstream, while user ids and emails never leave the database. Each language goes to its own opus subagent, briefed as a strict reviewer. Corrections a learner flagged as wrong go first, because a person already said "this is wrong" and a second model has already given a verdict on them. The judges mark every edit CORRECT, WRONG or UNCERTAIN. The skill groups the WRONG ones into failure classes, drafts a prompt diff in which each new line cites the cases behind it, runs that diff through a gate, and stops there. The skill's own rules make it propose-only: nothing reaches the code until I approve it.

**A weekly review.** `/mening-review` runs unattended every Monday morning from launchd. It does the same harvest over the last seven days and adds read-only health probes. Each edit gets two verdicts. Is the edit right? And if the explanation asserts a rule, is the rule true? The judges also check a watchlist of known false claims that kept coming back, for example "Danish verbs agree with their subject in person" (they don't). Watchlist keys are append-only, so weeks stay comparable. Every key is written with its count even when the count is zero, so a missing number means "not measured", never "none found". The output is a report, one JSON line in a metrics file, and a summary of at most ten lines sent to my Telegram. The review never fixes anything.

**A golden gate.** This is a small corpus per language. Each case lists the categories it must hit and the snippets it must leave alone. It runs against the real API with the exact request shape production sends, and it answers one question: did this change break something that used to work?

**A ledger.** `docs/llm-prompt-changelog.md` gets one entry per prompt change: date, target, change, reason, driving cases, gate result. Its header calls it the anti-oscillation memory. A proposal that undoes an earlier entry has to say so. Without it, the next session to look at a failure puts back the rule that was removed for a reason.

All judging runs on my Claude subscription through subagents, not on the metered API key. Any measurement of the corrector that decides a ship runs on the real API. I come back to that split below, because I learned it by getting it wrong.

## The first thing it told me: the rewrite didn't work

In July an audit pass judged 224 production edits and rewrote the Swedish, Finnish and Chinese prompt addons against the failure classes it found. The next audit, on 2026-08-14, judged 448 edits and compared the rates on both sides of that rewrite:

| language | metric | before 2026-07-11 | after |
|---|---|---|---|
| Swedish | wrong edits | 23 / 121 = 19.0% | 18 / 106 = 17.0% |
| Finnish | invented rules | 13 / 57 = 22.8% | 7 / 36 = 19.4% |

Both addons had been rewritten against exactly these classes, and neither rate moved by more than noise. The same audit put the whole corpus at about 99 wrong edits out of 448 (22%), plus roughly 58 correct edits that carried an invented rule.

The golden gate had gone green on that rewrite, 30 out of 30, as the next section shows. Production didn't follow. That table redirected everything after it. For these failure classes, rewording the per-language prompt was not the lever. The rest of this post is about what each class did respond to.

## What each failure class responded to

### Placement: the explanation language

A learner reported explanations arriving in the language they were learning instead of their own. On 2026-07-28 I measured it on seven of their real texts, in the exact production request shape, with three live runs per text, on the cheap model tier at temperature 0.2:

| variant | responses in the wrong language |
|---|---|
| production prompt | 6 / 21 |
| explanation rule moved to the end of the system prompt | 3 / 21 |
| temperature 0.0 | 5 / 21 |
| **reminder line after the learner's text, at the end of the user turn** | **0 / 21** |
| explanation-language field first, with assistant prefill | 0 / 21 |

Temperature is not the lever here: 0.0 did no better than 0.2. And the rule had been in the prompt all along. Moving it to the end of the system prompt halved the drift, and moving it to the end of the user turn removed it. A response drifted completely or not at all. The model commits to one language for the whole JSON, and that decision gets made at the end of the user turn, while the rule sat far away in the system prompt. Now the reminder sits right where the decision happens. The prefill variant scored the same, but it changed the output contract, so I took the other one.

0/21 is not proof of zero, so the code checks the answer too. It compares the writing system of every explanation against the interface language. It fires only when the two languages use different scripts and the whole response is off-script, so an explanation that quotes a word in the target language never trips it. When it fires, it triggers one repair call. If the second answer is still wrong it is kept anyway, because a correction in the wrong language beats no correction. To verify it, I sabotaged the system prompt on purpose. The first call drifted, and the repair brought it back.

### The parser: policies the model won't follow

The July pass climbed a ladder. Here are the golden-gate runs from 2026-07-11, against the live API:

1. The approved addon rewrite: 27 / 30.
2. Temperature 0.2 instead of the API default of 1.0, plus few-shot examples: 28 / 30.
3. The language addon moved late in the prompt: 29 / 30.
4. An absolute rule never to flag the optional Chinese particle 了: ignored.
5. The parser drops any edit whose two sides are identical once 了 is removed: 30 / 30, twice in a row.

So the ladder goes: a judgment rule, then concrete examples, then late placement, then an absolute rule, then code. The cheap tier had a strong prior and no wording could dislodge it. The ledger states the lesson as "trust the parser, not the prompt".

The same move came up again in August. 13 of the 448 audited edits quoted text the learner had never written, which broke highlighting and deduplication. A guard now pins every quoted snippet to a verbatim span of the learner's text. It repairs near-misses like a typographic apostrophe and drops the rest. Before it shipped, I replayed it over all 448 edits: it touched exactly those 13 and lost none of the clean ones. That replay is the step I'd keep from this. A guard that quietly eats good edits is worse than the defect it fixes.

### Model tier: invented rules

Invented rules were the largest single defect class in the August audit. The ledger has one example where the model taught a single Finnish verb with three different, mutually exclusive cases on three different days. The experiment on 2026-08-14 used 13 worst-case production texts, three live runs per text per variant, and 24 blind opus judges reading 755 unique explanations:

| variant | model tier | invented-rule rate per edit |
|---|---|---|
| baseline | cheap | 32.4% |
| + certainty rule in the system prompt | cheap | 30.5% |
| + the same rule at the end of the user turn | cheap | 31.3% |
| + a ban on grammatical terminology | cheap | 25.9% |
| baseline | strong | 15.1% |
| **+ certainty rule** | **strong** | **11.9%** |

Look at the ban row. The model was told not to name grammatical rules at all, and 89% of its edits still asserted one, against 90% without the ban. Whether a rule is true is a knowledge problem. Placement fixed the explanation language because the model knew the right answer and lost track of it. Here it doesn't know the answer, and no position in the prompt changes that. The certainty rule ("name a rule only when you are certain; a missing rule is fine, an invented one is the worst possible output") only works on a tier that can tell certain from uncertain.

I had to correct for two things. The fixtures were worst-case by design: the cheap baseline was 32.4% on them against about 13% across production. So I scaled the winner down and expected about 5% in production, instead of quoting 11.9%. And the stronger tier cost about three times as much per correction, roughly $0.015 against $0.005 at the time.

### Nothing works yet: a trend metric, not a gate

A few invented-rule classes survived on both tiers. After that change I tried to pin three of them in the golden corpus with a field that fails a case when the explanation contains a banned phrase. The very first live run on the shipped config reproduced two of the three. Those cases were catching real defects and were useless as a gate, both at once. They would fail at random on every future prompt change, and people learn to re-run a flaky gate until it goes green. I removed the bans the same day.

Since then, a gate may only assert what the shipped config passes practically every time. A defect that has been reduced but not eliminated is a trend metric by definition. That's what the weekly review's invented-rule rate and its watchlist are for.

## The verifier: one channel shipped, one didn't

The next idea was a second, fresh-context call after the correction with two powers: drop an edit it believes is wrong, or strip an invented rule out of an explanation. It was measured on 2026-08-31 by replay. I re-corrected 127 production submissions on the real API and ran the verifier over those same corrections, so every drop could be attributed to it. Then blind opus judges read 38 dropped edits and 53 kept ones as a control, shuffled together.

The ship gate was in the spec before anything was measured: the drop channel had to remove at least 50% of the wrong edits with no more than 3% false drops.

| drop policy | wrong edits removed (gate ≥ 50%) | false drops (gate ≤ 3%) |
|---|---|---|
| variant, original definition | 49% | 6.9–7.3% |
| variant and an invented rule | 34% | 4.5% |
| variant, tightened definition | 25% | 2.1% |
| tightened and an invented rule | 12% | 1.0% |

The curve never enters the box. Every policy that passes the false-drop limit collapses the removal rate. The false drops clustered in vocabulary and syntax, where the verifier called a calque or an unidiomatic phrase "acceptable usage". For idioms, a sentence you can parse is not the same as an acceptable one. The verifier's errors were also correlated across its two keys, so combining the keys couldn't rescue a judgment that was wrong upstream.

The rule channel looked different. After verification, the judges found invented rules on 3 of the 53 kept edits, against 8–17.5% across production. The strips it made were on target. And since that channel can't drop an edit, it can't produce a false drop. That half shipped, behind a flag, failing open. The drop half did not.

Three weeks later I tried the obvious next lever and put the verifier on opus. Over 270 stored edits containing 31 judged-false rules, opus caught 8 (26%) and the production tier caught 7 (23%). It was more precise but had the same blind spots, so it didn't ship.

## Judges, proxies, and what counts as evidence

The judging recipe that held up:

- Deduplicate outputs by content hash and give them anonymous ids. Variant labels live only in a separate keymap that the judge never sees.
- Use one judge per language, with known-good controls mixed in.
- Re-check every number a judge reports that can be checked without knowing the language against the raw rows before it goes into a report. The August audit says each one held, but you only learn that by checking.
- Remember what the judge is: a model, not a native speaker. Blind judging and controls protect against bias toward one variant. They don't protect against a blind spot the judge shares with the model it is judging.

Proxies are where I went wrong. In July, a cheap-model subagent playing the corrector passed all 25 gate cases for the rewrite. The live API then scored 27 / 30 on the same change, because a subagent harness isn't a bare API call. Later I ran a local proxy that serves the subscription as an API endpoint, and it turned out to ignore temperature and thinking without a word. On 2026-10-02 a pre-screen of a new model through it looked clean, while the real API failed the golden gate and returned empty schema skeletons. Since then, subscription subagents judge and give direction, and any decision about the corrector comes from the request shape production actually sends.

I broke that rule once, on the record. In December a new language addon was measured only on subagents, one sample per case. It came out nominally worse: two wrong edits against one. The targeted cases moved as intended, but the same wrong fix it had stopped repeating on one text showed up fresh on another, so even that improvement proves little. It went in with a ledger entry that says, in its own words, that the measurement is directional only. If that addon turns out wrong, the entry is where the next audit will start.

Two more habits came from other LLM pipelines in the same project.

**Pick the metric by replaying the whole corpus.** On 2026-08-08, prompt generation looked healthy on every surface metric. One prompt form even scored best on varied openings. Then a check across all 660 production prompts found that 33% of that form's outputs were literal translations of one of the three examples written into its instruction. The tell was convergence between unrelated users, not variety within one user. The same pass found that two API calls with identical inputs at temperature 1.0 produce near-identical prompts, with a median trigram similarity of 0.71. Sampling isn't what makes daily prompts differ. The changing input is. The repeat threshold was set by replaying all 660 prompts through the shipped Go function, which surfaced a false positive at 0.78 that a hand-picked set had missed.

**Audit a gate by breaking it.** The interface translations are LLM output in 15 locales, and I read two of them. A suite of gates guards the rest. Reading that suite found little. A reviewer told to inject realistic violations into a scratch copy found 13 gates that missed out of 55 injections. The worst miss was structural: a helper that skipped any locale it couldn't parse, which silently made every other gate pass for that locale.

## What the weekly line looks like

Selected rows from the metrics file. Rates are per judged edit:

| week ending | edits judged | wrong edits | invented rules | context |
|---|---|---|---|---|
| 2026-08-14 | 68 | 22.1% | 29.4% | first review, cheap tier |
| 2026-08-17 | 83 | 14.5% | 15.7% | straddles the switch: cheap slice 18.0% / 19.7%, strong slice 4.5% / 4.8% |
| 2026-08-24 | 135 | 3.7% | 8.1% | first week fully on the strong tier |
| 2026-08-31 | 40 | 17.5% | 17.5% | |
| 2026-09-14 | 165 | 7.3% | 13.3% | a language arrives with no addon |
| 2026-10-12 | 65 | 0% | 6.2% | first full week on a newer model |
| 2026-10-19 | 12 | 0% | 0% | |
| 2026-12-07 | 136 | 2.9% | 6.6% | |

This is monitoring, not an experiment. The model changed twice in this window, the verifier and several addons landed partway through, a single learner can make up most of a week's edits, and some weeks have a dozen edits in total. The judge is opus, not a human. I read it for direction and ignore the decimals.

The model switch is the one decision this line made directly. Two weekly reviews after the newer model went live on 2026-10-02, its cumulative count was 82 judged edits: 2 wrong (2.4%) and 5 invented rules (6.1%). Over its last four weeks, the previous model ran at 4.8–10.5% wrong and 7.5–13% invented rules. The sample was small, but it pointed the same way every week. The newer model also produces 1469 output tokens per correction on average against 604, all of the difference in thinking, with the visible explanations no longer than before. That cost is in the ledger next to the decision, where whoever revisits it will find it.

## What I'd carry into other systems

- Measure before rewriting a prompt, and again after. The rewrite you're sure of may move nothing.
- Match the fix to the failure. Use placement for a rule the model knows and drops. Use code for a policy it won't follow. Use a stronger tier for knowledge it lacks. Use a trend metric for what nothing fixes yet.
- Replay the whole real corpus through the shipped code before trusting a guard or a threshold, and judge it by what it loses.
- A gate asserts only what the shipped config passes practically every time.
- Write the ship gate down before the measurement, judge blind, and mix in controls.
- Proxies give direction. Decisions come from the request shape production sends.
- Keep a ledger, so a fix you removed for a reason doesn't quietly come back.
- Automate the audit, not the apply. A human merges every prompt change.

None of this needed a platform. It is two skills, a replay command, a test file, a markdown ledger and a launchd job, running on a subscription I already pay for. The expensive part is reading what it tells you when the answer is "no".
