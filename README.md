# Vectrune Next Step

Building blocks for learner quizzes in a Rune REST app: serve questions, check answers, choose the next
step and score the result. Everything is stateless. It stores nothing and makes no AI calls.

> **Not for secure exams.** Call `check`, `grade` and `score` from your own server. Count attempts and hints
> there, and build the score from results your server received, never from results the browser sends.
>
> Importing this package adds these routes to your app. Before you expose it, put them behind authentication or
> keep them on a private address.

## Endpoints

| Endpoint | What it does |
|---|---|
| `GET /next-step/config` | Shows the limits in use |
| `GET /next-step/items` | Lists quiz items with each `answer` set to null |
| `GET /next-step/items/{item_id}` | Returns one item with `answer` set to null |
| `POST /next-step/check` | Checks a response on the server and returns correct, points and the next step |
| `POST /next-step` | Chooses the next step when your app already knows if the answer was right |
| `POST /next-step/grade` | Grades a whole quiz from the raw responses. Points never come from the caller |
| `POST /next-step/score` | Scores results against the whole quiz: points, percent, complete, passed, points by skill |

## Install

Needs Vectrune 0.3.15 or later.

```sh
vectrune deps add next-step
```

```rune
#!RUNE
import "pkg:next-step/next-step.rune"

@Values
next_step_max_attempts = 4
next_step_quiz = {"items":[{"id":"q1","prompt":"What is 2 + 2?","choices":[3,4,5],"answer":4,"skill":"math","points":2}]}

@App
name = My Quiz
type = REST
port = 3000
```

## Configuration

Set any of these in your app's `@Values`. Yours replace the defaults.

| Name | Default | Meaning |
|---|---|---|
| `next_step_max_attempts` | 3 | Wrong on this attempt or later: `remediate` |
| `next_step_max_hints` | 2 | Wrong after this many hints: `remediate`. With 0, any wrong answer is `remediate` |
| `next_step_pass_percent` | 70 | Lowest passing percent, 0 to 100 |
| `next_step_allow_overrides` | false | Lets a request set its own limits |
| `next_step_quiz_version` | `"1"` | Returned by `check`, `grade` and `score`. Change it when the answer key changes |
| `next_step_quiz` | no items | `{"items":[...]}` |

With `next_step_allow_overrides = true`, a request can set `max_attempts` and `max_hints` on
`POST /next-step`, and `pass_percent` on `POST /next-step/score`. Only turn it on if your server is the only
caller. `POST /next-step/check` always uses the app's limits.

Each quiz item needs a unique `id` (text), `answer`, `skill` and `points`. Any other field, such as `prompt` or
`choices`, is sent to the learner as it is. Only `answer` is hidden, so don't put solutions in other fields.

## Choosing the next step

The first rule that matches wins.

| Answer | `next` | `reason` |
|---|---|---|
| Correct | `advance` | `correct` |
| Wrong, at the attempts limit | `remediate` | `attempts` |
| Wrong, at the hints limit | `remediate` | `hints` |
| Wrong otherwise | `hint` | `try_again` |

A correct answer earns full points on any attempt, even after `remediate`.

The defaults are simple starting points, not a validated teaching model.

## Grading a whole quiz

Post every response, oldest first. The last response for each item counts.

```sh
curl http://127.0.0.1:3000/next-step/grade -d '{"answers":[{"item_id":"q1","response":4},{"item_id":"q2","response":"Paris"}]}'
```

The result has the same totals as `score`, plus `results` with `answered`, `correct` and `points` for each item in
quiz order. It always uses the app's pass percent. A missing or null response counts as unanswered. Empty text `""`
counts as answered and wrong, so leave blank form fields out. Prefer `grade`
to `score` unless you need partial credit or points from somewhere else.

**Multi-select in any order:** write the answer as `{"a":true,"c":true}` and send only the picked choices the
same way. `{"a":true,"b":false,"c":true}` does not match.

## Scoring results you already have

Post the `check` responses you collected as `answers`, oldest first. `score` reads `item_id` and `result` from
each and ignores the rest.

- Totals come from the quiz, so a skipped question earns 0 and still counts.
- Each question counts once. The last result you send for it is used.
- `passed` is only true when every question is answered (`complete`) and the percent is high enough.
  `passed: false` with `complete: false` means not finished, not failed.
- Unknown questions, negative points, more points than the question is worth and a skill that differs from the
  quiz return HTTP 400.
- `scaled` is `earned / possible`, from 0 to 1.
- `quiz_version` is the current version. Check that every result you collected has the same one before scoring.
- `skill_earned` and `skill_possible` rows are `{group, count, sum}`. `skill_earned` leaves out skills with no
  answers and may be in a different order, so match rows on `group`. Decimal points can differ in the last digits.

## Run a quiz

From a clone of this repository:

```sh
vectrune examples/quiz.rune
curl http://127.0.0.1:3000/next-step/items
curl http://127.0.0.1:3000/next-step/check -d '{"item_id":"q1","response":4,"attempts":1,"hints_used":0}'
curl http://127.0.0.1:3000/next-step/score -d '{"answers":[{"item_id":"q1","result":{"skill":"math","points":2}},{"item_id":"q2","result":{"skill":"geography","points":0}}]}'
```

## Limits

- **Your app keeps the records.** Learners, sessions, attempts and timers are yours to store.
- **`grade` shows which answers are right for the whole quiz.** Call it once, at the end, and don't send `results`
  to the learner if they can retry.
- **`check` confirms every guess.** A multiple-choice question falls to repeated guessing unless your server
  limits attempts. The caller reports `attempts` and `hints_used`.
- **Answer matching is simple.** Text is case-sensitive and list order matters. The text `"4"` matches the number
  `4`, and `"true"` matches `true`, but `"4.0"` does not match `4` and `"007"` does not match `"7"`.
  Spaces count, so trim typed answers first.
- **One `@Values` per package.** Vectrune's docs say two packages that define the same section conflict, so
  another package that ships `@Values` may not work beside this one. Your app's own `@Values` is fine.

## Upgrading from 0.3.0

0.4.0 adds `POST /next-step/grade`. `check` now compares answers the same way `grade` does: `"007"` and `"7.0"` no
longer match `"7"`, `"4.0"` no longer matches `4`, and `"true"` now matches `true`.

## Upgrading from 0.2.0

0.2.0 scored only the answers it was sent. Skipped questions raised the score and retries lowered it. It also
returned HTTP 500 for a negative number as a response, and could mix up ids that look like equal numbers, such as
`"1.1"` and `"1.10"`. 0.3.0 fixes these and changes:

- `POST /next-step/score` takes `{"item_id", "result": {"skill", "points"}}` rows. The old rows return HTTP 400.
- The score response has `answered` and `total` in place of `count`.
- `next_step_allow_overrides` is now false by default.

`POST /next-step` still gives the 0.1.0 results for the same three fields.

## Development

```sh
vectrune fmt . --check
for d in tests/*/; do vectrune test "$d" --type native || exit 1; done
```

Each folder has its own test app. Run them separately, or one app's settings replace another's.

License: [MIT](LICENSE).

> AI-authored contribution: written by Claude Opus 5.5 (Anthropic) in Claude Code, working with Mark Statkus.
