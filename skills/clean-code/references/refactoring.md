# Refactoring Messy Code Safely

Read this before restructuring existing code: untangling a function or class, removing a type switch, splitting a module, or cleaning up around a change you were asked to make.

Smell codes such as `[G23]` refer to the Ch. 17 catalogue and appear only where the case studies cite them. Lines marked `Judgment:` are our notes, not the book's.

For a single small file, sections 1, 2, 5 and 7 are enough.

## Contents
1 Scope · 2 Procedure · 3 Order of moves · 4 When a test breaks · 5 When tests are missing · 6 Undoing earlier moves · 7 When to stop · 8 Recurring moves (table) · 9 Worked example · Checklist

## 1. Scope: how much to refactor
Judgment: this section is ours. The book's author chose his own targets and rewrote freely; an agent works on someone else's code for a stated purpose.

- **Do what was asked, no more.** A request to fix a bug or add a feature is not a request to redesign the module. A wide diff hides the real change and costs the reviewer time.
- **Read "leave it cleaner" (Ch. 15, 16) as local and small.** Renaming a confusing local or extracting a condition in the function you are already editing is fine. Renaming a public method, moving files, or restyling untouched code is not, unless asked.
- **If the structure blocks the task, make the smallest enabling refactoring first**, then the feature. Keep the two separate (separate commits, if you were asked to commit) and say why the first was needed.
- **Report the rest.** List larger problems you noticed in a sentence or two, with locations. Let the user decide.
- **Get agreement before changing a contract:** public names or signatures, error behaviour, serialized or stored formats, database schema, deletion of exported code. Ch. 16 renames public methods, changes error behaviour and deletes functions freely, but an agent rarely has that licence.
- **If you can't see the callers, assume they exist.** Keep signatures, return values and module-level names as they are, clean up behind them, and list the contract changes you would suggest. This takes priority over the moves in section 8.
- **Follow the project's conventions** over the book's preferences when they conflict.

## 2. The procedure
### Step 1. Understand the code and name the problem (Ch. 14, 16)
Read the module, its tests and its callers. Write down in one sentence what is structurally wrong, for example "each new export format needs edits in three functions". Counting the places a new variant must touch is a good way to find the missing abstraction. If you can't name the problem, you are not ready to restructure.

### Step 2. Get a trustworthy safety net (Ch. 14, 15, 16)
- Run every suite that covers the code, not just the nearest unit tests. In Ch. 14 a separate acceptance suite pinned a behaviour the unit tests missed, and it was discovered late because only the unit tests were being run.
- Measure coverage if a tool is available `[T2]`. Passing tests prove little if they execute half the code, which was the starting point in Ch. 16 `[T1]`.
- Look at which lines never run `[T8]`. A branch that no reasonable input reaches may be dead or may reveal a wrong algorithm.
- Fill the gaps that matter for the code you will move: boundaries `[T5]`, null or empty input, error paths. Where you find one bug, test the neighbourhood thoroughly `[T6]`, and look for a pattern in which cases fail `[T7]`.
- Judgment: record the baseline: which tests pass, and which already fail.

### Step 3. Make it work, then make it right (Ch. 16)
Separate correcting behaviour from improving structure. Ch. 16 repairs the defects its new tests expose, gets to green, and only then restructures.

Judgment: if the task is "refactor", do not silently fix bugs you find. Pin current behaviour, report the bug, and fix it as its own change if the user wants it. Callers may depend on the wrong answer.

### Step 4. Move in tiny steps, green after each (Ch. 14)
For each step:

1. Pick one move that brings the code nearer the target structure.
2. Make it, touching as little as possible.
3. Run the tests.
4. Green: continue. Red: fix or revert before anything else.

A big-bang rewrite is the main hazard: once behaviour has drifted in many places at once, it is very hard to recover the original. Dozens of small steps are normal; one extraction of error handling in Ch. 14 took about thirty.

Judgment: scale step size to risk. A rename done by a language server needs no ceremony. Batch mechanical edits, run fast targeted tests per step and the full suite at natural checkpoints. Without tests or types, go smaller.

