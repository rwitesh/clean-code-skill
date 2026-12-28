# Errors and Boundaries

Read this when writing or reviewing error handling, null/absent values, or code that touches a third-party library, another team's API, or an API that does not exist yet. Based on *Clean Code* Ch. 7-8. Lines starting `Judgment:` are this skill's notes, not the book's.

## Contents

- Errors: separate handling from logic; scope first; exceptions vs return codes; checked exceptions; context; classify by caller; special cases; null out; null in
- Mapping to Go, Rust and TypeScript
- Boundaries: contain foreign types; wrap; learning and boundary tests; APIs that don't exist yet
- Checklist

## Keep error handling separate from the main logic (Ch. 7)

**Rule:** Write the normal path so it reads as a plain sequence of steps, and put failure handling somewhere it can be read on its own.
**Why:** When the two are interleaved, neither the algorithm nor the recovery policy can be checked.
**Spot it:** Success steps sit in nested `if ok` blocks; more lines deal with failure than with work; one function both does the job and decides how to report failure.
**Fix:** Move the steps into a function that signals failure, and let a thin caller decide what failure means.

```python
# Before: the steps are buried in status checks
def publish_episode(episode_id):
    episode = load_episode(episode_id)
    if episode != NOT_FOUND:
        status = transcode(episode)
        if status == OK:
            push_to_feed(episode)
        else:
            log.error("transcode failed")
    else:
        log.error("no episode")

# After: one function does the work, one owns the failure policy
def publish_episode(episode_id):
    try:
        _transcode_and_push(episode_id)
    except PublishError:
        log.exception("could not publish episode %s", episode_id)

def _transcode_and_push(episode_id):
    episode = load_episode(episode_id)
    transcode(episode)
    push_to_feed(episode)
```

Judgment: log-and-continue is right only where the caller really can proceed. Otherwise let the error travel to a layer that can act on it, and log it once there rather than at every level.

## Signal failure with exceptions, not status codes (Ch. 7)

**Rule:** In a language with exceptions, raise when an operation cannot do its job. Don't return a sentinel or set a flag.
**Why:** A status code must be checked right after the call, and nothing reminds the caller who forgets.
**Spot it:** `-1`, `false`, `""` or an `INVALID` constant meaning "failed"; a `lastError` field; callers that ignore the return value.
**Fix:** Raise at the point of detection and delete the checks in between.

Judgment: the target is *ignorable* codes. Error values the compiler or linter makes you handle are a different thing; see the language mapping below. Expected outcomes, such as a failed form validation or a cache miss, are often better modelled as ordinary return values.

## Define the failure scope first (Ch. 7)

**Rule:** When code can fail partway, write the try/catch/finally (or equivalent) and a test that forces the failure before filling in the body.
**Why:** The block behaves like a transaction: whatever happens inside, the handler must leave the program in a consistent state. Starting there makes you decide what callers can rely on.
**Spot it:** Handlers added afterwards around a large body; state changed before the step that may fail; resources not released on the error path; no test for the failure path.
**Fix:**
1. Write a test that triggers the failure and asserts what the caller sees.
2. Write the block with a broad catch to get it passing.
3. Narrow the catch to the type actually raised.
4. Add the real logic inside, keeping the state guarantee.

Judgment: prefer the language's cleanup construct (`with`, `defer`, `using`, try-with-resources, RAII) to a hand-written `finally`. A catch block does not undo side effects by itself; use a real transaction, or build the new state and swap it in at the end.

## Prefer unchecked exceptions in application code (Ch. 7)

**Rule:** Don't make every intermediate function declare a low-level failure it neither causes nor handles.
**Why:** A new checked exception deep down forces signature edits all the way up, which breaks encapsulation and the Open/Closed Principle.
**Spot it:** `throws` lists that grow with each layer; high-level signatures naming SQL or socket errors; `throws Exception` used to silence the compiler.
**Fix:** Use unchecked types, or translate at a layer boundary into one type that layer owns. The book allows checked exceptions for critical libraries whose callers must respond.

Judgment: the book calls this debate settled. It isn't quite. Typed errors in Rust, Swift and Kotlin-style sealed results show that visible failure types are useful when they are cheap to propagate. The lasting lesson is not to leak low-level failure types through unrelated layers.

## Give every error enough context (Ch. 7)

**Rule:** Say which operation failed and how, and carry enough data for the handler to log it usefully.
**Why:** A stack trace shows where the code was, not what it was trying to achieve.
**Spot it:** Messages like "error" or "invalid input"; a new error raised without its cause; a catch that logs a fixed string and drops the original.
**Fix:** Include the operation, the key identifiers and the underlying cause.

```python
try:
    payload = tile_server.fetch(tile_id)
except TimeoutError as exc:
    raise MapRenderError(f"fetching tile {tile_id} for map {map_id} timed out") from exc
```

Judgment: keep secrets, tokens and personal data out of messages, and don't show internal detail to end users.

## Classify errors by how callers handle them (Ch. 7)

