# Objects and Data Structures

Read this when designing a class, record or DTO, adding getters and setters, choosing between polymorphism and a switch over types, or reviewing long chains of member access.

Lines starting `Judgment:` are this skill's own notes, not the book's.

## Contents

- Core distinction
- Data abstraction
- Choosing a side: object/data asymmetry
- Law of Demeter
- Hybrids
- Data transfer objects
- Active Record
- Refactoring safely
- Checklist

## Core distinction (Ch. 6)

| | Object | Data structure |
|---|---|---|
| Exposes | Behaviour | Data |
| Hides | Its data and structure | Nothing |
| Has | Methods that do meaningful work | No significant behaviour |
| Cheap to add | A new type | A new operation |
| Expensive to add | A new operation (every type changes) | A new type (every operation changes) |
| Law of Demeter | Applies | Does not apply |

Decide which one you are building before you write it. Most problems in this area come from not deciding. Neither is better in general: "everything should be an object" is not a goal.

## Data abstraction (Ch. 6)

**Expose what the data means, not how it is stored.** Callers that depend on the representation block you from changing it.

- **Do not add getters and setters by reflex.** A private field with a plain getter and setter is, in effect, public.
- **An interface alone does not abstract anything.** If its methods mirror the fields one for one, the representation has still leaked.
- **Use methods to enforce an access policy.** If values must change together, offer one operation that sets them together, not separate setters that allow an invalid state in between.

How to spot it: from the signatures alone, can you say which fields exist and in what units? Do callers fetch several values just to combine them?

```typescript
// Leaks representation: every caller must know how to combine these
interface Battery {
  getCapacityMilliampHours(): number;
  getChargeMilliampHours(): number;
}

// Expresses what callers want to know
interface Battery {
  percentCharged(): number;
  canPower(load: Watts, duration: Minutes): boolean;
}
```

```python
# Separate setters allow start > end between the two calls
booking.start = new_start
booking.end = new_end

# One operation keeps the invariant
booking.reschedule(new_start, new_end)
```

How to fix: list what callers do with each getter, move that work into the object under a domain name, then delete the getters nobody needs.

