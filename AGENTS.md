# AGENTS.md — AI Coding Agent Guidelines (`@qozara/google-auth-monorepo`)

This document defines operational guidelines, security constraints, and verification commands for AI coding agents working on **`google-auth`**.

---

## Critical Repository Invariants (Do Not Break)

1. **Zero-Dependency Core & React Separation**:
   - Keep core session management (`GoogleSessionStore`, scope normalization, expiry guards) dependency-free and SSR/test-safe (`localStorage` with in-memory fallback).
   - Keep React 18/19 bindings isolated to the `@qozara/google-auth/react` entrypoint.

2. **Strict Expiry & Scope Enforcement (Security-First)**:
   - Always enforce expiry safety buffers in `getValidAccessToken()` and preserve decoupled identity vs. Drive/Sheets scope tracking.
   - Run `npm audit --audit-level=high` before committing or pushing (and optional maintainer tooling such as `gitleaks`, `semgrep`, or `verify-gates.sh` if installed). Never commit real OAuth client secrets or `.env` files.

3. **Test-Driven Development (`Red -> Green -> Refactor`)**:
   - Write failing Vitest / React Testing Library tests in `packages/google-auth/tests/` before modifying production code; never skip or weaken assertions.

4. **GitFlow Branching & Zero Path Leakage**:
   - Never commit or push directly to `main`; use `feature/<name>`, `fix/<name>`, `refactor/<name>`, or `chore/<name>`.
   - Never leak absolute workstation paths (OS user home directories or `file:///`) into tracked files.

---

## Verification Command Registry

```bash
# Standard baseline verification (required for all contributors)
npm run check
npm run lint
npm test
npm run build
npm audit --audit-level=high

# Optional maintainer SDLC quality gates (if qozara/agent-harness is installed)
# ~/.config/agent-harness/core/scripts/verify-gates.sh "$(pwd)"
```

---

## Key File Map

| System Component | File Path |
| :--- | :--- |
| Google Auth Core & React Package | `packages/google-auth/` |
| Package Source & Tests | `packages/google-auth/src/`, `packages/google-auth/tests/` |
| Package Manifest & Scripts | `package.json` |

---

## Infrastructure (`qozara/infra`)

- This repository is a pure npm library package with **no** `qozara/infra` stack, Cloudflare DNS, Vercel project, or R2 resources.
- If a hosted docs site, demo app, or custom domain is ever added, onboard it declaratively via a new isolated stack under `qozara/infra/stacks/<name>/` (reusing `modules/qozara-app`).
