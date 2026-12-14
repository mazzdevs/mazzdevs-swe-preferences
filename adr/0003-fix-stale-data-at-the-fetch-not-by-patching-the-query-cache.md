# 0003. Fix stale server data at the fetch, not by patching the query cache

Status: Accepted

## Context

A screen can open with cached server data that another tab, user or request has since changed. A common shortcut is to hand-write the expected result into the query cache after a mutation (`queryClient.setQueryData` / `setQueriesData`) so the next screen "already has" the new value.

That hand-written copy has to match the server exactly, only covers changes made by this client in this tab, and needs its own predicate to find the right keys and its own tests. It does nothing when someone else made the change.

## Decision

- **Make the consumer fetch fresh data.** For a screen whose form or action depends on current server state, use `refetchOnMount: 'always'` and treat the query as not ready until `isFetchedAfterMount` is true. Show the loading state meanwhile.
- **After a mutation, invalidate; do not write.** Invalidate the affected query keys and let the refetch bring the server's answer. Do not write a guessed result into the cache.
- **Allow optimistic updates only for a stated UX need** (for example, instant toggle feedback), with a rollback on error. "The next page might be stale" is not such a need.
- **Treat any `setQueriesData` with a key predicate as a review flag.** Ask whether the consumer could refetch instead.

## Consequences

- Correct for changes made by anyone, not just this tab.
- Less code: no key predicates, no cache-reconciling tests.
- A loading state appears when opening a screen that was already cached. Accept this when correctness of a write depends on the data.
- Where a global default such as `refetchOnWindowFocus: false` is in place, do not assume cached data is current. Decide freshness per screen.

## Example

`GetDutchie/dutchie-nexus#3773` (NEXUS-1292, customer archive/restore). After a status change, the page patched `Status` and `StatusName` into every cached customer-detail query so a reopened profile would not submit a stale status, backed by tests of the patch. A reviewer pointed out that `refetchOnMount: 'always'` plus an `isFetchedAfterMount` gate in `detail-page.tsx` gives the form fresh data whoever changed the customer. The patch and its tests were deleted.
