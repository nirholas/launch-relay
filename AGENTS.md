# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

launch-relay is a Node.js CLI and SDK that launches coins on Robinhood Chain venues (PAIR, Virtuals, Pons and other launchpads discovered on chain) or in Uniswap V2, V3 and V4 pools you open, and can drive them from an event source such as pump.fun graduations. Dry run is the default; live mode needs `--live`, `LAUNCH_RELAY_ARMED=1` and a per-launch approval. It holds private keys, so never weaken a budget, rule or approval check.

- Source: https://github.com/nirholas/launch-relay
- Primary language: JavaScript
- License: Other (see the LICENSE file)

## Repository layout

- `bin/launch-relay.js`: the CLI
- `src/`: engine, rules, budget, approvals, `sources/`, `targets/`, `wallets/`, `chains/robinhood/` (venue catalog and pools)
- `contracts/`: Solidity source and committed compiled artifacts
- `site/`: static website built from the same code (`npm run site:build`)
- `test/`: vitest suite
- `tools/`: venue discovery, contract build and site scripts
- `examples/`, `docs/`, `deploy/`, `plugins/launch-relay/` (Claude Code skill)
- `index.d.ts`: public TypeScript declarations

Tests live in `test/`. Add or update a test next to the code you change.

## Setup

Node `^22.20.0 || >=24.5.0`.

```bash
npm install
```

## Commands

| Task | Command |
|---|---|
| start | `npm start` |
| test | `npm test` |
| lint | `npm run lint` |
| typecheck | `npm run typecheck` |
| build image | `docker build .` |
| site | `npm run site:build` then `npm run site:smoke` |

Run the test and lint commands above before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Conventions

- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read `CONTRIBUTING.md` before opening a pull request.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/launch-relay/issues
- Questions and ideas: https://github.com/nirholas/launch-relay/discussions
- Security issues: report privately at https://github.com/nirholas/launch-relay/security/advisories/new, never in a public issue.
