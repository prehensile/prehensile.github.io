# CLAUDE.md

Personal site for prehensile (Henry Cooke), served by GitHub Pages at
prehensile.github.io (custom domain in `CNAME`). Branch: `master`.

It's three things in one repo:

1. **A Jekyll site** (the root), built by GitHub Pages' own classic build.
   There is no Jekyll workflow in `.github/workflows`.
2. **A CV**, written in markdown and rendered to HTML + PDF by GitHub Actions.
3. **A timeline**, a separate Eleventy (11ty) project whose output is copied
   into `timeline/` by GitHub Actions.

Generated output is committed to the repo; the Actions push commits back to
`master`. Expect "github actions generated ..." commits and pull before pushing.

## Layout

| Path | What |
|---|---|
| `index.html`, `css/` | Hand-written landing page (static HTML, not a Jekyll layout) |
| `_layouts/`, `_includes/`, `_sass/` | Jekyll templates (theme: `jekyll-theme-primer` via github-pages) |
| `_posts/` | Blog posts → `/blog/YYYY/MM/DD/...`. Optional `thumbnail:` front matter (square image path) |
| `links/index.md`, `_layouts/links.html`, `_sass/_links.scss` | Link-in-bio page at `/linkinbio/`. Article card shows the latest post, or the one pinned by `article:` (slug, URL or filename) |
| `talks/` | Talk pages, markdown with `layout: page` and explicit `permalink` |
| `clock/`, `assets/` | Static bits |
| `_cv/` | CV **source and build**: `src/cv.md`, `src/style.css`, mdpdf scripts |
| `cv/` | CV **output** (`cv.html`, `cv.pdf`, generated) + `index.html` / `cv-viewer.js` viewer (hand-written) |
| `_timeline/` | Timeline **source**: an 11ty project with its own `CLAUDE.md`; read that for details |
| `timeline/` | Timeline **output** (generated; don't hand-edit) |
| `_timeline/notes/` | Timeline working notes (e.g. `categories.txt`). Not read by any build |
| `_notes/` | Working notes, dated `YYYY-MM-DD-*.md`. Not published (underscore dir) |

Jekyll ignores `_`-prefixed dirs, so `_cv/` and `_timeline/` (including their
`node_modules`) never get published.

## Builds

### Jekyll (local preview)
Needs **Ruby 3.3**, not Homebrew's default Ruby 4.0. `github-pages` > 223
won't resolve on Ruby 4, and 223 is broken on modern Ruby. Set up via direnv:
`.envrc` (`dotenv`) loads `.env`, which puts `/opt/homebrew/opt/ruby@3.3/bin`
on PATH and sets `LANG=en_GB.UTF-8` (Sass fails without a UTF-8 locale).
Both files are gitignored. Gems install to `vendor/bundle` (`.bundle/config`).

```sh
bundle install
bundle exec jekyll serve   # :4000
bundle exec jekyll build   # → _site/
```

If commands run outside a direnv-loaded shell (e.g. Claude's Bash tool), do
`eval "$(direnv export bash)"` first, or set PATH/LANG by hand.
Full background: `_notes/2026-12-10-local-jekyll-builds.md`.

### `_config.yml` gotchas
- Setting `exclude` **replaces** Jekyll's defaults, so `vendor`, `Gemfile`,
  `Gemfile.lock` must stay listed or local builds break.
- Quote globs: `- "*.sh"`. A bare `*` is a YAML alias.
- `github_username: prehnsile` looks like a typo; left as-is so far.

### CV (`_cv/`)
`npm run build` → `build-common.sh` → `mdpdf src/cv.md` → writes
`../cv/cv.pdf` and moves the intermediate HTML to `../cv/cv.html`.
`postinstall` runs `patch-mdpdf.mjs` (patches mdpdf). Dev: `build-dev.sh [-w]`.
CI (`generate-pdf.yaml`, every push): `build-ci.sh` rebuilds only if
`cv.md`'s last commit is newer than `cv.pdf`'s, then commits and pushes.
The `Dockerfile` in `_cv/` is an alternative build environment.

### Timeline (`_timeline/`)
`npm run build` (11ty) → `_timeline/_site/`, copied to `../timeline/`.
Content is `_timeline/content/YYYY/*.md` + images; categories are listed in
`_timeline/notes/categories.txt`. CI (`generate-timeline.yaml`, on pushes
touching `_timeline/**`) rebuilds if content commits are newer than
`timeline/index.html`, then commits and pushes.
Note: `_timeline/CLAUDE.md`'s "Deployment" section (subtree push to
`gh-pages`) is stale; deployment is the copy into `timeline/` described here.

## Working conventions
- Edit sources (`_cv/src`, `_timeline/content`), not generated output
  (`cv/cv.*`, `timeline/`), unless deliberately regenerating locally.
- Both CI jobs push to `master` and may race; their scripts `pull --rebase`.
