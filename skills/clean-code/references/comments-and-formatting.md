# Comments and Formatting

Read this when adding, reviewing or removing comments, deciding whether a doc comment is warranted, ordering code within a file, or tempted to change layout.

**Precedence:** the project's formatter, linter, style guide and surrounding code always win over any number or layout preference here. Never reformat lines unrelated to your task.

Lines starting `Judgment:` are this skill's own notes, not the book's.

## Contents

- Core stance on comments
- Decision table: keep, rewrite as code, or delete
- Turning a comment into code
- Writing a comment that earns its place
- Comment defects to flag
- Handling existing comments safely
- Vertical formatting
- Horizontal formatting
- Team rules and tooling
- Checklist

## Core stance on comments (Ch. 4)

- **Try code first.** Before writing a comment, look for a name, function, variable, type or test that carries the same information. Compilers and tests check code; nothing checks a comment.
- **Do not annotate a mess; fix it.** If a block needs narration to be followed, restructure it.
- **Treat a wrong comment as worse than none.** It actively sends the next reader the wrong way. The further a comment sits from its code, and the older it is, the less you should trust it.
- **When comment and code disagree, the code tells you what happens.**

Judgment: code does not tell you what was intended. When it disagrees with a comment, check tests, callers and history before deciding which one is the bug.

Judgment: the book calls every comment a failure of expression. That is too strong as a working rule. Code can show *what* and *how*, but rarely *why*, *why not the obvious alternative*, or *what breaks if you change this*. Write those down without apology.

## Decision table: keep, rewrite as code, or delete (Ch. 4)

| Comment type | Action | How |
|---|---|---|
| Licence or copyright header | Keep | Short; point to the licence rather than reproducing it |
| Reason for a decision, constraint or trade-off | Keep | Put it directly above the code it justifies |
| Warning of consequences (not thread-safe, slow, order matters) | Keep | State the hazard and what triggers it; prefer a type, assertion or annotation that enforces it |
| Emphasis on something that looks trivial but is not | Keep | Say what fails if the line is removed |
| Doc comment on a public API | Keep | Contract, units, errors, edge cases; not the implementation |
| Meaning of an opaque value from a library you cannot change | Keep, or wrap | Verify it is correct; better, hide the call behind a named function |
| Reference to a spec, RFC, paper or bug | Keep | Identifier plus the one fact that matters here |
| TODO | Keep if actionable | Say what and why, link a ticket; never use it to excuse bad code; review TODOs regularly and clear them |
| Algorithm overview at the top of a module | Keep if it orients the reader | A few lines; drop biography and history |
| Description of a regex, format or magic value | Rewrite first | Named constant or parser; keep an example of a matching input if still opaque |
| Explains what a condition or expression means | Rewrite | Extract a predicate or an explaining variable |
| Labels a step inside a long function | Rewrite | Extract a function named after the step |
| Header on a small private function | Rewrite | Improve the name; delete the header |
| Closing-brace label (`} // end while`) | Rewrite | Shorten or flatten the block |
| Section banner | Usually delete | If the sections are real, consider splitting the file |
| Restates the code or the signature | Delete | Nothing is lost |
| Doc comment present only because a rule demands it | Delete, or fill with real content | If a linter enforces it, satisfy the linter and make the text useful |
| Change log in the file | Delete | Version control holds it |
| Author byline | Delete | Use blame, or an ownership file |
| Commented-out code | Delete | Version control holds it |
| Venting, jokes, private notes | Delete | If it signals pain, fix the structure |
| Vague note only its author could decode | Rewrite or delete | Find out what is true, then state it precisely |
| Fact about a distant part of the system | Move | Put it beside the code that controls the fact |
| Heavy HTML markup in source comments | Rewrite | Plain text or the doc tool's light markup |

## Turning a comment into code (Ch. 4)

Choose the smallest change that makes the comment redundant:

1. **Rename** the function or variable.
2. **Introduce an explaining variable** for a sub-expression.
3. **Extract a function** whose name says what the comment said.
4. **Introduce a type or constant** for a unit, format or legal set of values. (Our addition.)
5. **Write a test** when the comment describes expected behaviour. (Our addition.)

