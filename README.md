# claude-config

Ethan's personal [Claude Code](https://claude.com/claude-code) configuration:
global instructions, settings, and slash-command skills for all projects.

## Contents

- **`CLAUDE.md`** — personal instructions loaded into every session
  (language conventions, commit/PR attribution, push restrictions,
  the `dev/` workplan+worklog convention).
- **`settings.json`** — model, theme, and update-channel preferences.
  Never put secrets here (see "Secrets" below).
- **`skills/`** — user-invocable skills: `dev-init`, `new-r-function`,
  `lint-changed`, `news-entry`, `worklog-entry`, `worklog-rotate`,
  `workplan-close` (backing the `dev/` convention), and
  `r-project-init` (adds R project conventions — structure, tidyverse
  style, roxygen2 — to a project's `CLAUDE.md`, and merges in
  R-specific `.gitignore`/`.gitattributes` lines; doesn't scaffold
  files itself, points to `usethis`/`devtools` for that).
- **`.githooks/pre-commit`** — blocks commits that look like they add
  a credential (see "Secrets" below).
- **`README.md`** — this file.

Only these files are tracked; `.gitignore` allowlists them
explicitly, so other local state under `~/.claude` (memory, project
history, credentials) never ends up in this repo.

## Personal information and preferences

Anyone reusing this repo should review it in full, but these are the
places they're most likely to want to make changes:

- **API endpoint** — `settings.json` sets `ANTHROPIC_BASE_URL` to
  UMass's `keymaker.genai.umass.edu` gateway, which only works with
  UMass credentials. Other users should remove that line (or point
  it at their own endpoint) to use Anthropic's default API.
- **Git preferences in `CLAUDE.md`** — in particular, Claude Code is
  told to never run `git push`, `git push --force`, or
  `gh pr merge`; it can create local commits, but publishing them is
  left to the user. That and the other conventions in `CLAUDE.md`
  reflect Ethan's own workflow preferences — other users should read
  through them and adjust to their own.

## Use

If `~/.claude` doesn't exist yet (or is empty), clone straight into
it:

```sh
git clone <repo-url> ~/.claude
```

If `~/.claude` already exists — e.g. Claude Code has already been run
there once and written machine-local state (auth credentials, caches,
`projects/`, etc.) — don't delete it and clone over it; that throws
away state this repo doesn't track. Instead, adopt the repo in place.
This fetches the real history and only touches the paths this repo
tracks, leaving everything else in `~/.claude` untouched:

```sh
cd ~/.claude
git init -b main
git remote add origin <repo-url>
git fetch origin
git checkout -f origin/main -- CLAUDE.md settings.json skills .githooks README.md .gitignore .gitattributes
git reset origin/main
git branch --set-upstream-to=origin/main main
```

Either way, once per clone, enable the pre-commit hook:

```sh
git config core.hooksPath .githooks
```

## Secrets

Never commit secrets (e.g. API tokens) to this repo — keep them in
an untracked file or your shell profile instead. The
`.githooks/pre-commit` hook (see "Use" above) does a best-effort
check for this (regex, plus a full `gitleaks` scan if that's
installed on PATH), but it's a backstop, not a guarantee.

## Ethan's machine setup

How this config is deployed across the machines I use, focused on
the API/auth piece on each:

- **All machines** — this repo is cloned to `~/.claude`;
  `ANTHROPIC_BASE_URL` comes from the tracked `settings.json`.
- **Personal Mac** — `ANTHROPIC_AUTH_TOKEN` is exported from
  `~/.zshrc` (untracked).
- **Cluster Windows machines** — the auth token is set as a personal
  environment variable through the Windows Settings GUI rather than
  in a shell profile.
- **Unity (UMass HPC)** — Linux. `ANTHROPIC_AUTH_TOKEN` is exported
  from `~/.bashrc`. Never run `claude` from a login node. Full setup
  notes (personal): `~/Documents/Umass/DataCore/unity_claude.md`
