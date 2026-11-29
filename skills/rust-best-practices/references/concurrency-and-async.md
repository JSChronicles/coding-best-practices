# Concurrency and Async

## Ownership and Thread Safety

Start with the simplest single-owner design. Add threads, tasks, channels, or
shared state only when they provide real latency, throughput, isolation, or
responsiveness benefits. For every concurrent activity identify its owner,
maximum population, result and error path, cancellation behavior, resources,
and how shutdown waits for it.

Choose the execution model from the workload. OS threads or a deliberately
owned parallel worker pool fit CPU-bound work; async tasks fit large amounts of
I/O-bound concurrency; real systems often combine both. Do not assume async is
automatically faster or that one task runs in parallel. An async block executes
sequentially between suspension points unless futures are joined, selected, or
spawned, and futures are lazy until polled by an executor.

`Send` and `Sync` are semantic guarantees, not compiler obstacles. Let auto
traits follow the fields when possible. Never add an unsafe implementation
without proving that all operations, aliases, callbacks, and destructors remain
thread-safe.

Prefer message passing or clearly owned mutation when it simplifies invariants.
When sharing state, protect the complete invariant with the appropriate lock.
Keep critical sections bounded, define lock ordering, handle poisoning according
to domain policy, and avoid calling unknown or reentrant code while locked.

Use atomics only with a documented state machine and memory-ordering argument.
If the proof is not clear, use a lock. Test subtle synchronization with a model
checker such as Loom when the supported primitives and risk justify it.

## Async Boundaries

Use the runtime and async ecosystem already selected by the project. A library
should avoid forcing a runtime on consumers unless runtime integration is its
purpose. Keep runtime-specific adapters at boundaries when practical.

- Never perform unbounded blocking I/O or CPU-heavy work on executor worker
  threads; use the runtime's blocking facility or a deliberately owned worker.
- Avoid holding synchronous or async lock guards across `.await` unless the lock
  and complete invariant were designed for it. This can cause deadlocks,
  starvation, loss of `Send`, or excessive contention.
- Await, join, or explicitly supervise spawned tasks. Detached tasks still need
  an error sink, lifetime owner, resource bounds, and shutdown story.
- Bound channels, queues, retries, fan-out, and in-flight operations. Decide
  whether overload blocks, sheds, coalesces, or fails.
- Propagate deadlines and cancellation to dependent work. Cancellation drops a
  future at an arbitrary suspension point, so partially completed operations
  must remain valid and resources must be released.
- Review cancellation safety in `select`-style loops; losing futures may be
  dropped and recreated, potentially losing messages or corrupting protocol
  state.

## Lifetimes, Streams, and Shutdown

Prefer structured lifetimes where child work cannot silently outlive its owner.
Do not use leaked values or process-global executors to sidestep lifetime design
without an explicit process-lifetime contract.

Streams and services need an end-of-stream policy, backpressure, error behavior,
and cleanup. Shutdown should stop intake, signal owned work, drain or abandon it
according to policy, enforce a bound, and release resources in a deliberate
order. Tests should cover normal completion, cancellation, timeout, overload,
dependency failure, and shutdown without relying on arbitrary sleeps.

## Sync/Async API Design

Do not provide a sync wrapper that creates a hidden runtime or blocks an
existing runtime unless that behavior is explicit and safe. Share domain logic
below I/O boundaries and offer separate adapters when both sync and async APIs
are genuinely required. Avoid async traits or boxed futures merely for stylistic
uniformity; choose them based on object safety, allocation, MSRV, public API, and
consumer needs.

## Validation

Run ordinary tests plus targeted stress or model tests for concurrency changes.
Use Miri for supported unsafe concurrency primitives, but remember it is not a
general scheduler or performance test. Make time controllable in async tests
when the runtime supports it and assert observable state transitions rather than
wall-clock timing.
