# Installation

The [README](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/README.md#add-it-to-your-app) and the [install notes](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/docs/install-notes.md) have the full text.

## Requirements

- **Node** `^22.22.2 || ^24.15.0 || >=26.0.0`
- **npm.** The hook denies `pnpm`, `yarn`, and `bunx` to the agent.
- **Python 3.9 or later**, started as `python3`. The hook is a Python script with no packages.
- **Cursor 2.4 or later**
- **Linux.** On macOS only the hook's tests were run. Windows is not expected to work as shipped.
- **Google Chrome**, for the plan and generate jobs

## With the installer

Clone the kit next to your app, then run the installer from the clone:

```bash
git clone https://github.com/syedmuhdahmad/cursor-qa-agents.git
cd cursor-qa-agents
node scripts/install-into.mjs ../my-app --dry-run
node scripts/install-into.mjs ../my-app
```

The first command prints what would change and writes nothing. The second copies the files and merges `package.json`, `.cursor/hooks.json`, and `.cursor/mcp.json`. It does not run `npm install`. Read the end of its output: a `WARNING:` means that a skipped file leaves part of the kit switched off.

Then, in your app:

```bash
npm install
npx playwright install chromium
```

## By hand

Copy these from the clone into the root of your app:

```text
.cursor/  .cursorignore  test/  AGENTS.md  vitest.config.ts  playwright.config.ts
```

Do not copy `package.json` over yours. Add the dev dependencies and the four `test:*` scripts that the [README](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/README.md#add-it-to-your-app) lists.

## Open it in Cursor

Open the app folder with **File → Open Folder** as a trusted workspace, and use **Agent** mode in chat. An untrusted workspace loads no project hooks. In a monorepo, copy the kit into the app package and open that package folder.

## Things that go wrong

- `npm install` stops with `ERESOLVE` when your app has `"@types/node": "^20"`. Use the kit's range.
- With `test` in `exclude` of `tsconfig.json`, an import alias works in test files only with `test/tsconfig.json`. The installer adds it.
- A JavaScript app needs a `tsconfig.json` with `"allowJs": true` for an alias.
- Without Maestro on your machine, delete the `maestro` entry from `.cursor/mcp.json`.
- Every action is denied: see [If every action is denied](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/docs/install-notes.md#if-every-action-is-denied).

The install notes [list the rest](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/docs/install-notes.md#things-that-go-wrong-on-install).

## Upgrading

Copy the files again or run the installer. Its dry run lists every file of yours that differs. Overwrite the kit's own folders under `.cursor/`, merge the files you changed, and delete a skill folder that the new version no longer has. See [Upgrading](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/docs/install-notes.md#upgrading).
