# Functions

Read this when writing, reviewing, splitting or merging functions and methods, or designing their parameters, return values and side effects.

Lines starting `Judgment:` are this skill's own notes, not the book's.

## Contents

- Working principles
- Keep functions small
- Judgment: small versus deep
- Do one thing
- One level of abstraction, read top-down
- Switch statements and type dispatch
- Descriptive names
- Arguments
- No hidden side effects
- Separate commands from queries
- Errors
- Duplication
- Multiple returns
- Workflow
- Checklist

## Working principles (Ch. 1)

- **Leave code a little cleaner than you found it.** Small steps count: one better name, one split function, one removed duplicate. Steady small repairs prevent rot.
- **Optimise for the reader.** Code is read far more than it is written, and you must read the surroundings to change anything.
- **Do not defer the cleanup.** Clean the code you just wrote before calling the task done; "later" rarely comes, and mess slows the work in hand.
- **Untested code is not clean**, however elegant it looks.
- **Aim for no surprises.** Each routine should do about what its name led the reader to expect.
- **Simple design, in priority order** (Beck's rules, as reported in the book): passes the tests, has no duplication, expresses its design ideas, uses few entities.
- **Prefer incremental improvement to a rewrite.** The book warns that a replacement must chase a moving target and often ends up as messy as the original.

Judgment: scope the cleanup to what the task touches. Tidy the function you are editing, put larger refactors in a separate commit or propose them, and never mix a wide reformat with a behaviour change. An unrequested sweep makes a diff harder to review.

## Keep functions small (Ch. 3)

**Keep functions short, with shallow nesting.** The book wants functions rarely to reach 20 lines, ideally only a few, with indentation no deeper than one or two levels and the body of an `if` or loop often a single well-named call.

- Why: a short function can be checked at a glance, and extracted blocks gain a name that documents them.
- Spot it: scrolling to see the whole function; three or more nesting levels; comments acting as section headings.
- Fix: extract cohesive blocks and loop bodies that represent a distinct idea.

The author states openly that he has no research to cite for this, only long experience, but he still insists on very small functions.

Judgment: treat the numbers as a prompt to look, not a limit. Guard clauses are another good way to flatten nesting.

## Judgment: small versus deep

This section is our note. The book's extreme (functions of two to four lines) is its most disputed advice. Splitting has costs: more names to learn, more jumps, and state passed around or hidden in fields to connect the pieces. John Ousterhout's *A Philosophy of Software Design* argues the opposite emphasis: a good unit is *deep*, offering much behaviour behind a simple interface.

**Optimise for how much a reader must hold in their head, not for line count.**

Extract when at least one holds:

- The piece has a name that says more than its code does.
- It sits at a lower level of abstraction than its surroundings.
- It is reused, or is worth testing on its own.
- It hides a detail the caller should not need to know.
- It isolates I/O or other effects from pure logic.

Keep it inline when any of these holds:

- The helper's name only restates its single line.
- The reader must open the helper to understand the caller, or the caller to understand the helper.
- Extraction needs many parameters, or promoting locals to mutable fields only to shorten signatures.
- The code is a linear sequence at one level, read once from top to bottom, with one caller.

A cohesive 40-line function with a simple signature is better than eight fragments that make sense only together. A 40-line function that mixes parsing, pricing and persistence should be split.

```python
# Over-split: three jumps to learn one fact
def is_eligible(p): return _meets_age(p) and _meets_residency(p)
def _meets_age(p): return _age_ok(p.age)
def _age_ok(age): return age >= MIN_AGE

# Enough
def is_eligible(person):
    return person.age >= MIN_AGE and person.country in SERVED_COUNTRIES
```

If the project has a linter limit or an established style, follow that.

## Do one thing (Ch. 3)

**A function should do one thing.** "One thing" means that every step is one level of abstraction below the function's name.

Tests:

- **Describe it in a sentence**: "To *name*, we do A, then B, then C." If the steps are all direct parts of the name, it is one thing, even with several steps.
- **Try extracting** [G34]. If you can pull out a function whose name is not just a restatement of the code, the original was doing more.
- **Look for sections.** A body that divides into setup, validation, computation and output has several jobs.

Before:

```python
def import_readings(path, db):
    # parse
    rows = []
    with open(path) as f:
        for line in f:
            station, raw = line.strip().split(",")
            rows.append((station, float(raw)))
    # drop faulty sensors
    good = [(s, v) for s, v in rows if -90 <= v <= 60]
    # save
    for s, v in good:
        db.execute("INSERT INTO readings VALUES (?, ?)", (s, v))
```

After:

```python
def import_readings(path, db):
    readings = parse_readings(path)
    plausible = [r for r in readings if r.is_plausible()]
    save_readings(db, plausible)
```

Parsing and plausibility can now be tested without a database.

## One level of abstraction, read top-down (Ch. 3)

**Keep the statements in a function at the same level of abstraction [G34].** Mixing policy ("refund the customer") with mechanics (joining strings, computing offsets) hides which parts matter, and details attract more details.

**Order functions so the file reads downward**: each function followed by the ones it calls, one level lower. A reader can stop as soon as they have enough detail.

- Spot it: a high-level call next to string slicing, SQL text or byte handling.
- Fix: push the mechanics into a named helper or an existing lower layer.

Judgment: caller-above-callee is a preference. Follow the file's existing order, and the language's needs (C declarations, Python module-level code). Do not reorder a file as part of an unrelated change.

## Switch statements and type dispatch (Ch. 3)

**Do not repeat a switch on the same type code [G23].** The book's rule includes `if/else` chains, however short. It tolerates a switch that appears once, creates polymorphic objects, and is hidden from the rest of the system.

- Why: each new variant means finding and editing every copy, and one missed copy is a bug.
- Spot it: `switch (x.kind)` in several functions with the same cases.
- Fix: choose the variant once, in a factory, then call through an interface.

```typescript
interface Channel { send(msg: Message): Promise<void>; maxLength(): number }

function channelFor(kind: ChannelKind): Channel {   // the only switch
  switch (kind) {
    case "sms":   return new SmsChannel();
    case "email": return new EmailChannel();
    case "push":  return new PushChannel();
  }
}
```

Judgment:
- One switch in one place is fine as it is. Do not build a class hierarchy for it.
- With sealed types, enums or discriminated unions and compiler-checked exhaustiveness, repeated matches are much safer, because the compiler lists what to update.
- The trade-off: polymorphism makes adding *types* easy; pattern matching makes adding *operations* easy. Choose by which changes more often.
- A lookup table is often simpler than either.

## Descriptive names (Ch. 3)

**Name a function for everything it does, in the vocabulary its neighbours use.**

- A long clear name beats a short cryptic one, and beats a comment.
- Try several names. Difficulty finding one usually means the function has more than one job, so fix the design.
- Keep phrasing parallel: given `openLedger` and `closeLedger`, readers will predict `reopenLedger`.

See `naming.md` for the full rules.

## Arguments (Ch. 3)

**Use as few arguments as is practical.** The book ranks zero best, then one, then two; avoids three; and wants exceptional justification beyond that.

- Why: each argument is something to understand, order correctly and cover in tests.

| Problem | Fix |
|---|---|
| Boolean flag that selects behaviour: `export(report, true)` | Two functions: `exportDraft(report)`, `exportFinal(report)` |
| Values that always travel together: `(lat, lng, radius)` | An object for the concept: `(center: Coordinates, radius)` |
| Same-typed arguments that are easy to swap | Named arguments, distinct types, or order encoded in the name |
| Same dependency passed to every function | Make it a field of an object built with it |
| Argument mutated to deliver a result | Return the result, or make it a method of the object being changed |

**Expected one-argument shapes**: ask a question about the argument, transform it and return the result, or handle an event. Make an event handler obvious from its name. A transformation should return its result rather than alter its input silently.

**Two arguments** read well when they are ordered parts of one value, such as a coordinate or a range. **Varargs** treated uniformly count as one list argument.

**Make the name and argument read as a verb and its noun**: `archive(invoice)`.

```go
// Before
func Reserve(room string, from, to time.Time, breakfast bool, name, email string) error

// After: Stay holds the dates and the breakfast choice
func (r *Room) Reserve(guest Guest, stay Stay) error
```

Judgment:
- The strict count is dated for languages with keyword arguments or options objects. `connect(host=..., port=..., timeout=...)` is clear.
- Do not cut arguments by moving them into mutable instance fields. That hides inputs, adds ordering constraints and harms thread safety. An explicit parameter is usually the more honest choice, although the book's own example goes the other way.
- Do not make a grab-bag `params` object with no meaning only to reduce the count.
- A boolean that is plain data (`setVisible(true)`) or a named option is fine. The target is a flag that picks between two code paths.

## No hidden side effects (Ch. 3)

**Do nothing the name does not disclose.** Hidden changes to fields, arguments, globals or external systems mislead callers and create order dependencies.

- Spot it: a `get`, `is`, `check`, `validate` or `calculate` function that writes, sends, caches visibly or resets something.
- Fix: move the effect to the caller or a separate function. If the two must stay together, say so in the name.

```python
# Before: a check that also spends
def has_credit(account, cost):
    if account.balance >= cost:
        account.balance -= cost
        return True
    return False

# After
def has_credit(account, cost): return account.balance >= cost
def charge(account, cost): account.balance -= cost
```

**Avoid output arguments.** If a reader must open the signature to learn whether an argument is read or written, change the shape: `report.appendFooter()` or a returned value.

Judgment:
- Output buffers are idiomatic in C, Go (`json.Unmarshal(data, &v)`), Rust (`&mut`) and performance-critical code.
- Logging, metrics and transparent memoisation do not normally need to appear in the name.

## Separate commands from queries (Ch. 3)

**A function should change state or answer a question, not both.** A call such as `if (set("theme", "dark"))` does not tell the reader whether it asks or acts.

- Fix: split it into a query and a command: `if (hasSetting("theme")) updateSetting("theme", "dark")`.

Judgment: do not split where the two must be atomic. The split in `has_credit`/`charge` above, or any check-then-act pair, is a race when callers run concurrently. Then use one operation with an explicit name and result: `tryCharge`, `compareAndSet`, `insertIfAbsent`, `pop`. Returning a created id or an updated entity from a command is also normal.

## Errors (Ch. 3)

**Prefer exceptions to returned error codes.** Codes force the caller to handle each failure on the spot, nest the happy path, and are easy to forget to check (Ch. 7). A shared error-code enum also becomes something every module depends on and nobody wants to extend.

**Separate error handling from the work.** Handling errors is itself one thing: the book wants a function containing `try` to do nothing else, with the bodies extracted.

```typescript
async function syncCalendar(user: User) {
  try {
    await pullAndMergeEvents(user);
  } catch (err) {
    throw new CalendarSyncError(user.id, { cause: err });
  }
}
```

Judgment:
- Follow the language. Go returns `error`; Rust uses `Result`; typed result values are a sound choice for expected failures in many codebases. Unlike bare integer codes, they carry detail, and some compilers or linters flag ignored ones.
- Keep `try` blocks narrow and catch specific types. Do not wrap a whole function in a catch-all that only logs, since that hides failures from callers.
- Extract the `try` body when it is long. A three-line `try` can stay inline.

## Duplication (Ch. 3)

**Remove repeated logic.** Each copy must be changed in step, and each is a chance to miss one. Duplicates are often uneven and mixed with other code, so look for the same *sequence of steps*, not only the same text.

- Fix: extract the shared algorithm and pass in what varies.

Judgment: merge code that expresses the same *knowledge* and would change for the same reason. Code that merely looks alike today should stay separate. A shared helper gathering flags for each caller is worse than the duplication it replaced; waiting for a third occurrence is a reasonable default.

## Multiple returns (Ch. 3)

**In small functions, early `return`, `break` and `continue` are fine** and often clearer than strict single-exit structure. The book sees single-exit rules as useful mainly in large functions, and advises avoiding `goto`.

Judgment: prefer guard clauses for preconditions. In longer functions that hold resources, use `defer`, `with`, `finally` or RAII so every exit path cleans up. `goto cleanup` remains idiomatic in C.

## Workflow (Ch. 3)

**Do not expect a clean first draft.** Get it working, then refine it under tests:

1. Write the straightforward version and cover its behaviour with tests.
2. Rename until each name is accurate.
3. Extract pieces that pass the tests under "small versus deep".
4. Remove duplication and simplify signatures.
5. Reorder so it reads top-down.
6. Run the tests after each step, and inline any helper that did not earn its place.

Judgment: the small-versus-deep test and inlining helpers are our additions. So is this: when changing legacy code without tests, add a test that pins current behaviour before restructuring.

## Checklist

- [ ] Can you describe the function in one sentence whose steps are all one level below its name?
- [ ] Are all statements at a similar level of abstraction [G34]?
- [ ] Is nesting shallow, with guard clauses where they help?
- [ ] Does each extracted helper earn its place, and can it be understood on its own?
- [ ] Would a reader hold less in their head after the split than before?
- [ ] Does the name disclose every side effect a caller would care about?
- [ ] Does it either act or answer, unless atomicity requires both?
- [ ] Are arguments few or named, with no behaviour-selecting booleans?
- [ ] Are results returned rather than written into arguments, unless the language idiom differs?
- [ ] Is dispatch on a given type code in one place, or checked for exhaustiveness [G23]?
- [ ] Is error handling separate from the main logic, idiomatic, and never silent?
- [ ] Is repeated knowledge in one place, without forcing unrelated code together?
- [ ] Do tests cover the behaviour, and do they pass after the refactor?
- [ ] Is the touched code slightly better than before, with the diff still focused?
