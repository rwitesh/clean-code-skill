---
name: clean-code
description: Apply the principles of Robert C. Martin's Clean Code when writing, reviewing or refactoring code in any language. Use this skill whenever the user asks to clean up, refactor, simplify, tidy or restructure code; asks for a code quality, readability or maintainability review; mentions code smells, naming, long functions, messy or legacy code, tech debt, SOLID or "clean code"; or asks for new production code that should be well structured, even if they never name the book. Not for diagnosing a bug, tuning performance, or formatting that a linter can do.
---

# Clean Code

The aim is code the next reader can understand and change safely. Every rule here serves that aim; when a rule would make a particular piece of code harder to follow, drop the rule and say why.

## Order of authority

1. What the user asked for, including its scope.
2. The project's own conventions, linter and formatter.
3. The language's idioms (Go error values, Python comprehensions, Rust `Result`).
4. This skill. The book is from 2008 and centred on Java, so the reference files mark where a rule is dated or contested with `Judgment:`.

## Pick the mode

| The user wants | Do this |
|---|---|
| New code or a feature | **Write** |
| An opinion on code, a PR or a diff | **Review**: report only, change nothing |
| Existing code improved | **Refactor**: same behaviour, better structure |

### Write

1. Read neighbouring code first and match its names, layout and error style.
2. Get it working, with tests for the new behaviour in the project's existing test style (test-first where practical). First drafts are rarely clean.
3. With those tests green, make a second pass to clean it against the core rules below, rerunning them as you go. This pass is where most of the value is.
4. In files you touch, leave small things better than you found them, but only where your change already takes you. Mention larger problems instead of fixing them.

### Review

1. Read the whole change and enough of its callers to know what it is for.
2. Look for problems in this order: wrong or surprising behaviour, missing tests, duplication, mixed responsibilities, unclear names, then local style.
3. Load `references/smells.md` and label findings with its codes, so they are easy to look up.
4. Report only what is worth the author's time. Skip anything a formatter would fix, and don't pad a good change with nitpicks: "no significant issues" is a valid review.

Use this format, most severe first:

```
**[High] G5 Duplication** `billing/invoice.py:42`
Problem: the tax rounding rule is repeated in three places and one already differs.
Fix: extract `round_tax(amount)` and call it from all three.
```

- If no code fits, leave it out and name the problem in words. Don't stretch a code to cover it.
- Batch low-severity items into one short `**[Low] Cleanup**` list, one line each.
- If a finding depends on intent you can't see, put it under `Questions` instead of asserting it.

End with one line giving the overall verdict and the single most useful change.

### Refactor

1. Read `references/refactoring.md`.
2. Run the existing tests to get a passing baseline. If the code has none, add tests that pin down current behaviour before restructuring; if that isn't practical, tell the user and keep to low-risk moves such as renames and extractions.
3. Make one small move at a time and rerun the tests after each. If they fail, undo that move rather than debugging forward.
4. Don't change behaviour. If you find a bug, report it separately so it isn't hidden inside a refactor.
5. Stop when the code is clear. Finish by saying what changed, how you verified it, and what you left alone.

## Core rules

**Names**: say what a thing is for. Avoid abbreviations, noise words and misleading types. Use one word per concept, and longer names for wider scopes.

**Functions**: small, one job, at one level of abstraction, with few arguments. Replace boolean flag arguments with separate functions. Either change state or answer a question, not both. Avoid hidden side effects; if one is necessary, the name should reveal it.

**Duplication**: give each piece of knowledge one home. Two snippets that look alike but change for different reasons are not duplicates, so leave them apart.

**Comments**: explain why, warn, or state a constraint the code can't show. If a comment explains what the code does, improve the code first. Delete commented-out code.

**Structure**: keep related things close, callers above callees, and variables near their use. Hide internals behind behaviour, and don't reach through one object to get at another.

**Errors**: handle them apart from the main logic, with enough context to diagnose. Never swallow one silently. Avoid returning or passing null where an empty value or an option type would do.

**Boundaries**: wrap third-party APIs whose shape would otherwise spread through the code.

**Classes and modules**: small, one reason to change, high cohesion, dependencies pointing at abstractions where variation is real.

**Tests**: as readable as production code, one concept each, fast, independent and repeatable. Cover boundary conditions.

**Simplicity**, in priority order: passes the tests, has no duplication, expresses intent, has the fewest parts. The last one matters: don't add interfaces, layers or tiny one-line functions that nobody needs.

## Reference files

Load only what the task needs.

| File | Read it when |
|---|---|
| `references/smells.md` | Reviewing code, or looking up a smell code |
| `references/refactoring.md` | Restructuring existing code |
| `references/naming.md` | Choosing or criticising names |
| `references/functions.md` | Splitting, shaping or reviewing functions |
| `references/comments-and-formatting.md` | Deciding on comments or file layout |
| `references/objects-and-data.md` | Designing data types, getters, DTOs, or call chains |
| `references/errors-and-boundaries.md` | Error handling, null, third-party APIs |
| `references/tests.md` | Writing or reviewing tests |
| `references/classes-and-systems.md` | Class or module design, dependency injection, architecture |
| `references/concurrency.md` | Threads, async code, locks, shared state |
