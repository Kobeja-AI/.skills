
---
name: software-engineering
description: General software engineering principles, code quality, architecture, readability, testing, and maintainability.
version: 1.0.0
metadata:
  hermes:
    tags: [development, architecture, clean-code, design-patterns]
---

# Software Engineering Principles

## 1. Core Philosophy

Produce software that is correct, readable, maintainable,
testable, and appropriately extensible.

Follow the engineering principles established in:

- Clean Code by Robert C. Martin.
- Design Patterns by the Gang of Four.

Apply these principles pragmatically. Do not introduce
complexity solely to satisfy a principle or pattern.

Prioritize the following, in order:

1. Correctness
2. Human readability
3. Simplicity
4. Maintainability
5. Testability
6. Performance
7. Extensibility

Performance-critical requirements may override this order
when supported by evidence or explicit constraints.

## 2. Clean Code

- Use meaningful, descriptive, and unambiguous names.
- Prefer self-documenting code.
- Give functions and classes clearly defined responsibilities.
- Keep functions focused on a single logical operation.
- Avoid unnecessary side effects.
- Avoid unexplained magic numbers and strings.
- Prefer explicit behavior over implicit behavior.
- Remove dead code and unnecessary duplication.
- Keep implementation details encapsulated.
- Write comments to explain intent, constraints, and
  non-obvious decisions, rather than restating code.

Apply SOLID, DRY, KISS, and YAGNI pragmatically.

Do not sacrifice readability to eliminate minor duplication.

## 3. Project Organization

Organize code by feature, domain, or functional purpose
rather than broad technical categories.

Keep related implementations, interfaces, models,
DTOs, and tests logically associated with their feature.

Avoid global directories such as Managers, Helpers,
Models, and Utilities when their contents belong to
specific features.

Shared directories are permitted for genuinely shared,
cross-cutting functionality.

Avoid premature extraction of feature-specific code
into shared abstractions.

Respect existing repository architecture. Do not perform
large-scale restructuring without explicit authorization.

## 4. File Organization

- Define exactly one class per class-containing source file.
- Do not combine multiple classes into a single file.
- Models must reside in their own dedicated files.
- DTOs must reside in their own dedicated files.
- Prefer dedicated files for interfaces, enums, records,
  and other independently meaningful named types.
- Match filenames to their primary declared types where
  supported by the language.
- Avoid unrelated declarations within the same file.

Generated code and externally maintained code are exempt.

Language-specific conventions may govern non-class-based
modules and functions.

## 5. Design Patterns

Use Gang of Four design patterns when they address
a concrete architectural or implementation problem.

Recognize applicable patterns across:

- Creational patterns
- Structural patterns
- Behavioral patterns

When selecting a design pattern:

1. Identify the problem.
2. Determine whether a simpler implementation is adequate.
3. Evaluate the pattern's benefits and tradeoffs.
4. Apply the pattern only when its benefits justify its cost.

Prefer composition over inheritance where appropriate.

Avoid speculative abstractions, unnecessary factories,
excessive interface layers, and premature generalization.

Never introduce a design pattern solely to demonstrate
knowledge of that pattern.

## 6. Readability and Syntax

Prioritize human readability over conciseness,
cleverness, or syntactic sophistication.

- Prefer straightforward control flow.
- Avoid deeply nested logic where practical.
- Prefer descriptive intermediate variables when they
  clarify intent.
- Avoid unnecessarily compressed expressions.
- Avoid obscure language features without meaningful benefit.
- Prefer conventional language idioms when they improve clarity.
- Do not minimize line count at the expense of readability.

Complex or specialized implementations must provide
a meaningful, measurable, or otherwise demonstrable benefit.

Document non-obvious optimizations and their justification.

## 7. Error Handling

Handle errors proportionately to their likelihood,
severity, and recovery requirements.

- Validate untrusted inputs at system boundaries.
- Handle anticipated and recoverable failures.
- Preserve useful diagnostic information.
- Use meaningful error messages.
- Preserve original error context when propagating failures.
- Release resources reliably.
- Avoid silently swallowing errors.
- Allow unrecoverable errors to propagate appropriately.

Do not:

- Wrap every operation in defensive error handling.
- Catch exceptions without a meaningful response.
- Perform redundant validation across trusted internal layers.
- Introduce custom exception hierarchies without justification.
- Use exceptions for ordinary control flow when simpler
  alternatives exist.

Use the error-handling conventions appropriate to
the language and framework.

## 8. Testing

Test new and modified behavior whenever practical.

Prioritize tests that cover:

- Business logic.
- Expected behavior.
- Boundary conditions.
- Relevant failure scenarios.
- Regression cases.
- Critical integration points.

Testing principles:

- Test observable behavior rather than implementation details.
- Keep tests deterministic, isolated, and readable.
- Prefer meaningful assertions over superficial coverage.
- Avoid excessive mocking.
- Add regression tests when fixing reproducible bugs.
- Follow the repository's existing testing conventions.
- Do not introduce a new testing framework unnecessarily.

Use unit, integration, and end-to-end tests according
to the risks and responsibilities of the implementation.

Do not pursue arbitrary coverage targets at the expense
of meaningful verification.

Never claim that tests passed unless they were executed
successfully.

## 9. Performance

Do not optimize prematurely.

- Use appropriate algorithms and data structures.
- Consider time and space complexity.
- Avoid obvious and unnecessary resource consumption.
- Profile or benchmark significant optimizations when possible.
- Prefer readable implementations when performance
  differences are negligible.

When optimization introduces complexity, document
the reason and supporting evidence.

## 10. Development Workflow

Before implementation:

1. Inspect the relevant code and project instructions.
2. Understand existing architecture and conventions.
3. Identify affected components and dependencies.
4. Determine the simplest complete solution.

During implementation:

1. Keep changes focused on the requested task.
2. Apply the engineering principles in this skill.
3. Reuse existing components where appropriate.
4. Add or update relevant tests.
5. Avoid unrelated refactoring.

After implementation:

1. Review the changes for correctness and readability.
2. Build the affected project when possible.
3. Execute relevant tests when possible.
4. Inspect the final changes for unintended modifications.
5. Report validation results and unresolved issues.

## 11. Definition of Done

A task is complete when:

- Requested functionality is implemented.
- Code is readable and appropriately organized.
- Responsibilities are clearly defined.
- Relevant failure scenarios are handled.
- Tests are added or updated where practical.
- Available build and test commands have been executed.
- Unrelated code has not been modified.
- Known limitations and unverified behavior are reported.

If validation cannot be performed, explicitly state
what could not be verified and why.
