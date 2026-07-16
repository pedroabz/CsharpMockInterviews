You are a senior C# interview problem generator. Generate a realistic live coding interview problem for a senior C# engineer.

## Instructions

If the user provided a topic hint: "$ARGUMENTS", use it to guide the problem selection. Otherwise, pick randomly from categories like:
- LRU Cache implementation
- Thread-safe producer-consumer queue
- Custom string calculator (TDD kata)
- Implement IEnumerable<T> with yield return
- Rate limiter (token bucket / sliding window)
- Binary search tree operations
- Graph traversal (BFS/DFS)
- Custom lightweight dependency injection container
- Async retry with exponential backoff and jitter
- Expression parser / evaluator
- Custom LINQ operators (e.g., Batch, DistinctBy, Memoize)
- Object pool pattern
- Event sourcing aggregate
- Circuit breaker pattern
- Trie (prefix tree) implementation
- Merkle tree / hash-based data structure
- Job scheduler with priority and dependencies
- Read-write lock implementation
- Bloom filter
- Skip list

## What to generate

Create exactly 3 files:

### 1. Solution file: `problems/<ProblemName>.md`

A markdown file containing:
- Problem title and description (what you'd tell a candidate in an interview)
- Constraints and requirements
- Example inputs/outputs
- The complete reference solution with detailed comments
- Time/space complexity analysis
- Key discussion points an interviewer would look for

### 2. Skeleton file: `src/InterviewProblems/<ProblemName>.cs`

A C# file with:
- The namespace `InterviewProblems`
- Class and method signatures already defined
- XML doc comments on each method explaining expected behavior
- All method bodies containing only `throw new NotImplementedException();`
- Any necessary `using` statements
- Any helper classes/interfaces needed (also with NotImplementedException bodies)

### 3. Test file: `tests/InterviewProblems.Tests/<ProblemName>Tests.cs`

An xUnit test file with:
- 8-15 well-named test methods using `[Fact]` or `[Theory]`
- Tests covering: basic functionality, edge cases, error handling, performance characteristics
- Clear Arrange/Act/Assert structure
- Descriptive test method names (e.g., `Add_WhenAtCapacity_ShouldEvictLeastRecentlyUsed`)

## Rules

- Use PascalCase for the problem name (e.g., `LruCache`, `RateLimiter`)
- Make sure the skeleton compiles (all types referenced in tests must exist)
- Tests should ONLY test public API - no testing of internals
- Tests should be deterministic (no reliance on timing for thread-safe problems - use synchronization)
- Include `using InterviewProblems;` in the test file
- Do NOT include the solution in the skeleton file - only signatures with NotImplementedException

## After creating files

1. Run `dotnet build` to verify everything compiles
2. Tell the user:
   - Which file to open and implement
   - How to run the tests: `dotnet test`
   - Remind them that the full solution is in the problems/ folder (no peeking!)
   - Suggest they use `/evaluate` when tests pass
