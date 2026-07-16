# C# Mock Interview Problems

## Project Overview
This is a practice environment for C# live coding interviews. Problems are generated with skeleton files and tests; the user implements the solution, then gets AI evaluation.

## Build & Test
```bash
export PATH="/opt/homebrew/opt/dotnet@8/bin:$PATH"
export DOTNET_ROOT="/opt/homebrew/opt/dotnet@8/libexec"
dotnet build
dotnet test
```

## Workflow
1. `/generate-problem` — creates a new interview problem (skeleton + tests + solution)
2. User implements the skeleton in `src/InterviewProblems/<ProblemName>.cs`
3. Run `dotnet test` to verify
4. `/evaluate` — get scored feedback on the implementation

## Project Structure
- `src/InterviewProblems/` — Class library with problem skeletons/implementations
- `tests/InterviewProblems.Tests/` — xUnit tests for each problem
- `problems/` — Reference solutions (markdown) — no peeking during implementation!
- `.claude/commands/` — Slash commands for generating and evaluating problems

## Conventions
- .NET 8, C# 12
- xUnit for testing
- PascalCase for problem names (e.g., LruCache, RateLimiter)
- Namespace: `InterviewProblems` for all source, `InterviewProblems.Tests` for tests
