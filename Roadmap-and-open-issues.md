# Roadmap and open issues

The [issue list](https://github.com/syedmuhdahmad/cursor-qa-agents/issues) is the source. This page groups the open issues as they stood on 2026-10-10.

## Models and testing

| Issue | What it is about |
| --- | --- |
| [39](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/39) | Test the kit on three Cursor models: Claude Opus 5 (high), Composer 2.5 (mid), Gemini 3.8 Flash (low) |
| [30](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/30) | Testing still open after the first runs in Cursor |
| [27](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/27) | Skills and the qa role on low-tier models. The work is on `main`. No pass rate is agreed yet. |
| [28](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/28) | The "smallest fix" steps in the heal and fix flows. It closes with pull request 38. |

## Mobile

| Issue | What it is about |
| --- | --- |
| [21](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/21) | Roadmap: mobile end-to-end testing with Maestro on Android and iOS |
| [22](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/22) | Maestro groundwork: routing, hook rules, and file layout |
| [23](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/23) | Maestro on Android: skills, emulator setup, and CI |
| [24](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/24) | Maestro on iOS: skills, simulator setup, and CI |
| [36](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/36) | A Jest skill for unit tests in a React Native app |

## Upkeep

| Issue | What it is about |
| --- | --- |
| [20](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/20) | Remove the `RTK_DISABLED=1` prefix once RTK ships its fixes |
| [17](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/17) | Dependabot. Alerts and updates are on. A grouped pull request has not been seen yet. |

## Not supported today

- Windows. It cannot start the hook by its `.py` path.
- A package manager other than npm for the agent's own commands.
- An app under test on a host other than `localhost` or `127.0.0.1`.