**Rule:** Design error types around what the catcher will do, not around which component or vendor failed.
**Why:** Most handlers do the same thing whatever the cause, so a type per cause only multiplies identical catch blocks.
**Spot it:** Several catch clauses with near-identical bodies; vendor exception types in business code; subclasses nobody catches separately.
**Fix:** Wrap the source and translate its errors into one type for that area, with details carried as data. Add a second type only when some caller needs to catch one and let the other through.

```typescript
class SmsUnavailable extends Error {}
class SmsRejected extends Error {}   // separate because callers retry the first and never this one

class SmsSender {
  constructor(private readonly vendor: VendorSmsClient) {}

  async send(to: PhoneNumber, body: string): Promise<void> {
    try {
      await this.vendor.dispatch({ msisdn: to.e164, text: body });
    } catch (cause) {
      if (isInvalidRecipient(cause)) throw new SmsRejected(`recipient refused by carrier`, { cause });
      throw new SmsUnavailable(`sending SMS failed`, { cause });
    }
  }
}
```

## Remove special cases from the normal flow (Ch. 7)

**Rule:** If a "failure" is really an ordinary business case, return an object that already behaves correctly for it (the Special Case pattern).
**Why:** Callers follow one path and the odd case lives in one place.
**Spot it:** A catch block that computes a default and carries on; the same `if missing, use X` at several call sites.
**Fix:** Have the provider return the special-case object.

```python
# Before
try:
    plan = plans.for_account(account_id)
    limit = plan.upload_limit()
except PlanNotFound:
    limit = FREE_UPLOAD_LIMIT

# After: plans.for_account returns FreePlan() when no paid plan exists
limit = plans.for_account(account_id).upload_limit()
```

Judgment: use this only when the default is correct for every caller. A special case that hides a real fault, such as returning the free plan because the database was down, is worse than an exception.

## Don't return null (Ch. 7)

**Rule:** Don't use null to mean "nothing" or "it failed". Return an empty collection, return a special-case object, or raise.
**Why:** Each null return hands every caller a check, and a single missed one fails far from the cause.
**Spot it:** Null checks on nearly every line; `if (list != null)` before a loop; nested guards.
**Fix:** Return `[]` for "none". Wrap third-party functions that return null so the null stops at the wrapper.

Judgment: the danger is *untracked* null. `Optional`, `Option<T>`, Kotlin/Swift `T?` and `T | undefined` under `strictNullChecks` make absence visible and checked, so they are fine for a lookup that may legitimately miss. Still return empty collections rather than optional ones, unless "none" and "unknown" differ.

## Don't pass null (Ch. 7)

**Rule:** Treat null arguments as forbidden by default, except where an external API requires them.
**Why:** The callee has no good response. Throwing a different exception or asserting documents the problem but still fails at runtime.
**Spot it:** Calls like `render(doc, null, null, true)`; functions that open with a stack of null guards for internal callers.
**Fix:** Forbid null arguments by convention, so any null argument is a bug to fix at the caller.

Judgment: to remove a legitimate "no value" argument, split the function, offer an overload or default, or pass a special-case object.

Judgment: let the type system enforce this where it can. At trust boundaries (HTTP input, public library entry points, deserialised data) validate explicitly and fail fast; inside, don't repeat the checks.

## Mapping to languages with error values (our note)

Judgment: Ch. 7 assumes Java-style exceptions. In languages where errors are values, keep the goals (main path readable, failures impossible to miss, context attached, types shaped by the caller) and use the local idiom. Don't introduce exceptions or `panic` to follow the book literally.

| Book's advice | Go | Rust | TypeScript |
| --- | --- | --- | --- |
| Exceptions over return codes | Return `error` last; never discard it with `_` silently | `Result<T, E>` with `?`; `panic!` for bugs only | Throw for unexpected faults; a discriminated union for expected outcomes |
| Keep the main path clear | Return early on error, success path unindented | `?` and combinators | `async`/`await` with one `try` at the layer that decides |
| Add context | `fmt.Errorf("load route %s: %w", id, err)` | `.map_err(...)`, or `.context(...)` with `anyhow` | `new Error(msg, { cause })` |
| Classify by caller | Sentinel or typed errors only where callers use `errors.Is`/`errors.As` | Enum variants callers match on (libraries); an opaque error in applications | Union tags or error classes callers branch on |
| Don't return null | `(T, bool)` or `(T, error)`; a nil slice is a valid empty one | `Option<T>` | `T \| undefined` with `strict` on; `[]` for none |
| Scoped cleanup | `defer` | `Drop` | `finally`, or `using` where supported |

- **Go:** repeated `if err != nil` is idiomatic, not clutter to abstract away. Reduce it by extracting functions, not by hiding control flow. `%w` makes the wrapped error part of your API; use `%v` when callers should not depend on it. Avoid returning a nil pointer with a nil error.
- **Rust:** `unwrap()` outside tests and prototypes is the equivalent of an unchecked null. Use `expect` with the invariant as its message when failure would be a bug. Converting errors with `From` at module edges is the wrapper advice in another form.
- **TypeScript:** thrown types are not in signatures and a caught value is `unknown`, so narrow before use. Pick one convention per layer; mixing `Result` objects and throws in one module means callers must handle both. Unawaited promises lose errors.

