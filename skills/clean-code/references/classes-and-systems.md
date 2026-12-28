# Classes and Systems

Read this when designing, splitting or reviewing classes and modules, wiring dependencies, choosing architecture, or judging whether a design is simple enough. Based on *Clean Code* Ch. 10-12. Lines starting `Judgment:` are this skill's notes, not the book's.

"Class" also covers modules, packages and structs with methods. The rules about responsibility and dependency apply without inheritance.

## Contents

- Classes (Ch. 10): layout and encapsulation; responsibility; cohesion; extension; dependency inversion
- Systems (Ch. 11): construction vs use; factories; injection; cross-cutting concerns; growth; decisions and standards; domain languages
- Simple design (Ch. 12): the four rules in order; tests; duplication; expression; minimal parts
- Checklist

## Lay classes out top-down and keep them closed (Ch. 10)

**Rule:** Put constants first, then fields, then public methods, each followed by the private helpers it uses. Keep fields and helpers private.
**Why:** The reader meets the important parts first, and private details stay free to change.
**Spot it:** Public mutable fields; helpers far from their only caller; members made public "for the tests".
**Fix:** Reorder and narrow visibility. The book lets a test justify slightly wider access, but only after looking for a way to keep the member private.

Judgment: the ordering is a Java convention; follow the language's formatter and the file's existing order. Wanting to test a private method usually means it belongs in its own unit with a public interface.

## Give each class one responsibility (Ch. 10)

**Rule:** Keep classes small, measuring size in responsibilities, not lines. A class should have one reason to change (Single Responsibility Principle, SRP).
**Why:** Mixed responsibilities mean a change for one purpose can break another, and readers wade through code they don't need.
**Spot it:**
- No concise name fits, or the name is vague: `Manager`, `Processor`, `Super...`.
- A description of about 25 words needs "and", "or", "if" or "but".
- Different people or events trigger changes to different parts. A class with few methods can still fail this.

**Fix:** Name the reasons to change, then move the fields and methods for each into its own class.

```python
# Before: changes when pricing changes and when the label layout changes
class Parcel:
    def __init__(self, weight_kg, zone, recipient): ...
    def shipping_cost(self): ...
    def label_as_zpl(self): ...

# After
class Parcel: ...                 # weight, zone, recipient
class ShippingRates:              # changes with pricing
    def cost_of(self, parcel): ...
class ZplLabelPrinter:            # changes with label format
    def render(self, parcel): ...
```

Many small classes have no more moving parts than a few large ones; the logic is the same but easier to find. Getting code to work and getting it organised are separate steps, so do the second before calling the task done.

Judgment: "one reason to change" depends on where you draw the line. Split along changes that have happened or are clearly coming, not along every distinction you can imagine. A deep class with a small interface over real complexity is often better than several shallow ones that must be read together. In a framework that fixes a name such as `Manager`, the name alone is no evidence.

## Keep cohesion high (Ch. 10)

**Rule:** Have few instance variables, and have most methods use most of them.
**Why:** When fields and methods depend on each other, the class is one idea.
**Spot it:** Groups of methods that each touch a separate group of fields; fields that exist only to pass values between a few private methods; private helpers that relate to only a small subset of what the class does.
**Fix:** Turn each cluster of fields and methods into its own class. When extracting from a long function would need many parameters, the shared variables may be a class waiting to be named.

```typescript
// Before: two clusters sharing a class
class Playlist {
  private tracks: Track[] = [];
  private position = 0;
  private shareToken?: string;
  private shareExpiry?: Date;
  next() { /* tracks, position */ }
  shuffle() { /* tracks, position */ }
  createShareLink() { /* shareToken, shareExpiry */ }
  isShareValid() { /* shareToken, shareExpiry */ }
}

// After: Playlist keeps tracks and position; ShareLink owns token and expiry
class ShareLink {
  constructor(readonly token: string, private readonly expiry: Date) {}
  isValidAt(now: Date): boolean { return now < this.expiry; }
}
```

Do this in small steps under tests that capture current behaviour, running them after each one. It is a restructuring, not a rewrite.

Judgment: the book moves locals into fields to avoid long parameter lists. That creates hidden inputs and ordering between methods, and shared static state is unsafe under concurrency. Prefer passing values explicitly, or grouping them in a small immutable object, and use fields for state that really outlives one call.

## Organise so new features mostly add code (Ch. 10)

**Rule:** Arrange classes to be open to extension and closed to modification (Open-Closed Principle, OCP).
**Why:** Editing a working class puts everything in it at risk; adding a new one doesn't.
**Spot it:** Each new variant means editing the same class or the same `switch` in several places; private methods that serve only one variant.
**Fix:** Give each variant its own type behind a small shared interface, and move variant-only helpers with it.

