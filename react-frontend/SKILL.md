---
name: react-frontend
description: Build and maintain React/TypeScript web frontends.
version: 1.0.0
metadata:
  hermes:
    tags: [react, typescript, frontend, web, testing]
---

# React / TypeScript Frontend Engineering

## Scope and precedence

Activate for React components, application state, browser APIs, routing, frontend integration, and frontend tests. Follow `software-engineering` for universal code-quality rules and `ui-ux-design` for user-facing interaction and presentation when applicable. Follow repository-level instructions for framework and package choices; do not change the stack gratuitously.

## Inspect before changing

1. Identify React, TypeScript, bundler, router, test runner and styling versions from `package.json` and lockfile.
2. Inspect component composition, feature boundaries, API clients, state conventions and build scripts.
3. Check whether UI work is mock-backed or live-backed. Do not silently change that distinction.
4. Respect accessibility and responsive behavior established in the project.

## React architecture

- Prefer function components and hooks. Keep render calculations pure and side effects in appropriate effects or external data layers.
- Keep component state near its owner; derive redundant state rather than synchronizing copies.
- Use props for local composition, Context for limited cross-tree concerns, and a state library only for demonstrably complex shared state.
- Separate data access from rendering: components consume typed application services or hooks, not raw URLs or environment-dependent transport logic.
- Group code by feature; extract shared components only after real reuse emerges.
- Use stable keys derived from entity identity rather than array position where rows can be inserted, removed, or sorted.
- Treat asynchronous updates and effects as cancelable; clean up subscriptions, timers, event listeners and requests.
- Never store secrets in browser-delivered environment variables. Variables prefixed `VITE_` are public.

## TypeScript contracts

- Prefer `strict` mode and explicit domain types at external boundaries.
- Validate data from untrusted APIs at the boundary when runtime correctness depends on shape; compile-time types do not validate JSON.
- Avoid `any`, non-null assertions and large unions of partially valid states. Model loading, success and error states explicitly.
- Keep DTOs distinct from view-only presentation state when their responsibilities differ.
- Maintain stable API contracts and intentional error mappings across mocks and live implementations.

## UI implementation

- Use semantic HTML and native controls before inventing custom controls.
- Make all actions keyboard accessible, with visible focus and meaningful accessible names.
- Label form fields, report validation near controls and announce async status when relevant.
- Include loading, empty, error, offline and success states for data-dependent features.
- Use responsive layouts that avoid horizontal overflow and support narrow screens.
- Do not add animation, effects or dependencies unless they improve comprehension.

## Data and performance

- Prefer server-owned truth for tasks, agents, VM state and execution history; avoid optimistic claims of successful remote operations.
- Account for out-of-order responses, cancellation, reconnection and server errors.
- Avoid unnecessary rerenders with clear state ownership; use memoization only after a measurable or obvious benefit.
- Virtualize long lists only where justified by scale.
- Use explicit cleanup for WebSocket, SignalR, polling and event subscriptions.
- Keep integration clients replaceable for deterministic tests.

## Verification and handoff

- Run repository formatting, TypeScript checks, linting, tests and production build where available.
- Test critical interactions and edge states, not only static rendering.
- Manually verify keyboard, narrow viewport and loading/error states when browser tooling exists.
- Report what was validated versus assumed. Never claim a live integration was tested using a mock.
