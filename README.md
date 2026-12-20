# digitalfrontier.continue

A user-scope Daintree plugin that registers the **Continue CLI** as a named, selectable agent. It is standalone and declarative: exactly one `agent:register` capability, exactly one agent entry, no code, no `dist/`, no `package.json`.

- Maintained by **Digital Frontier**.
- The CLI itself — `cn`, published as `@continuedev/cli` — is Continue's; the vendor is named here only as the CLI's provenance.

## Registration

| Manifest field | Value |
| --- | --- |
| `name` | `digitalfrontier.continue` |
| `authors` | Digital Frontier (role: Maintainer) |
| agent `id` | `continue` |
| `command` (executable) | `cn` |
| `executableNames` (alias) | `cn` |
| `packages.npm` | `@continuedev/cli` |
| `iconId` | `./icons/continue.svg` — an original simple abstract mark, not a vendor logo |
| `capabilities` | `["agent:register"]` (the only capability) |

`scope` is omitted on purpose: this is a user-scope plugin, and Daintree refuses `contributes.agents` under project scope. The `$schema` is pinned to Daintree commit `65dbea3a71e9cf6dc4f312cea5387f400000689e` (immutable), and `engines.daintree` is `>=0.54.0`.

## Declared launch behavior

Both modes of `initialPromptForm` are declared, matching the CLI's observed root:

| Mode | Form args | Behavior |
| --- | --- | --- |
| interactive | `["{prompt}"]` | A prompt is passed as a bare positional argument. A launch with no prompt adds nothing, so bare `cn` opens the TUI and `cn <prompt>` starts the TUI with that prompt. |
| headless | `["-p", "{prompt}"]` | One-shot print; `caveat: exits-after-reply`. Headless may have allowed tools after policy config; this plugin never claims zero tools and declares no `--auto` or allow flags. |

## Static readiness

This plugin declares no `detection`, no readiness probe, no hooks, and no state tracking: its readiness is **static** — the manifest data is all there is, and nothing is probed at load or launch. **Passive binary availability is a different thing:** Daintree may locate `cn` on `PATH` (or via the `packages` hint) at launch, which is passive availability, not a readiness probe — no process, output, or help is checked, and help output is not treated as readiness. Daintree launches `cn` as a plain named terminal whose working/waiting state it does not track.

## Package members (proposed, source-only)

No archive exists — nothing has been packaged. The proposed source-only package members are exactly:

- `plugin.json` — the manifest
- `icons/continue.svg` — the original simple abstract icon
- `README.md` — this file

`EVIDENCE.md` and `fixtures/` are repository documentation only; the root `.dntrignore` keeps them out of the package, and it also excludes `.claude/`, `.planning/` and `audit-logs/` as a clean future shipping policy (none of those folders is created or modified here).

## Held (deliberately not declared)

- **`resume`** — not bound: the CLI's resume flag defaults to the latest session, and there is no session-capture evidence.
- **Terminator** — no `--`: the CLI's index has pre-parse dispatch, so `--` is not claimed to prove global safety, and no unverified terminator is used. Strict flag-like and subcommand-like prompt payloads are held.
- **Hooks, help-as-ready, slash dispatch, readiness/detection** — held.
- **Context injection, MCP, permission bypass or approval flags, native-path guesses, provider configuration, settings/prompt templating** — not declared.
- **Model and tool behavior** — the pinned official CLI docs document the TUI/one-shot and `apiBase` mechanism only; the effective Flynn, no-fallback, high effort, and tool controls are not documented there and are held.
- **Caller suffix** — Daintree only appends caller options after the prompt value; with no terminator it does not prove they become positional, and the headless form does declare `-p`.
- **Offline gate** — hold/refusal only; no CLI refusal or Daintree refusal is recorded or claimed.

Pinned registry, source, and doc citations: `EVIDENCE.md`. Inert launch cases (not read by Daintree): `fixtures/launch-v1.json`.