```java
interface ExportFormat { byte[] write(Report report); }

final class CsvExport implements ExportFormat { /* CSV quoting lives here */ }
final class PdfExport implements ExportFormat { /* page layout lives here */ }
// Adding XLSX adds a class; the others are untouched.
```

**When not to:** the book is explicit that a class which is logically complete, with no change in prospect, should be left alone. The trigger is actually having to open the class.

Judgment: a single exhaustive `switch` or `match` over a closed set is fine, and in Rust, Kotlin, Swift or TypeScript the compiler lists what to update. Polymorphism suits growing sets of variants; pattern matching suits stable variants with growing operations. Prefer interfaces, composition or plain functions to the base-class hierarchy the book uses.

## Depend on abstractions at volatile points (Ch. 10)

**Rule:** Have a class depend on an interface expressing what it needs, and receive the implementation from outside (Dependency Inversion Principle, DIP).
**Why:** It isolates the class from change in the details, and makes it testable with fixed inputs.
**Spot it:** Constructors that build their own network clients; tests whose results vary with live data; domain code importing infrastructure.
**Fix:** Define a narrow interface near the consumer and pass it in.

```go
type Forecaster interface {
	RainChance(ctx context.Context, at Location) (float64, error)
}

type IrrigationPlanner struct{ forecast Forecaster }

func NewIrrigationPlanner(f Forecaster) *IrrigationPlanner { return &IrrigationPlanner{forecast: f} }
// The test passes a stub that always returns 0.8.
```

Judgment: reserve this for things that vary, are slow, or cross a process boundary. An interface with one implementation and no test need is usually clutter; Ch. 12 likewise warns against requiring an interface for every class.

## Separate construction from use (Ch. 11)

**Rule:** Build and connect objects in one place at startup, and let the rest of the program assume they are ready.
**Why:** Scattered construction hard-codes concrete choices, hides the setup strategy and makes testing harder.
**Spot it:** `if (x == null) x = new RealThing(...)` in getters; singletons reached from business code; environment variables read deep in the logic; import-time side effects.
**Fix:** Move wiring to `main` or modules it calls. Dependencies point from `main` toward the application, and the application knows nothing about `main`.

```python
# main.py: the only file that knows the concrete types
def main():
    settings = Settings.from_env()
    store = PostgresRecipeStore(settings.database_url)
    app = RecipeApp(store=store, search=RecipeSearch(store))
    serve(app, port=settings.port)
```

Judgment: the book concedes that one lazy initialisation does little harm. When laziness is needed for startup cost, put it in the wiring layer or a lazily built provider and make it thread-safe.

## Use a factory when the application decides timing (Ch. 11)

**Rule:** If runtime logic must decide *when* to create an object, give it a factory interface and keep *how* on the wiring side.
**Why:** The application controls timing and arguments without knowing concrete types.
**Spot it:** Domain code that needs infrastructure settings only to construct something.
**Fix:** Inject a factory; a function such as `new_upload: Callable[[str], Upload]` is often enough.

Judgment: plain value objects and entities need no factory. Call the constructor.

## Inject dependencies (Ch. 11)

**Rule:** Let classes declare what they need and stay passive about obtaining it. `main` or a container supplies it.
**Why:** Resolving dependencies is a second responsibility.
**Spot it:** Service locators or registry lookups inside business methods, which still have the object fetching its own dependencies.
**Fix:** Accept dependencies through constructor parameters or setters.

Judgment: the book presents setter and constructor injection as equals and centres on a container with XML configuration. Today prefer constructor injection, which never leaves an object half-built, and wire by hand until that becomes a burden. Many Go, Python and TypeScript services never need a container. A long constructor list is a sign that the class does too much.

## Keep cross-cutting concerns out of domain code (Ch. 11)

**Rule:** Apply persistence, transactions, security, caching and similar concerns around domain objects, declaratively or by wrapping, not inside each one.
**Why:** These concerns cut across every object, so inlining them spreads the same code everywhere and ties the domain to its infrastructure.
**Spot it:** Domain classes that must extend framework types or implement empty lifecycle hooks; the same begin/commit/log/authorise lines in many methods; tests that need a container running; duplicate types that only shuttle fields.
**Fix:** Keep domain logic in plain objects with no framework dependency. Add concerns through decorators, middleware, interceptors or framework annotations.

```typescript
const withCache = (inner: ExchangeRates, cache: Cache): ExchangeRates => ({
  rate: (pair) => cache.getOrLoad(pair.key, () => inner.rate(pair)),
});
```

Judgment: the chapter's Java proxies, AspectJ and EJB comparisons are dated; middleware and decorators fill the role now. Heavy interception hides control flow, so keep it to truly uniform concerns and make it easy to find. A few persistence annotations on an entity are an acceptable compromise, as the book also allows. Separate transfer types are worth having at an API edge where the outside contract must evolve independently.

## Grow architecture incrementally (Ch. 11)

