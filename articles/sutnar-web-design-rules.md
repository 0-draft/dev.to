---
title: I Looked Up Where Six Web Design Rules Come From
published: true
description: 'Miller''s 7±2, the 400 ms Doherty threshold, three clicks and three more, next to what their sources say.'
tags:
  - showdev
  - webdev
  - design
  - ai
series: ShowDev
cover_image: 'https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/sutnar-web-design-rules/cover.png?v=dee4ee6f'
id: 5371072
date: '2026-12-25T19:57:59Z'
---

I've been collecting web design notes, each with a link and a quote from the source. Some of the best-known rules didn't match theirs.

| The rule | The source |
| --- | --- |
| Menus need 7±2 items | Miller's paper is about memory, not menus. He suspected the recurring seven was "[only a pernicious, Pythagorean coincidence](https://psychclassics.yorku.ca/Miller/)" |
| Respond within 400 ms (Doherty) | The 1982 IBM report says "[below one second](https://jlelliotton.blogspot.com/p/the-economic-value-of-rapid-response.html)". I couldn't find a 400 ms threshold in it |
| Everything within three clicks | 44 users, 620 tasks: [no more likely to quit after 3 clicks than after 12](https://articles.centercentre.com/three_click_rule/) |
| Lay the page out in an F | From the people who found the pattern: "[negative for users and businesses](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/)" |
| 45 to 75 characters per line | In [a 2005 screen test](https://researchinuserexperience.wordpress.com/2005/07/), 95 was the fastest |
| The golden ratio looks better | A [1995 review](https://www.yorku.ca/christo/papers/Green.golden.Perception-1995.pdf): if the effects are real, "they are fragile as well" |

The notes are on a site called sutnar.

- Site: <https://kanywst.github.io/sutnar/> (Japanese: <https://kanywst.github.io/sutnar/ja/>)
- Source: <https://github.com/kanywst/sutnar>

The first page is one inbox in 22 styles from 1993 to 2026. The HTML stays the same and only the CSS changes.

![An inbox in the glossy style of 2006, above a row of years from 1993 to 2026](./assets/sutnar-web-design-rules/history.png?v=f3606b2f)

There's also a picker for current looks and layouts. It gives you a brief to paste into a coding agent.

![The picker: a sample order app on the left, tiles for 22 looks on the right](./assets/sutnar-web-design-rules/picker.png?v=13145448)

Or install the notes as a skill:

```sh
npx skills add kanywst/sutnar
```

If I misread a source, [open an issue](https://github.com/kanywst/sutnar/issues/new).
