# Unity asynchronous programming

## Choose the existing abstraction
Use the project's existing Task, UniTask, Unity Awaitable or coroutine conventions. Check version and package availability before selecting APIs. Coroutines are cooperative scheduling, not worker threads. Awaiting a Task does not by itself guarantee a background thread or a main-thread continuation. Unity Awaitable and some UniTask sources may be single-consumption; do not assume they can be awaited repeatedly like Task. Verify the specific API contract.

## Lifetime and cancellation
Establish the owning lifetime before starting work: enable period, object, pool lease, scene or application service. Pass cancellation tokens through supported calls and link caller cancellation to owner cancellation when necessary. Cancel before disposing owned token sources, and manage their disposal without racing active registrations. A destruction token does not cancel on disable or pool return; use an appropriate separate lifetime. Verify availability of destroyCancellationToken or package equivalents.

Cancellation is cooperative; some operations continue despite cancellation. After an await, validate ownership and Unity object validity before updating state. Guard against stale completions after newer requests, scene changes or reused views. Where multiple requests can overlap, explicitly choose latest-wins, serialization, deduplication or independent operation semantics.

## Threading and errors
Only call main-thread-only Unity APIs on the main thread. Move genuinely expensive pure computation to workers when justified, use immutable/safely synchronized inputs and return to the main thread for engine changes. Avoid Task.Result, Wait and sync-over-async on the main thread. Do not assume ConfigureAwait(false) preserves Unity context.

Prefer awaitable return values over async void. Use async void only where a callback contract requires it, and ensure exceptions are observed. For deliberate fire-and-forget, use the project's supported exception reporting mechanism and explicit lifetime ownership. Treat expected cancellation differently from failures; do not indiscriminately swallow exceptions. Do not report cancellation as successful completion.

## Time and retries
Choose scaled time, unscaled time or real elapsed time deliberately. Use bounded timeouts/retries for transient external failures only when appropriate; avoid retrying non-idempotent operations without safeguards. Release late-arriving resources if the owner no longer accepts them.

## Verification
Test success, failure, cancellation, overlapping requests, disabling/destroying the owner, and scene transitions. Use controllable completion sources where practical instead of arbitrary sleeps. Check that exceptions are observed and no stale result mutates a new owner.
