# 2026-12-10: getting local Jekyll builds working

Local `bundle exec jekyll build` / `serve` was failing. It now works.

## What was wrong

1. **Ruby too new (root cause).** Homebrew's default Ruby is 4.0. Every
   `github-pages` release after 223 depends (via `commonmarker 0.2x`) on
   Ruby < 4.0, so Bundler silently resolved to `github-pages 223`, which pins
   Jekyll 3.9.0 + Liquid 4.0.3. Those don't run on modern Ruby:
   - `cannot load such file -- bigdecimal` (no longer a default gem since Ruby 3.4)
   - then `undefined method 'tainted?'` (Liquid 4.0.3 calls a method removed in
     Ruby 3.2; github-pages 223 pins Liquid so it can't be upgraded)

   Adding gems to the Gemfile can't fix this; the Ruby version has to change.

2. **`_config.yml`: `- *.sh` is invalid YAML.** A leading `*` is a YAML alias,
   so the glob needs quoting: `- "*.sh"`. (This would also have broken the
   real GitHub Pages build if committed unquoted.)

3. **Custom `exclude` replaces Jekyll's default excludes.** So `vendor/`
   (where Bundler installs gems locally) was being processed as site content.
   Added `vendor`, `Gemfile`, `Gemfile.lock` to the list.

4. **No UTF-8 locale.** Nothing in the shell config sets `LANG`, and Sass then
   reads files as US-ASCII and chokes on a non-ASCII character in the
   `jekyll-theme-primer` stylesheet.

## What I changed

On the machine:
- `brew install ruby@3.3` (keg-only, so it sits alongside Ruby 4 and doesn't
  replace it). 3.3 matches what GitHub Pages builds with.

In the repo (local only, gitignored):
- `.env`: `PATH` puts `/opt/homebrew/opt/ruby@3.3/bin` first; sets
  `LANG=en_GB.UTF-8`. (Previously pointed at the Ruby 4 paths.)
- `.envrc`: new, contains just `dotenv`. direnv only reads `.envrc` by
  default, so it hadn't actually been loading `.env`. `direnv allow`ed.

In the repo (tracked):
- `_config.yml`: quoted `"*.sh"`; added `vendor`, `Gemfile`, `Gemfile.lock`
  to `exclude`.
- `.gitignore`: added `.envrc` (alongside `.env`, `.bundle`, `vendor`).
- `Gemfile`: unchanged (`github-pages`, `webrick` for `serve`, `csv`).
- Deleted and regenerated `Gemfile.lock` and `vendor/bundle` (both had been
  built for Ruby 4). Now on `github-pages 233` / Jekyll 3.10.0 / Liquid 4.0.4.

## How to use

Open a fresh shell in the repo (so direnv loads), then:

```sh
bundle install            # first time / after Gemfile changes
bundle exec jekyll serve  # http://localhost:4000
```

If it breaks again, check `ruby -v` in the repo says 3.3.x first.
