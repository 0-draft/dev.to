---
title: I Sent My Admission Policy the Same Pod Seven Ways
published: true
description: 'A CLI that takes a Pod your Kubernetes admission policy refuses and sends it again, written other ways.'
tags:
  - showdev
  - kubernetes
  - security
  - go
series: ShowDev
id: 5415930
date: '2026-12-30T14:35:27Z'
---

I made a CLI that takes a Pod your Kubernetes admission policy refuses and sends it again, written other ways.

- Source: <https://github.com/dyokto/respell>
- Install: `brew install kanywst/tap/respell`

I tried it on this rule:

```cel
object.spec.containers.all(c, !c.image.startsWith('bad.example/'))
```

| Sent as | Result |
| --- | --- |
| `bad.example/app` | refused |
| `BAD.EXAMPLE/app` | admitted |
| `Bad.example/app` | admitted |
| `bad.example:443/app` | admitted |
| `bad.example/app:latest` | refused |
| init container | admitted |
| sidecar | admitted |

The `careful` rule in [policies.yaml](https://github.com/dyokto/respell/blob/main/e2e/policies.yaml) refuses all of them.

Pods only for now. If you know a spelling it misses, [open an issue](https://github.com/dyokto/respell/issues/new).
