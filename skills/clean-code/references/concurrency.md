# Concurrency

Read this when writing, reviewing or debugging code where more than one thread, task, goroutine or process touches the same state or resource, including code that merely runs inside a concurrent host (web server, job runner, UI framework).

Lines starting `Judgment:` are our notes, not the book's.

## Contents

1. Decide whether you need it
2. Design principles
3. Shared-state rules
4. Compound operations and where to lock
5. Know your library
6. Execution models
7. Deadlock: four conditions and how to break each
8. Shutdown
9. Testing threaded code
10. Mapping to modern practice
11. Checklist

## 1. Decide whether you need it (Ch. 13, App. A)

Concurrency separates *what* runs from *when* it runs. That can improve structure and throughput, but it adds overhead, code, and bugs that rarely reproduce.

- **Find out where the time goes first.** Overlapping work helps when tasks wait on I/O. Extra threads do not speed up work that already saturates the CPU; that needs more processors or a better algorithm.
  - Spot: a thread pool added "for speed" with no measurement, or a pool far larger than the core count doing pure computation.
  - Fix: measure, classify the work as I/O-bound or CPU-bound, then choose. Keep a throughput test with an explicit target.
- **Expect the design to change.** Partitioning work, ownership and shutdown are design decisions, not a wrapper around a sequential loop.
- **Don't assume the framework makes you safe.** A server may run handlers concurrently, so fields on singleton handlers, module globals and caches are shared state.

`Judgment:` in runtimes with a global interpreter lock (standard CPython builds), threads help I/O but not pure-Python CPU work; use processes or native code that releases the lock. The lock does not make compound operations in your code atomic.

## 2. Design principles (Ch. 13, App. A)

### Separate concurrency policy from business logic
Why: threading has its own reasons to change and its own failure modes. Mixed code forces you to debug both at once.

Spot: one function that accepts work, spawns threads, computes results and handles shutdown; domain classes that import locks or executors.

Fix: put domain logic in plain objects that know nothing about threads. Put scheduling behind one small component, so changing from a thread per job to a bounded pool touches one place.

```python
# Before: policy and work are tangled, and thread count is unbounded
def on_upload(photo):
    def work():
        thumb = resize(photo, 200)
        store.save(photo.id, thumb)
    threading.Thread(target=work).start()

# After: the work is plain and testable; the policy is replaceable
def make_thumbnail(photo, store):
    store.save(photo.id, resize(photo, 200))

class PooledScheduler:
    def __init__(self, workers):
        self._pool = ThreadPoolExecutor(max_workers=workers)

    def schedule(self, fn, *args):
        return self._pool.submit(fn, *args)   # caller must observe the future's errors
```

### Bound the concurrency
Why: one thread or task per request works in a demo and exhausts memory, sockets or connections under load.

Spot: a spawn inside an accept loop or a loop over user-sized input, with no limit.

Fix: a fixed-size pool, semaphore or worker group, with the limit configurable.

`Judgment:` a bounded pool can still have an unbounded queue in front of it (the case for Python's `ThreadPoolExecutor` and Java's `newFixedThreadPool`). Under sustained overload, bound the queue too and decide whether to block, reject or drop.

### Make workers independent
Give each worker its own partition of the data, passed in as arguments and held in locals. If nothing is shared, nothing needs a lock.

Spot: workers appending to a common list or updating common counters as they go.

Fix: each worker returns its result; one owner merges them.

## 3. Shared-state rules (Ch. 13, App. A)

`Judgment:` the book does not rank these; we suggest trying them in this order.

1. **Don't share.** Partition the data or keep it local.
2. **Copy.** Hand out read-only snapshots, or let each worker fill its own copy and merge in one thread. Measure before rejecting this on allocation cost; avoiding a lock often pays for the copy.
3. **Encapsulate.** If state must be shared, hide it behind one object that does its own guarding. Every extra place that can update it is a place to forget the lock.
4. **Guard with the smallest correct critical section.** Lock all of the invariant, and nothing else.

