# Tests

Read this when writing, reviewing or refactoring automated tests, or deciding how to test a change. Based on *Clean Code* Ch. 9. Lines starting `Judgment:` are this skill's notes, not the book's.

## Contents

- Hold tests to production standards
- Test-first cycle
- Readability; build-operate-check; a testing language; the efficiency exception
- Asserts and concepts per test
- F.I.R.S.T.
- Checklist

## Hold tests to production standards (Ch. 9)

**Rule:** Give test code the same care in naming, structure and size as production code.
**Why:** Tests must change whenever the code does. Messy ones get slower to change until the team drops them, and then nobody dares to clean the production code either.
**Spot it:** Names like `test1` or `x2`; copied setup blocks; hundred-line tests; a small behaviour change that breaks dozens of unrelated tests; tests commented out or skipped "for now".
**Fix:** Refactor tests as part of the same change. If one edit breaks many tests, move the shared knowledge into one helper instead of patching each.

The payoff is freedom to change: a trusted suite is what makes refactoring safe, even in badly structured code.

Judgment: the book argues that dirty tests are no better than none. In a legacy system an ugly test that pins down current behaviour is still valuable. Keep it, use it to refactor safely, then clean it.

Judgment: the book ties confidence to coverage. Coverage shows what was executed, not what was checked, so treat it as a way to find gaps and not as a goal.

## Work test-first in small steps (Ch. 9)

**Rule:** The three laws of TDD, in short:
1. Write production code only to satisfy a failing test.
2. Write only as much of a test as is needed to fail; failing to compile counts.
3. Write only as much production code as makes that test pass.

**Why:** Code gets covered as it is written and is testable by construction.
**Spot it:** Large untested additions; tests that never failed; code for cases no test mentions.
**Fix:** Take the next smallest behaviour, watch its test fail for the expected reason, make it pass, then refactor with everything green.

Judgment: whether strict TDD beats other disciplined approaches is contested. For exploratory spikes, UI layout or glue code, testing just after is reasonable. Two habits are worth keeping regardless: for a bug fix, first write a test that reproduces it; and see every new test fail at least once, or you don't know that it can.

## Optimise tests for reading (Ch. 9)

**Rule:** Say a lot with few expressions, and show only details that matter to the behaviour under test.
**Why:** Readability matters at least as much in tests as in production code, and irrelevant detail buries the intent.
**Spot it:** Parsing, casts, object wiring or URL building in the body; literals with no visible bearing on the result; the same sequence of calls repeated across tests (duplication, smell G5).
**Fix:** Push incidental detail into well-named helpers. Leave the inputs that determine the outcome in plain sight.

```python
# Before: which of these details matter?
def test_waitlist():
    v = Venue(id=7, name="Hall", tz="UTC", seats=2, address=Address("1 A St", "X", "00000"))
    e = Event(venue=v, title="t", starts_at=datetime(2030, 1, 1, 9, 0), organiser=User(1, "o@example.com"))
    b = BookingService(InMemoryBookings(), FakeMailer(), FakeClock())
    b.book(e, User(2, "a@example.com"))
    b.book(e, User(3, "b@example.com"))
    r = b.book(e, User(4, "c@example.com"))
    assert r.status == "W"
    assert r.position == 1

# After: capacity 2, third booking waits
def test_booking_a_full_event_joins_the_waitlist():
    event = event_with_capacity(2)
    fill(event)

    booking = book(event)

    assert_waitlisted(booking, position=1)
```

Judgment: don't hide the cause. If the reader must open a helper to learn why the expected value is right, the helper removed too much. Some repetition in tests is fine when it keeps each one readable on its own.

## Structure as build, operate, check (Ch. 9)

**Rule:** Give each test three visible parts: set up data, perform one operation, verify the result. Given/when/then and arrange/act/assert are the same shape.
**Why:** Readers find the action and the expectation at once.
**Spot it:** Setup and assertions interleaved; several operations with checks between them; assertions hidden inside setup helpers.
**Fix:** Separate the parts with blank lines. If a second operate step appears, it is probably a second test.

Judgment: an end-to-end or workflow test may legitimately alternate steps and checks, because the sequence is the thing being tested. Keep those few.

## Grow a testing language (Ch. 9)

**Rule:** Build helpers that speak in domain terms on top of the raw APIs, and write tests with those.
**Why:** Tests get shorter to write and easier to read, and an API change is absorbed in one place.
**Spot it:** Tests driving the system through the same low-level calls; assertion messages that mean nothing in the domain.
**Fix:** Let it emerge. Extract a helper when repeated detail obscures tests, not in advance. Useful kinds:
- builders with sensible defaults: `an_order(paid=True)`
- actions: `submit(order)`
- domain assertions: `assert_refused(result, reason="expired")`

Compact, comparable state also helps. Where a test checks several related values, compare one readable representation instead of a column of booleans the eye has to decode.

