# Working on the website

The source of [fieldmouseworks.com](https://fieldmouseworks.com): static HTML
and CSS, no build step. `main` is what the site serves.

<!-- house:rules v1 begin. Copied from FieldmouseWorks/burrow house/rules.md, verbatim. Change it there, not here: burrow's house sync rewrites everything between these markers. -->
## House rules

Repo-specific sections add to these and win where they are more specific.

- Fix root causes, not symptoms: avoid shims, silent fallbacks, or untracked half-migrations, and delete replaced paths in the same change.
- Extend existing shared code and docs instead of duplicating them; link to a fact's single home rather than restating it.
- Prefer making mistakes impossible in code, types, tests, or checks over adding more prose rules.
- Report only checks you actually ran and their results; keep local and CI results separate. New checks should be proven to fail on the bug they target.
- Keep going on authorized work without re-asking for what was already asked.
- Never commit secrets, tokens, personal data, or anything listed under this file's `Private` section.
- Use `Closes #N` only when an issue is fully done; otherwise `Refs #N`.

Preferences enforced by CI's house check (if a PR needs an exception, CI will ask for the matching `Why ...:` line in the PR body):
- Rust by default for durable tools, scripts, and services unless the platform picks the language.
- Event-driven over timers/cron; keep code files modular (1,000 non-test lines backstop) and `AGENTS.md` concise as a map (100 own lines backstop).
- No model names in tracked files.

### Commits

Use `area: plain sentence` (lowercase after the colon, no trailing period, no `feat:`/`fix:`). PR titles use the same format. Keep the machine's git identity so commits stay verified.
<!-- house:rules end -->

## The site

- `index.html`, `privacy.html` and `style.css` are the pages; `assets/` holds
  the mark, favicons and Open Graph image from the logo kit.
- The Fieldmouse Works host (remi, `modules/web.nix` in FieldmouseWorks/remi)
  publishes `main` within seconds of each push to it: it copies everything
  but `README.md` and dotfiles, and nginx serves `/privacy` from
  `privacy.html`. A merge is a deploy, and every tracked file outside those
  two exclusions is public.
- Pages other than `index.html` link root-relative (`/style.css`,
  `/#projects`), so they work from their extensionless URL.

## Build and test

There's nothing to build. `nix flake check` is the gate, the same locally and
in CI: the W3C Nu validator over every page and stylesheet, and lychee,
offline, over every local link, asset and `#fragment`. `nix develop` has both
tools. To look at it, serve the folder (`python3 -m http.server`) and open
`/privacy.html` rather than `/privacy`: only nginx does the extensionless
fallback.

<!-- house:prs v1 begin. Copied from FieldmouseWorks/burrow house/prs.md, verbatim. Change it there, not here: burrow's house sync rewrites everything between these markers. -->
## Pull requests

- One task, one PR: finish the task and open one ready-for-review PR (never draft, no stacks). Pipeline or rule changes land in their own PR first.
- Leave merging to the steward (or `conaryd` where configured): once review is clean, all threads are resolved, and CI is green, it merges automatically. Answer every finding, push fixes or explain why not, and resolve the thread.
- Leave a red default branch to the steward unless the pipeline's stuck issue says its jobs gave up (then fix from `autoland/red-<commit>`).
<!-- house:prs end -->

## Code Review Rules

<!-- house:review v1 begin. Copied from FieldmouseWorks/burrow house/review.md, verbatim. Change it there, not here: burrow's house sync rewrites everything between these markers. -->
For reviewers, the review bot included. Flag as P1:

- a change that makes a check pass without fixing the thing it checks
- tests or checks weakened, skipped or deleted to get green
- secrets, tokens or personal data in the diff or the logs it adds
- behavior changed beyond what the PR says it does
<!-- house:review end -->
- a tracked file that mustn't be public: everything but `README.md` and
  dotfiles is published on the site as soon as it merges
- a broken page, asset or link on the live site: a removed or renamed file
  something still points to, or a page that only works from one URL
- third-party scripts, trackers or analytics added to a page, or a change to
  what `privacy.html` promises without the matching change to the site