**A single line is not necessarily atomic.** `count++` is a read, an add and a write. Two threads can both read 41 and both write 42, losing an update. Look for increments, `+=`, check-then-set, lazy initialisation and read-modify-write on any shared field.

**Know your language's memory model** well enough to say which operations are atomic. In Java, for example, plain 64-bit `long` and `double` writes are not guaranteed to be atomic.

`Judgment:` atomicity is only half the problem. Without synchronization (a lock, atomic, `volatile`, or channel operation), another thread may never see a write or may see writes out of order. Guard reads as well as writes; a locked setter with an unlocked getter is a bug. In Go, C and C++ treat any data race as a defect even if it looks harmless.

**Keep critical sections few and small.** Don't reduce their number by making each one large. Locks add delay and contention. Do slow work (network, disk, parsing, callbacks) outside the lock.

```go
// Before: every caller waits for the network
func (c *RateCache) Refresh(code string) error {
    c.mu.Lock()
    defer c.mu.Unlock()
    rate, err := c.api.Fetch(code)
    if err != nil {
        return err
    }
    c.rates[code] = rate
    return nil
}

// After: only the map write is guarded
func (c *RateCache) Refresh(code string) error {
    rate, err := c.api.Fetch(code)
    if err != nil {
        return err
    }
    c.mu.Lock()
    defer c.mu.Unlock()
    c.rates[code] = rate
    return nil
}
```

`Judgment:` small does not mean split. Breaking one invariant across two short lock scopes creates a race. The "after" version also permits duplicate or out-of-order refreshes; if that matters, add per-key de-duplication or versioning.

**Avoid calling one locked section from another.**

`Judgment:` nested locking is how lock-order deadlocks start. Never call unknown code (listeners, callbacks) while holding a lock.

## 4. Compound operations and where to lock (Ch. 13, App. A)

Individually thread-safe methods do not make a thread-safe sequence. Between two calls, another thread can invalidate what the first one told you.

Spot: `if has(...) then get/put(...)`, `if not empty then pop`, `size()` followed by an index, or iteration over a shared collection.

Prefer one method on the shared object per logical operation. When the caller needs several steps, choose:

| Option | How | Use when |
|---|---|---|
| Server-based locking (default) | The shared object offers one method that does the whole operation under its own lock | You own the class |
| Adapted server | Wrap the class in one that adds the combined, locked method | You can't change the class; all access must go through the wrapper |
| Client-based locking | Every caller takes the same lock around the sequence | Last resort |
| Tolerate the failure | Catch and recover from the rare bad interleaving | Rarely; only if provably harmless |

Server-based locking wins because the policy lives in one place, callers don't repeat it, and nobody can forget it. With client-based locking, one missed call site breaks all the others.

```java
// Before: both calls are synchronized, yet two threads can sell the last seat
if (seats.hasAvailable()) {
    ticket = seats.reserveNext();
}

// After: one atomic operation; the API is honest about "none left"
Optional<Ticket> ticket = seats.tryReserveNext();
```

`Judgment:` across processes or machines, an in-memory lock protects nothing. Move the atomic step to the shared store: a transaction, unique constraint, conditional update, or idempotency key.

## 5. Know your library (Ch. 13, App. A)

- **Use the platform's concurrent collections** and their compound operations (put-if-absent, compute, compare-and-set) instead of a plain collection plus hand-written locks.
- **Use the standard executor or pool and futures**, not hand-rolled thread management. Start independent work, do other work, then wait for the result.
- **Consider non-blocking atomics for single values** such as counters and flags. They retry on conflict instead of blocking.
- **Know the coordination primitives**: explicit locks, counting semaphores, latches.
- **Check thread safety before sharing any library object.** Database connections, date formatters and ordinary collections are common offenders. `Judgment:` treat undocumented as unsafe.

`Judgment:` the book's performance claims date from Java 5. Atomics are not always faster under heavy contention, and a concurrent map is not a free upgrade for unshared data. Measure. Several atomics together do not protect an invariant that spans them; use a lock or swap one immutable snapshot. Avoid writing your own lock-free structures.

## 6. Execution models (Ch. 13)

Most problems are a variation of one of these. Name the model, then use its known solution.