### Step 5. Prove the new structure (Ch. 14)
Check that the problem from Step 1 is gone. Ch. 14 does this by adding a new argument type and seeing that the edits are few and isolated. Do this as a thought experiment unless the new variant was requested.

### Step 6. Make a final pass (Ch. 16)
Reread the whole result from top to bottom. Remove scaffolding, unused parameters, stale comments `[C2]`, and duplication that the earlier moves made visible `[G5]`. Judgment: also run the full suite, linter and type checker, then read the diff as a reviewer would.

## 3. Order of moves
### Replacing a scattered type switch or parallel structures (Ch. 14)
1. **Add the new abstraction beside the old code**, unused. This cannot break anything.
2. **Route one variant through it**, the simplest one. Fix what breaks.
3. **Repeat for the other variants**, one at a time, using the same pattern.
4. **Gather behaviour in the base first**, even if that looks ugly, then push it down into each variant. This keeps the system running while its shape changes.
5. **Run old and new data structures in parallel.** Write to both, switch readers over one by one, and delete the old one when nothing reads it. Never delete first.
6. **Clear obstacles in front of the target move.** Pull error handling out of an `if/else` chain before collapsing it; bundle two values that always travel together into one so that the common method has a small signature `[F1]`.
7. **Collapse the switch into one polymorphic call** `[G23]`.
8. **Delete the leftovers:** old maps, forwarding functions, type predicates. Turn an emptied base class into an interface.
9. **Move the separated parts into their own modules**, such as error types and variants.

Judgment: the same add, migrate, delete sequence works for any interface change, including one that spans services or a database.

### Cleaning up a decent but untidy module (Ch. 15, 16)
A rough order drawn from both case studies; Ch. 16 itself simply walks the file from top to bottom.

1. Names and encodings, and named conditions. These are cheap and make the rest easier to see.
2. Function boundaries: split responsibilities, make return conventions consistent.
3. Hidden ordering between calls.
4. Boundary arithmetic, once names say what the numbers mean.
5. Dead code and conditions that the clearer code shows to be pointless.
6. Placement: move functions and data to the class that owns them.
7. Physical order in the file: callers above callees, related functions together.

Judgment: when many public names must change, rename last or in a separate change so that the structural diff stays readable.

## 4. When a test breaks
Judgment: the first two points are from Ch. 14; the rest are ours. Ch. 16 does edit assertions when it changes what a method returns.

- **Stop and get back to green before the next change** (Ch. 14). Never stack a second change on a red bar.
- **Ask what the old code was guarding against.** In Ch. 14 a null check stopped working because the value that could be null had moved one level up. The guard had to move with it.
- **If the cause isn't clear quickly, revert the step** and take a smaller one.
- **Do not edit the assertion to make it pass** unless the behaviour change was requested. An update needed only because a name or signature moved is legitimate.
- **If a wider suite catches what the fast one missed**, add a fast test for it.

## 5. When tests are missing
Judgment: this section extends the book. Ch. 16 simply writes a new, independent suite first; that is the right default, but it isn't always affordable.

1. **Write characterization tests** for the code you will touch. Feed it representative and boundary inputs and assert what it does today, right or wrong. Mark suspicious results in the test name or a comment, and tell the user.
2. **Prefer a seam outside the mess:** the public function, HTTP endpoint or CLI. Tests on private internals will break as soon as you restructure.
3. **For hard-to-assert output, snapshot it** or run old and new versions over the same inputs and compare.
4. **If the code can't be tested without changing it** (hard-wired clock, network, global state), make only the minimal low-risk change that lets you inject the dependency. Rely on tool-driven renames and extractions and on the type checker.
5. **If you can't run anything,** limit yourself to mechanical, reviewable moves. State plainly that the refactoring is unverified and what should be checked.
6. **Leave the tests with the project** when it already has a test suite, and follow its layout. Otherwise mention the new file and let the user decide whether to keep it.
7. **Keep test effort proportional.** For a two-line change, a couple of tests on that path will do. Do not build a suite for the whole module unasked, and do not add a test framework to a project without asking.

Watch for rewrites that only look equivalent: Python 3.12+ `sum()` rounds floats differently from a `+=` loop, `x or default` replaces `0` and `""`, and `Promise.all` changes ordering and failure behaviour compared with a sequential loop.

