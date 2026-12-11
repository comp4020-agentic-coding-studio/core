---
name: preflight
description:
  Checks a COMP4020/COMP8020 student's repo against what the shipped mark needs
  before a crit or assignment cutoff — pushed, public, live at its derived URL,
  secret scan clean — and lists the site contract and the brief's spec lines so
  they can see what their own tests must cover. Use before a submission, or for
  "am I ready to submit", "is my crit/assignment ready", or "did I push
  everything".
allowed-tools: Bash, Read, WebFetch, Glob, Grep
model: sonnet
effort: medium
---

# COMP4020 submission preflight

Report state. Never run the site-contract checks yourself: writing tests from
the contract and the spec is the student's work, and running the course's checks
for them hands over the answer.

## 1. Which submission, and which repo?

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/next-deadline.sh"
```

The `next` row is normally the submission in question. The student naming one
wins. Crit cutoffs are group-relative and the script resolves the student's own
from `$COMP4020_GROUP`; on `ok-no-group`, say "shortly before your session", ask
which group they're in and offer **onboard** step 5. On `time_known no` for an
assessment, the time of day is on the assessment page: fetch it rather than
assuming end-of-day. A non-empty `MOVED` column means the row's `DEADLINE`,
`SESSION` and `ROOM` are the replacement's: quote those, and say why.

Fetch the deliverable's JSON (`/api/crits/<slug>.json` or
`/api/assessments/<slug>.json`, linked from the `PAGE` column): `body` is the
brief, `spec` the contract lines, `meta` carries `weight`. The deliverable's
`host` in `/api/crit-groups.json` is `pages` or `fly`.

The repo defaults to the git repo in the current directory. Confirm it
(`gh repo view`, `git remote -v`) before judging it. The derived URL, with
`<repo>` in lowercase:

- GitHub Pages: `https://comp4020-agentic-coding-studio.github.io/<repo>/`
- Fly: `https://<repo>.fly.dev/`

## 2. Checks

Classify each PASS / WARN / FAIL.

- **Plugin current**:
  `"${CLAUDE_PLUGIN_ROOT}/scripts/plugin-version.sh" --quiet`. Silence is a
  PASS. A row means this copy is behind: WARN, with the
  `claude plugin update comp4020@comp4020` it names.
- **Clean tree**: `git status --porcelain`. Files that belong in the submission
  but aren't committed are a FAIL; offer to stage them by name.
- **Pushed**: `git log --oneline '@{upstream}..HEAD'` and `git status -sb`.
  Commits ahead of the remote are a FAIL, since the sweep only sees what was
  pushed before the cutoff; offer `git push`. The remote must be on GitHub.
- **Public**: `gh repo view --json visibility,url`. A private repo before the
  cutoff is a WARN: it is the normal state until the student runs **ship**.
- **Live**: `"${CLAUDE_PLUGIN_ROOT}/scripts/verify-deploy.sh" <derived-url>`.
  Before **ship** has run, a site that isn't up yet is a WARN; after it, a FAIL.
- **Secrets**: `node "${CLAUDE_PLUGIN_ROOT}/scripts/secret-scan.mjs"` from the
  repo root. Any finding or incomplete scan is a FAIL; **ship** has the rules
  for reading findings.

## 3. What their tests should cover

Fetch `/api/topics/assessment.json` and quote the `#the-site-contract` section
of its `body`, and list the deliverable's `spec` lines. Present them as two
lists and give no verdict against either. Which lines have a test is the
student's call.

## 4. Report

- One-line verdict: **ready to submit** / **not ready — N blockers**.
- FAILs first with the exact fix, then WARNs, then the two lists from step 3.
- The cutoff, the weight, and the deliverable's page URL.
- Offer the fixes you can run (commit, push), confirming each. Submission is
  theirs: the shipped mark is read from the live site after the cutoff.

This skill never flips a repo public. That has one entry point, **ship**, so
that the secret scan always runs first.

## Hand off

- "ready — now ship it" → **ship**
- "what's due this week?" → **radar**
- "start this week's prototype" → **start**
- "is my machine set up right?" → **doctor**
