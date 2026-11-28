---
name: ui-ux-design
description: Design accessible, responsive, usable app interfaces.
version: 1.0.0
metadata:
  hermes:
    tags: [ui, ux, accessibility, design-system, responsive]
---

# UI / UX Design

## Scope

Activate for screens, information architecture, workflows, interaction models, visual styling, accessibility and responsive layouts. Complement the frontend technology skill; do not duplicate React or backend implementation rules.

## Establish context

1. Identify the users, their principal tasks, the environment and constraints.
2. Review existing design tokens, components, layouts and screenshots before changing visual language.
3. Identify primary and secondary actions, information urgency, failure modes and potentially destructive operations.
4. Preserve visual consistency unless a redesign is explicitly requested.

## Information architecture

- Organize around user goals rather than internal service topology alone.
- Make the primary action and current operational state immediately discoverable.
- Use clear navigation labels, predictable destinations and consistent page structure.
- Prioritize essential status, failures and pending approvals; keep secondary diagnostics accessible without drowning core tasks.
- Prefer progressive disclosure rather than putting every control on one page.
- Distinguish observed data from estimated, stale, synthetic or unavailable data.

## Visual system

- Define reusable tokens for spacing, typography, color, radius, elevation and breakpoints.
- Maintain a consistent hierarchy with concise headings, restrained emphasis and ample whitespace.
- Use color alongside text or icons for status; never encode important meaning in color alone.
- Use contrast appropriate to text and controls; verify rather than assume compliance.
- Prefer a small cohesive component vocabulary over a library of one-off styles.
- Avoid decorative gradients, heavy shadows, excessive motion and misleading 'live' indicators.

## Interaction design

- Provide immediate feedback for interactions and distinguish accepted requests from completed operations.
- Design explicit states for idle, loading, empty, populated, stale, offline, denied, error and success when relevant.
- Require confirmation for destructive or high-impact actions; name the exact target and consequence.
- Design pending approval workflows that show command/context, scope and expiry, and never silently auto-approve.
- For generated text, allow review and editing before execution; provide copy and submit as separate steps.
- Error messages explain what failed and an actionable next step without leaking secrets or internal details.

## Accessibility and responsiveness

- Design for keyboard-only use and predictable tab/focus order.
- Prefer semantic controls, visible focus rings, descriptive labels and accessible status announcements.
- Keep touch targets usable and text scalable.
- Verify at desktop and mobile widths, including long content and translated strings.
- Honor reduced-motion preferences when motion is present.

## Review workflow

1. Sketch layout and hierarchy before styling complex screens.
2. Build with existing tokens and components where available.
3. Check all interactive states and critical workflows.
4. Inspect actual rendering using browser tooling when possible; correct overflow, spacing, alignment and legibility.
5. Record accessibility and usability limitations explicitly if testing is unavailable.

## Deliverable standard

A completed UI should communicate where the user is, what is happening, what can be done next, and whether an action succeeded—without requiring them to infer it from visual decoration.
