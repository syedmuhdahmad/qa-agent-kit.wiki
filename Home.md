# Cursor QA agent

This kit is a set of Cursor files that you copy into a React or Next.js app, so that the Cursor agent writes and fixes the app's tests:

- Vitest unit and integration tests
- Playwright end-to-end tests
- Maestro flows for a mobile app (a preview)

The agent reads your application source and does not edit it. When a test fails because the product is wrong, it reports the bug and does not weaken the test.

## How it works

- **One skill for each job.** You start a job from the `/` menu in Agent chat. Each skill is a list of numbered steps with templates to copy.
- **One verdict line.** Every test run ends with a `QA-VERDICT:` line. The agent copies it and does not judge the runner's output itself.
- **A hook that enforces the rules.** It denies an edit to application source, a command such as `npm install`, and text that hides a failing test.

## Pages

| Page | What it has |
| --- | --- |
| [[Installation]] | Requirements, the files to copy, and the installer |
| [[Jobs and commands]] | The four web jobs, the prompts, the reply, and the verdict line |
| [[The hook]] | What the hook allows and denies, and its limits |
| [[Supported models and evaluation]] | The three model tiers, and what was run on each |
| [[Mobile testing with Maestro]] | The three mobile jobs and what was run |
| [[Using RTK]] | Why every test command starts with `RTK_DISABLED=1`. Only for people who use RTK. |
| [[Roadmap and open issues]] | What is not done and not tested |
| [[Contributing]] | Checks, style, and how a release is made |

## Version

The current release is [v0.1.0](https://github.com/syedmuhdahmad/cursor-qa-agents/releases/tag/v0.1.0). `.cursor/qa/VERSION` in your copy says which version you have. The [changelog](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/CHANGELOG.md) starts with the things you must do when you upgrade.

## Where the detail is

This wiki is a short guide. The repository holds the full text, and it is the source when the two differ: the [README](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/README.md) and the files under [`docs/`](https://github.com/syedmuhdahmad/cursor-qa-agents/tree/main/docs).
