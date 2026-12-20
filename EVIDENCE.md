# Evidence — digitalfrontier.continue

Pinned source evidence for the manifest in this repository. Nothing here was executed: no CLI invocation, no network fetch, no smoke test. The pins below are recorded as given.

## CLI provenance (pinned)

- npm package: `@continuedev/cli`, registry version **1.5.47**.
- That version pins `gitHead` **d3f60ba9dd3fb5bfd3c91d6fbb41ce1aa768db45**.
- Wrapper script SRI: `sha512-gtpewV3RoIOD9dyTtKIBi1SY0VOHRu3Ehe7C/mmnswm+j34MPyrcQhQaWj/m+jdfGO4fNIKdrgGIlLso1ULDFw==`.

## Source at the pinned gitHead

- `extensions/cli/src/index.ts:171-194, 199-224, 277-296` — root command: optional positional `prompt`, boolean `-p` (print), root chat mode. The index has pre-parse dispatch.
- `commands/chat.ts:560-612` — headless and TUI initialPrompt are separated.

Conclusions used in the manifest:

| Invocation | Mode |
| --- | --- |
| `cn` (no prompt) | TUI chat |
| `cn <prompt>` | interactive (TUI with initial prompt) |
| `cn -p <prompt>` | headless; exits after reply |

Therefore `initialPromptForm.interactive` is `["{prompt}"]` and `initialPromptForm.headless` is `["-p", "{prompt}"]` with `caveat: "exits-after-reply"` (headless only; the interactive TUI does not exit after reply).

Because the index has pre-parse dispatch, `--` is not claimed to prove global safety and no unverified terminator is used; strict flag-like and subcommand-like payload handling is held. Headless may have allowed tools after policy config; zero tools is never claimed, and no `--auto` or allow (bypass) flags are declared. Caller options are appended by Daintree only after the `{prompt}` value; with no terminator it is not proven that they become positional, and the headless form does declare `-p`.

## Official docs (pinned pages)

`cli/quickstart`, `cli/tui-mode`, `cli/headless-mode`, `customize/model-providers/top-level/openai` — document the TUI/one-shot and `apiBase` mechanism. They do not document the effective Flynn, no-fallback, high effort, or tool controls; those are held.

## Daintree docs (pinned copies, read before editing)

- `agent-brief.md` — `contributes.agents` is refused under `scope: "project"` (one of six refused contribution types), so this plugin is user-scope and omits `scope`; `engines.daintree` must be an open-ended lower bound, never a caret.
- `getting-started.md` — the user-scope manifest shape (`name`, `version`, `displayName`, `description`, `authors`, `engines`, `capabilities`, `contributes`) and the `$schema` form.
- `contribution-excerpt.txt` — the Agents contribution: required `id`/`name`/`command`/`color`/`iconId`; `command` as a bare PATH binary name; `executableNames` aliases a bare lowercase command claims by default; `packages` (npm/pypi); `initialPromptForm` requires both modes, `{prompt}` exactly once as a whole arg, `caveat` values `may-be-ignored` / `exits-after-reply`; `permissionBypassArgs` exists but is not used here; `supportsContextInjection` defaults to `false` (not set); no `detection` means a plain named terminal whose working/waiting state Daintree does not track.
- `schema-excerpt.txt` — `AgentContributionSchema` is `.strict()` (only the documented fields); `AgentPromptFormSchema` is `.strict()` with 1–20 args and exactly one whole-arg `{prompt}`; `initialPromptForm` is `.strict()` with both `interactive` and `headless` required.

## Manifest pins

- `$schema` is immutable at Daintree commit **65dbea3a71e9cf6dc4f312cea5387f400000689e**: `https://raw.githubusercontent.com/daintreehq/daintree/65dbea3a71e9cf6dc4f312cea5387f400000689e/schemas/plugin.schema.json`.
- `engines.daintree`: `>=0.54.0`.
- Exactly one capability (`agent:register`) and exactly one agent entry; `scope` omitted (user scope).

## Explicit holds

1. `resume` — not bound: the resume flag defaults to the latest session; no session-capture evidence.
2. Terminators — no `--`: pre-parse dispatch in the index; no unverified terminator is used.
3. Hooks — held.
4. Help-as-ready — held.
5. Slash dispatch — held.
6. Detection/readiness — held; readiness is static (manifest data only).
7. Strict flag/subcommand-like payloads — held.
8. Effective Flynn, no-fallback, high effort, tool controls — held (not in the pinned official docs).
9. Context injection, MCP, bypass/approval flags, native-path guesses, provider configuration, settings/prompt templating — not declared.
10. Caller suffix — Daintree only appends caller options after the `{prompt}` value; with no terminator it is not proven they become positional; the headless form does declare `-p`.
11. Offline gate — hold/refusal only: no CLI refusal or Daintree refusal is recorded or claimed.
