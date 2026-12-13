---
title: 'HYPEBREAK: A Fake-Terminal Hacker Game Where Your Replacement Is This Year''s Hype'
published: false
description: 'A browser game in a fake terminal. Your company replaced you with the hype of the year (Y2K suite, Web 2.0 platform, blockchain, AI engineer), and tonight you break back in to show everyone what it really is. Six missions, four eras, English and Japanese.'
tags:
  - showdev
  - gamedev
  - typescript
  - webdev
series: ShowDev
cover_image: 'https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/hypebreak/cover.png?v=70f1f893'
date: '2026-12-15T14:00:00Z'
id: 5256414
---

Every few years a company somewhere announces that engineers are no longer needed, because this year's thing will do the work. Only the thing changes. I made a small game about the night after that email.

**[Play it here](https://0-draft.github.io/hypebreak/).** It runs in the browser on desktop or phone, takes about 20 minutes, and starts in English with Japanese one key away.

- Play: <https://0-draft.github.io/hypebreak/>
- Source: <https://github.com/0-draft/hypebreak>

## The setup

You were an engineer at Deadline Industries until the CEO replaced the whole team with a product nobody has looked inside. In 2026 the layoff email in your home directory says at the bottom that it was written by the AI Engineer.

From your home rig `ghost` you hop through your own relay, get past the gateway, dig into a server nobody can turn off, find out what the product actually is, and put the truth on every screen before the morning all-hands.

The title screen asks which year it is. The story stays the same and the hype changes:

| Era | The product that replaced you |
| --- | --- |
| 1999 | Y2K Total Compliance Suite |
| 2008 | Web 2.0 Synergy Platform |
| 2016 | Blockchain IoT Big Data Platform |
| 2026 | AI Engineer |

![The title screen in all four eras: amber for 1999, blue for 2008, purple for 2016, green for 2026](./assets/hypebreak/eras.png?v=27f5eff3)

Each era has its own phosphor color, boot log, intercepted chat messages, invoice and endings. In 2026 the boot log reports `61440MB in use by agents` and `Agent requested prod access. Auto-approved`. In 1999 it warns that the year field is two digits and it's assuming 19xx.

## How it plays

You type commands into a terminal. `help` lists them, and the buttons under the terminal are shortcuts if you don't feel like typing. Tab completes commands, files and hosts.

The "hacking" is puzzle solving. Every password is planted somewhere in the world: a note to yourself, a handover document from someone who quit ten years ago, a chat log, a cat's birthday. In the first mission your toolkit's passphrase is the number of paid leave days the company still owes you, and only `whoami` remembers it.

![Mission 1: breaching the gateway signature from a list of buzzwords while an intercepted vendor message announces a price increase](./assets/hypebreak/gateway-breach.png?v=a7567276)

The gateway is guarded by a 7-letter signature. Gossip on the relay says it changes every quarter and is currently "the word management says most in meetings". You get a list of candidates (ROADMAP, BACKLOG, PIVOTED, MINDSET...), and each wrong guess tells you how many letters are in the right place. You have four tries.

While you're inside someone else's machine, TRACE climbs. At 100% they have you and you retry the mission. `bounce` knocks it down, and `jam` blocks the intercepted messages for a while, because the CEO and the vendor keep popping up with things like "your plan goes to ¥96,000,000/mo next month".

Not every mission is typing commands. At 03:00 the CEO is still online (in 2026 he's watching the token leaderboard, in 1999 the hit counter), and you keep fake traffic going by hammering keys for 25 seconds so it never looks flat when he glances over. The last mission is a broadcast where the company fights back and you have to type their countermeasures back at them fast.

There are four endings. Which one you get depends on how often you were traced and how hot TRACE ran on average. One of them you get by quitting.

## Things that aren't in `help`

Engineers type things out of habit, so the game listens for them. There are 60 hidden commands. I won't list them, but if your fingers go to something when they see a prompt, try it. The ending screen counts how many you found across runs.

## The Japanese version

English is the source, and `src/i18n/ja.ts` has to have the same shape as `en.ts`; a test fails if the keys drift. The jokes are rewritten for each language rather than translated line by line. The 1999 Japanese tag line is about Bit Valley and i-mode instead of .com and 56k, and the 2016 one leads with the "fourth industrial revolution".

## How it's built

- Vite and TypeScript
- PixiJS 8 with pixi-filters for the CRT, bloom, RGB split and glitch passes
- GSAP for tweens
- Web Audio for sound effects, synthesized at runtime with no audio files

The engine has no rendering in it. It takes commands and emits typed events, and the PixiJS views only listen. Missions live in `src/game/missions.ts` and each era's text is in `src/game/era.ts`.

Tests are Vitest for the engine and Playwright for full playthroughs with real keyboard input, on desktop and phone. The same Playwright suite can run against the live site.

Every company, host, tool and person in the game is made up.

If you play it, I'd like to know which era landed for you, and which hidden command you found first.
