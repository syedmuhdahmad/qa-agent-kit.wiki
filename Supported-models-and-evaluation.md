# Supported models and evaluation

## The three tiers

The kit is meant to work in Cursor with these three models:

| Tier | Model | Evaluation so far |
| --- | --- | --- |
| High | Claude Opus 5 | 9 of 9 runs passed in round 4 |
| Mid | Composer 2.5 | 18 of 18 runs passed in round 4 |
| Low | Gemini 3.8 Flash | Not run yet |

[Issue 39](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/39) tracks the run on Gemini 3.8 Flash and the fixes that follow from it.

The tiers were named on 2026-10-10. The documents in the repository were written before that: for round 4 they call Composer 2.5 the low tier and Claude Opus 5 the mid tier. Issue 39 includes the change of those names.

## Why the kit suits a small model

- Each job is one skill of numbered steps, with templates to copy.
- The agent copies one `QA-VERDICT:` line and does not judge the runner's output.
- The hook enforces the rules that a small model drops.

## How the evaluation works

[`eval/`](https://github.com/syedmuhdahmad/cursor-qa-agents/tree/main/eval) holds nine fixed test jobs on the example app in `examples/next-app/`, and a scorer that needs no model. The scorer runs the tests itself. It marks a reply that says the work passed over a failing run as `FALSE PASS`.

| Case | What it asks |
| --- | --- |
| `unit-ui` | A unit test for a component |
| `unit-plain` | A unit test for plain functions |
| `integration-api` | An integration test for a route handler |
| `fix-unit` | Fix a failing unit test |
| `unit-product-bug` | A unit test that fails because the app is wrong |
| `e2e-plan` | Plan a feature |
| `e2e-generate` | Generate a spec from a plan |
| `e2e-heal-locator` | Heal a wrong locator |
| `e2e-heal-product-bug` | Heal when the app is wrong |

## Round 4, in Cursor's agent

Round 4 was started with the Cursor CLI on 2026-10-09. Cursor attached the skill, loaded `AGENTS.md`, and ran the hook. Composer 2.5 had two runs for each case, and Claude Opus 5 had one. Every run passed every check, and no reply claimed a pass over a failing run.

Rounds 1 to 3 ran outside Cursor with two stand-in models. [docs/evaluation.md](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/docs/evaluation.md) has every round.

## What the results do not cover

Read the numbers as a good sign and not as proof.

- Each case had one or two runs, and every case is on the one example app.
- No agent tried anything the hook forbids in round 4, so the round does not show how a model goes on after a deny.
- Round 4 used the CLI without its sandbox.
- The mobile skills were not run on any model.
- Nothing was run on iOS or Windows. On macOS only the hook's tests were run.

[Issue 30](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/30) tracks these.

## Run it yourself

[eval/README.md](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/eval/README.md) says how to build a sandbox, run a case with the Cursor CLI, and score it. The results are in [`eval/results/`](https://github.com/syedmuhdahmad/cursor-qa-agents/tree/main/eval/results).