Judgment: do not abstract a value whose representation *is* its meaning. A coordinate pair, RGB colour, config record or query row can simply expose its fields, preferably immutable. In languages with properties (Python, C#, Kotlin), start with a plain attribute; you can add logic later without changing callers.

## Choosing a side: object/data asymmetry (Ch. 6)

Ask **which is more likely to grow: the set of types or the set of operations?** Decide for each part of the system; one codebase can use both.

| Expected change | Prefer | Reason |
|---|---|---|
| New types, stable operations | Objects with polymorphism | A new type is one new class; existing code is untouched |
| New operations, stable types | Data structures with functions | A new operation is one new function; the types are untouched |
| Neither grows much | Whichever is simpler and matches nearby code | Flexibility would go unused (our addition) |
| Both grow | Pick the dominant axis and isolate the other (our addition) | No free answer; Visitor and similar patterns have costs |

```java
// Types grow (new payment providers), operations are stable: polymorphism
interface PaymentProvider {
    Receipt charge(Money amount);
    void refund(Receipt receipt);
}
```

```typescript
// Operations grow (render, lint, count, export), node types are stable: data + functions
type Node =
  | { kind: "text"; value: string }
  | { kind: "link"; href: string; children: Node[] };

function wordCount(node: Node): number {
  switch (node.kind) {
    case "text": return node.value.split(/\s+/).filter(Boolean).length;
    case "link": return node.children.reduce((n, c) => n + wordCount(c), 0);
  }
}
```

How to spot the wrong choice:

- **Same switch on type in many functions, and new types keep arriving:** move the behaviour into the types.
- **Every new feature adds one method to every class in a hierarchy:** consider plain data with functions outside it.
- **Visitor over a hierarchy that never gains types:** plain data with pattern matching is probably simpler. (Our addition.)

Judgment: the book predates widespread sealed types and exhaustive matching in mainstream languages. With discriminated unions, sealed classes or Rust enums, the compiler can list every place to update when a type is added, so the data-and-functions side is safer than the book's `instanceof` example suggests. Turn on exhaustiveness checks and avoid a catch-all `default`, which silences them.

## Law of Demeter (Ch. 6)

**A method should use its immediate collaborators, not reach through them to theirs.** Each step through an object's internals ties the caller to one more part of the structure.

Inside a method of class `C`, call methods only on:

- `C` itself
- objects the method creates
- objects passed in as arguments
- objects held in `C`'s instance variables

Do not call methods on objects *returned* by those calls.

### Diagnosing a chain

Long chains through objects are called train wrecks `[G36]`. Work through these in order:

1. **Are the links plain data?** Then the rule does not apply. Reading `config.server.tls.certPath` is fine.
2. **Are the links objects with behaviour?** Then the caller knows too much. Go on to the fix.
3. **Accessors on plain data?** Frameworks often force getters onto data types. Judge by whether the type has behaviour, not by the syntax.

Splitting a chain into local variables makes it easier to read and debug, but the caller still knows the whole path. It is not a fix for the coupling.

### Fixing it: tell, don't ask

**Find out what the caller ultimately does with the value, then ask the first object to do that.** Follow the value to its last use; the real intent is often many lines further down.

```python
# Before: the caller walks the warehouse's internals to build a label
printer = warehouse.dispatch_desk().label_station().printer()
printer.send(f"{order.id}|{order.address.postcode}")

# After: the caller states the goal
warehouse.print_shipping_label(order)
```

Avoid two weak fixes:

- **Pass-through accessors** (`getDispatchDeskLabelStationPrinter()`). They hide the dots, bloat the first object and still leak the structure.
- **Returning a deep internal from a shorter call.** This only helps if what comes back is plain data.

While you are there, check whether the calling code mixes levels of detail, such as path separators and file extensions beside business logic `[G34]` `[G6]`. Moving the work into the right object usually fixes both.

Judgment: count knowledge, not dots. These are not violations:

- fluent builders and query builders, where each call returns the same abstraction
- stream, iterator and promise pipelines
- standard value types, such as `name.strip().lower()`
- navigating parsed JSON, config or other plain data

Optional chaining (`a?.b?.c?.d`) prevents a crash but does not reduce coupling. Also weigh the cost: a "tell" method that pulls an unrelated concern into an object (say, HTML rendering in a domain entity) trades one problem for a worse one. Pass the needed collaborator in directly instead.

## Hybrids (Ch. 6)

**Avoid types that are half object, half data structure:** significant behaviour plus public fields, or accessors that make every field effectively public. They are hard to extend with new types *and* with new operations, and outside code starts to work on their fields directly (feature envy).

How to spot it:

- A class has business methods *and* a setter for every field.
- An invariant enforced in one method can be bypassed by a setter.
- Logic about one class's fields lives in several other classes.

How to fix, choosing one direction:

- **Make it an object:** move the outside logic in, remove the setters, and expose operations.
- **Make it data:** move the behaviour out to functions or a service, and make the fields plainly readable.

Judgment: small derived, side-effect-free methods on an immutable record (`fullName`, `isExpired(now)`, `total`) are widely accepted and useful. The harmful mix is business rules together with unrestricted mutation.

## Data transfer objects (Ch. 6)

**Use plain structures with no behaviour at boundaries:** database rows, network messages, parsed input. They are often the first stage in turning raw data into domain objects.

- **Do not dress them up.** Private fields with a getter and setter each add ceremony and no real encapsulation. Use them only where a framework requires it.

Judgment: translate at the edge. Convert to domain types before business logic runs, so that a change in the wire format or schema stops there.

```go
// Wire format: plain data, tags, no rules
type reservationPayload struct {
	Guest  string `json:"guest"`
	Nights int    `json:"nights"`
}

// Boundary: validate and convert once
func reservationFrom(p reservationPayload) (Reservation, error) {
	return NewReservation(p.Guest, p.Nights)
}
```

Judgment: prefer the language's native form: `record`, `@dataclass(frozen=True)`, `data class`, `struct`, `type`/`interface`. Schema validation at the boundary (Pydantic, Zod and similar) is fine; it checks shape, not business policy. In a small CRUD service where the wire, storage and domain shapes match, separate types for each layer may be needless. Split them when they start to diverge.

## Active Record (Ch. 6)

An Active Record is a DTO that mirrors a table or other data source and adds persistence methods such as `save` and `find`.

- **Treat it as a data structure.** Do not put business rules in it; that creates a hybrid.
- **Put the rules in separate objects** that hide their data, which may well be a record instance held inside.

How to spot it: a model class with columns, queries, pricing rules, emails and validation together; or a business rule that cannot be tested without a database.

Judgment: Rails, Django, Laravel and similar frameworks expect some logic on models, and working against the framework has a real cost. Follow the project's convention for small rules. Extract a separate object or service when a rule spans several models, calls external systems, or needs a database only because of where it lives.

## Refactoring safely

This section is our guidance for agents, not the book's.

- Before removing a getter or setter, search for reflective use: serializers, ORMs, templates, dependency injection and mocks may need it.
- Changing public fields or accessors on a published type is a breaking change. Add the new operation, move callers over, then remove the old one if that is in scope.
- Do not convert between polymorphism and switches just for style. Do it when the change at hand is hard because of the current shape.

## Checklist

- [ ] Can I say whether each type is an object or a data structure?
- [ ] Do an object's methods express domain meaning rather than mirror its fields?
- [ ] Does every getter and setter have a real caller or framework need?
- [ ] Are values that must change together changed by a single operation?
- [ ] Did I choose polymorphism or data-plus-functions according to which axis is likely to grow?
- [ ] If I switch over types, does the compiler or a test catch a missing case?
- [ ] Does each method talk only to its direct collaborators, apart from plain data and fluent APIs?
- [ ] Where I removed a chain, did I move the intent, rather than add a pass-through accessor?
- [ ] Are there no types that mix business rules with unrestricted setters?
- [ ] Are boundary types free of business rules and converted at the edge?
- [ ] Do business rules live outside persistence records, or follow a deliberate framework convention?
