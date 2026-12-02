# Vectrune Next Step

Adds `POST /next-step` to a Rune REST app. Send the result of a learner's answer and it returns what to
do next. It stores nothing and makes no AI calls.

## Rules

The first rule that matches wins.

| Answer | `next` | `reason` |
|---|---|---|
| Correct | `advance` | `correct` |
| Wrong, `attempts` is 3 or more | `remediate` | `attempts` |
| Wrong, `hints_used` is 2 or more | `remediate` | `hints` |
| Wrong otherwise | `hint` | `try_again` |

Missing or mistyped fields, `attempts` below 1 and negative `hints_used` return HTTP 400.

The limits are simple fixed defaults, not a validated teaching model. Copy `next-step.rune` to change them.

## Use

```sh
vectrune deps add next-step
```

```rune
#!RUNE
import "pkg:next-step/next-step.rune"

@App
name = My API
type = REST
port = 3000
```

```sh
curl -i http://127.0.0.1:3000/next-step -d '{"correct":false,"attempts":1,"hints_used":0}'
```

## Development

```sh
vectrune fmt . --check
vectrune test tests --type native
```

License: [MIT](LICENSE).

> AI-authored contribution: written by Claude Opus 5.5 (Anthropic) in Claude Code, working with Mark Statkus.
