---
title: 'How True Are Business Laws? 79 of Them, Graded Against the Evidence'
published: false
description: 'Business Laws is a catalogue of the sayings and findings people quote at work, from the jam study to the 7-38-55 rule. Each one gets an evidence grade and a verdict on whether the popular version survives, with the sources and the date they were checked.'
tags:
  - showdev
  - business
  - psychology
  - opensource
series: ShowDev
cover_image: 'https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/business-laws-how-true/cover.png?v=cd0a0cca'
id: 5340914
---

Sell shovels in a gold rush. The 2-6-2 rule. Cross the chasm. Business writing is full of laws like these, and they get quoted the same way whether they come from a replicated experiment or from nowhere at all.

I wanted to know which was which, so I made a catalogue. Each law sits beside where it came from, why it would happen, where it breaks and how good the evidence is. Every claim has a source with the date it was checked.

- Site: <https://kanywst.github.io/business-laws/> (Japanese at `/ja/`)
- Source: <https://github.com/kanywst/business-laws>

## Two grades

Each law is graded on two separate questions.

**Evidence** is how much support exists at all:

- **Strong**: replicated experiments or field studies, ideally a meta-analysis, and the effect survives large preregistered replications.
- **Moderate**: real empirical support, but contested size, mixed replications, or support only in some settings.
- **Weak**: case studies, anecdotes, a single small study, or studies that failed to replicate.
- **None found**: no empirical test I could find. Not the same as false.

**How true?** is whether the claim as people repeat it survives that evidence: Holds up, Partly true, Overstated, Mostly myth, or Untested.

The two don't always match. The mere exposure effect has strong evidence but is only partly true, because liking turns down after many exposures.

Of the 79 laws, 6 hold up, 45 are partly true, 26 are overstated, 1 is mostly myth and 1 is untested. Here are four of them.

## Holds up: the planning fallacy

"It always takes longer and costs more than planned." Evidence: Moderate. Verdict: Holds up.

Daniel Kahneman and Amos Tversky named it in a June 1977 technical report: "Scientists and writers, for example, are notoriously prone to underestimate the time required to complete a project, even when they have considerable experience of past failures to live up to planned schedules."

The numbers behind it:

- In Buehler, Griffin and Ross (1994), students predicted a thesis would take 33.9 days on average. It took 55.5.
- Bent Flyvbjerg reports that nine out of ten megaprojects have cost overruns: the Channel Tunnel by 80%, Boston's Big Dig by 220% in real terms.

It is graded Moderate rather than Strong because there is no large preregistered replication or meta-analysis among the sources, and the cause is argued over. Love and Ahiaga-Dagbui (2018) call splitting cost underestimation into "error or lie" a false dichotomy; Flyvbjerg and coauthors reply that the critics rely on non-valid data and stand by 86% of large transport projects overrunning. The underestimate is clear. How much is optimism, deliberate lowballing or scope change is not.

It also applies to your own plans only. In Buehler's studies, observers overestimated how long other people would take.

The first thing the site suggests is to start from how long similar finished projects took. On real project data, reference class forecasting beat Monte Carlo and earned-value methods for both cost and time (Batselier and Vanhoucke, 2016).

## Overstated: choice overload

"Offer too many options and people buy nothing." Evidence: Weak. Verdict: Overstated.

This is the jam study. In 2000 Sheena Iyengar and Mark Lepper set up a tasting booth at Draeger's Supermarket in Menlo Park with either 24 or 6 jams. The 24-jam display drew more people (60% of 242 passers-by stopped, against 40% of 260). But only 3% (4 people) of those who stopped there later bought a jar, against nearly 30% (31 people) at the 6-jam display.

The experiment is real. The general rule people took from it is not:

- Scheibehenne, Greifeneder and Todd (2010) pooled 63 conditions from 50 experiments (N = 5,036) and found a mean effect of "virtually zero", with large variation between studies.
- Chernev, Böckenholt and Goodman (2015, 99 observations, N = 7,202) did find a significant effect once four conditions are taken into account: a complex choice set, a difficult decision task, uncertain preferences, and a goal of spending as little effort as possible.