```typescript
// Before: the eye jumps between the matcher and the name
expect(door.isLocked()).toBe(true);
expect(door.isOpen()).toBe(false);
expect(alarm.isArmed()).toBe(true);

// After
expect(securityState()).toEqual({ door: "locked", alarm: "armed" });
```

Judgment: the book accepts a terse coded string for this kind of state, admitting it strains its own naming advice. Named fields, as above, usually read better and give clearer failure diffs. Reserve dense encodings for grids, boards or timelines where the layout itself carries meaning.

## Relax efficiency, not cleanliness (Ch. 9)

**Rule:** Test code may use more CPU or memory than production code would accept. It may not be less clear.
**Why:** The test environment has different constraints, but the same readers.
**Spot it:** Clever caching or pooling in fixtures that makes them hard to follow; or the reverse, "it's only a test" used to excuse a mess.
**Fix:** Choose the simple implementation in helpers and fakes, provided the suite stays fast overall.

## Test one concept per test (Ch. 9)

**Rule:** Cover a single concept in each test function, with as few asserts as that concept needs.
**Why:** The name can state the behaviour, and a failure points to one cause.
**Spot it:** Names containing "and", or `test_misc`; repeated act/assert groups; comments introducing sections.
**Fix:** Split by concept and name each test after its rule. Splitting also exposes the general rule behind the cases, and with it the cases nobody wrote.

```go
// One rule per test, with its cases in a table
func TestDiscountNeverTakesPriceBelowZero(t *testing.T) {
	cases := []struct {
		name            string
		price, discount int
		want            int
	}{
		{"smaller than price", 500, 200, 300},
		{"equal to price", 500, 500, 0},
		{"larger than price", 500, 900, 0},
	}
	for _, c := range cases {
		t.Run(c.name, func(t *testing.T) {
			if got := applyDiscount(c.price, c.discount); got != c.want {
				t.Errorf("applyDiscount(%d, %d) = %d, want %d", c.price, c.discount, got, c.want)
			}
		})
	}
}
```

**On "one assert per test":** the book treats it as a good guideline, not a law. It prefers several asserts to the duplicated setup or class hierarchy needed to avoid them. Several asserts on one outcome are fine; asserts on unrelated outcomes are not.

Judgment: parameterised tests, which the book does not discuss, remove most of the tension. Use one table per rule; a table whose rows need flags to switch behaviour is several tests in disguise.

## Follow F.I.R.S.T. (Ch. 9)

| Property | Means | Spot a violation | Fix |
| --- | --- | --- | --- |
| **Fast** | Quick enough to run constantly | People skip the suite; sleeps; a real database behind pure logic | Separate logic from I/O; fake slow dependencies; split off slow suites |
| **Independent** | No test relies on another; any order works | Passes alone but fails in the suite, or the reverse; shared mutable fixtures | Fresh state per test; run in random order |
| **Repeatable** | Same result in any environment, including offline | Flaky runs; depends on clock, time zone, locale, network, random seed | Inject the clock and randomness; isolate external systems |
| **Self-validating** | Passes or fails by itself | Output someone must read or compare by hand | Assert on the result |
| **Timely** | Written just before the code it covers | Code judged "too hard to test" afterwards | Test first; treat testing difficulty as design feedback |

Control time instead of waiting for it.

```python
def test_session_expires_after_idle_limit():
    clock = FakeClock()
    session = Session(clock, idle_limit=minutes(15))

    clock.advance(minutes(16))

    assert session.is_expired()
```

Judgment: "repeatable anywhere" fits unit tests. Integration tests need real infrastructure; make it disposable (containers, temporary schemas) and run them separately. Never point tests that write data at production just because the book's list of environments includes it.

Judgment: fakes have a cost the chapter does not dwell on. Tests that assert which internal methods were called break on every refactor. Fake what crosses a process boundary or is slow or non-deterministic, use real collaborators otherwise, and assert on observable results.

## For agents changing tests (our note)

Judgment: these follow from the chapter's aims rather than its text.
- When a test fails after your change, work out whether the test or the code is wrong before editing either. Don't weaken an assertion, skip a test or regenerate a snapshot just to get green.
- Match the project's framework, helpers and naming before adding your own. Look for an existing builder first.
- Report tests you could not run. Don't imply that they passed.

## Checklist

- [ ] Does the test name state the behaviour and the condition?
- [ ] Are the build, operate and check parts easy to see?
- [ ] Is every detail in the body relevant to the outcome?
- [ ] Does it test one concept, with no more asserts than that needs?
- [ ] Is repeated setup in a named helper that leaves the cause visible?
- [ ] Did you see the test fail for the right reason?
- [ ] Does it pass alone, in any order, and offline?
- [ ] Are time, randomness and external systems under the test's control?
- [ ] Is the suite fast enough to run on every change?
- [ ] Would it survive a refactor that keeps behaviour the same?
- [ ] Are edge cases and failure paths covered, including the bug just fixed?
- [ ] Would you accept this code's quality in production?
