# AGENTS.md — AI Coding Agent Guidelines (`@qozara/google-auth-monorepo`)

This document defines operational guidelines, security constraints, and verification commands for AI coding agents working on **`google-auth`**.

---

## Critical Repository Invariants (Do Not Break)

1. **Zero-Dependency Core & React Separation**:
   - Keep core session management (`GoogleSessionStore`, scope normalization, expiry guards) dependency-free and SSR/test-safe (`localStorage` with in-memory fallback).
   - Keep React 18/19 bindings isolated to the `@qozara/google-auth/react` entrypoint.

2. **Strict Expiry & Scope Enforcement (Security-First)**:
   - Always enforce expiry safety buffers in `getValidAccessToken()` and preserve decoupled identity vs. Drive/Sheets scope tracking.
   - Run `npm audit --audit-level=high`, `gitleaks`, and `semgrep` (via `verify-gates.sh`) before committing or pushing. Never commit real OAuth client secrets or `.env` files.

3. **Test-Driven Development (`Red -> Green -> Refactor`)**:
   - Write failing Vitest / React Testing Library tests in `packages/google-auth/tests/` before modifying production code; never skip or weaken assertions.

4. **GitFlow Branching & Zero Path Leakage**:
   - Never commit or push directly to `main`; use `feature/<name>`, `fix/<name>`, `refactor/<name>`, or `chore/<name>`.
   - Never leak absolute workstation paths (OS user home directories or `file:///`) into tracked files.

---

## Verification Command Registry

```bash
# Deterministic SDLC quality gates
~/.config/agent-harness/core/scripts/verify-gates.sh "$(pwd)"

# Typecheck, lint, tests, and build
npm run check
npm run lint
npm test
npm run build
```

---

## Key File Map

| System Component | File Path |
| :--- | :--- |
| Google Auth Core & React Package | `packages/google-auth/` |
| Package Source & Tests | `packages/google-auth/src/`, `packages/google-auth/tests/` |
| Package Manifest & Scripts | `package.json` |
