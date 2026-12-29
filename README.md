<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0-draft/.github/main/images/marks/dev.to-dark.png"><img alt="" src="https://raw.githubusercontent.com/0-draft/.github/main/images/marks/dev.to-light.png" width="96"></picture>

# dev.to articles

Markdown source of the articles at [dev.to/kanywst](https://dev.to/kanywst). A push to `main` publishes them.

<!-- stats:start -->

**166** articles (12 unpublished) · **154** live on dev.to · **171** reactions · **35** comments

Most reacted: [RFC 8693 Deep Dive: Token Exchange](https://dev.to/kanywst/rfc-8693-deep-dive-token-exchange-310i) (13 reactions)

<!-- stats:end -->

[Full article index](./INDEX.md)

## Writing an article

```bash
cp templates/article-template.md articles/<slug>.md
```

The slug becomes part of the dev.to URL. Images go under `articles/assets/<slug>/` with relative paths. `articles/DRAFT/` and `articles/JA/` are gitignored and never published.

Set `published: true` in the frontmatter to publish on the next push. To schedule an article, leave `published: false` and set a future `date:` in UTC; an hourly job publishes it.

After publishing, a bot commits the dev.to `id` and `date` back into the frontmatter. Pull before the next edit.

[docs/publishing.md](docs/publishing.md) covers how the sync, scheduling, image caching and CI checks work.

## Setup

The workflows need a repo secret `DEVTO_API_KEY`, generated in the dev.to account settings.

```bash
make setup      # .venv + pinned dependencies
make check      # validate + lint + links, whole repo
make lint-changed validate-changed   # exactly what CI gates on
make links-external                  # slow: reports third-party link rot
make index                           # regenerate INDEX.md and README stats
make diagrams                        # re-render every D2 source to PNG
make bump-assets                     # cache-bust image refs whose asset changed
make schedule-dry                    # what the scheduler would publish, writes nothing
```

## Reusing this repository

Delete the `id:` and `date:` lines from any article you keep. Those ids belong to this account, and `devto-cli` aborts the whole batch when it meets an id your token cannot see.

If your articles already exist on dev.to but the local copies have no `id`, run the publish workflow by hand with the `reconcile` input enabled. It matches articles by title and adopts their ids instead of creating duplicates.

## License

Tooling (`scripts/`, `.github/`, `Makefile`, `templates/`) is [MIT](./LICENSE). Article content under `articles/`, including diagrams and images, is [CC BY 4.0](./articles/LICENSE).

Publishing uses [`@sinedied/devto-cli`](https://github.com/sinedied/devto-cli).