**Rule:** Build for today's requirements with concerns well separated, and add infrastructure when scale calls for it. Don't design everything up front.
**Why:** Nobody gets a system right first time, and a heavy early design resists change because people are reluctant to discard it.
**Spot it:** Queues, plugin systems or services with no current need; stories slowed by the architecture; or the opposite, no agreed direction at all.
**Fix:** Start simple but decoupled, and test domain logic without the infrastructure. Keep a general idea of scope, goals and structure.

Judgment: some choices are costly to reverse: public APIs, stored data formats, tenancy, security model, consistency guarantees. Think those through early. "Decoupled" does not mean "distributed"; a modular monolith meets this advice.

## Decide late, and adopt standards for value (Ch. 11)

**Rule:** Postpone a decision until the last moment at which it can still be made responsibly. Adopt a standard or framework only when it demonstrably helps.
**Why:** Later decisions use better information. A standard can bring reuse and shared skills, but it can also be heavier than the problem.
**Spot it:** Technology chosen before the need is known; "it's the standard" as the only reason given.
**Fix:** Keep the option open behind a narrow interface, note what would trigger the decision, and choose the simplest thing that works now.

Judgment: deferring has a cost too. If the open question makes everyone build abstractions around it, decide.

## Let code speak the domain's language (Ch. 11)

**Rule:** Express domain logic in terms a domain expert would recognise, through a small internal API or domain-specific language where it pays.
**Why:** The smaller the gap between concept and code, the fewer translation mistakes.
**Spot it:** Business rules visible only as index arithmetic and flag checks.
**Fix:** `if booking.overlaps(maintenance_window)` rather than four timestamp comparisons.

Judgment: start with good types and method names. A custom parser or elaborate fluent API is a product you must then maintain.

## Apply the four rules of simple design in order (Ch. 12)

Kent Beck's rules, highest priority first. When two conflict, the earlier one wins.

1. **All tests pass.**
2. **No duplication.**
3. **Intent is clear.**
4. **As few classes and methods as possible.**

After every few lines added, ask whether the design just got worse. If so, clean up and rerun the tests.

Judgment: many practitioners put clarity ahead of removing duplication, especially when the shared code has no good name. Use that order when an extraction would make the code harder to follow.

### 1. Make it verifiable

**Rule:** Have tests that run all the time and pass.
**Why:** A system you can't verify shouldn't ship. Pressure to be testable also pushes toward small classes and loose coupling.
**Spot it:** "Hard to test" given as the reason for no test.
**Fix:** Treat that difficulty as a design fault: split responsibilities or inject the dependency.

### 2. Remove duplication

**Rule:** Eliminate repeated knowledge, even a few lines of it.
**Why:** Each copy is extra work and extra risk when the rule changes.
**Spot it:** Identical lines; similar lines that could be made identical; two implementations of one fact, such as a stored `is_empty` flag beside a count.
**Fix:** Derive one from the other, or extract a method. Small extractions often reveal a misplaced responsibility. For algorithms that differ in one step, the book uses Template Method; passing the step in does the same job without inheritance.

```python
def close_month(ledger, apply_local_rules):
    totals = summarise(ledger)
    adjusted = apply_local_rules(totals)   # the only part that varies
    return post(adjusted)
```

Judgment: code that looks alike but changes for different reasons is not duplication. Merging it couples unrelated things and leads to flag parameters. If unsure, wait for a third case.

### 3. Express intent

**Rule:** Make the code explain itself to the next reader.
**Why:** Most of the cost is maintenance, and maintainers lack the context you have now.
**Spot it:** A name whose contents surprise you; a design pattern in use but not named; tests that don't show how the class is used.
**Fix:** Better names, smaller units, standard pattern names where they truly apply, and tests that serve as examples. Reread the code after it works; the most important step is to make the effort.

### 4. Keep the parts few

**Rule:** Don't multiply classes and methods for their own sake.
**Why:** SRP and deduplication can be overdone, and each part adds something to learn.
**Spot it:** An interface for every class by policy; data and behaviour always split by decree; one-line classes that only forward calls.
**Fix:** Inline what isn't earning its place. This rule ranks last, so never use it to justify duplication, obscurity or missing tests.

## Checklist

- [ ] Can you describe each class in about 25 words without "and", "or", "if" or "but"?
- [ ] Does each class have one reason to change, and a specific name?
- [ ] Do most methods use most of the fields?
- [ ] Would the next likely variant mostly add code and leave existing code alone?
- [ ] Are volatile or slow dependencies passed in behind narrow interfaces?
- [ ] Is concrete wiring confined to `main` or a composition module?
- [ ] Can domain logic be tested without a framework, database or network?
- [ ] Are cross-cutting concerns applied in one place?
- [ ] Does every piece of infrastructure serve a need that exists now?
- [ ] Do all tests pass, before and after each refactoring step?
- [ ] Is each piece of knowledge stated once, without merging things that only look alike?
- [ ] Does every interface, class and layer earn its place?
