# WIZZARD Physical Interaction Framework 1.0.0

[![Windows and Linux CI](https://github.com/KamilChmi/wizzard-physical-interaction/actions/workflows/wizzard-physical-interaction.yml/badge.svg?branch=main)](https://github.com/KamilChmi/wizzard-physical-interaction/actions/runs/50603582363)

I commissioned this Lua sample to demonstrate a server-side design problem: when two players reach for the same case, only one reservation may succeed. The state machine keeps the case tied to its network identity through carry, placement, storage and transfer. Portable and mocked tests verify those contracts; I have not verified them in a live FiveM session.

**Lua / CfxLua / OneSync · Public source · 99 automated cases passed on Windows and Linux**

[Read the state machine](resources/wizzard_interaction/core/interaction.lua) · [Inspect the test suites](tests/) · [CI results: 99 tests per OS](https://github.com/KamilChmi/wizzard-physical-interaction/actions/runs/50603582363)

## Quick start

Use [official Lua 5.4.9](https://www.lua.org/ftp/), or compatible Lua 5.4 locally. No GTA V, FiveM server or registration key is needed for these portable tests. From the repository root:

~~~sh
lua -v
lua tests/run.lua core
lua tests/run.lua mock
lua tests/run.lua all --junit wpi-results.xml
~~~

[Standalone Windows and Linux CI](https://github.com/KamilChmi/wizzard-physical-interaction/actions/runs/50603582363) checked 19 Lua files and passed 99 Lua cases per OS: 70 core, 15 mocked server and 14 mocked client. It also passed the synthetic PowerShell installer checks. See [the workflow](.github/workflows/wizzard-physical-interaction.yml).

## Architecture and documentation

- [Installation and controls](docs/INSTALL.md): isolated FiveM resource and optional PowerShell lab.
- [Architecture](docs/ARCHITECTURE.md): states, entity identity, concurrency, recovery, diagnostics and trade-offs.
- [Protocol](docs/PROTOCOL.md): packet directions, revisions, server observations and client presentation.
- [Verification](docs/VERIFICATION.md): completed testing and the remaining native FiveM gates.
- [Provenance](docs/PROVENANCE.md): source boundaries and contribution disclosure.

## Key engineering decisions

- **Reserve once.** The server handles requests in sequence. When two reach it with the same revision, the first valid reservation advances that revision; the second cannot claim the case against stale state.
- **Separate identity from its network address.** A logical case is not just a network number. The adapter checks the pinned entity and reconciles state without adopting an unrelated object.
- **Make interrupted transfers recoverable.** An offer retains the original holder until the intended recipient accepts. A recipient disconnect during the transfer leaves the case with its original holder rather than creating a second owner.
- **Use revisioned updates.** Snapshots reconcile clients that miss state changes; operation identifiers prevent a stale completion from finishing a newer action.

## Repository layout

~~~text
resources/wizzard_interaction/
  fxmanifest.lua
  core/                   portable Lua model, request guard, state machine
  shared/                 synthetic demo constants and protocol names
  server/                 OneSync observations, transport and recovery
  client/                 replica, input, animation, attachment and diagnostics
tests/                    pure Lua and separately marked mocked adapters
examples/                 isolated cfg and optional stock spawn helper
scripts/                  stage/launch an isolated Windows lab
tools/lua/                pinned CI toolchain build recipe
.github/workflows/        hosted Lua matrix, not a FiveM runtime test
~~~

**Evidence boundary.** Portable logic and mocked adapters do not verify GTA physics, native animation or a live two-client session. The isolated lab uses stock models at runtime, does not bundle game assets and requires OneSync; logical server ownership is distinct from control of a streamed entity. No production anti-cheat, framework, database or persistent inventory is supplied.

This sample does not contain Imperial Fire Department, Imperial Roleplay or FORSAKEN source or assets. [Provenance and license scope](docs/PROVENANCE.md).
