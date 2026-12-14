# Mojentic 4.0.0

Status: authorized by Stacey on 2026-12-14. One coordinated major release of all
six ports.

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
- After the release, move each 3.x consumer to `4.0` from the package registry,
  with its gates. Bedrock deploys to production on every push to `main`.
- Client repositories move under their own release rules, not under this plan.