| Model | Shape | Main risks | Usual approach (our note) |
|---|---|---|---|
| Producer-consumer | Producers fill a bounded queue; consumers drain it; each waits on the other | Stuck waits, especially at shutdown | Library blocking queue or channel, with a defined close signal |
| Readers-writers | Many readers, occasional writers | Writers starve if readers always win; throughput drops if writers always win; stale reads | Read-write lock with a known fairness policy, or immutable snapshots swapped atomically |
| Dining philosophers | Workers each need several shared resources at once | Deadlock, livelock, poor throughput | Global acquisition order, or one arbiter |

Vocabulary for reviews:

- **Bound resource**: fixed in size or number (connections, buffers).
- **Mutual exclusion**: only one thread at a time may use the resource.
- **Starvation**: a thread is kept from progressing for very long or forever.
- **Deadlock**: threads wait on each other and none can continue.
- **Livelock**: threads stay busy reacting to each other without progressing.

## 7. Deadlock: four conditions and how to break each (App. A)

Deadlock needs all four conditions. Break any one and it cannot happen. Pools count as resources too: exhausting two connection pools in opposite orders deadlocks exactly like two locks.

| Condition | Meaning | How to break it | Cost |
|---|---|---|---|
| Mutual exclusion | The resource can't be used simultaneously and is limited | Use something that allows simultaneous use (atomics); provide at least as many resources as competing threads; check all are free before taking any | Often impossible; the second resource may depend on the first |
| Lock and wait | A thread holds what it has while waiting for more | Refuse to wait: if one is busy, release everything and retry | Starvation, or livelock with wasted CPU |
| No preemption | Resources can't be taken from their holder | Let a waiter ask the holder to release; a holder that is itself waiting gives up everything and restarts | Request handling is tricky |
| Circular wait | T1 holds A and wants B; T2 holds B and wants A | **Default choice:** everyone acquires in one global order | Resources may be held longer than needed; no order is possible if the first determines the second |

```python
# Before: transfer(a, b) and transfer(b, a) can deadlock
with src.lock:
    with dst.lock:
        move(src, dst, qty)

# After: order by a stable unique key, whatever the direction
if src.id == dst.id:
    return                      # a non-reentrant lock would self-deadlock
first, second = sorted((src, dst), key=lambda bin: bin.id)
with first.lock, second.lock:
    move(src, dst, qty)
```

`Judgment:`
- Checking that resources are free and then taking them is itself a race unless the check and the acquisition are one atomic step.
- When retrying, use try-lock with a timeout plus randomised backoff and a retry limit to reduce livelock.
- Best of all, restructure so that no thread needs two locks.
- A common modern variant is a pool task that blocks on another task queued to the same full pool. Don't wait on a pool from inside it.

Don't "fix" a suspected deadlock by adding logging until it disappears; that only shifts the timing. Find which of the four conditions to break. `Judgment:` a thread dump usually shows the cycle.

## 8. Shutdown (Ch. 13)

**Design and test shutdown early.** It is harder than it looks, and it is where stuck waits surface.

Spot:
- A parent that joins its children with no timeout; one stuck child hangs the process.
- A consumer blocked on a queue whose producer has already exited.
- A stop flag that is only checked between blocking calls.

Fix: get shutdown working early and review existing algorithms.

`Judgment:` define who signals stop, how blocked workers wake up, whether queued work is drained or dropped, and the deadline after which you force exit. Stop producers first, close the queue, let consumers drain, then release shared resources.

## 9. Testing threaded code (Ch. 13, App. A)

Passing tests don't prove concurrent code correct; they only lower the risk. Aim for tests that *can* expose a fault, and run them often.

1. **Treat every unexplained failure as a threading bug until shown otherwise.** Don't re-run until green and move on.
2. **Get the non-threaded logic right first.** Test plain objects without threads, so you never chase both kinds of bug at once.
3. **Make the threaded code pluggable.** Run it with one worker, many, and a changing number; with real collaborators and with fast, slow and variable-speed doubles; for a configurable number of iterations.
4. **Make it tunable.** Expose worker counts as configuration, and measure throughput at different settings.
5. **Run more threads than cores** to force switching.
6. **Run on every target platform**, repeatedly and under varied load. Schedulers differ.
7. **Force unusual orderings.** Inject random yields or sleeps at suspect points through a hook that does nothing in production. Better, use a tool that does it for you.
8. **Randomise the settings in CI and log them on failure**, including any seed, so the failing conditions can be recreated.

