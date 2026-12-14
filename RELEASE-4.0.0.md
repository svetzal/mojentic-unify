# Mojentic 4.0.0

Status: released on 2026-12-14, in all six ports, as authorized by Stacey that day.

## Why a major version

OpenAI's newer reasoning models accept function tools only on the Responses API.
Mojentic had fallen behind. 4.0.0 makes Responses the default for the OpenAI
gateway and makes Chat Completions the legacy choice. A caller that uses the
OpenAI gateway with another OpenAI-compatible server must now select Chat
Completions, so this is a breaking change.

## What 4.0.0 contains

Every port implements all of it.

1. **OpenAI Responses API by default.** `OPENAI-RESPONSES.md`.
2. **Reasoning controls aligned: native or nothing.** `PARITY.md`, "Reasoning
   controls by provider". Anthropic applies to Python, Swift and Kotlin. The
   oMLX change applies to Swift.

Not in 4.0.0: pluggable compaction
([#6](https://github.com/svetzal/mojentic-unify/issues/6)).

## Rules for every port

- The contracts in this repository are binding. Report a gap or an ambiguity. Do
  not decide a contract change inside a port. Elixir's behaviour is the reference
  where a contract is silent.
- Elixir lands first. The other five follow.
- Work lands on the port's `main`, one port per commit. Run the whole
  `.hone-gates.json` before every landing.
- Replace the 3.0.0 authorization section in the port's `AGENTS.md` with a short
  pointer to this file.
- The CHANGELOG `Unreleased` section lists every change since the last release,
  with breaking changes and migration steps first.
- Copy the fixtures from `fixtures/openai_responses/` unchanged.

## Release

Release only when all six ports are ready, so 4.0.0 means the same features
everywhere. A port is ready when:

- its gates pass and CI is green on `main`
- each decision in `OPENAI-RESPONSES.md` and each reasoning rule has a test
- its live example completes a two-round tool call on `gpt-6.2-sol` and
  `gpt-6.3-astra`, ordinary and streaming

Then release each port with the process in its `AGENTS.md`. Move every version
constant with the manifest: 3.0.0 shipped with three of them wrong at first.
Verify each published package with a fresh consumer install, and record the
result in this file.

## Consumers

Found on 2026-12-14 by a search of the manifests under `~/Work/Projects`:

| Consumer | Requirement | Effect of publishing 4.0.0 |
| -------- | ----------- | -------------------------- |
| `zk-chat`, `image-namer` | `mojentic>=3.0.0` | a fresh install takes 4.0.0 at once |
| `context-mixer` | `mojentic>=1.0.0` | a fresh install takes 4.0.0 at once |
| `bedrock`, `bedrock-workshop`, `epilogue-tracker`, `gilt-cli`, `mailctl-cli`, `microgentic`, `context-mixer2`, `parite-cli` | 3.x range | none until the range moves |
| `usher` | 1.5 | none |

- Before Python 4.0.0 is published, check the three projects with open ranges.
  Checked on 2026-12-14 with the 4.0 code: the test suites of all three pass, and
  each creates the gateway for OpenAI itself. `zk-chat` sets `temperature` to 1.0 for
  every model, which some OpenAI models reject on the Responses API. Remove that
  setting when it moves to 4.0.
- A consumer that points the gateway to another OpenAI-compatible server must select
  Chat Completions. Augure serves `/responses`, but it streams the answer even when the
  request does not ask for a stream (checked on 2026-12-14). Mojentic's ordinary calls
  cannot read that.
- After the release, move each 3.x consumer to `4.0` from the package registry,
  with its gates. Bedrock deploys to production on every push to `main`.
- Client repositories move under their own release rules, not under this plan.

## Release record

Each port passed its whole `.hone-gates.json` on the release commit, and CI was green
on all six release commits before the first one was published.

| Port | Release commit | Release CI | Registry | Fresh consumer check |
| ---- | -------------- | ---------- | -------- | -------------------- |
| Elixir | `ce3b828` | [49400505372](https://github.com/svetzal/mojentic-ex/actions/runs/49400505372) | [Hex 4.0.0](https://hex.pm/packages/mojentic/4.0.0) | New Mix project on Linux resolved 4.0.0; both OpenAI gateways load |
| Python | `73e6dda` | [49400511283](https://github.com/svetzal/mojentic/actions/runs/49400511283) | [PyPI 4.0.0](https://pypi.org/project/mojentic/4.0.0/) | New venv installed 4.0.0; the default API is `responses` |
| Rust | `d0ed3e6` | [49400515363](https://github.com/svetzal/mojentic-ru/actions/runs/49400515363) | [crates.io 4.0.0](https://crates.io/crates/mojentic/4.0.0) | New Cargo project resolved 4.0.0, built and ran |
| TypeScript | `223fc6f` | [49400518686](https://github.com/svetzal/mojentic-ts/actions/runs/49400518686) | [npm 4.0.0](https://www.npmjs.com/package/mojentic/v/4.0.0) | New npm project installed 4.0.0; the default API is `responses` |
| Kotlin | `ea5003d` | [49400528348](https://github.com/svetzal/mojentic-kt/actions/runs/49400528348) | [Maven Central 4.0.0](https://repo1.maven.org/maven2/com/vetzal/mojentic/mojentic-core/4.0.0/) | `tests/distribution` consumer against Maven Central: 7 tests pass |
| Swift | `b3d1bb7` | [49400522322](https://github.com/svetzal/mojentic-sw/actions/runs/49400522322) | [tag v4.0.0](https://github.com/svetzal/mojentic-sw/releases/tag/v4.0.0) | New SwiftPM package resolved 4.0.0; `Mojentic.version` is 4.0.0 |

Found during the release:

- Swift's first CI run with the Responses work failed on Linux. The library streams
  correctly there, checked against a real HTTP server. The new tests streamed through a
  custom `URLProtocol`, whose bytes FoundationNetworking does not give to a task
  delegate. On Linux they now use the line transport.
- TypeScript's release run shows a failure. The npm publish passed. Its documentation
  job did not find the artifact that it had uploaded, and a rerun then found two. A
  manual run of the workflow deploys the documentation.
