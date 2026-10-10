# Mobile testing with Maestro

Three skills plan, write, and fix [Maestro](https://maestro.dev) flows for an Android or iOS app. Treat them as a preview.

| Job | Skill |
| --- | --- |
| Plan the coverage of a mobile app | `/qa-mobile-plan` |
| Generate flows from a plan in `test/mobile/plan/` | `/qa-mobile-generate` |
| Fix a flow (`.flow.yaml`) | `/qa-mobile-heal` |

[docs/mobile.md](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/docs/mobile.md) has what you need, the prompts, the layout, and what was run.

## How the flows are laid out

The flows follow Maestro's [page object model recipe](https://docs.maestro.dev/examples/recipes/implementing-the-page-object-model-pom).

- One flow file serves both platforms and holds no id.
- The ids are in element files, which are separate for each platform: `test/mobile/elements/android/<screen>.js` and `test/mobile/elements/ios/<screen>.js`.
- A job that is told `This is Android.` never reads, creates, or edits the iOS files.

## What you do yourself

You start the device and install the app. Every flow clears the app's data on that device.

The `maestro` entry in `.cursor/mcp.json` is the one MCP server of the kit. Turn it on in Cursor settings for the mobile jobs only, because an enabled server adds its tool list to each request.

## What was run, and what was not

- **Run:** on one Android emulator with a React Native sample app: the `maestro test` command and its output, the three MCP tools the skills call, the `fixme` mark, flows that take their ids from element files, and one generate job and one heal job. No model ran: scripts applied the tables of the generate skill.
- **Not run:** anything on iOS, the skills on a model, a sample app with a sign-in screen, and CI.
- **Open:** the mobile skills are longer than the web skills and have not been tried on a low-tier model.

The [open points](https://github.com/syedmuhdahmad/cursor-qa-agents/blob/main/docs/mobile.md#open-points) list the rest. The roadmap is [issue 21](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/21), with [Android](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/23) and [iOS](https://github.com/syedmuhdahmad/cursor-qa-agents/issues/24).