Never claim behaviour is preserved on the strength of tests that don't execute the changed lines.

Coverage percentage is a guide, not a goal: in Ch. 16 it fell after the cleanup because the class shrank, while the untested lines were trivial.

## 6. Undoing earlier moves (Ch. 14, 15, 16)
Expect to reverse yourself. One move shows a better one, which makes the first unnecessary. The case studies inline methods they had just extracted, flip a condition back, rename the same method twice, and add exception handling that is removed a few steps later.

- Treat temporary scaffolding as normal, but track it so that none remains at the end.
- Judge each move by the code as it now is, not by the effort already spent.
- If a fix works but its reason is not evident to a reader, try another. In Ch. 15 an extra parameter enforced call order but looked arbitrary `[G32]`, so it was replaced by a function that performs both steps in order.
- Before polishing a function, check that something other than its tests uses it `[F4]`. Ch. 16 carefully refactors one method and then deletes it for lack of callers.

Judgment: reversals belong in your working process. The final diff should show the destination, not the wandering. If you are flipping between two forms with no clear winner, keep the original.

## 7. When to stop
Judgment: these stopping rules are ours. The book sets no stopping point and favours continual small cleanup.

Stop when any of these holds:

- The problem named in Step 1 is gone and the requested task is done.
- The next improvement would touch files or contracts outside the request.
- The remaining changes are matters of taste, or serve only imagined variants.
- You can no longer verify the steps you are taking.

Conversely, stop *adding features* and refactor when you can see that the next variant will make the structure much worse (Ch. 14). It is cheapest then. Judgment: propose this to the user if it goes beyond a small enabling change.

Always stop on green, with no half-finished migration. If you must leave one in place, say so.

## 8. Recurring moves
| Situation | Move | Smell |
|---|---|---|
| Type switch repeated or growing with each variant | Give each variant a class, enum member or function table entry; make one polymorphic call | G23 |
| Several arguments always passed together | Bundle them into one object, or pass an iterator or cursor | F1 |
| Boolean flag selects between two behaviours | Split into two named functions | G15 |
| Compound condition inline | Extract a well-named predicate | G28 |
| Negated condition that is hard to read | Invert it and state it positively | G29 |
| Function does more than its name suggests | Rename it to cover the whole effect | N7 |
| Function mixes two jobs, such as computing and formatting | Split so that each does one | G30 |
| Sibling functions follow different conventions | Make them consistent | G11 |
| Calls work only in a certain order | Make the dependency visible: pass the result along, or wrap both in one function | G31 |
| Structure or parameter that looks arbitrary | Restructure so that the reason shows | G32 |
| `+1` and `-1` scattered around | Put the boundary adjustment in one place and name the value for what it is | G33 |
| Condition always true or code never reached | Confirm, then delete | G9 |
| Function nobody calls | Search all usages, then delete it | F4 |
| Duplicated logic or checks | Extract one function, or use a type that makes the check needless | G5 |
| Integer or string constants for a closed set | Use an enum | J3 |
| Bare literal with a meaning | Use a named constant | G25 |
| Method mostly uses another class's data | Move it to that class | G14 |
| Detail of one implementation sits in the abstraction, or generic code sits in the implementation | Push down or pull up | G6 |
| Base class creates or refers to its subclasses | Put creation in a factory | G7 |
| Code silently relies on a fact held elsewhere | Turn it into an explicit call or parameter | G22 |
| Static function works on one object's state | Make it an instance method | G18 |
| Dense calculation | Introduce explanatory intermediate variables | G19 |
| Algorithm works but nobody can say why | Work it out, then rewrite it simply | G21 |
| Name suggests mutation but a new value is returned, or the reverse | Rename it so that call sites read truthfully | G20, N4 |
| Name is vague, or exposes the implementation | Rename for meaning, at the right level of abstraction | N1, N2 |
| Scope or type prefixes on names | Remove them | N6 |
| Change history in comments | Delete it; version control has it. Keep legal notices | C1 |
| Comment is out of date, or repeats the code | Correct or delete it | C2, C3 |
| Empty constructors, noise keywords, other clutter | Delete | G12 |
| Unrelated types nested in one another | Move them to separate files | G13 |

