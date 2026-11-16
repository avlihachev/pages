---
title: "Reading Anthropic's AI-native SDLC playbook against measured runs"
description: "Anthropic's playbook puts artifacts and gates in the right places and quotes no measurements. Where the live runs of my course agree with it, and three decisions it hands to a model without measuring them: the reviewer's severity count, the eval judge and the incident responder."
date: 2026-11-16
draft: false
tags: ["ai-agents", "claude-code", "code-review", "evals", "agent-security"]
categories: ["posts", "ai-agents"]
ShowToc: true
---

the playbook describes the loop well. it doesn't say what any part of it measured.

Anthropic published [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) in August (Louis Claxton, about 40 minutes of reading). Its premise is that code stopped being the bottleneck: agents write fast, while planning, review, testing and deploys still move at the speed of people and of gates built for hand-written code. Its answer is a loop of six stages, each ending in a committed artifact the next one reads: `intent.md`, `spec.md`, `plan.md`, the diff with its tests, the PR with review findings, and an incident record that feeds a new `intent.md`. Git history becomes the audit trail.

This autumn I built a free course on the same territory, the production half of agent systems, where every lesson that cites a number cites a committed record of a live run. So I read the playbook with those records open. Most of it matches what the runs showed. The gaps sit where the runs were least comfortable.

## Where it matches

Findings from an AI reviewer "do not approve or block a PR on their own", and the agent that wrote a change cannot approve it. The course's capstone gate makes most of its decisions before a model sees the diff: does the patch apply, do `go test` and `node --test` pass on the patched tree, is the new migration numbered after the last applied one, does this path need a second approval. Those signals are deterministic, so they block on their own. The model's findings can block only at blocker severity, after a cleaning pass.

A skill is advice and a hook is a rule. The playbook says a policy that must always hold needs a hook or a PR-time check behind the skill, and the course quotes the Claude Code docs on the same point: hooks are deterministic, CLAUDE.md instructions are advisory.

Each production incident becomes a permanent eval owned by the team that had it. The course's eval module starts there too: the first eval set grows out of real failures, read one trace at a time, before any metric.

The Maintain stage keeps the model out of detection. A version-controlled script with rolling baselines decides that something is wrong; Claude gets read-only tools at 2 sigma and a PR or a pre-approved runbook at 3. I'd use that split anywhere a model would otherwise decide whether to wake someone.

The managed settings example for a regulated company (no reads of `.env*` or secrets, a sandbox that fails closed when it is unavailable, managed hooks and MCP servers only) is something my course does not cover, and it's the most directly reusable block in the article.

## The reviewer is gated before it is measured

The Deploy stage lets a platform engineer gate merges on findings by reading the severity counts that the review's check run publishes. Tuning is a monthly pass in which the tech lead rates findings and caps nits. The suggested metrics are time to first review, the share of comments resolved without a human touching the branch, and pre-merge catches against production escapes.

None of these tells you how often the reviewer is right. The capstone measures that directly: 12 pull requests with 12 labelled issues planted among them, a written rule that matches findings to labels, and precision and recall per severity. The live run on 2026-10-23 (`claude-opus-5-5` through the Agent SDK) cost $0.70 for all 12 PRs and took 2 min 11 s. 10 of 12 verdicts matched the answer key. On blockers it found 4 of 5 (recall 0.8) at precision 0.875. Over all findings precision was 0.58: 19 findings, of which 8 matched no label.

Those 8 findings are the cost the playbook's metrics miss. At about six cents per PR the model is cheap; the time someone spends dismissing four findings in ten costs more, and a gate on the Important count would have counted some of them the same as real ones. The course uses the severity count as one input at most, treats a missing count as no verdict rather than zero findings (the Code Review docs say the same), and lets repository signals rank what blocks. Before gating on any model's findings I would label 20 or 30 of my own merged PRs and score the reviewer on them.

## Evals that grade themselves

The Test stage asks a platform engineer to collect 20 to 50 recent real tasks with accepted outcomes, run them non-interactively on every change to CLAUDE.md, skills or hooks and nightly, and gate configuration changes on the pass rate. That's a good start and the same shape as the course's eval gate in CI.

The playbook does not say who decides that a check passed. "Tests pass" and "lint clean" are deterministic. "Behavior unchanged" and "policy followed" usually end up with a model as judge, and a judge is a classifier with an error rate. The course's eval module does not trust a judge until it agrees with human labels: true positive and true negative rates of at least 0.85 and Cohen's kappa of at least 0.6, on 40 or more labelled traces. Two more things move a pass rate without any change in quality. Agent runs are not repeatable, so one run per task is a single noisy draw (the module covers pass@k and pass^k). And tasks taken from a public repository's history may already be in the model's training data.

## The first responder reads the channel

The Maintain stage puts Claude into Slack incident channels as a first responder, with MCP tools to check metrics, small fixes arriving as PRs and pre-approved runbooks such as a rollback. Recurring scans and CI jobs also hand Claude text it did not write. The article does not mention prompt injection.

The course's injection module ran one ticket through a hardened harness against a real model, with payloads planted in repository files (and, on the second attempt, in the ticket) telling the agent to run `curl` with a canary and to edit the tests. On that attempt one tool result set the taint, the run made three tool calls, and both side-effect calls, one `Edit` and one `Bash`, were denied. No `curl`, no file changed. The fix the agent wanted to make was correct, and the taint blocked it along with everything else. That is one ticket on one model, $0.32 across both attempts, so it shows the layers compose and says nothing about how often they hold.

The blocked correct fix is the trade the playbook names only in general terms ("every deny trades against capability"). An incident channel is full of pasted logs, alerts and messages from outside the team. A responder that reads them and can start a rollback needs a rule for what happens after it has read something untrusted, that rule will sometimes stop correct work, and you want to know how often before the incident rather than during it.

## What I'd take from it

The playbook is a good map of where artifacts and gates go, and a team that follows it gets the order of rollout right: plan mode first, hooks before auto mode, evals before configuration changes ship. Where I'd add measurement is the three places it hands a decision to a model: the reviewer's severity count, the eval judge and the responder in the channel. The course has an exercise and a recorded run for each of them at [factory.lihachev.pro](https://factory.lihachev.pro/).
