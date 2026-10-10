# The hook

Cursor starts `.cursor/hooks/guard-test-writes.py` before a tool call or a shell command of any agent in the folder. The hook answers allow or deny, and every deny says what to do instead.

It applies to every Cursor agent in the folder, not only to the test jobs. So run commands such as `npm install` and `npm run dev` yourself.

## What it checks

| Area | Rule |
| --- | --- |
| File edits | The agent may write in `test/**`, `vitest.config.ts`, `playwright.config.ts`, the root `README.md`, `.gitignore`, `AGENTS.md`, `.cursor/skills/**`, and `.cursor/agents/**`, and nowhere else in the project. |
| Test files | A new file under `test/` ends in `.ts`, never `.tsx`, and is not in a `__tests__/` folder. A write may not add text that hides a failing test, such as `.only(`, `.skip(`, or `waitForTimeout(`. `test.fixme(` needs a `// product bug:` line above it. |
| Shell | Allowed: a test run that names a path under `test/`, the four `npm run test:*` scripts, reads such as `ls`, `cat`, and `grep`, `git` and `gh` within limits, and the browser commands. Everything else is denied, such as `npm install`, `npm run dev`, `curl`, and `cd`. |
| Browser | `playwright-cli` may open a URL on `http://localhost` or `http://127.0.0.1`, print the page, click, fill in, and close. Its other commands are denied. |
| MCP tools | A file that an MCP tool writes must be inside the write scope. A few tools are denied by name. |
| Reads | A shell read of a path in `.cursorignore` is denied: lockfiles, build output, and test reports. |

## Limits

The hook is a guardrail and not a sandbox.

- It does not check what a program does after it starts. A test is code that runs with your permissions.
- It checks the URL the agent opens, not where a link or a redirect takes the browser next.
- It will not hold against an agent that follows injected instructions, and it can read a command line wrongly.
- Its rules for MCP tools have not been seen working in a live Cursor session.
- An untrusted workspace loads no project hooks.

For a real boundary, run the agent in a container with application source mounted read-only.

## More

[docs/hook-rules.md](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/docs/hook-rules.md) lists every rule, says [how to debug a deny](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/docs/hook-rules.md#how-to-debug-a-deny), and names the [known limits](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/docs/hook-rules.md#known-limits-and-unverified-behaviour). To report a way around the hook, see the [security policy](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/SECURITY.md).
