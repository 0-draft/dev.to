---
title: 'No Junior Panic: A Page to Send When a Junior Outshines You'
published: false
description: 'Someone junior to you is better at something. That''s normal. A one-page site in the spirit of No Hello, for engineers who get anxious when a junior colleague outshines them. English and Japanese.'
tags:
  - showdev
  - career
  - webdev
  - mentalhealth
series: ShowDev
cover_image: 'https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/nojuniorpanic/cover.png?v=7e4d11a6'
id: 5340882
---

Someone junior to you is better at something. That's normal. What you do next is what matters.

That's the whole page. I made a small site that says it, for engineers who get anxious when a junior colleague outshines them, in the same spirit as [No Hello](https://nohello.net/) and [No Meat Proxy](https://nomeatproxy.com/): one page, one point, a link you can send.

- Site: <https://kanywst.github.io/nojuniorpanic/> (Japanese at [/ja/](https://kanywst.github.io/nojuniorpanic/ja/))
- Source: <https://github.com/kanywst/nojuniorpanic>

## What's on it

A design review. You froze on a question and your junior answered it. Afterwards, in DM, there are two ways it can go:

![Two Slack DMs side by side. Don't: "Btw, I was about to say that." (You weren't.) Junior: "Ah, sorry." Do: "Thanks for jumping in back there. How did you know that?" Junior: "No worries, I'd just happened to look into it."](./assets/nojuniorpanic/chat.png?v=49f6e144)

Under that, three things worth knowing:

- You're not the only one. Plenty of experienced engineers write about exactly this feeling.
- The real risk is what tends to come with envy. Studies of workplace envy found it barely touched people's own work. What went with it was excluding, undermining and snapping at others.
- Asking costs less than you think. In experiments, people asked for advice on a hard problem rated the asker as more competent, not less.

Then a short list of things that don't help (pretending you already knew, writing off their speed as "they're young" or "it's just AI", quietly leaving them out of meetings) and things that do ("I don't know that one. Can you show me?", saying thanks when they bail you out, checking for envy before you nitpick their PR).

## Sending it

If someone sent you this, it's not an accusation. The page says so at the top: whoever sent it has felt this too. It's also fine to send it to yourself.

There's a Copy link button, and two Slack emoji you can download and add as custom emoji, `:no_junior_panic:` and `:junior_panic:`, for when a link is too much.

There's also a hidden view from the junior's side of the desk. I won't say how to open it, but engineers will find it.

## Japanese

The Japanese page is 後輩が優秀。で？ at [/ja/](https://kanywst.github.io/nojuniorpanic/ja/). Translations are one YAML file each, checked against a schema in CI, so adding a language is a copy, a translation and `npm test`.

## How it's built

Eleventy, deployed to GitHub Pages on push to `main`. The layout, stylesheet and build setup are adapted from No Meat Proxy (MIT). The logo, social cards and emoji are drawn as SVG and rendered to PNG.

If a junior has made you sweat lately, I'd like to hear what you did next.
