# Contributing

[CONTRIBUTING.md](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/CONTRIBUTING.md) is the full guide. Everyone who takes part follows the [code of conduct](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/CODE_OF_CONDUCT.md).

## Set up and check a change

From the repository root:

```bash
npm ci
npm run test:hook
npm run test:reporters
node --test "scripts/*.test.mjs"
node --test "eval/*.test.mjs"
npm run lint:md
npm run check:playwright-cli-skill
npm run typecheck
npx vitest run --passWithNoTests
npx playwright test --list
node scripts/test-example.mjs
```

CI runs the same commands on every pull request and on every push to `main`. [Checks](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/CONTRIBUTING.md#checks) says what each one checks.

## Things to know before you change a skill

- A skill is one `SKILL.md` of numbered steps, written so that a low-tier model can follow it.
- Several files must stay in step with a skill: `AGENTS.md`, the hook, the README, and the evaluation cases. See [What must stay in step](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/CONTRIBUTING.md#what-must-stay-in-step).
- After a change to a skill, run the evaluation. See [[Supported models and evaluation]].

## Writing style

Plain English, short sentences, sentence-case headings, and no em dashes. A commit message is one full sentence that names the issue. See [Writing style](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/CONTRIBUTING.md#writing-style).

## Releases

Versions follow Semantic Versioning. `.cursor/qa/VERSION` holds the version, and [CHANGELOG.md](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/CHANGELOG.md) records each change. See [Release](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/CONTRIBUTING.md#release).

## Report a vulnerability

Do not open a public issue for a way around the hook. Follow the [security policy](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/SECURITY.md).
