---
name: start
description:
  Starts a COMP4020/COMP8020 student's next deliverable — a weekly crit
  prototype or an assignment. Clones the repo the course provisioned, fetches
  the brief and spec, and gives the student's agent the cutoff, derived URL and
  site contract. Use at the start of a crit week, or for "start this week's
  prototype", "start assignment 1", "clone this week's repo", or "pull this
  week's spec".
allowed-tools: Bash, Read, WebFetch, Glob, Grep
model: sonnet
effort: medium
---

# COMP4020 start

The course provisions one private repo per student per deliverable, holding only
a README that links the brief and the contract, and a `.gitignore` covering
`.claude/` and `mise.local.toml` (the course key and Fly token). Stack,
instruction file, tests, CI and hooks are the student's to choose and build with
their agent. This skill gets them to the empty repo with the facts in hand, then
stops.

## 1. Which deliverable?

```sh
"${CLAUDE_PLUGIN_ROOT}/scripts/next-deadline.sh"
```

The row marked **`next`** is the target: the first deliverable whose deadline is
still ahead. The script resolves the calendar, the teaching break and the
student's group-relative cutoff, so don't re-derive them. Cases where `next`
isn't the answer:

- the student **names a target**; that wins
- its repo is **already cloned and under way**; the target is the row after it
- **`next` shares its `REPO_PREFIX` with an assessment row** still ahead (a
  retro crit): the target is that assessment, since the retro presents it
- **two rows share the `next` deadline**: ask which they're starting
- **no `next` row**: the deliverables are done; say so and stop

On `status ok-no-group`, ask which group they're in and offer **onboard**
step 5.

The repo is `<REPO_PREFIX>-<handle>` in lowercase. A prefix shared with a
deliverable they already have means the same repo: no new clone, so skip to
step 3.

## 2. Clone it

```sh
gh repo clone comp4020-agentic-coding-studio/<REPO_PREFIX>-<handle>
```

`gh repo clone` writes into the current directory, so `cd` to where they keep
course repos first (offer to create `~/comp4020/` on the first run). Never
`gh repo create`, and confirm before any push.

If the repo isn't there, run **doctor** and read its `org` row: inactive
membership is the common cause, and provisioning skips anyone who hasn't joined.
Otherwise the deliverable hasn't been provisioned yet. Say which, and stop.

## 3. Fetch the brief and spec

Read the target's JSON: `/api/crits/<slug>.json` for `kind: crit`,
`/api/assessments/<slug>.json` for `kind: assessment`. `body` is the brief and
`spec` the contract lines. Use the course's words: the **brief** poses the
problem and leaves room for a response; the **spec** is the fixed contract every
response satisfies. Don't call either a "working spec" or write a second one
into the repo.

Fetch the site contract: `/api/topics/assessment.json`, the `#the-site-contract`
section of `body`.

## 4. Brief the student's agent

State, from what you fetched:

- the cutoff, from the `next` row, with its time
- the derived URL the shipped mark reads, with `<repo>` in lowercase:
  `https://comp4020-agentic-coding-studio.github.io/<repo>/` for a Pages
  deliverable, `https://<repo>.fly.dev/` for a Fly one (the deliverable's `host`
  in `/api/crit-groups.json` says which)
- the site contract, as published
- the brief and the spec lines

Then stop. Interrogating the brief and agreeing a plan is the student's next
step with their agent. Don't suggest a stack, tests, tooling or file layout, and
don't start building.

The repo stays private, with Actions off, until **ship** flips it.

## Fly deliverables

- the Fly app is named after the repo, in lowercase
- the token arrives by Ed DM when the repo is created, as a block for a
  `mise.local.toml` in the repo root, which the provisioned `.gitignore` covers
- machine shape limits are at `/topics/hosting-access/`
- the site's onboarding page covers the full setup, and **doctor** checks the
  token against the app

## Hand off

- "what's due this week?" → **radar**
- "am I ready to submit?" → **preflight**
- "make it public and deploy it" → **ship**
- "is my machine set up right?" → **doctor**
