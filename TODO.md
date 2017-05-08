Core DNS code
=============

- [X] Per-upstream RTT estimators, in order to dynamically adjust retries/timeouts.
- [ ] Parse EDNS-Client-Subnet data.
- [ ] Implement zone purge. Quick and lazy way: use a suffix trie (or qptrie) alongside of the current cache data structure.
- [ ] Implement zone purge. More efficient way: rewrite the current cache data structure to use suffix tries instead of hash tables to index names.
- [ ] Update the `rust-framestream` crate (used by dnstap) to use Tokio/Futures.
- [ ] Make all the currently hard-coded values configurable.
- [ ] Configuration reload (without restarting everything).
- [ ] Performance: replace boxed `Future`s with `impl Trait` or enumerations.
- [ ] Performance: use `smallarray` instead of heap-allocated vectors where applicable.
- [ ] Performance: review non-refcounted `Clone()` calls, review `Arc` usage.
- [ ] Performance: review mutexes/rwlocks. Remove them, reduce their scope, make them fine-grained (cheap with `parking_lot`), instrument them.
- [ ] TCP fallback for upstream servers.
- [ ] Make the DNS parsing code a standalone crate.
- [ ] Add more metrics, especially metrics that can be useful to understand the root cause when things go wrong.
  - [ ] RR types
  - [ ] Response sizes (histograms over a time window)
  - [X] Number of inflight queries to upstream servers
  - [X] Average RTT (eventually: use histograms over a time window)
- [ ] Keep track of top-k IPs, names, queries/upstream server, nxdomain/upstream server, nxdomain/zone. This will be useful for detecting attacks & rate limiting.
- [ ] Security: implement SLIP.
- [ ] Add a test framework + measure code coverage.
- [ ] Fuzz all the critical paths.
- [ ] Replace threads with dedicated processes, measure performance implications.

DNS packet inspection/mangling
==============================

- [ ] Write a new crate to walk over RRs, expose properties with an object-like API, and allows in-place modification of RRs.

Multi-tenancy
=============

Hooks
=====

Configurable logging
====================