```python
# Before
# skip parcels that customs is holding and that we can't reroute
if parcel.status == 4 and not (parcel.flags & 0x02):
    continue

# After
if parcel.is_stuck_in_customs():
    continue
```

```go
// Before
time.Sleep(d * 1000000) // d is in milliseconds

// After
time.Sleep(time.Duration(delayMillis) * time.Millisecond)
```

Judgment: stop when extraction makes things harder to follow. A one-line comment beats a 60-character function name, or a helper used once that forces the reader to jump away.

## Writing a comment that earns its place (Ch. 4)

- **Explain why, not what.** If deleting the comment would lose no information, delete it.
- **Be precise.** A nearly right description of blocking, timing, ordering or error behaviour causes real bugs. Re-read the code after writing the comment and check each claim.
- **Make it self-contained.** A reader should not have to open another module to decode it.
- **Make the link to the code obvious.** If the comment mentions a quantity, the reader must be able to see which term in the expression it refers to.
- **Keep it local.** Do not state a default, limit or behaviour that another file controls; it will drift.
- **Keep it short.** Cite the spec; do not reproduce it.

```typescript
// Weak: raises questions it does not answer
// allow some extra for overhead
const limit = payload.length + 64;

// Better: the names carry the arithmetic, the comment carries the reason
// The gateway counts its signature toward the size limit, so reserve room for it.
const limit = payload.length + SIGNATURE_BYTES;
```

An intentionally empty or swallowed error handler needs a reason that answers the reader's next question: why is this safe, and what state are we in afterwards?

```java
} catch (CacheUnavailableException e) {
    // Safe to ignore: the price was already read from the database above;
    // the cache write only speeds up the next request.
}
```

### Doc comments

- **Public API:** document it well. Cover behaviour callers cannot infer from the signature: units, ranges, nullability, errors, side effects, concurrency, ownership.
- **Internal code:** skip formal doc comments by default. A good name on a small function does more.
- **Never require one on everything.** Blanket rules produce filler and copy-paste errors.

Judgment: "public" should include any boundary other teams or packages depend on, even inside one repository. In dynamic languages, docstrings may also feed help output, type hints or generated schemas; keep those. Follow language convention where it is firm, such as Go's doc comments on exported names.

## Comment defects to flag (Ch. 4)

| Symptom | Likely defect |
|---|---|
| Takes longer to read than the code beneath it | Redundant |
| Parameter list repeats the names and adds nothing | Mandated filler |
| Same sentence on two different fields | Copy-paste error |
| Says "returns when X" but the code polls, waits or throws | Misleading |
| Sits above an unrelated declaration | Orphaned by a later insertion |
| Mentions a parameter, default or function that no longer exists | Stale |
| Needs its own explanation | Unclear connection |
| Several paragraphs of background | Too much information |

## Handling existing comments safely

This section is our guidance for agents, not the book's.

- When you change code, update or remove every comment that describes it, including the doc comment and nearby examples.
- Keep comments you do not understand until you have checked history or callers. An odd remark may be the only record of a production incident.
- Do not strip comments from code outside your task, even if they fit the "delete" rows. Mention them instead.
- Do not touch functional comments: linter suppressions, type-checker directives, build tags, encoding markers, shebangs, code-generation markers, licence headers.
- Do not leave narration about your own edit ("changed to use the new client", "fixed per review"). That belongs in the commit message.
- Deleting commented-out code is safe only if version control really has it. Check that the file is tracked.

## Vertical formatting (Ch. 5)

### File size

Prefer small files. From the Java projects it surveyed, the book concludes that sizeable systems can be built from files of around 200 lines, with about 500 as a ceiling. It presents this as desirable, not as a hard limit.

Judgment: use size as a prompt to look for mixed responsibilities, not as a reason to split. Languages differ: Go and Python files often hold several related types, and tests, generated code and data tables run long. Splitting one cohesive module into fragments makes it worse.

### Top-down order

- **Name the file so a reader knows whether it is the right one.**
- **Put high-level concepts first, detail last.** Someone reading only the top should get the gist.
- **Put callers above callees, close together.** The reader can then expect a helper just below its first use.

