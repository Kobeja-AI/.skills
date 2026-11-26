
---
name: csharp-backend-simple
description: Build and maintain ASP.NET Core backend services
version: 1.0.0
metadata:
  hermes:
    tags: [csharp, dotnet, backend]
---

# C# Backend Development

## When to Use
Use for .NET backend tasks involving APIs,
services, persistence, and application architecture.

## Engineering Practices
- Follow the repository's existing architecture.
- Prefer dependency injection over global state.
- Use async/await for asynchronous I/O.
- Propagate CancellationToken where appropriate.
- Validate untrusted inputs at system boundaries.
- Do not introduce unnecessary abstractions.

## Procedure
1. Inspect the relevant project and existing patterns.
2. Identify affected interfaces and dependencies.
3. Plan significant architectural changes.
4. Implement the smallest complete solution.
5. Add or update relevant tests.
6. Execute available validation commands.
7. Summarize changes and verification results.

## References
Read references/aspnet-core.md for ASP.NET Core
specific tasks.

Read references/entity-framework.md for EF Core
persistence tasks.

## Verification
- Run dotnet build.
- Run relevant dotnet test projects.
- Report skipped tests and remaining risks.
