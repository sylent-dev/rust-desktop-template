# Facts for the agents

The facts of this project that the shared review agents read: their method and the rules of each ecosystem live in [claude-skills](https://github.com/sylent-dev/claude-skills), installed in `~/.claude/agents/` and `~/.claude/agent-references/`. One `##` section per topic: an agent runs `grep -n '^## ' docs/agents.md`, then reads only its sections, and applies its generic rule when one is missing. When a fact here contradicts a rule of an ecosystem file, this file wins.

A fact already written elsewhere is referred to, not copied. Sections read so far: `dependency-reviewer` reads Project, Stack, Reviewed files, Read when and Dependencies; `code-reviewer` reads Project, Stack, Reviewed files, Read when and Code review.

The sections below describe the template; a new project replaces the placeholders (`<…>`) with its own facts as they become known, and keeps the others true when it adds a dependency, a workflow or a check.

## Project

<What the application does, for whom, and how they run it (one or two sentences, from `specs.md`).> Released as archives for Linux, Windows and macOS (`CLAUDE.md`, Releases). What is at stake: <what a broken dependency would cost the users (an external service and its guardrails, their files, their accounts)>; what installs code on the user's machine.

## Stack

- Type: desktop application, released as an executable per system (`CLAUDE.md`, Releases).
- Languages: Rust (egui and eframe), Fluent for the texts (`locales/`).
- Dependency ecosystems: `cargo`, `rust-toolchain`, `github-actions` (`.github/dependabot.yml`).

## Reviewed files

`src/` (with its tests), `Cargo.toml`, `rust-toolchain.toml`, `deny.toml`, `about.toml`, `.github/` (`CLAUDE.md`, Code review).

## Code review

- Checks: `cargo clippy --workspace --all-targets --all-features -- -D warnings` and `cargo test --workspace --all-features`.
- Critical code: <what a quiet mistake would cost most, named with its modules>; in every project, the guardrails of an external service, the matching of outside data and what installs code on the user's machine (`CLAUDE.md`, Code review).
- The recorded numbers of the ignored tests of measures, and the files a tool of the project generates, stay the same in a refactoring.
- Code of one system: `scripts/clippy-windows.sh` and `scripts/clippy-macos.sh` lint it from Linux; the tests of the CI run on Linux only.
- Texts: in `locales/`, with the same variables in every language.

## Read when

- A version upgrade set aside, or one to note for later: `backlog.md`.
- A hand test to name: `docs/tests/README.md`, by system (`linux/`, `windows/`, `macos/`).
- The libraries and why each one is there: `docs/technical-choices.md`.
- <An external service the application calls (a crate of the network): its usage note, `docs/<service>-usage.md`.>

## Dependencies

- Manifests: `Cargo.toml` at the root; `[target.'cfg(target_os = "linux")'.dependencies]` holds `winit` (the X11 backend of the window); `[dev-dependencies]` run in the tests only. `rust-toolchain.toml` pins the Rust that builds the releases (Dependabot proposes the next one); `rust-version` is the minimum (`CLAUDE.md`, Development).
- CI (`.github/workflows/ci.yml`): format, Clippy and tests on Linux, Clippy on Windows and for macOS from Linux, the minimum Rust version; skipped when only Markdown files and `docs/` change. The tests never run on Windows or macOS.
- Release workflow (`.github/workflows/release.yml`): on a pull request that changes `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`, `deny.toml`, `about.toml`, `about.hbs` or the workflow itself, it checks the advisories and the licenses (`cargo deny --locked check advisories licenses`, `cargo about`) and builds the four archives: read its result too, above all for a crate of one system.
- Advisories workflow (`.github/workflows/advisories.yml`): `cargo deny --locked check advisories` every day, not on the pull requests; `deny.toml` lists the advisories ignored, each with its reason and when to remove it.
- Licenses: `deny.toml` (each license one the application may ship under its own, MIT OR Apache-2.0), with `accepted` of `about.toml` kept the same.
- Actions: each one pinned to a commit with its version in a comment; `.github/scripts/pinned-actions.sh`, run by the CI, fails on a tag or a branch.
- Move together: `egui` and `eframe` share one version, and `winit` follows the one of `eframe`; `fluent-syntax` follows the one of `fluent-bundle`. The comments of `Cargo.toml` are the source.
- Sensitive, and their hand test (`docs/tests/`): the clipboard (the `clipboard` feature of `eframe`, checked in the CI by `.github/scripts/system-clipboard.sh`), the window (`eframe`, `winit`): a copy pasted in another application, the window opened on each system.
- Turned off on purpose: the default features of `eframe`, `egui` and `simplelog` (`default-features = false`); the features kept are chosen in `Cargo.toml`, with their reasons.
