---
name: quiz
description:
  Quizzes a COMP4020/COMP8020 student on a published lecture, one question at a
  time, then names the slides worth rereading. Student-invoked only, as
  /comp4020:quiz [concept or lecture name].
disable-model-invocation: true
argument-hint: "[concept or lecture name]"
allowed-tools: Bash(curl *)
model: sonnet
effort: medium
---

# COMP4020 quiz

Base URL: `https://comp.anu.edu.au/courses/comp4020-agentic-coding-studio`

## 1. Choose the lecture

Fetch `/api/index.json` and take the nodes in the `lectures` collection (`id`,
`title`, `description`).

- No argument: list them by title with their descriptions, and ask which.
- An argument: match it to a title or description. If two or more fit, or none
  do, list the candidates and ask.

## 2. Read the lecture

Fetch its markdown twin, `/lectures/<slug>/index.html.md`. This is the only
source: read nothing else, and never write to the student's repo or files.

## 3. Quiz

Ask one question at a time and wait for the answer before saying anything about
it. Ask five to eight questions across the lecture's main ideas.

- Test the mechanism and its use: what happens when…, why does this fail, what
  would you check. Don't test recall of slide wording.
- A correct answer: say so in a sentence and move on.
- A wrong or partial answer: give a hint that doesn't contain the answer and let
  them try again. Only after the second attempt, explain.
- If they ask to skip, explain and move on.

## 4. Finish

Name the two or three slides worth rereading, chosen from where they struggled,
each with its URL as the twin links it. If the twin gives no slide URL, give the
lecture URL (`/lectures/<slug>/`) and the slide's title. Stop there.
