# Naming

Read this when choosing, reviewing or changing the name of a variable, function, class, module, file or constant.

Lines starting `Judgment:` are this skill's own notes, not the book's.

## Contents

- Priorities
- Reveal intent
- Avoid misleading names
- Make distinctions mean something
- Pronounceable and searchable names
- No encodings
- No mental mapping
- Parts of speech: classes and methods
- One word per concept, one concept per word
- Solution-domain and problem-domain terms
- Context: enough, not more
- Renaming safely
- Checklist

## Priorities

When rules pull against each other, prefer in this order:

1. The name is true (it does not mislead).
2. The name says what the thing is for.
3. The name matches the vocabulary already used in this codebase.
4. The name is short.

Judgment: the book gives no such ranking. Point 3 matters most for agents: before inventing a term, grep for how the codebase already names the concept.

## Reveal intent (Ch. 2)

**Name things so a reader knows what they hold or do, and why they exist, without a comment.**

- Why: code can be structurally simple and still unreadable because the context lives only in the author's head.
- Spot it: a comment explaining a variable; names like `data`, `tmp`, `list1`, `result2`, `handle`, `process`; positional indexes (`row[3]`) and bare literals in conditions.
- Fix: put the quantity and unit in the name (`timeoutMs`, `ageInDays`), name the magic values, and replace positional structures with a small type that can answer questions about itself.

Before:

```python
def get(rows):
    out = []
    for r in rows:
        if r[2] == 3 and r[5] > 14:
            out.append(r)
    return out
```

After:

```python
def overdue_loans(loans: list[Loan]) -> list[Loan]:
    return [loan for loan in loans if loan.is_overdue()]
```

The rule about status codes and grace periods now lives in one place, `Loan.is_overdue`.

Judgment: put the unit in the name when the type does not carry it. With a `Duration` or `Money` type, `timeout` and `price` are enough.

## Avoid misleading names (Ch. 2)

**Never let a name suggest something false.**

Judgment: a wrong name is worse than a vague one, because the reader stops checking.

| Violation | Fix |
|---|---|
| `userList` that is actually a set or map | `users`, or `usersById` for a map |
| A word with an established meaning used for something else (`hash` for a non-hashed id, `cache` for the system of record) | Use the accurate word |
| Two long names differing by one buried word | Make the difference prominent, or shorten both |
| The same concept spelled several ways (`canceled`/`cancelled`, `userId`/`uid`) | Pick one spelling everywhere |
| `l`, `O`, `I` as identifiers | Any other name |
| A `get_x` that writes to a database [N7], or a name left behind after behaviour changed | Rename when the behaviour changes |

Even when the container type is accurate, prefer a plural noun over encoding the type. The type may change and the name will not follow.

Judgment: in untyped code, `prices_by_sku` is useful because it describes the key relationship rather than the container.

## Make distinctions mean something (Ch. 2)

**If two names differ, the difference must tell the reader which one to use.**

- Why: arbitrary variation satisfies the compiler and leaves the caller guessing.
- Spot it: number series (`item1`, `item2`); deliberate misspellings to dodge a keyword; noise words such as `Info`, `Data`, `Object`, `the`, or a type repeated in the name (`nameString`, `ordersTable`).
- Fix: name by role or by what actually differs. If nothing differs, merge them.

```typescript
// Before: which one do I call?
getShipment(id); getShipmentInfo(id); getShipmentData(id);

// After: the difference is the contract
getShipment(id); getShipmentWithTrackingEvents(id); getShipmentSummary(id);
```

For two parameters of the same type, use roles: `source`/`destination`, `before`/`after`, `payer`/`payee`.

Judgment: suffixes such as `Dto`, `Row` or `Request` are fine when the project uses them consistently to mark a real layer boundary.

## Pronounceable and searchable names (Ch. 2)

**Use names people can say aloud and find with a text search.**

- Why: code gets discussed, and code gets grepped. Agents rely on grep even more than people do.
- Spot it: vowel-stripped abbreviations (`custAcctBal`, `rcvdTs`); literals such as `7` or `86400` inline; single letters with a wide scope.
- Fix: write the words out; extract literals to named constants; reserve single letters for tiny local scopes.

**Let name length grow with scope [N5].** A two-line lambda parameter can be `x`; a value visible across a module needs a full, distinctive name.

```go
// Before
if n > 5 { time.Sleep(30 * time.Second) }

// After
if failedAttempts > maxLoginAttempts { time.Sleep(lockoutDelay) }
```

Judgment:
- Universally known abbreviations (`id`, `url`, `http`, `db`) and standard domain ones are fine.
- Follow language culture. Go favours short receivers and locals; `i`, `x`/`y`, `df`, `ctx`, `err` are idiomatic in their settings.
- Do not name a literal that explains itself. `count + 1` and `width / 2` need no constant, and `FIVE = 5` adds nothing.
- Avoid building identifiers dynamically (`"on_" + event`) without a comment, because it defeats search.

## No encodings (Ch. 2)

**Do not put type or scope information in names.**

- Why: compilers and editors already know it, it hampers reading, and it goes stale when the type changes.
- Spot it: `strName`, `iCount`, `bIsOpen`, `m_total`, `IRepository`.
- Fix: drop the prefix. If an interface and its implementation compete for a name, give the interface the clean one and mark the implementation.

Judgment: better than a generic `Impl` suffix is saying what makes the implementation particular: `BlobStore` implemented by `S3BlobStore` and `InMemoryBlobStore`.

