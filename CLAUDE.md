# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Note

`AGENTS.md` is the canonical, detailed rulebook for this repo (code quality rules, changelog format, provider-adding checklist, release process, parallel-agent git rules). Read it for any non-trivial task. This file summarizes the essentials and the big-picture architecture; where the two overlap, `AGENTS.md` wins.

## Commands

Run all commands from the repo root unless noted.

- `npm install` — install all workspace dependencies.
- `npm run build` — build all packages (ordered: tui → ai → agent → coding-agent → mom → web-ui → pods).
- `npm run check` — Biome (lint + format with `--write`, errors on warnings) + `tsgo --noEmit` + web-ui's own `tsc` check. **Required before committing after code changes.** Does NOT run tests. Note: `check` for web-ui needs `npm run build` to have run first (it consumes compiled `.d.ts` files).
- `./test.sh` — run the full test suite with all API keys/auth stripped from the environment (skips LLM-dependent tests). Backs up and restores `~/.pi/agent/auth.json`. This is what CI-equivalent local testing uses.
- `./pi-test.sh [args]` — run the `pi` coding agent from source (tsx, no build). Add `--no-env` to run with API keys unset.

### Running a single test

Tests use Vitest. Run them **from the package root**, not the repo root:

```bash
cd packages/ai
npx tsx ../../node_modules/vitest/dist/cli.js --run test/specific.test.ts
```

### Agent-specific command rules (from AGENTS.md)

- After code changes, run `npm run check` and fix all errors, warnings, and infos before committing.
- Do NOT run `npm run dev`, `npm run build`, or `npm test` unless explicitly asked.
- Only run specific tests when the user instructs.
- A husky `pre-commit` hook runs `npm run check` and re-stages formatted files. `git commit --no-verify` is forbidden.

## Architecture

A TypeScript ESM monorepo (npm workspaces, Node ≥20) of layered packages for building LLM agents. All packages are published under `@mariozechner/*` and share a single lockstep version number (currently `0.53.0`) — every release bumps all packages together.

The dependency layering, bottom to top:

```
tui ──┐
       ├─> coding-agent ─> mom
ai ──> agent ──┘
ai ──> web-ui
ai ──> pods
```

### packages/ai — `@mariozechner/pi-ai`
The unified multi-provider LLM layer. Everything else that talks to an LLM goes through here.
- `types.ts` — central type system: `Api` union, `KnownProvider`, `Model`, `StreamOptions`/`ApiOptionsMap`, and the standardized streaming event types (`text`, `tool_call`, `thinking`, `usage`, `stop`).
- `providers/` — one file per provider/API (anthropic, google, openai-completions/responses, bedrock, vertex, azure, copilot, etc.). Each exports a `stream<Provider>()` returning an `AssistantMessageEventStream` plus message/tool conversion. `register-builtins.ts` wires them into the registry.
- `stream.ts` — the public entry: credential detection (`getEnvApiKey`), `mapOptionsForApi` (maps the unified `SimpleStreamOptions` to provider options), and the `streamFunctions` dispatch map.
- `models.generated.ts` — generated model catalog (gitignored from lint/format). Regenerated via `scripts/generate-models.ts`. Only tool-calling-capable models are included.
- Key feature: **cross-provider handoffs** — a serialized context from one provider can be continued on another.
- **Adding a new provider touches many files in a fixed sequence — follow the detailed checklist in `AGENTS.md` ("Adding a New LLM Provider"), including the full list of test files every provider must be added to.**

### packages/agent — `@mariozechner/pi-agent-core`
Stateful agent runtime built on `pi-ai`. Tool execution + event streaming + state management. Core distinction: `AgentMessage` (app-facing, extensible via declaration merging, includes custom message types) vs. the underlying LLM messages. `agent-loop.ts` drives the prompt→tool-call→tool-result cycle; `agent.ts` is the subscribable `Agent` class.

### packages/coding-agent — `@mariozechner/pi-coding-agent` (the `pi` CLI)
The flagship: a minimal terminal coding harness. Designed to be extended rather than forked.
- Runs in four modes (`src/modes/`): **interactive** (TUI), **print/JSON** (`print-mode.ts`), **RPC** (process integration), and an **SDK** (`core/sdk.ts`) for embedding.
- `src/core/` is the heart: `agent-session.ts` (session orchestration), `session-manager.ts`, `settings-manager.ts`, `auth-storage.ts`, `model-resolver.ts`/`model-registry.ts`, `compaction/` (context compaction), `extensions/`, `skills.ts`, `prompt-templates.ts`, `slash-commands.ts`, `keybindings.ts`, `system-prompt.ts`, and the built-in `tools/` (bash, read, write, edit, find, grep, ls).
- Extensibility surfaces — Extensions (TypeScript), Skills (CLI tools), Prompt Templates, Themes — bundled and shared as "Pi Packages" via npm/git. Philosophy: **keep the core minimal; new features belong in extensions, not the core** (see CONTRIBUTING.md).

