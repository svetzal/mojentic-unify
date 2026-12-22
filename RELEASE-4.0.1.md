# Mojentic 4.0.1

Status: prepared, not released. **Do not push any port before the release.** The
repositories are public and 4.0.0 has the faults, so a push shows them to everyone.
Stacey decides when it goes out.

## What 4.0.1 contains

A security release of the file tools, in all six ports. The `Security` section of each
CHANGELOG has the details. `PARITY.md`, "File sandbox", has the behaviour and the
differences between the ports.

## Release

1. In each port, fetch and check that `origin/main` has nothing new. If it has, rebase
   the local commits and run the whole `.hone-gates.json` again.
2. If the day is not the date of the 4.0.1 heading in the CHANGELOG, correct it.
3. Push `main` of all six ports in one go. Wait until CI is green on all six release commits.
4. Release each port at once with the process in its `AGENTS.md`.
5. Verify each published package with a fresh consumer install.
6. Push this repository, with the six new submodule commits and the record below.
7. Consider a GitHub security advisory for each port, for people on older versions.

## Release record

Each port passed its whole `.hone-gates.json` on the release commit.

| Port | Release commit | Release CI | Registry | Fresh consumer check |
| ---- | -------------- | ---------- | -------- | -------------------- |
| Elixir | `e3d8721` | | | |
| Python | `53c951a` | | | |
| Rust | `b0c56fa` | | | |
| TypeScript | `1b4a4f2` | | | |
| Kotlin | `f3b91a8` | | | |
| Swift | `60fb833` | | | |