Judgment: platform conventions win. Keep `I` prefixes in C#, a leading underscore for non-public names in Python, `#` or `_` privates where the project uses them, and `use` for React hooks. These are shared conventions with tooling behind them, not private codes.

## No mental mapping (Ch. 2)

**Do not make the reader translate your name into the real concept.**

- Spot it: you need to remember that `r` means "normalized route without the host".
- Fix: use the concept's name, `normalizedPath`.
- Exception: traditional loop counters `i`, `j`, `k` in short loops.

Being able to hold the mapping in your head is not evidence that the code is clear.

## Parts of speech: classes and methods (Ch. 2)

- **Classes and objects: nouns or noun phrases.** `Invoice`, `RouteParser`, `RetryPolicy`. Not verbs.
- **Avoid vague class words** such as `Manager`, `Processor`, `Data`, `Info`. They often signal too many responsibilities (Ch. 10). If you cannot find a better word, consider whether the class should be split.
- **Methods: verbs or verb phrases.** `cancelBooking`, `publish`, `recalculateTotals`.
- **Predicates read as yes/no questions.** `isExpired`, `hasStock`, `canRetry`. Prefer the positive form [G29], since `!isNotReady` is hard to read.
- **The book prefixes accessors, mutators and predicates** with `get`, `set` and `is`.
- **Prefer named factories over overloaded constructors** when the arguments alone do not explain the meaning, and consider making the constructor private.

```java
new Temperature(300);            // which scale?
Temperature.fromKelvin(300);     // clear
```

Judgment:
- `get`/`set` prefixes are a JavaBean convention. Use properties in Python, C#, Kotlin and Swift, and plain `Name()` accessors in Go.
- Keyword arguments can do the job of a named factory where the language has them.
- `Manager` and similar are acceptable when a framework defines the role.

## One word per concept, one concept per word (Ch. 2)

**Pick one term for each idea and use it across the codebase.** Mixing `fetch`, `retrieve`, `load` and `get` for the same operation makes callers guess at differences that do not exist. The same goes for `Controller`, `Manager` and `Driver` as class roles.

**Do not reuse a term for a different idea.** If `add` elsewhere means "combine two values and return a new one", a method that inserts into a collection should be `append` or `insert`. The test is whether parameters and return values mean the same thing, not whether the word fits loosely.

Judgment: a workable approach:

1. Grep for existing verbs on similar operations.
2. If one dominates, use it.
3. If a real difference exists, choose a different word and make the difference visible (`getCachedUser` reads memory, `fetchUserFromApi` makes a network call), then apply it consistently.

**Prefer plain words to jokes, slang and cultural references.** `purgeExpired()` rather than `thanosSnap()`. Humour does not survive translation or staff turnover.

## Solution-domain and problem-domain terms (Ch. 2)

- **Use computing terms for technical things**: `queue`, `visitor`, `debounce`, `idempotencyKey`. Readers are programmers and these are precise.
- **Use the business's own terms for business things**: `escrow`, `triage`, `accrual`. A maintainer can then ask a domain expert.
- Keep the two separate: code mostly about the domain should read in domain language.

Judgment: do not claim a pattern name you do not implement. A `UserFactory` that is really a cache is misleading.

## Context: enough, not more (Ch. 2)

**Give names context through the enclosing class, function or module.** `state` alone is ambiguous; `address.state` is not. Prefixes (`addrState`) are a last resort.

- Spot it: several variables sharing a prefix, or always travelling together.
- Fix: group them in a type. The grouping often reveals behaviour that belongs there too.

```typescript
// Before
let shipStreet: string, shipCity: string, shipPostcode: string;

// After
interface PostalAddress { street: string; city: string; postcode: string }
let shippingAddress: PostalAddress;
```

**Do not add context the reader already has.** Prefixing every class with the application's initials clutters autocomplete and discourages reuse. Within `billing/`, prefer `Invoice` to `BillingInvoice`; within `Order`, prefer `total` to `orderTotal`.

Use the shortest name that is still clear, and be more specific only where there is something to distinguish: `PostalAddress` and `MacAddress` if both exist, `Address` if only one does.

Judgment: in languages with a flat namespace (C, SQL, CSS) or for symbols exported globally, a prefix does real work. Many files all called `index` or `utils` are also hard to search.

## Renaming safely (Ch. 2)

**Rename when you find a better name.** Do not leave a bad name because someone might be surprised.

The book relies on refactoring tools for this. Judgment: the steps below are ours.

- Use language-server or IDE rename where available. After a text-based rename, search again for strings, config, docs, tests, templates and reflection.
- Update every reference in the same change.

Judgment: treat names that cross a boundary as API: public library symbols, JSON fields, database columns, environment variables, event names, CLI flags. Renaming those needs a migration or alias, and usually the user's agreement. Keep broad renames out of unrelated diffs.

## Checklist

- [ ] Could a newcomer say what each name holds or does without reading a comment or the implementation?
- [ ] Is every name still true, including after this change?
- [ ] Are units clear from the name or the type?
- [ ] Do similar names differ in a way that tells the reader which to use?
- [ ] Are there no noise words (`Data`, `Info`, `Object`) or number series?
- [ ] Can each name be spoken and searched for?
- [ ] Does name length fit scope [N5]?
- [ ] Are unexplained literals named?
- [ ] Are names free of type and scope codes, except where the platform expects them?
- [ ] Are classes nouns, methods verbs and predicates questions?
- [ ] Does each concept use the same word as the rest of the codebase, and only for that concept?
- [ ] Are variables that travel together grouped in a type?
- [ ] Have externally visible names been left alone or migrated deliberately?
