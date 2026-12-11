---
name: handbook
description:
  Answers questions about COMP4020/COMP8020 Agentic Coding Studio (ANU) course
  admin and content — assignment due dates and weights, marking, policies,
  weekly schedule, crits, lectures, and teaching staff — by querying the live
  course website. Use whenever the user asks about COMP4020 logistics,
  deadlines, assessment, or "the course".
allowed-tools: Bash, WebFetch
model: sonnet
effort: low
---

# COMP4020 course info

Answer course questions by fetching from the live course website. This skill
carries **routing knowledge only** — which endpoint answers which kind of
question. All course facts (dates, weights, policies, schedules) live on the
site, so always fetch fresh rather than answering from memory or from earlier
turns in a long conversation.

Base URL:

```
https://comp.anu.edu.au/courses/comp4020-agentic-coding-studio
```

## Endpoints

| Endpoint                        | What it returns                                                                                                                                                                                                                                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/api/index.json`               | Every content node: `{id, type, title, description, tags, related, meta}`, plus `spec` (the checkable requirement lines) on crit and assessment nodes. `meta` carries the structured facts (`week`, `due`, `weight`, `draft`) — most factual questions are answerable from the index alone. Start here. |
| `/api/<collection>/<slug>.json` | One node in full: the fields above plus `links` and `body` (complete markdown of the page).                                                                                                                                                                                                             |
| `/llms.txt`                     | Annotated index of every page on the site (including pages not in the API, e.g. people), grouped by section, with a generated **Key dates** block (every due date, weight and week, plus census and the last day to drop). Draft pages are marked `(draft)`.                                            |
| `/<page>/index.html.md`         | Any listed page as clean markdown (e.g. `/people/ben-swift/index.html.md`, `/lectures/<slug>/index.html.md`). The page's HTML head links it. Prefer this to scraping HTML.                                                                                                                              |
| `/llms-full.txt`                | Full text of every page inline (~85k tokens; slide decks left out). The fallback when you can't route a question to a specific node. Draft pages carry a `_Draft: …_` notice line.                                                                                                                      |

This table is the routing map for course **content** — it isn't exhaustive of
every live endpoint. Course **logistics** data (crit-group session times and
cutoffs) lives at `/api/crit-groups.json`, not a content node, and course
**budget** data lives at strproxy's own `/api/me`, not the course site at all —
both are handled by other skills (**radar**, **preflight**, **ship**, **start**,
**doctor**, **balance**), not this one.

Node collections in the API: `topics` (admin and logistics pages only, all
tagged `admin` and listed at `/admin/`), `assessments`, `crits`, `lectures`
(each with `title` and `description`). The **people** collection (convenor, TAs,
guest lecturers) is _not_ in the API — people pages are plain HTML, not
JSON/markdown (see the people routing rule below).

Node ids are refs that map directly to page URLs: `assessments/assignment-1` ↔
`/assessments/assignment-1/` ↔ `/api/assessments/assignment-1.json`. A node's
`related` list includes connections declared from either end, so "what relates
to X" is answerable from X's entry alone.

Two URLs that look like nodes but aren't: the hall of fame (`/hof/`) and the
prototype gallery (`/gallery/`) are listing pages with no `/api/` node; read
their markdown twins or HTML instead.

## Routing

- **Due dates, weights, weeks** — the Key dates block at the top of `/llms.txt`
  answers most of these in one fetch. For anything finer, fetch
  `/api/index.json` and read the node's `meta`: `{week, due, weight, draft}` for
  assessments, `{week, draft}` for crits. Always match by title in the index —
  never construct a slug by guessing, since an assignment's colloquial name
  ("assignment 3") may appear only parenthetically in the title of a
  differently-slugged node. A crit's slug number is not its week — trust
  `meta.week`. `due` is an ISO date; the page `body` (per-node JSON) states the
  precise time-of-day and timezone rules, so fetch and quote those rather than
  assuming. If the node's own body doesn't state a time (a draft page often
  won't), the **assessment** topic's overview table carries the canonical due
  times — check there before saying the time is unstated.
- **Policies and course admin** (extensions, academic integrity, marking,
  enrolment, conduct) and **how-to guides** (submitting work, tool setup) ---
  `topics` nodes, all tagged `admin`. Fetch the matching node's JSON and answer
  from its `body`.
- **What to hand in, and how long it should be** — `/topics/assessment/`, at
  `#what-you-submit` and `#word-counts`. Route there for any "what exactly do I
  submit / how long should it be" question, whatever the deliverable. A crit or
  assessment node's `spec` has no lengths.
- **The site contract** (what a deployed page must satisfy for the shipped mark)
  — `/topics/assessment/#the-site-contract`, machine-readable as markdown in
  `/api/topics/assessment.json`.
- **A concept, or what a lecture covers** — concepts are taught in the lectures,
  published at `/lectures/<slug>/`. Find the slug from the `lectures` nodes in
  `/api/index.json` (title and description), then fetch the markdown twin at
  `/lectures/<slug>/index.html.md`.
- **Who teaches the course** — the People section of `/llms.txt` gives each
  person's role in their description. For contact details, fetch
  `/people/<slug>/` (HTML): the email lives in the page's frontmatter-driven
  details list, which the markdown twin doesn't carry.
- **Anything you can't route** — `/llms-full.txt` and search the text.

## Answering rules

- Cite the human-facing page URL (base URL + `/<node-id>/`) in your answer so
  the user can verify.
- For anything relative to now ("how long until", "is that this week"), anchor
  to the machine's real date — `date +%Y-%m-%d` — never an assumed today.
- `meta.draft: true` means the page is placeholder or not-yet-finalised content
  — say so when answering from it ("the site currently lists X, but the page is
  marked draft").
- If an endpoint 404s or a fact isn't on the site, say the site doesn't answer
  it and point the user to the course convenor — don't guess or fill in from
  general knowledge.
