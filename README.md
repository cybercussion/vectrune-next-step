# Vectrune Next Step

Building blocks for learner quizzes in a Rune REST app: serve questions, check answers, choose the next
step and score the result. Everything is stateless. It stores nothing and makes no AI calls.

## Endpoints

| Endpoint | What it does |
|---|---|
| `GET /next-step/config` | Shows the limits in use |
| `GET /next-step/items` | Lists quiz items with each `answer` set to null |
| `GET /next-step/items/{item_id}` | Returns one item with `answer` set to null |
| `POST /next-step/check` | Checks a response on the server and returns correct, points and the next step |
| `POST /next-step` | Chooses the next step when your app already knows if the answer was right |
| `POST /next-step/score` | Totals points, percent, pass or fail, and points by skill |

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
| `next_step_max_hints` | 2 | Wrong after this many hints: `remediate` |
| `next_step_pass_percent` | 70 | Lowest passing percent |
| `next_step_allow_overrides` | true | Lets a request set its own limits |
| `next_step_quiz` | no items | `{"items":[...]}` |

A request can also set `max_attempts` and `max_hints` on `POST /next-step`, and `pass_percent` on
`POST /next-step/score`. Set `next_step_allow_overrides = false` to ignore those. `POST /next-step/check`
always uses the app's limits.

Each quiz item needs `id` (text), `answer`, `skill` and `points`. Any other field, such as `prompt` or
`choices`, is sent to the learner as it is. Only `answer` is hidden, so don't put solutions in other fields.

## Choosing the next step

The first rule that matches wins.

| Answer | `next` | `reason` |
|---|---|---|
| Correct | `advance` | `correct` |
| Wrong, at the attempts limit | `remediate` | `attempts` |
| Wrong, at the hints limit | `remediate` | `hints` |
| Wrong otherwise | `hint` | `try_again` |

The defaults are simple starting points, not a validated teaching model.

## Run a quiz

From a clone of this repository:

```sh
vectrune examples/quiz.rune
curl http://127.0.0.1:3000/next-step/items
curl http://127.0.0.1:3000/next-step/check -d '{"item_id":"q1","response":4,"attempts":1,"hints_used":0}'
curl http://127.0.0.1:3000/next-step/score -d '{"answers":[{"skill":"math","points":2,"max_points":2},{"skill":"geography","points":0,"max_points":1}]}'
```

Each `check` result includes `skill`, `points` and `max_points`, so your app can collect the results and post
them to `score`.

## Limits

- **Your app keeps the records.** Learners, sessions, attempts and timers are yours to store.
- **Not for secure exams.** The caller reports `attempts`, `hints_used` and points, and anyone who can reach
  `check` can keep guessing. Add your own authentication, and call `score` from your server.
- **Matching is exact.** Text is case-sensitive, list order matters, and the number `4` also matches `"4"`.
- **One `@Values` per package.** Vectrune's docs say two packages that define the same section conflict, so
  another package that ships `@Values` may not work beside this one. Your app's own `@Values` is fine.

## Upgrading from 0.1.0

`POST /next-step` gives the same results for the same three fields. 0.2.0 needs Vectrune 0.3.15, and extra
`max_attempts` or `max_hints` fields, which 0.1.0 ignored, now set the limits.

## Development

```sh
vectrune fmt . --check
vectrune test tests/defaults --type native
vectrune test tests/quiz --type native
```

Run the two folders separately. Together, one test app's settings replace the other's.

License: [MIT](LICENSE).

> AI-authored contribution: written by Claude Opus 5.5 (Anthropic) in Claude Code, working with Mark Statkus.
