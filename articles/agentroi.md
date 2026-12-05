---
title: 'agentroi: are your AI coding subscriptions paying off?'
published: false
description: A Go CLI that reads the logs your coding agents already keep, prices them at API rates, and divides by what you pay each month.
tags:
  - showdev
  - ai
  - go
  - cli
series: ShowDev
cover_image: 'https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/agentroi/cover.png'
---

I pay a monthly fee for Claude and wanted to know if it was a good deal. The usage trackers I tried answered a different question: how many tokens I burned, and what they would have cost on the API. What I wanted was that number divided by the fee, per subscription, so I wrote [agentroi](https://github.com/kanywst/agentroi).

```text
$ agentroi
  API value $640/mo  ÷  you pay $130/mo   → 4.92x  well worth it

SUBSCRIPTIONS
  subscription      plan          fee/mo  API value/mo  return
  Claude            Max 5x          $100          $547   5.47x 547% ████████████████
  ChatGPT (Codex)   Plus (auto)      $20           $67   3.33x 333% ██████████
  GitHub Copilot    Pro              $10           $26   2.62x 262% ████████
    ↳ credits are billed at API rates since 2026-06: value past the included credits is overage on your bill, not a bonus
```

![agentroi on made-up logs: the API value of a month, then the return with plans set, then the Japanese report](https://raw.githubusercontent.com/kanywst/agentroi/main/demo/demo.gif)

The output and the demo above run on made-up logs from the repo's `tools/demodata`.

## What it reads

Everything comes from files the agents already write: Claude Code's JSONL under `~/.claude/projects`, Codex sessions, Gemini CLI and Qwen Code chats, Copilot CLI events, opencode's and Goose's SQLite, Cline, Roo and Kilo task files in VS Code-family editors, Grok Build, Factory Droid and Aider, 13 in all. Every request is priced from a snapshot of LiteLLM's price table. There is no telemetry, and the only network call is `agentroi prices update`, which refreshes that snapshot.

Codex writes your ChatGPT plan into its session logs (`plan_type`), so Codex needs no setup unless you are on Pro $200 or $500 (plain `pro` is read as the $100 tier). For the rest:

```bash
agentroi set claude=max-5x chatgpt=plus   # remembered
agentroi --plan claude=ultra              # what if, this run only
agentroi --month last --detail
```

## Cache decides the number

In my own Claude Code logs, almost every input token is a cache read. Uncached input is a rounding error, and the value splits between cache reads, cache writes and output. So the result rests on two prices: the cache read rate, and whether a cache write was billed at the 5-minute or the 1-hour rate. Claude Code logs both, and on Opus 5.5 the 1-hour write costs 60% more. agentroi prices them separately, along with the long-context tiers, fast mode and the 1.1x US-only inference surcharge.

## Not every plan has a multiple

Subscriptions bill in three ways, and the return means something different in each:

| Billing | Subscriptions | What the return means |
| --- | --- | --- |
| Quota | Claude, ChatGPT, Google AI, Grok, Factory, opencode Go, Qwen | the deal you get; several times over is normal for heavy use |
| Credits at API rates | GitHub Copilot, since 2026-06-01 | about 1x by design |
| Your own API key | Cline, Roo Code, Kilo Code, Goose, Aider | nothing to divide by; the API value is your actual spend |

Since June, Copilot spends its AI credits at API prices, so anything past the included credits is overage on your bill. The 2.62x in the example above is not a deal: whatever went past the included credits shows up on your bill. When a Copilot plan is set, agentroi prints that note under the row.

opencode can send a request through its own plans, through Copilot, or through your key, and Cline can hand requests to Claude Code. agentroi counts each request once, under the subscription that paid for it.

## Other tools

[ccusage](https://github.com/ccusage/ccusage) and [tokscale](https://github.com/junhoyeo/tokscale) read 20 or more agents, and [splitrail](https://github.com/Piebald-AI/splitrail) about as many as agentroi. All three have daily reports and live views, and tokscale has a leaderboard. [CodeBurn](https://github.com/getagentseal/codeburn) is the closest: it also takes your plan and shows API-equivalent spend against it, with live quota and a menu bar app. agentroi does less: one screen with the return per subscription, keeping quota, credits and your own key apart.

## Try it

```bash
brew install --cask kanywst/tap/agentroi
agentroi
```

Or `go install github.com/kanywst/agentroi@latest`. Plan prices go stale fast: they live in [`plans.json`](https://github.com/kanywst/agentroi/blob/main/internal/plans/plans.json) with a source URL and a date for each subscription, and a pull request with a newer source is welcome.
