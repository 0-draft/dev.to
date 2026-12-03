---
title: 'Introducing Dyokto: nine authorization projects in one org, and what the move broke'
published: true
description: I moved nine authentication and authorization projects from my personal account into a new GitHub org. The redirect covers less than you would think.
tags:
  - opensource
  - security
  - authorization
  - github
series: ShowDev
cover_image: 'https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/introducing-dyokto/cover.png?v=237e6ce0'
id: 5175412
date: '2026-12-03T11:37:39Z'
---

Since 2025 everything I wrote about authentication and authorization went under my personal account, next to my dotfiles and a movie watchlist. If you landed on [y509](https://github.com/dyokto/y509) from awesome-go, nothing told you that the same person also maintained an AuthZEN plugin for OPA, a WIMSE reference implementation and a proxy-wasm policy engine, or which of those were meant to be deployed and which were experiments.

So this week they moved into one org: [github.com/dyokto](https://github.com/dyokto). The name is Greek for two-eight.

## What goes in

Dyokto takes software that sits at a boundary and decides what crosses it: workload identity, delegation, authorization, edge enforcement. Nine projects today:

| Project | What it does | Status |
| --- | --- | --- |
| [visado](https://github.com/dyokto/visado) | Checks every request behind Envoy: workload credential, delegation chain, policy decision. Rust. | v0.4, pre-alpha |
| [zopa](https://github.com/dyokto/zopa) | A policy engine that runs inside the proxy as WebAssembly (77 KB in the v0.8.0 release, 61 KB in v0.2.0). Zig. | v0.8, alpha |
| [opa-authzen-plugin](https://github.com/dyokto/opa-authzen-plugin) | OPA answering the OpenID AuthZEN Authorization API. | v0.12 |
| [omega](https://github.com/dyokto/omega) | SPIFFE workload identity and an AuthZEN PDP in one binary. | v0.15 |
| [wimsey](https://github.com/dyokto/wimsey) | Reference implementation of the IETF WIMSE drafts. Rust. | v0.10 |
| [mcp-opa-authz](https://github.com/dyokto/mcp-opa-authz) | MCP server that gives agents authorization answers from Rego or any AuthZEN PDP. | v0.7 |
| [whosent](https://github.com/dyokto/whosent) | Reads a delegation chain and shows who is at the root. | v0.6 |
| [y509](https://github.com/dyokto/y509) | X.509 chain inspector that catches what browsers forgive. | v1.17 |
| [spiffe-compliance-checker](https://github.com/dyokto/spiffe-compliance-checker) | Checks SPIFFE artifacts against every MUST in the spec. | v0.8 |

The rule for what lives where is written down as [RFD 0002](https://github.com/dyokto/.github/blob/main/rfd/0002-where-repositories-live.md). The short version: Dyokto takes software a stranger would put in front of their own system, not writing about software. Explainer sites stay in [0-draft](https://github.com/0-draft). Security tools that are not about auth (a leak finder, a pre-install audit) stay personal. To get in, a repository needs Apache-2.0, a passing CI, at least one signed release and a Scorecard run. One project, mcp-opa-authz, was relicensed from MIT before it moved.

One project did not move: mandatum, an archived delegation format. No other implementation issued it, and the AuthZEN working group [decided](https://github.com/openid/authzen/issues/612) that its MCP profile will not define a trust-anchored `context.agent` field, because the validated OAuth token already carries the acting party. visado verifies delegation from the token. [RFD 0001](https://github.com/dyokto/.github/blob/main/rfd/0001-scope.md) has the reasoning.

## What the transfer broke

GitHub's transfer redirect covers the web UI, `git clone`, the API and release downloads. `https://github.com/kanywst/y509` answers `301` to `dyokto/y509`. That is most of it. These are the things it does not cover.

**The org's Actions policy.** I set the new org to require actions pinned to a full commit SHA. omega's CI went straight to `startup_failure` on the first push after the move, because 60 `uses:` lines were on tags. The fix was mechanical, but nothing warns you before the transfer.

**GitHub Pages project sites.** `kanywst.github.io/visado` does not follow the repository. It just 404s. I put small forwarding pages at the old paths in my user site, and for omega, whose Helm chart index lived on Pages, a sync job that copies `index.yaml` over so `helm repo update` keeps working.

**Container images.** ghcr packages stay with the old owner. New releases push to `ghcr.io/dyokto/<name>`, and the old images stay where they are, so every README now says which tags live where.

**Go module paths.** The proxy already serves the code under the new path, but the `go.mod` inside still declares the old one:

```text
$ go install github.com/dyokto/y509/cmd/y509@v1.17.0
go: github.com/dyokto/y509/cmd/y509@v1.17.0: version constraints conflict:
	github.com/dyokto/y509@v1.17.0: parsing go.mod:
	module declares its path as: github.com/kanywst/y509
	        but was required as: github.com/dyokto/y509
```

The old path keeps working until a release changes `go.mod`. After that, anyone running `go install github.com/kanywst/y509/...@latest` gets the same error in reverse. So the order for each Go project is: a patch release on the old path that adds `// Deprecated: moved to github.com/dyokto/<name>`, then the first release on the new path. Packagers who build with `-X github.com/kanywst/...` for the version string need a heads-up too, or their binary reports `dev`.

**Signing identities.** cosign keyless certificates name the workflow by repository path. Releases from now on are signed as `https://github.com/dyokto/<name>/.github/workflows/...`, so `cosign verify` examples show both identities, one for old releases and one for new.

**Names other systems hand out.** The MCP Registry name `io.github.kanywst/mcp-opa-authz` carries the old owner. It needs a new name and a deprecation notice on the old one. crates.io shows the old repository URL until the next publish.

**Links in other people's repositories.** awesome lists, an OPA ecosystem page, Nix and FreeBSD packages, and two IETF drafts whose Implementation Status sections list wimsey. All of them still work through the redirect. The ones that build from the module path get fixed together with the release that changes it. The rest are small PRs.

**One rule to keep the redirects alive.** If you ever create a new repository with an old name under the old owner, every redirect for it stops. I wrote that down where I will see it.

## The officer

The mark is an unimpressed officer with a 28 stamp on his cheek. His line is "says who?", which is the question every project in the org asks of a request.

He has a face for the answers:

| | | | | | |
| --- | --- | --- | --- | --- | --- |
| ![says who?](https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/introducing-dyokto/says-who.png?v=75a9c16b) | ![401](https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/introducing-dyokto/who-are-you.png?v=65c2ff67) | ![403](https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/introducing-dyokto/denied.png?v=f5532874) | ![fine](https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/introducing-dyokto/allowed.png?v=74e2454c) | ![expired](https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/introducing-dyokto/expired.png?v=58303bdd) | ![forged](https://raw.githubusercontent.com/0-draft/dev.to/refs/heads/main/articles/assets/introducing-dyokto/forged.png?v=0938a639) |
| says who? | 401 | 403 | fine. | expired | forged |

The [homepage](https://dyokto.github.io) lets you send him a request and see which face you get.

## What is next

The projects were written separately. The next piece is one `docker compose up` where omega issues the workload identity, visado checks it and the delegation chain at Envoy, omega's AuthZEN PDP decides, and zopa enforces a finer rule inside the proxy, with a request that gets a 401, one that gets a 403 and one that gets through.

It is one maintainer for now. If you run any of these, or you are looking at AuthZEN, WIMSE or SPIFFE for your own system, try one and open an issue where it breaks. If you want to write code, the issues labelled [`good first issue`](https://github.com/search?q=org%3Adyokto+label%3A%22good+first+issue%22+state%3Aopen&type=issues) are small and say what done looks like. Questions go to [Discussions](https://github.com/dyokto/.github/discussions).

- Org: <https://github.com/dyokto>
- Homepage: <https://dyokto.github.io>
- How to contribute: [CONTRIBUTING.md](https://github.com/dyokto/.github/blob/main/CONTRIBUTING.md)
