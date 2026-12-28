# Smells and heuristics catalog

Read this when reviewing code and you need a code to cite (for example `G5`), or when you want to look up what a cited code means. All 66 codes come from Ch. 17, wording ours.

## Contents

- [How to use](#how-to-use)
- [C: Comments](#c-comments) (C1-C5)
- [E: Environment](#e-environment) (E1-E2)
- [F: Functions](#f-functions) (F1-F4)
- [G: General](#g-general) (G1-G36)
- [G examples](#g-examples)
- [J: Java](#j-java) (J1-J3)
- [N: Names](#n-names) (N1-N7)
- [T: Tests](#t-tests) (T1-T9)
- [Overlapping codes](#overlapping-codes)
- [Checklist](#checklist)

## How to use

- Cite one code per finding, the most specific that fits, with file, line and concrete fix. Low-severity items can be batched, and a finding with no matching code goes without one.
- **The severity column is our judgment, not the book's.** The book does not grade the codes, though it does single out G5 (duplication) as especially important.
  - **high**: likely to cause or hide a bug, or to make change unsafe. Fix before merge.
  - **medium**: a real maintenance cost. Fix now if the code is being touched, otherwise note it.
  - **low**: readability or polish. Batch these, and never block on them alone.
- Move a severity up or down for context: a magic number in a billing rule is not a magic number in a demo script.
- A smell is a prompt to look closer, not proof of a defect. Follow the project's own conventions where they conflict with this list.

## C: Comments

| Code | Label | Detect | Fix | Severity |
|---|---|---|---|---|
| C1 | Inappropriate information | Changelogs, author names, dates or ticket metadata kept in comments | Move it to version control or the tracker; keep comments for technical notes | low |
| C2 | Obsolete comment | Comment disagrees with the code, or describes something no longer there | Update it at once or delete it | medium; high if it misstates a contract |
| C3 | Redundant comment | Comment or doc block only restates the code or signature | Delete it, or replace it with what the code cannot say | low |
| C4 | Poorly written comment | Rambling, vague, ungrammatical or stating the obvious | Rewrite it short and exact | low |
| C5 | Commented-out code | Blocks of disabled code | Delete it; history keeps it | medium |

Judgment: a tracker link that explains why a workaround exists is a technical note, not a C1 violation. Legally required licence headers are fine too.

## E: Environment

| Code | Label | Detect | Fix | Severity |
|---|---|---|---|---|
| E1 | Build takes more than one step | Setup needs several manual commands, hunted-down files or tribal knowledge | One command to fetch, one to build; script the rest | medium |
| E2 | Tests take more than one step | No single command runs all unit tests | Add one entry point (`make test`, `npm test`) and use it in CI | medium |

Judgment: in a monorepo, one command per package plus one for everything meets the intent.

## F: Functions

| Code | Label | Detect | Fix | Severity |
|---|---|---|---|---|
| F1 | Too many arguments | More than three parameters | Group related values into an object, or move the function onto the type that holds them | medium |
| F2 | Output arguments | A parameter is passed in so the function can write to it | Return the result, or mutate the receiver instead | medium |
| F3 | Flag arguments | A boolean parameter switches behavior | Split into two named functions | medium |
| F4 | Dead function | No callers | Delete it | medium |

Judgment: named or keyword arguments soften F1 and F3, since the call site explains itself. Out-parameters that are idiomatic (Go's `json.Unmarshal(data, &v)`, caller-supplied buffers) are acceptable. Before applying F4, check for reflection, framework hooks and public API consumers.

## G: General

| Code | Label | Detect | Fix | Severity |
|---|---|---|---|---|
| G1 | Multiple languages in one file | SQL, HTML, shell or config embedded at length in another language | Move it to its own file or a builder; keep any remainder small | low |
| G2 | Obvious behavior missing | Function omits what its name leads a caller to expect | Implement the expected behavior, or rename to narrow the promise | high |
| G3 | Wrong at the boundaries | Empty, zero, max, first/last or null cases unhandled or assumed fine | List every boundary, write a test for each, fix what fails | high |
| G4 | Overridden safeties | Disabled warnings, skipped failing tests, blanket lint or type ignores | Restore the check and fix the cause; if unavoidable, scope narrowly and say why | high |
| G5 | Duplication | Copied blocks, the same condition chain in several places, or parallel algorithms | Extract a function or type; polymorphism for repeated chains; Template Method or Strategy for parallel algorithms | high |
| G6 | Wrong level of abstraction | A base type, interface or module holds details only some implementations need | Move details down, general concepts up, and separate them completely | medium |
| G7 | Base depends on derivative | Base class names, imports or type-checks its subclasses | Override in the subclass, or put selection in a factory | high |
| G8 | Too much information | Wide interface, many public members, many protected members for subclasses | Hide data, helpers and constants; expose the fewest entry points | medium |
| G9 | Dead code | Impossible branches, a catch that nothing triggers, unreachable cases | Delete it | medium |
| G10 | Vertical separation | Variables declared far from use, private helpers far from their caller | Declare just above first use; put helpers just below first call | low |
| G11 | Inconsistency | Same concept named or handled differently in similar places | Choose one way and apply it everywhere | medium |
| G12 | Clutter | Empty constructors, unused variables, comments that say nothing | Remove it | low |
| G13 | Artificial coupling | A general enum, constant or helper lives in an unrelated specific class | Move it where it belongs, not where it was handy | medium |
| G14 | Feature envy | Method mostly reads or writes another object's data | Move the behavior to the object that owns the data | medium |
| G15 | Selector arguments | A boolean, enum or int argument picks which behavior runs | Split into separate functions | medium |
| G16 | Obscured intent | Dense expressions, cryptic abbreviations, raw numbers | Rename, name the intermediates, break up the expression | medium |
| G17 | Misplaced responsibility | Code sits where a reader would not look, or does work its name does not imply | Put it where the names lead a reader; if performance dictates otherwise, say so in the name | medium |
| G18 | Inappropriate static | Static function whose behavior may plausibly need to vary by type | Make it an instance method; keep static for operations that will never be polymorphic | low |
| G19 | Missing explanatory variables | Calculation or match groups used inline without names | Store the steps in well-named variables | low |
| G20 | Name does not say what it does | You must open the body to learn the unit, the effect or whether it mutates | Rename, or regroup the work into functions that can be named well | medium |
| G21 | Algorithm not understood | Flags and special cases added until tests passed; author cannot explain why it works | Refactor until it is evident why it is correct | high |
| G22 | Logical dependency not physical | Module assumes a fact about another (a size, format or order) without asking for it | Have the owner expose the fact and read it from there | medium |
| G23 | Conditional instead of polymorphism | The same type switch appears more than once | Keep at most one switch per kind of selection, and use it to create the polymorphic objects | medium |
| G24 | Conventions not followed | Layout, naming or structure departs from the team standard | Follow the standard; let a formatter and linter enforce it | low |
| G25 | Magic values | Unexplained literal numbers or strings, in tests too | Name the constant | medium |
| G26 | Imprecision | Floats for money, unchecked null, first match assumed unique, races dismissed as unlikely | Decide exactly, then handle or check each exception | high |
| G27 | Convention where structure would do | A design rule is upheld only by naming or discipline | Let the compiler enforce it: abstract methods, types, exhaustive checks | medium |
| G28 | Raw conditionals | Compound boolean logic inside `if` or `while` | Extract a predicate named for its intent | low |
| G29 | Negative conditionals | Negated predicates, worst when doubled | State the positive form | low |
| G30 | Function does several things | Body has sections, or mixes looping, deciding and acting | Extract until each function does one thing | medium |
| G31 | Hidden temporal coupling | Calls must run in order but nothing shows or enforces it | Make each step return what the next one needs | high |
| G32 | Arbitrary structure | No reason for the placement or nesting, such as a widely used public class inside an unrelated one | Restructure so the reason shows, following the system's convention | low |
| G33 | Scattered boundary conditions | The same `+ 1` or `- 1` repeated | Compute it once in a named variable | medium |
| G34 | Mixed abstraction levels | Policy and low-level formatting or I/O in the same body | Keep statements one level below the function's name; extract the rest | medium |
| G35 | Configuration buried low | Default or setting hard-coded deep in a helper | Define it at the top level and pass it down | medium |
| G36 | Transitive navigation | Chains through collaborators, `a.b().c().act()` | Ask the direct collaborator for the service (Law of Demeter) | medium |

Judgment on G codes:

- **G5**: merge code that changes for the same reason. Two blocks that merely look alike today may be cheaper left apart; a wrong abstraction costs more than a small repeat.
- **G7**: the book itself exempts a strictly fixed set of subclasses that always ships with its base, such as a state machine.
- **G14**: the book itself exempts cases such as report formatting, where moving the method would tie the data class to a presentation format.
- **G18**: the book prefers instance methods when unsure. In Python, Go, TypeScript or functional code, a free pure function is a good default; flag it only when variation is a real prospect.
- **G23**: the book calls every switch suspect. Exhaustive matching over a closed sum type (Rust, Kotlin, Swift, discriminated unions) is safe and often clearer, especially when operations grow faster than types.
- **G1**: JSX, SQL in a query layer and similar framework norms are fine.
- **G30**: stop extracting when a helper's name only repeats its body.
- **G36**: fluent builders, stream pipelines and plain nested data are not violations. The concern is walking through behavior-bearing objects.

## G examples

**G15 / F3, split a selector**

```python
# before: what does True mean at the call site?
export_invoice(invoice, True)

# after
export_invoice_as_draft(invoice)
export_invoice_as_final(invoice)
```

**G22, ask instead of assuming**

```typescript
// before: the uploader guesses the store's limit
const BATCH = 500;
for (const part of chunk(rows, BATCH)) store.insert(part);

// after: the store states its own limit
for (const part of chunk(rows, store.maxBatchSize())) store.insert(part);
```

**G26, be precise**

```python
# before: float money, and the first hit is assumed to be the only one
total = 19.99 * qty
user = find_users(email=email)[0]

# after
total_cents = unit_price_cents * qty
matches = find_users(email=email)
if len(matches) != 1:
    raise ExpectedOneUser(email, len(matches))
user = matches[0]
```

**G31, expose the order**

```go
// before: works only in this order, and nothing says so
job.load()
job.validate()
job.submit()

// after: each step needs the previous result
draft := load(path)
order, err := validate(draft)
if err != nil {
    return err
}
return submit(order)
```

**G34, one level of abstraction**

```python
# before: policy mixed with CSV syntax
def export_overdue(loans):
    out = "id,days_late\n"
    for loan in loans:
        if loan.days_late > 0:
            out += f"{loan.id},{loan.days_late}\n"
    return out

# after
def export_overdue(loans):
    overdue = [loan for loan in loans if loan.is_overdue()]
    return to_csv(overdue, columns=["id", "days_late"])
```

**G36, talk to the direct collaborator**

```java
// before
order.getCustomer().getAccount().getLedger().charge(fee);

// after
order.chargeCustomer(fee);
```

## J: Java

These three are Java-specific. Outside Java, apply the general equivalent and cite it in words, not as a J code.

| Code | Label | Detect | Fix | General equivalent | Severity |
|---|---|---|---|---|---|
| J1 | Long import lists | Two or more single-class imports from one package | Import the package with a wildcard | Keep imports short and tidy, following the language's norm | low |
| J2 | Inherited constants | Class implements an interface only to reach its constants | Use a static import | Do not use inheritance or mixins for namespace access; import the constant from its owner | medium |
| J3 | Int constants instead of enums | Groups of `public static final int` standing for a set of options | Use an `enum`, with methods and fields where useful | Use an enum, literal union or sum type rather than bare ints or strings | medium |

Judgment: J1 is widely disputed. Many Java style guides ban wildcard imports, and Python's `from x import *` is discouraged. Do not raise J1 in review unless the project's own style asks for wildcards.

## N: Names

| Code | Label | Detect | Fix | Severity |
|---|---|---|---|---|
| N1 | Not descriptive | Name reveals nothing, or its meaning has drifted | Rename it now, and recheck names as the code changes | medium |
| N2 | Wrong abstraction level | Name exposes an implementation detail that callers should not rely on | Name the concept at the level of the interface | medium |
| N3 | Non-standard nomenclature | Invented word where a pattern, language or domain term exists | Use the established term, including the project's domain vocabulary | low |
| N4 | Ambiguous name | Name is too broad to tell it from its neighbours | Say exactly what it does, even if the name gets long | medium |
| N5 | Length does not fit scope | Terse name used across a wide scope | Short names for tiny scopes, longer and more exact ones for wide scopes | low |
| N6 | Encodings | Type, scope or subsystem prefixes such as `strName`, `m_total` | Drop the prefix | low |
| N7 | Hidden side effects | A `get` or `is` name that also creates, writes or sends | Put the effect in the name, or separate it out | high |

```typescript
// N2: before, commits every implementation to SMTP
interface Notifier { sendSmtp(mailbox: string, body: string): void }
// after
interface Notifier { notify(recipient: string, body: string): void }

// N7: before, a "get" that writes
getCart(userId)
// after
getOrCreateCart(userId)
```

Judgment: prefixes the language or framework gives meaning to (`_private` in Python, `#field` in JavaScript, `use` for React hooks) are conventions, not N6 violations.

## T: Tests

| Code | Label | Detect | Fix | Severity |
|---|---|---|---|---|
| T1 | Insufficient tests | Conditions or calculations that no test exercises | Test everything that could possibly break | high |
| T2 | No coverage tool | Nobody can say which lines or branches are untested | Run coverage and look into the gaps | medium |
| T3 | Trivial tests skipped | Simple behavior left untested because it looks obvious | Write the test; it is cheap and documents behavior | low |
| T4 | Ignored test marks an ambiguity | An unclear requirement is not recorded anywhere, or a skipped test does not say what it is asking | Use a skip to record an unclear requirement, state the question, and get it answered | medium |
| T5 | Boundaries untested | Only mid-range inputs covered | Add tests at and on either side of each boundary | high |
| T6 | Thin tests near a bug | Bug fixed with a single regression test | Test that function exhaustively, since bugs cluster | medium |
| T7 | Failure pattern unread | Failures fixed one by one without comparing them | Look for what the failing inputs share; keep cases complete and ordered so patterns show | low |
| T8 | Coverage pattern unread | A failing test is debugged without checking which code the passing tests run | Compare the code run by passing and failing tests | low |
| T9 | Slow tests | Suite is slow enough that people skip it | Speed it up: remove real I/O and sleeps, split out slow suites | medium |

T7 and T8 are diagnostic techniques more than defects. Use them while debugging; they rarely make a review finding.

Judgment: coverage shows what is untested, not what is well tested, so do not treat a percentage as the goal. For T1, spend the effort where a break is plausible. For T3, skip tests of generated code and plain accessors. For T4, requiring the question to be written down is our addition. T4 (a skip that records an open question) differs from G4 (a skip that hides a failure).

## Overlapping codes

| If you see | Prefer | Rather than |
|---|---|---|
| Unused function | F4 | G9, G12 |
| Unreachable branch | G9 | G12 |
| Boolean that switches behavior | F3 | G15 (use it for enum, int or string selectors) |
| Vague function name | G20 | N1 (use it for variables, types and modules) |
| Name hides a write | N7 | G20, N4 |
| Boundary bug present | G3 | T5 (use it when only the test is missing) |
| Repeated `+ 1` | G33 | G5 |
| Repeated type switch | G23 | G5 (use it when a whole algorithm is copied, switch included) |
| Swallowed exception | No code: write "swallowed error", high, and see `errors-and-boundaries.md` | G4 (it covers disabled checks and tests) |
| Constant in the wrong module | G22 if it is an assumption about another module, G35 if it is a setting | G17, G13 |

This table is our triage advice, not the book's.

## Checklist

- [ ] Are boundaries, nulls, money, uniqueness and concurrency handled exactly? (G3, G26)
- [ ] Are all safeties on: warnings, types, tests? (G4)
- [ ] Is each piece of knowledge in one place? (G5, G23, G33)
- [ ] Can someone explain why the algorithm is correct? (G21)
- [ ] Is any required call order enforced by the signatures? (G31)
- [ ] Does each function do one thing, at one level, with few arguments and no flags? (G30, G34, F1, F3)
- [ ] Do names state behavior, units and side effects? (N1, N4, N7, G20)
- [ ] Does code live where a reader would look, next to the data it uses? (G14, G17, G13)
- [ ] Are interfaces small and free of reach-through chains? (G8, G36)
- [ ] Is dead, commented-out and redundant material gone? (C3, C5, F4, G9, G12)
- [ ] Do the tests cover boundaries and the area around each fixed bug, and run fast from one command? (T1, T5, T6, T9, E2)
- [ ] Does every finding have a location and a fix, and a code where one fits?
