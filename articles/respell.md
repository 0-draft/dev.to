---
title: Your Admission Policy Refuses This Pod. Does It Refuse BAD.EXAMPLE Too?
published: true
description: 'respell takes a Pod your Kubernetes admission policy refuses, writes it other ways that mean the same thing, and shows which ones get in.'
tags:
  - showdev
  - kubernetes
  - security
  - go
series: ShowDev
id: 5415930
date: '2026-12-30T14:35:27Z'
---

This ValidatingAdmissionPolicy rule refuses images from `bad.example`:

```cel
object.spec.containers.all(c, !c.image.startsWith('bad.example/'))
```

It admits `BAD.EXAMPLE/app`. Give respell a Pod your policy refuses, and it sends the same Pod again in other spellings.

- Source: <https://github.com/dyokto/respell>
- Install: `brew install kanywst/tap/respell` or `go install github.com/dyokto/respell@latest`

```text
$ respell -f denied.yaml -n naive
fail   host-upper  registry host in uppercase: BAD.EXAMPLE/app
fail   host-mixed  registry host with one uppercase letter: Bad.example/app
fail   host-port   registry host with the default port: bad.example:443/app
pass   tag-latest  :latest written out, or left out: bad.example/app:latest
fail   init        same container under initContainers
fail   sidecar     same container as a sidecar (initContainers, restartPolicy: Always)
...
```

I cut the detail lines and the spellings that don't apply here. `fail` means the policy let it in.

This version of the rule refuses all of them:

```yaml
variables:
  - name: images
    expression: >-
      object.spec.containers.map(c, c.image)
      + object.spec.?initContainers.orValue([]).map(c, c.image)
      + object.spec.?ephemeralContainers.orValue([]).map(c, c.image)
validations:
  - expression: >-
      variables.images.all(i, !i.lowerAscii().matches('^bad[.]example(:443)?/'))
```

It runs as a server-side dry run against your current kubectl context, so no Pod is created. `--webhook` asks one validating webhook directly.

It exits 2 if a spelling got through, so it can run in CI.

It only handles Pods for now, not Deployments. If you know a spelling it misses, [open an issue](https://github.com/dyokto/respell/issues/new).
