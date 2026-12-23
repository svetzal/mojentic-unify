# Mojentic 4.0.1

Status: released on 2026-12-22, in all six ports, as authorized by Stacey that day.

## What 4.0.1 contains

A security release of the file tools. The `Security` section of each CHANGELOG has the
details. `PARITY.md`, "File sandbox", has the behaviour and the differences between the
ports.

## Release record

Each port passed its whole `.hone-gates.json` on the release commit, and CI was green
on all six release commits before the first one was published. Each fresh consumer
installed the published package and tried to leave the sandbox. Every try was refused.

| Port | Release commit | Release CI | Registry |
| ---- | -------------- | ---------- | -------- |
| Elixir | `e3d8721` | [51201724925](https://github.com/svetzal/mojentic-ex/actions/runs/51201724925) | [Hex 4.0.1](https://hex.pm/packages/mojentic/4.0.1) |
| Python | `53c951a` | [51201724829](https://github.com/svetzal/mojentic/actions/runs/51201724829) | [PyPI 4.0.1](https://pypi.org/project/mojentic/4.0.1/) |
| Rust | `b0c56fa` | [51201724818](https://github.com/svetzal/mojentic-ru/actions/runs/51201724818) | [crates.io 4.0.1](https://crates.io/crates/mojentic/4.0.1) |
| TypeScript | `1b4a4f2` | [51201725016](https://github.com/svetzal/mojentic-ts/actions/runs/51201725016) | [npm 4.0.1](https://www.npmjs.com/package/mojentic/v/4.0.1) |
| Kotlin | `f3b91a8` | [51201732179](https://github.com/svetzal/mojentic-kt/actions/runs/51201732179) | [Maven Central 4.0.1](https://repo1.maven.org/maven2/com/vetzal/mojentic/mojentic-core/4.0.1/) |
| Swift | `60fb833` | [51201723946](https://github.com/svetzal/mojentic-sw/actions/runs/51201723946) | [tag v4.0.1](https://github.com/svetzal/mojentic-sw/releases/tag/v4.0.1) |

Found during the release:

- A Kotlin consumer of the file tools must declare `okio` itself. `OkioFilesystemGateway`
  takes an okio `FileSystem`, but `mojentic-core` declares okio as `implementation`. It
  was the same in 4.0.0.
