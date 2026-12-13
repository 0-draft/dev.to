---
title: 'Spotify Was a Misheard Word: 161 Tech Name Origins, Each With Its Sources'
published: false
description: 'Codename collects where company, product and open-source names come from, and the rules behind release codenames like Debian''s Toy Story characters. Every story cites its sources, and the ones that are myths or still argued about say so.'
tags:
  - showdev
  - astro
  - opensource
  - history
series: ShowDev
cover_image: 'https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/codename-name-origins/cover.png?v=fdcf561b'
date: '2026-12-17T14:00:00Z'
id: 5256410
---

Spotify is supposed to be "spot" plus "identify". According to Daniel Ek, it started as a mistake. He and Martin Lorentzon were shouting name ideas between rooms, Ek misheard something Lorentzon said as "Spotify", and they came up with the spot-and-identify story afterwards because the real one was embarrassing.

A lot of name stories are like that. Yahoo's "Yet Another Hierarchical Officious Oracle" was a joke the founders made at the time; the word itself is Jonathan Swift's name for the brutes in Gulliver's Travels. I wanted one place that tells the story with the source right under it, and says plainly when the popular version is a myth.

- Site: <https://kanywst.github.io/codename/> (Japanese at `/ja/`)
- Source: <https://github.com/kanywst/codename>

![Codename's Spotify page: "A misheard word; spot + identify was added afterwards", with a Disputed badge above the origin story](./assets/codename-name-origins/name-spotify.png?v=57690d67)

## 161 names, 20 of them disputed

The site has 161 entries: 69 companies, 42 open-source projects, 27 services, 15 languages, 6 products and 2 standards. Each has a one-line meaning, the origin story in English and Japanese, and at least one source. Company histories and the creators' own words come first, Wikipedia after them.

20 entries carry a Disputed badge. That means the story is contested or the well-known version is wrong, and the text says which. A few I like:

- **Apache HTTP Server**: the ASF has said the name was chosen out of respect for the Apache nations. The 1995 project docs called it "a cute name which stuck" and a pun on "A PAtCHy server". In a 2000 interview Brian Behlendorf said the name came "out of the blue" and that he heard about the patchy pun from someone else.
- **Docker**: everyone reads it as a dock worker loading containers, which fits. I couldn't find Solomon Hykes saying that anywhere, so the entry says it's unconfirmed.
- **Kikkoman**: the tortoise-shell mark is said to honour Katori Jingu shrine, but Kikkoman itself says the pattern was common from the Heian period and the true origin is unclear.

Not every good story is disputed. Linus Torvalds wanted to call his kernel Freax and thought "Linux" was too egotistical. Ari Lemmke, a volunteer admin of the FUNET FTP server at Helsinki University of Technology, didn't like Freax and put the files in a directory called `linux` without asking.

## Fifteen ways a name gets made

Every entry is tagged with one to three of 15 patterns: person, acronym, recursive acronym, myth, fiction, place, nature, borrowed word, portmanteau, pun, misspelling, number, descriptive, made up, renamed.

The biggest group surprised me: renamed. 55 of the 161 started life under a different name. Portmanteaus come next with 39, then borrowed words with 33. Recursive acronyms are the smallest club after numbers: GNU, PHP, Wine and YAML. Even Wine's is not clean; its early FAQs also read it as "WINdows Emulator", and accounts differ on which came first.

## Sixteen naming rules

The other half of the site is release codenames, the conventions that turn a product line into a series. There are 16 of them, each with the series in release order.

![Codename's Debian page: every release from buzz (1.1) to trixie (13), with sid marked as unstable and never released](./assets/codename-name-origins/rule-debian.png?v=075ee98f)

Debian names every release after a Toy Story character because Bruce Perens, Debian Project Leader at the time, also worked at Pixar. Unstable is always sid, the neighbour kid who breaks toys.

Docker's random container names are a rule too. The generator joins an adjective to the surname of a notable scientist or hacker, and the source has one hard-coded exception:

```go
if name == "boring_wozniak" /* Steve Wozniak is not boring */ {
```

The rest: Android desserts (public from Cupcake to Pie, internal only after that); macOS big cats, then California places; Ubuntu's alliterative animals; NVIDIA's scientists; Intel's North American places; Windows place names up to the Whistler Blackcomb era; the Linux kernel's `NAME` string; OpenStack; Spring Cloud's London Underground stations; Claude's model tiers; Node.js LTS elements; Linux Mint; WordPress's jazz musicians; Eclipse's release trains.

Linux Mint is my favourite of these. Every codename up to 22.3 was a feminine name, nearly always ending in "a", with the first letter working through the alphabet from Ada to Zena. Then the alphabet ran out, and from version 27 the names are masculine, starting with Adrien.

## Two JSON files and a validator

The data is `data/names.json` and `data/rules.json`, built into a static Astro site. `npm run validate` refuses an entry without an https source, with zero or more than three patterns, or with Japanese text missing from the Japanese side or leaking into the English side. A rule needs at least three examples.

```text
$ node scripts/validate.mjs
ok: 161 names, 16 rules, 163 logos
```

Sources rot, so a weekly workflow requests every source URL and opens an issue when one stops answering, instead of leaving a red run nobody looks at.

Every page has a "Report a mistake" link that opens a prefilled GitHub issue. If you have a better source for a story, or know a popular one that is wrong, please use it. The text in `data/` is CC BY 4.0, and adding a name is one JSON entry with a source; [CONTRIBUTING.md](https://github.com/kanywst/codename/blob/main/CONTRIBUTING.md) has the details.