```python
def settle_invoice(invoice, ledger):
    charge = _amount_due(invoice)
    ledger.post(invoice.account, charge)

def _amount_due(invoice):
    return invoice.subtotal - _credits_applied(invoice)

def _credits_applied(invoice):
    return sum(c.amount for c in invoice.credits)
```

Judgment: some languages need definitions before use (C and C++ without declarations, top-level script code, `const` arrow functions called during module load). Some projects sort members by visibility or alphabetically. Follow the local convention.

### Blank lines and density

- **Separate thoughts with a blank line:** between imports, declarations, functions, and distinct steps in a body.
- **Keep tightly related lines together.** Filler comments or blank lines between related fields push them apart for no gain.
- **Read blank lines inside a function as a hint.** Several distinct paragraphs may mean several functions.

### Distance

Keep related things vertically close `[G10]`. The more one piece is needed to understand another, the closer they belong.

| Element | Where it goes |
|---|---|
| Local variable | Next to its first use |
| Loop variable | In the loop statement |
| Instance fields | One predictable place, conventionally the top of the class |
| Called function | Just below its caller |
| Functions with parallel names or doing variations of one task | Together, even if they do not call each other |
| Closely related concepts | Same file, unless there is a strong reason to separate them |

- **Avoid protected fields.** They split a variable's definition from its use across files.
- **Keep constants at the level where they make sense** `[G35]`. A well-known default should be visible in the high-level function and passed down, not buried in a low-level helper.

Judgment: the book also puts locals at the top of a function, on the basis that its functions are very short. In anything longer, declare at first use; that also permits `const`/`final` and narrower scope.

## Horizontal formatting (Ch. 5)

- **Keep lines short.** The author's personal limit is 120 characters, and he regards 80 as somewhat arbitrary. Use the project's configured limit.
- **Use spaces to show association.** Space around assignment and after commas; none between a function name and its parenthesis.
- **Do not align columns** of declarations or assignments. Alignment draws the eye away from the types and operators, and one rename touches every line. If a list is long enough to want alignment, ask whether the class is too big.
- **Indent every scope consistently.** Do not squeeze a branch, loop or function body onto one line to save space.
- **Make empty loop bodies visible.** Avoid them where possible; otherwise use braces and an indented body so that a stray semicolon cannot hide.

Judgment: spacing by operator precedence (`b*b - 4*a*c`) is a nice touch that most formatters erase. Do not fight the formatter; use parentheses or a named sub-expression. Column alignment is fine where the formatter produces it (`gofmt` aligns struct fields) or in tabular test data. One-line lambdas, guard clauses and trivial accessors are idiomatic in many languages.

## Team rules and tooling (Ch. 5)

- **One style per codebase, applied by a tool.** Consistency matters more than which style wins; personal preference yields to the team's.

Judgment: these working habits are ours:

- **Before writing code,** look for `.editorconfig`, Prettier, ESLint, Black, Ruff, `gofmt`, `rustfmt`, Checkstyle, Spotless or similar, and run what the project uses.
- **No tool configured?** Match the nearest files. Do not introduce a formatter unasked.
- **Keep formatting changes in their own commit** so that behaviour changes stay reviewable.
- **In review,** do not raise layout points a formatter would settle. Spend attention on ordering, proximity and file responsibility, which tools cannot judge.

## Checklist

- [ ] Did I try a better name, function, variable or type before writing each comment?
- [ ] Does each remaining comment give a reason, warning, contract or reference the code cannot?
- [ ] Is every claim in the comments I wrote or left near my change true of the current code?
- [ ] Can each comment be understood without opening another file?
- [ ] Are public API contracts documented, and internal functions free of filler docs?
- [ ] Is my change free of commented-out code, change logs, bylines and notes about the edit itself?
- [ ] Does each TODO say what, why and where it is tracked?
- [ ] Have I left functional comments such as suppressions and build tags intact?
- [ ] Does the file read from high level to low level, with callers near callees where the language allows?
- [ ] Are variables declared near use, and related functions grouped?
- [ ] Did I run the project's formatter and linter, and accept their output over this file?
- [ ] Is the diff free of unrelated reformatting?