A naive loop of two threads hitting a broken counter may pass a huge number of times before failing. Raising the iteration count is a weak strategy; perturbing the schedule is far stronger.

```typescript
// Two overlapping calls; the fake gateway holds both open at the await
test("concurrent redemptions use the voucher once", async () => {
  const gate = deferred<void>();
  const service = new VoucherService({ validate: () => gate.promise });
  const attempts = [service.redeem("V1"), service.redeem("V1")];
  gate.resolve();
  const results = await Promise.allSettled(attempts);
  expect(results.filter(r => r.status === "fulfilled")).toHaveLength(1);
});
```

`Judgment:` the instrumentation tool the book recommends is old. Look first for your platform's equivalent: Go's `-race`, ThreadSanitizer for C and C++, `jcstress` for Java, `loom` for Rust. Race detectors only report races on paths that actually run, so they complement stress tests. Prefer latches, barriers and fake clocks to `sleep` when you need one specific ordering; sleeps make tests slow and flaky.

## 10. Mapping to modern practice

`Judgment:` this whole section is ours. The book predates most of these tools, but its principles carry over.

- **async/await on one event loop** (JavaScript, Python asyncio): no parallel access between awaits, but every `await` is a point where other tasks can run. Check-then-act across an `await` is a race. Re-check afterwards, make the claim before awaiting, or use an async lock. Never block the loop with CPU work or synchronous I/O. Multi-threaded async runtimes (.NET, Tokio, Swift) have ordinary thread races as well.
- **Fan-out**: `Promise.all` or `gather` over user-sized input is the unbounded-spawn problem again. Add a concurrency limit. `Promise.all` also doesn't cancel the remaining work when one promise fails.
- **Goroutines and channels**: passing ownership through a channel applies "don't share". Channels still deadlock (circular sends, nobody receiving) and leak goroutines blocked forever. Let the sender close the channel, and pass a `context` for cancellation. A mutex is often clearer for simple guarded state.
- **Structured concurrency** (Python `TaskGroup`, Kotlin scopes, Swift task groups, Go `errgroup` as an approximation): child tasks can't outlive their scope, and failures propagate. Prefer it to fire-and-forget; it handles much of section 8. Cancellation is usually cooperative, so children must still respond to it.
- **Virtual or lightweight threads**: cheap threads remove the need to pool *threads*, not the need to limit *resources*. Use semaphores around connections and downstream calls.
- **Actors**: one owner per piece of state. Watch for reentrancy at suspension points, unbounded mailboxes, and actors waiting on each other.
- **Type-level help**: Rust's `Send`/`Sync` and Swift's `Sendable` checks catch data races at compile time, but not deadlocks or logical races.

## 11. Checklist

- [ ] Is concurrency justified by measured waiting time or a real structural need?
- [ ] Is the scheduling policy separate from business logic, and can that logic be tested without threads?
- [ ] Is the number of threads, tasks and queued items bounded and configurable?
- [ ] Could the shared state be removed by partitioning, copying or returning results?
- [ ] Is each remaining piece of shared state owned by one object that guards both reads and writes?
- [ ] Are all check-then-act and read-modify-write sequences atomic, including across an `await`?
- [ ] Are critical sections free of I/O, slow work and callbacks, while still covering the whole invariant?
- [ ] Is every shared library object documented as thread-safe?
- [ ] If anything holds two locks or pooled resources, is there one global acquisition order?
- [ ] Do retries have backoff and a limit?
- [ ] Does shutdown wake every blocked worker and finish within a deadline, and is it tested?
- [ ] Are errors from background tasks observed rather than lost?
- [ ] Do tests vary worker count, timing and load, and run with a race detector where one exists?
- [ ] Has every intermittent failure been investigated rather than re-run?
