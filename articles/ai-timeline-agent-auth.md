---
title: 'Which AI Clients Can Sign In to an MCP Server, and Since When'
published: false
description: 'A table of 11 AI clients against 7 MCP and OAuth features (remote servers, OAuth, DCR, protected resource metadata, CIMD, elicitation). 65 of the 77 cells have a dated source and a quoted phrase; the other 12 are left blank on purpose.'
tags:
  - showdev
  - mcp
  - oauth
  - ai
series: ShowDev
cover_image: 'https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/ai-timeline-agent-auth/cover.png?v=1d7ed3b6'
date: '2026-12-16T14:00:00Z'
id: 5262735
---

If you run a remote MCP server behind OAuth, you need to know which clients can actually sign in to it. Does Cursor do Dynamic Client Registration? Does Codex CLI read protected resource metadata? Has anyone besides VS Code shipped Client ID Metadata Documents?

I couldn't find one place that answered this with dates and sources, so I built a table.

- Site: <https://0-draft.github.io/ai-timeline/matrix/> (Japanese: <https://0-draft.github.io/ai-timeline/ja/matrix/>)
- Source: <https://github.com/0-draft/ai-timeline>

![The client support table in December 2026: 11 clients down the side, 7 features across the top, each cell showing the month support appeared](https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/ai-timeline-agent-auth/matrix-dec-2026.png?v=3bdb086d)

## The table

11 clients down the side: Claude Desktop, claude.ai, Claude Code, ChatGPT, Codex CLI, Cursor, VS Code with Copilot, Windsurf, Gemini CLI, Zed and Goose.

7 features across the top:

- local MCP servers over stdio
- remote MCP servers
- OAuth sign-in for remote servers
- Dynamic Client Registration (RFC 7591)
- Protected Resource Metadata discovery (RFC 9728)
- Client ID Metadata Documents (CIMD)
- elicitation

Each filled cell has a date, the page it came from, and a phrase copied from that page. Each cell links to its source, and hovering shows the quote. For VS Code's CIMD cell it is "Authentication support for remote MCPs now supports the Client ID Metadata Document (CIMD) authentication flow", dated 2025-11-12.

65 of the 77 cells are filled. As of December 2026, all 11 clients do remote servers and OAuth, 10 do DCR, 9 do protected resource metadata, 8 do CIMD and 7 do elicitation. Four clients have all seven: Claude Desktop, Claude Code, Codex CLI and VS Code. Windsurf has three.

## Drag the date back

There is a slider over the table. Move it to July 2025 and only 32 of the 65 are there yet.

![The same table set to July 2025: 32 of 65 cells filled, the rest hatched as not yet supported](https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/ai-timeline-agent-auth/matrix-jul-2025.png?v=adc47861)

CIMD is the clearest case. VS Code had it in November 2025. Claude Code followed in March 2026 (v2.1.81), Zed and Goose in April, Codex CLI in August. Anthropic's web and desktop apps and ChatGPT document it now, but I have no first-ship date for them.

## A blank cell is not a "no"

A blank cell means I found no primary source, not that the client lacks the feature.

Take Cursor's remote server cell. Forum posts suggest SSE servers worked from version 0.45 in January 2025, but no changelog line says so. The cell shows "by Dec 2026": the docs confirm support on the day I fetched them, and the real date may be earlier. 15 of the 65 cells are dated that way and drawn in a lighter color.

Some evidence also got turned down. Windsurf's v1.11.0 notes mention Streamable HTTP and MCP authentication, but the entry sits under "JetBrains Improvements", so the editor's OAuth cell uses v1.12.28 instead.

## The weekly record behind it

The table is one page of a bigger record: 325 dated entries in four tracks (121 products, 81 security, 69 agent auth, 54 usage), each with a source and a quoted phrase. There is a page per week and a page per entry.

The agent-auth track has the context around the table. The 2026-W49 week, for example, has GitHub Copilot server-to-server authentication going GA with short-lived GitHub App installation tokens, AWS IAM previewing a SPIFFE-based identity per agent, and the OpenID FAPI working group telling Australia's CDR it should be "the safe route for AI agents acting for consumers". W50 has Cursor running shared cloud agents under team service accounts while using the auth of whoever is steering them.

## Checking the quotes

Every Monday a job reads 27 sources (release feeds of the MCP spec and the clients, vendor and security blogs, the IETF datatracker, NVD) and a model sorts what it finds into draft entries. A script drops any draft whose quote is not on the source page, the rest becomes a pull request, and I read the sources before merging.

Every Sunday another job fetches every page again and checks each quote. The last run checked 444 quotes on 375 pages and found one gone: NIST had rewritten its AI RMF page when it published the SI RMF 2.0 draft on 9 December. I replaced the quote and added the draft as its own entry.

## How it's built

Astro, static, on GitHub Pages, in English and Japanese. The data is plain YAML in the repo, one file per track plus one for the table. It is also served as `/data/events.json`, `/data/events.csv` and an Atom feed per language.

If a cell is wrong or you have an earlier primary source for one, open an issue with the link.
