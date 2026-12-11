---
name: ship
description:
  Ships a COMP4020/COMP8020 deliverable — scans for secrets, flips the repo
  public, enables GitHub Actions, gets the site deployed and checks the live
  URL serves. Student-invoked only (/comp4020:ship). Not for checking whether
  the work is ready; that's preflight.
disable-model-invocation: true
allowed-tools: Bash, Read, WebFetch, Glob, Grep
model: sonnet
effort: medium
---

# COMP4020 ship

The flip is the one irreversible thing in this course. Once the repo is public,
its whole commit history has been served to the world, and a later force-push
does not unring that. Check first, scan second, flip last, and stop at the first
sign of trouble.

Repos start private with GitHub Actions disabled (the organisation's Actions
minutes for private repos are limited), so shipping is two switches: public and
Actions on.

## 1. Confirm what you're shipping

Default to the git repo in the current directory and confirm it
(`gh repo view --json nameWithOwner,visibility,isArchived`). It must be in the
`comp4020-agentic-coding-studio` org; a repo under a personal account is not the
one your tutor marks.

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/next-deadline.sh"
```

The `next` row carries the deliverable and its cutoff, already resolved against
the student's group. Say the cutoff out loud before anything becomes public.
Shipping after it is allowed; the sweep that records the shipped mark runs
shortly after the cutoff, and `/topics/assessment/` on the course site has the
rules.

The deployed site lives at the derived URL, with `<repo>` in lowercase:

- GitHub Pages: `https://comp4020-agentic-coding-studio.github.io/<repo>/`
- Fly: `https://<repo>.fly.dev/`

The deliverable's brief says which it is (`/api/crits/<slug>.json` or
`/api/assessments/<slug>.json`).

## 2. Is it ready?

Run **preflight** and read its verdict. Stop on any FAIL and say so; don't offer
to flip anyway. WARNs are the student's call: show them and continue only on a
clear yes. A WARN that the plugin is behind is the exception: name the
`claude plugin update comp4020@comp4020` it gives for later and carry on, since
an update needs a restart and a cutoff doesn't wait.

## 3. Scan for secrets, before the flip

```sh
node "${CLAUDE_PLUGIN_ROOT}/scripts/secret-scan.mjs"
```

It fetches remote refs, then scans the tracked and untracked worktree and every
branch, remote and tag diff, and checks that a repo-local
`.claude/settings.local.json` is ignored. It never prints a matched value. Local
stashes and the inside of binary files are out of scope.

- **A concrete key shape** (course key, Anthropic, GitHub, Fly.io, AWS, private
  key) is a stop. Removing it from the tip commit leaves it in history, and
  rewriting history is easy only while the repo has never been public. Tell them
  to rotate the credential regardless.
- **`credential assignment`** is a heuristic that fires on anything shaped like
  `password = "..."`, test fixtures included. Read the matching line and judge:
  a real secret is the stop above; a dummy value is fine, and say why.
- **An incomplete scan** (no `git` or Node, a fetch failure, an unreadable file)
  is a stop. Never fall through to the flip.

If it exits cleanly, report the surfaces it covered, and say that pattern
scanning is not a guarantee.

## 4. Flip, enable Actions, deploy

Confirm in one sentence that names what becomes public: _"this makes `<repo>`
--- all source and all commit history --- permanently public. Proceed?"_ Then,
and only then:

```sh
gh repo edit <owner>/<repo> --visibility public --accept-visibility-change-consequences
gh api -X PUT /repos/<owner>/<repo>/actions/permissions -F enabled=true
```

A 403 on either means the student isn't admin or the org restricts the change:
say so and don't retry. If `gh repo edit` dies with `unknown flag`, the `gh` is
older than 2.46 (doctor checks); use
`gh api -X PATCH /repos/<owner>/<repo> -f visibility=public` instead. `-F`, not
`-f`, so `enabled` is sent as a boolean.

Neither switch triggers a deploy, and the workflow is the student's own, so
assume nothing about its file name, jobs or triggers. Have the student's agent
read `.github/workflows/` and the repo, work out how this repo deploys, and
trigger that deploy. For Pages, enabling the Pages site is part of that job;
`/ship` only checks the result. If nothing in the repo deploys, say so plainly
and stop.

## 5. Verify the live site

A finished run is not a live site. Run this every time, including when the repo
was already public:

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/verify-deploy.sh" <derived-url>
```

It polls until the page serves, then checks that the same-origin css and js the
page references resolve. A project Pages site is served from `/<repo>/`, so a
build for the domain root returns 200 while every stylesheet 404s; neither
localhost nor a status code shows that, and fetching the URL yourself reads the
same 200.

Report the URL and what the script found. On missing assets, the base path is
wrong: have the agent fix it, redeploy and re-verify. A repo that never went
live earns no shipped mark.

Then tell the student the sweep applies the site contract to the live page
(`/topics/assessment/#the-site-contract`). Don't run those checks for them.

## 6. Tag the shared repo

Skip unless more than one row in step 1's output shares this deliverable's
`REPO_PREFIX` and it is a crit. That repo keeps moving after the cutoff, so tag
the deployed commit to freeze what was marked:

```sh
git tag -a crit-<num> -m "crit <num> cutoff state" <deployed-sha>
git push origin crit-<num>
```

`<num>` is the crit's `num` in `/api/crit-groups.json`; `<deployed-sha>` is the
commit the live site was built from. Re-shipping before the cutoff may move the
tag (`git tag -fa`, then force-push that tag ref only). Never move it after the
cutoff.

## Notes

- Never `--force` anything, and never rewrite history on a public repo. The one
  exception is moving a `crit-<num>` tag before its cutoff.
- A repo already public is not an error; skip to the deploy and verify steps. A
  private repo has not been shipped.
- If `isArchived` is true the student has been off-boarded; ask them to talk to
  the convenor.

## Hand off

- "am I ready to submit?" → **preflight**
- "what's due this week?" → **radar**
- "start next week's prototype" → **start**
