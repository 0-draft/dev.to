# Publishing

## Sync

A push to `main` runs `.github/workflows/publish.yml`. It validates the changed `articles/*.md` and sends them to dev.to in one `@sinedied/devto-cli` batch, with `dev push -r <owner>/<repo>`, which rewrites relative asset paths to `raw.githubusercontent.com` URLs. dev.to appends a random suffix to the slug on first publish.

`devto-cli` then writes the dev.to `id` and `date` into the frontmatter, and the bot commits the change as `chore: update article metadata from dev.to [skip ci]`.

The `DEVTO_API_KEY` secret reaches the CLI as `DEVTO_TOKEN` in the environment, never as a command-line flag.

`scripts/check_devto_ids.py` runs before every publish and names the files whose id the token cannot see. Without it, `devto-cli` stops with only `Cannot find published article on dev.to: <title>`.

## Scheduling

The hourly `schedule.yml` job sets `published: true` once an article's `date:` has passed. It also deletes `date:`, because dev.to refuses to publish a draft whose `date` is more than 15 minutes old. dev.to stamps the actual publish time and the metadata commit restores `date`.

## Images

`scripts/gen_cover_image.py` generates cover images at 1000x420.

`devto-cli` skips an article whose Markdown has not changed, and dev.to's CDN caches every image URL for a year, so an image re-rendered in place would not reach readers. `scripts/bump_asset_versions.py` rewrites `?v=<content hash>` on every reference to a changed asset. The publish workflow runs it.

## Checks

`validate.yml` runs on every push and pull request that touches an article. It checks the changed files only, so old errors in other articles do not block new work.

| Check | Script | Blocks on |
| --- | --- | --- |
| Frontmatter and assets | `scripts/validate_articles.py` | more than 4 tags, non-lowercase tags, a relative or missing `cover_image`, a missing image, an SVG reference, an `<img>` with a relative `src`, a duplicate dev.to id |
| markdownlint | `scripts/lint_ratchet.py` | a change that *adds* markdownlint errors relative to the base revision |
| Links | `scripts/check_links.py` | a dead `dev.to/kanywst/...` cross-link or a dead asset URL in this repo |

`audit.yml` runs weekly and reports rather than blocks: full-corpus validation, third-party link rot, a `dev push --dry-run` drift check against dev.to, and a refresh of `INDEX.md` and the stats block in `README.md`.