```typescript
type RedeemResult =
  | { kind: "redeemed"; credit: number }
  | { kind: "expired"; on: Date }
  | { kind: "alreadyUsed" };
// Expected outcomes are in the type; a lost database connection still throws.
```

## Contain foreign interfaces (Ch. 8)

**Rule:** Keep a third-party or very general type inside the class, or small family of classes, that uses it. Don't take it or return it in public APIs.
**Why:** Providers design for breadth and you need something narrow. A broad type lets any holder misuse it, and its changes reach everywhere it was passed.
**Spot it:** The same cast, key lookup or parsing at many call sites; raw maps, SDK responses or ORM rows crossing modules; a vendor import in dozens of files.
**Fix:** Wrap it in a domain type exposing only the operations you need, which is also where business rules can be enforced.

```typescript
// Before: every holder can clear it or insert junk, and must know the key format
function applyFlags(flags: Map<string, unknown>) { /* ... */ }

// After
class FeatureFlags {
  private readonly values: ReadonlyMap<string, boolean>;
  constructor(values: ReadonlyMap<string, boolean>) { this.values = new Map(values); }
  isEnabled(flag: FlagName): boolean {
    return this.values.get(flag) ?? false;
  }
}
```

Judgment: the book itself says not to wrap every map. A local collection or a private field needs nothing. Skip wrappers for stable, ubiquitous things (standard library types, your web framework inside its own handlers) and spend them on volatile, awkward or hard-to-test dependencies. A wrapper that mirrors the vendor API method for method isolates nothing.

## Wrap third-party APIs behind something you own (Ch. 7-8)

**Rule:** Depend on an interface you control and touch the vendor in as few places as possible.
**Why:** One place to change on upgrade or replacement, easy faking in tests, and an API in your own vocabulary.
**Spot it:** Business logic that builds vendor request objects; tests that patch vendor internals; vendor names in domain code.
**Fix:** Use a thin wrapper, or an Adapter that converts the interface you want into the one provided. Translate data and errors there.

## Learn an API through tests (Ch. 8)

**Rule:** When a library is unfamiliar, write small tests that call it the way you intend to use it, before using it in production code.
**Why:** Learning and integrating together makes it unclear whose bug you are chasing. The tests cost little, since you had to learn the API anyway.
**Spot it:** Guesswork inside production code; comments like "seems to need this call first".
**Fix:** Write one test per question, record what you find as assertions, then put that knowledge in the wrapper.

```python
def test_parser_keeps_first_value_for_duplicate_headers():
    parsed = vendor_mail.parse("X-Tag: a\nX-Tag: b\n\nhi")
    assert parsed.headers["X-Tag"] == "a"
```

## Keep boundary tests for upgrades (Ch. 8)

**Rule:** Keep tests that exercise the dependency as production does, and run them on each new version.
**Why:** They show incompatible changes at once. Without them teams put off upgrades.
**Spot it:** Every test fakes the vendor, so nothing would notice a behaviour change.
**Fix:** Keep a small suite against the real library or a sandbox, covering only behaviour you rely on.

Judgment: tests that hit a live network service belong in a separate, less frequent run so the main suite stays fast and repeatable.

## Code against an interface you wish you had (Ch. 8)

**Rule:** If the other side is not ready or not known, define the interface you need, code to it, and write an adapter when the real API arrives.
**Why:** You aren't blocked, your code stays in its own terms, and you get a seam for testing.
**Spot it:** Work stalled on another team; speculative code against a guessed vendor format; TODOs scattered through business logic.
**Fix:**

```go
// Owned by us, shaped by what checkout needs.
type TaxQuoter interface {
	Quote(ctx context.Context, basket Basket, dest Region) (Money, error)
}

// Used in tests now; a real adapter follows when the tax service publishes its API.
type fixedTax struct{ amount Money }

func (f fixedTax) Quote(context.Context, Basket, Region) (Money, error) { return f.amount, nil }
```

Judgment: keep the wished-for interface small, and expect to revise it. Details such as latency, batching and partial failure often don't fit the first guess.

## Checklist

- [ ] Can the main path be read without wading through failure handling?
- [ ] Is every failure impossible to miss (raised, or a value the caller must handle)?
- [ ] Is state consistent and are resources released if any step fails?
- [ ] Does each error name the operation, the key identifiers and the cause?
- [ ] Do error types match distinctions that callers actually act on?
- [ ] Are ordinary "missing" cases handled by the provider and not by catch blocks?
- [ ] Do functions return empty collections or explicit optionals, never surprise nulls?
- [ ] Are null arguments absent from internal calls, and is outside input validated at the edge?
- [ ] Does the error style match the language's idiom and the surrounding code?
- [ ] Are vendor types and vendor errors confined to a wrapper or adapter?
- [ ] Does any test exercise the real dependency in the way production uses it?
- [ ] Does each wrapper earn its place by narrowing, translating or isolating something?