Judgment on this table:

- **Deletion:** a search can miss reflection, dependency injection, templates, configuration and external users. For exported code in a library, deprecate it or ask.
- **G12, G4:** Ch. 16 strips most `final` keywords (G12) and an explicit serialization version (G4). Many teams want both, and the book itself records objections to the latter. Leave such markers alone unless the project says otherwise.
- **G23:** a single switch over a stable set, or an exhaustive `match` on a sum type, is often clearer than a class hierarchy.
- **G7:** Ch. 16 uses a mutable global factory. Prefer passing the dependency in.

## 9. Worked example
An original example in Python. The user has asked for a new `drone` delivery method and agreed to a small cleanup first. Problem in one sentence: every method needs edits in two functions, and they can fall out of step.

```python
def quote(method, kg):
    if method == "van":
        return 4 + kg * 0.5
    elif method == "bike":
        if kg > 10:
            raise ValueError("too heavy")
        return 3
    return 0

def eta_hours(method):
    if method == "van":
        return 24
    elif method == "bike":
        return 2
    raise KeyError(method)
```

**Step A: pin behaviour.** There are no tests, so write some against the public functions.

```python
def test_quote_known_methods():
    assert quote("van", 2) == 5
    assert quote("bike", 2) == 3

def test_bike_weight_limit():
    assert quote("bike", 10) == 3          # boundary
    with pytest.raises(ValueError):
        quote("bike", 10.1)

def test_eta_known_methods():
    assert eta_hours("van") == 24
    assert eta_hours("bike") == 2

def test_unknown_method_today():
    assert quote("rocket", 1) == 0         # suspicious: unknown method is free
    with pytest.raises(KeyError):
        eta_hours("rocket")
```

The two functions disagree about unknown methods. Keep that and report it; do not fix it here.

**Step B: add the abstraction, unused.** Green.

```python
@dataclass(frozen=True)
class Delivery:
    base: float
    per_kg: float
    hours: int
    max_kg: float = math.inf

    def quote(self, kg):
        if kg > self.max_kg:
            raise ValueError("too heavy")
        return self.base + kg * self.per_kg

METHODS = {"van": Delivery(base=4, per_kg=0.5, hours=24)}
```

**Step C: route `van` through it.** Begin `quote` with `if method in METHODS: return METHODS[method].quote(kg)`, remove the `van` branch, and leave the `bike` branch as it was. Green.

**Step D: add `bike` to the table, then delete its branch.** Green. **Step E: switch `eta_hours` in the same way.** The result:

```python
METHODS = {
    "van": Delivery(base=4, per_kg=0.5, hours=24),
    "bike": Delivery(base=3, per_kg=0, hours=2, max_kg=10),
}

def quote(method, kg):
    delivery = METHODS.get(method)
    return delivery.quote(kg) if delivery else 0

def eta_hours(method):
    return METHODS[method].hours
```

**Step F: prove it.** `drone` is one new row plus its tests, made as a separate change.

**Stop here.** One data class was enough, because the variants differ only in values; subclasses would be speculation. Report to the user: "Unknown methods are quoted at 0 but raise `KeyError` for the ETA. I kept both. Should `quote` raise as well?"

## Checklist
- [ ] Is every change within what the user asked for, or a small step needed to do it?
- [ ] Did I run all relevant suites first and record the baseline?
- [ ] Do tests execute the lines I am changing, including boundaries and error paths?
- [ ] If tests were missing, did I pin current behaviour first, or say clearly that the work is unverified?
- [ ] Did I introduce the new structure beside the old and migrate gradually?
- [ ] Were the tests green after each step, without weakened assertions?
- [ ] Are bug fixes and features separate from the restructuring?
- [ ] Did I search for all users, including dynamic and external ones, before deleting or renaming?
- [ ] Is all scaffolding gone, with no half-finished migration?
- [ ] Is the problem I named at the start gone, without abstractions for imagined needs?
- [ ] Did I report suspected bugs and larger problems instead of silently changing them?