The site's "where it breaks" section has a small example that I keep thinking about. Two displays are seen by 100 shoppers each. One attracts 60 people and sells to six. The other attracts 20 and sells to four. Conversion among those who stopped doubles from 10% to 20%, while total purchases fall. If you only look at conversion, the smaller range wins.

So "cut your range and sales will rise" is not a safe general rule. Where overload does show up, grouping options helps: the mere presence of categories raised the satisfaction of choosers unfamiliar with the domain (Mogilner, Rudnick and Iyengar, 2008).

## Partly true: sell shovels in a gold rush

"In a gold rush, sell shovels." Evidence: Weak. Verdict: Partly true.

The saying has no known author. Quote Investigator traced stories of men selling picks and shovels to miners back to 1876 and 1881, and the full adage to a UPI item of 19 August 1981. Nothing links it to Mark Twain.

The best test I found is Clay and Jones (2008), who used the 1850 and 1852 censuses. Economic outcomes "were generally small or even zero for miners but were positive and large for nonminers". That supports the saying for the California gold rush, although "nonminers" covers far more than tool sellers.

For modern booms there are only cases, picked on both sides. Nvidia's fiscal-2026 revenue was $215.9 billion, up 65%. Cisco, a main supplier to the dot-com build-out, reported an excess inventory charge of $2.2 billion and a net loss of $2.69 billion for its third quarter of fiscal 2001. I found no systematic study of whether suppliers out-earn entrants across booms. Weak, because the strategy rests on selected cases; Partly true, because the historical core holds.

## Mostly myth: the 7-38-55 rule

"Only 7% of communication is words; 38% is tone of voice and 55% is body language." Evidence: Weak. Verdict: Mostly myth. It is the only law on the site with that verdict.

The numbers come from two 1967 studies by Albert Mehrabian, one with Morton Wiener and one with Susan Ferris. Both looked at inconsistent messages, where a word's meaning and the way it was delivered disagreed, and only about liking. Mehrabian's own website states the result as "Total Liking = 7% Verbal Liking + 38% Vocal Liking + 55% Facial Liking", and says that unless a communicator is talking about their feelings or attitudes, "these equations are not applicable".

David Lapakko (2007) describes the two studies as having serious methodological limitations, and found the formula "widely disseminated across the Internet" with "little or no understanding of the research that generated these numbers". I could not open the 1967 papers or their abstracts, and the page says so; the formula and its limits come from Mehrabian's website.

Later work points the other way. When people tried to infer what someone was actually thinking, the words contributed most to accuracy and visual cues the least (Hall and Schmid Mast, 2007; Gesn and Ickes, 1999). Across five experiments with 1,772 people, listening without video gave more accurate reads of others' emotions than video alone or video with sound (Kraus, 2017).

The narrow finding is real: when tone and face contradict a word about liking, people tend to believe the tone and face. The version on slides, that most of any message is nonverbal, is the part that fails.

## How it's put together

Each law is a Markdown file in English and one in Japanese. The frontmatter holds the grades, the attribution, the one-line holds and fails, and the sources, each with its URL and the date it was accessed. The body has the same six sections in both languages: what to do, origin, mechanism, in practice, where it breaks, evidence. Claims in the body cite those sources inline by id.

`npm run validate` checks the schema, that the English and Japanese files match, that every citation points at a real source, and that no law overlaps with [Hammurabi](https://github.com/kanywst/hammurabi), the sister catalogue of engineering laws. Conway, Goodhart, Parkinson and Pareto live there and are not repeated here. A weekly workflow requests every source URL so dead links show up.

I also kept a list of 52 candidates I turned down and why, most of them because Hammurabi already has them. Text and data are CC BY-SA 4.0. If a source has moved, or a study on the site has since failed to replicate, an issue or pull request is very welcome.
