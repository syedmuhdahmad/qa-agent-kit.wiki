# Jobs and commands

In Agent chat, type `/` and pick a skill from the menu. Then add the file or the feature. Ask for one job in one prompt.

| Job | Prompt | What the agent does |
| --- | --- | --- |
| Unit or integration test | `/qa-unit src/components/SignIn.tsx` | Writes `test/unit/components/SignIn.test.ts` with 2 to 6 tests and runs it. Given a test file, it runs and fixes that file. |
| Plan | `/qa-plan sign-in` | Opens the feature in the browser and saves `test/e2e/plan/sign-in.plan.md` with 3 to 8 scenarios. |
| Generate | `/qa-generate test/e2e/plan/sign-in.plan.md` | Writes page classes in `test/e2e/pages/` and the spec, then runs the spec. |
| Heal | `/qa-heal test/e2e/sign-in.spec.ts` | Runs one failing spec and fixes the test, one line at a time, in at most three rounds. |

- A `route.ts` file, or a file under an `api/` folder, gets an integration test in `test/integration/`.
- **Start the app yourself** before a plan or generate job. The hook denies `npm run dev` to the agent. Without the app, the reply is `BLOCKED: start the app with npm run dev, then ask again.`
- For another address, say so in the prompt: `/qa-plan checkout. Base URL http://localhost:4000. Route /cart/checkout.`
- The mobile jobs are on [[Mobile testing with Maestro]].

## With a small model

Keep each prompt to one file, one feature, or one plan. Ask for generate in two prompts:

```text
/qa-generate test/e2e/plan/sign-in.plan.md page classes only
/qa-generate test/e2e/plan/sign-in.plan.md spec only
```

## The reply

Every skill ends with a form that the agent fills in. `Verdict:` is `PASS`, `FAIL`, or `BLOCKED:` with what you need to do. A plan ends with `DONE`. The last line, `Not checked:`, says what the agent did not run.

## The verdict line

Every Vitest and Playwright run ends with one line that the agent copies:

```text
QA-VERDICT: PASS (passed 3, failed 0, skipped 0, files 1)
QA-VERDICT: FAIL (passed 0, failed 0, skipped 2, files 1) reason: skipped or todo tests count as a failure
QA-VERDICT: PASS-WITH-FIXME (passed 5, failed 0, skipped 0, fixme 1, files 1)
```

`PASS` means that at least one test ran and every test passed on its first attempt. A skipped test, a retried test, a stray `.only`, and a run with no tests are `FAIL`. No line is never a pass.

## When the app is wrong

No skill changes what the test expects.

- `/qa-unit` and `/qa-generate` leave the test failing and name the source line under `Bug:`.
- `/qa-heal` marks that one test `test.fixme(`, under a `// product bug:` comment that names the source file and line.

## Run the tests yourself

```bash
npm run test:unit
npm run test:integration
npm run test:e2e
```

## More

[docs/jobs.md](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/docs/jobs.md) has more on each job, a whole reply, the browser steps, and every case of the verdict line. The README says why every test command starts with `RTK_DISABLED=1`: see [Using RTK](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/README.md#using-rtk).