### packages/tui — `@mariozechner/pi-tui`
The terminal UI framework behind interactive mode. Differential rendering (only redraws changes), synchronized output via CSI 2026 (flicker-free), bracketed paste, inline images (Kitty/iTerm2), autocomplete. Components in `components/`; input handling in `editor-component.ts`, `keys.ts`, `keybindings.ts`, `stdin-buffer.ts`, `kill-ring.ts`, `undo-stack.ts`.

### packages/mom — `@mariozechner/pi-mom`
Self-managing Slack bot that delegates to the pi coding agent. Runs over Slack Socket Mode with full bash access, ideally in a Docker sandbox. See `packages/mom/docs/`.

### packages/web-ui — `@mariozechner/pi-web-ui`
Web components (mini-lit + Tailwind v4) for browser chat UIs on top of `pi-ai`/`pi-agent-core`. IndexedDB storage, CORS proxy, artifacts, attachment extraction. Built separately with `tsc` (excluded from the root `tsgo` check, hence the extra `cd packages/web-ui && npm run check`).

### packages/pods — `@mariozechner/pi`
CLI to deploy/manage vLLM on remote GPU pods with auto tool-calling config and OpenAI-compatible endpoints.

## Conventions

### Code quality (from AGENTS.md)
- Avoid `any` unless truly necessary; check `node_modules` for real external type defs rather than guessing.
- **Never use inline/dynamic imports** — no `await import(...)`, no `import("pkg").Type` in type positions. Always top-level standard imports.
- Don't remove/downgrade code to silence type errors from outdated deps — upgrade the dep instead.
- Ask before removing functionality that looks intentional.
- **All keybindings must be configurable.** Never hardcode `matchesKey(keyData, "ctrl+x")`; add defaults to `DEFAULT_EDITOR_KEYBINDINGS` or `DEFAULT_APP_KEYBINDINGS`.

### Formatting (biome.json)
Tab indentation (width 3), line width 120. `noExplicitAny` and `noNonNullAssertion` are off; `useConst` is enforced. Biome is the source of truth — run `npm run check`, don't hand-format.

### Path aliases
`tsconfig.json` maps every `@mariozechner/pi-*` import to that package's `src/` so cross-package imports resolve to source during typecheck. Use the published package name in imports, not relative paths across packages.

### Changelogs
Each package has its own `packages/*/CHANGELOG.md`. New entries go under `## [Unreleased]` only, appended to existing subsections (`Breaking Changes`, `Added`, `Changed`, `Fixed`, `Removed`). Released version sections are immutable. Read the full `[Unreleased]` block before adding. **Contributors do not edit CHANGELOGs — maintainers do** (CONTRIBUTING.md); the release script finalizes them.

### Commits & git (parallel-agent safety — from AGENTS.md)
Multiple agents may share a worktree. **Never** use `git add -A`/`git add .`, `git reset --hard`, `git checkout .`, `git clean -fd`, `git stash`, `git push --force`, or `git commit --no-verify`. Stage only the specific files you changed (`git add <path>`), verify with `git status` first. Include `fixes #<n>` / `closes #<n>` when an issue/PR is related. Resolve rebase conflicts only in your own files; abort and ask if a conflict is in a file you didn't touch.

### Style
Short, concise, technical prose. No emojis in commits, issues, PR comments, or code. No cheerful filler.

### Releasing
`npm run release:patch` (fixes + features) or `npm run release:minor` (API breaking changes). No major releases. The script handles version bump, CHANGELOG finalization, commit, tag, publish, and re-adding `[Unreleased]` sections.

## CI

`.github/workflows/ci.yml` runs on push/PR to `main`: `npm ci` → `npm run build` → `npm run check` → `npm test` on Node 22, with system deps installed (cairo/pango/jpeg/gif/rsvg for canvas, plus `fd` and `ripgrep` which the coding-agent's find/grep tools shell out to).
