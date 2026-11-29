# System-Design Question Bank

Contains D1-D19 from the prep document, rewritten as interactive interview cards.
Use only the **Prompt** to start. **Coach only** sections supply incremental
clarifications, possible architectures, and failure questions, not a mandatory
single solution. All numbers are practice assumptions, not company traffic data.
These are common interview themes, not a verified current company ranking.

Begin with the learner's scope questions. Supply scenario details when asked, then
keep them consistent. Select one deep dive at a time rather than reading the entire
card aloud. Start from a simple viable design and justify any extra infrastructure.

## D1. Chat and Messaging App

**Prompt:** Design a service for private and group messaging where online recipients see messages in under a second and offline recipients can catch up later.
**Coach only - scope:** Text versus attachments, group limits, receipts, presence, multiple devices, retention, encryption, and geographic scope. Example scale if requested: 10 billion messages/day, about 116000 messages/second on average before fan-out.
**Coach only - explore:** Persistent connections and a connection registry; durable conversation history; offline sync cursors; asynchronous push notifications; attachments in object storage. Trace persist, acknowledge, deliver, and reconnect.
**Coach only - deep dive:** Per-conversation ordering authority versus timestamp sorting; idempotent client message IDs; fan-out on write versus read; hot groups; presence TTL; end-to-end encryption's effects on search and device sync.
**Coach only - failure question:** The message is stored, but the sender never gets an acknowledgement and retries. What prevents two copies and ensures delivery still happens?
**Coach only - guardrail:** Snowflake/ULID timestamps alone do not establish a strict total conversation order. Identify the durable ordering and publish/recovery boundaries rather than claiming WebSockets guarantee delivery.

## D2. File Storage and Sync

**Prompt:** Design file upload, download, sharing, and synchronization across a user's devices, including interrupted transfers.
**Coach only - scope:** Maximum file size, version history, permissions, offline edits, conflict behavior, quotas, and user count. Example assumptions: 100 million users and files up to 10 GB.
**Coach only - explore:** File metadata and chunk manifests separate from object storage; short-lived authorized upload URLs; resumable chunk transfers; commit metadata after uploads; change notifications and cursor-based sync.
**Coach only - deep dive:** Concurrent-edit conflicts, metadata consistency, orphan cleanup, per-user versus cross-user deduplication, sharing revocation, and storage tiers.
**Coach only - failure question:** All chunks uploaded, but the version commit fails. What does another device see, and how are abandoned chunks reclaimed safely?
**Coach only - guardrail:** Deduplication can leak another user's file presence. Signed URLs confer access until expiry unless additional revocation controls exist; do not promise immediate revocation from a metadata check alone.

## D3. Video and Music Streaming

**Prompt:** Design a service where creators upload media and users play it reliably across different devices and network speeds. Choose video or music as the initial variant.
**Coach only - scope:** On-demand versus live, upload limits, codecs, playback startup goal, geography, licensing, offline playback, and recommendation exclusions.
**Coach only - explore:** Originals in object storage; asynchronous transcoding; segmented renditions and manifests; CDN delivery; client adaptation; metadata and search separate from bulk media.
**Coach only - deep dive:** Bandwidth-driven capacity planning, popular versus long-tail cache strategy, transcoding backlog, resumable uploads, rights management, and royalty-grade event accounting.
**Coach only - failure question:** A new release causes a cache-miss burst while a transcoding worker fails halfway through a rendition. Which paths stay available, and how is unfinished work recovered?
**Coach only - guardrail:** Avoid proxying every media byte through application servers. Approximate public counters and exact billing have different correctness requirements.

## D4. Search Autocomplete

**Prompt:** As a user types a query, return five to ten relevant completions within roughly 100 milliseconds.
**Coach only - scope:** Popularity versus personalization, freshness, languages, spelling tolerance, filtering, and requests per search. Keystrokes amplify query traffic; estimate that amplification explicitly.
**Coach only - explore:** Aggregated query counts; prefix index/trie with precomputed candidates; versioned in-memory snapshots; small fresh-trend overlay; client debounce and stale-response cancellation.
**Coach only - deep dive:** Top-K per prefix, pruning and memory, hot-prefix splits, snapshot rollout, trend merging, and privacy-aware suggestion filtering.
**Coach only - failure question:** A hot prefix dominates one shard while a new snapshot is being published. How do latency and result consistency remain acceptable?
**Coach only - guardrail:** Searching every completion for each keystroke can violate latency. A prefix shard is not automatically balanced just because it is distributed.

## D5. Web Crawler and Search Engine

**Prompt:** Design a crawler that discovers, fetches, and indexes web pages; include query serving only if agreed in scope.
**Coach only - scope:** Page types, domain restrictions, robots.txt, politeness, recrawl freshness, duplicate handling, and index serving. Example scale: one billion pages per month.
**Coach only - explore:** Per-host URL frontier; fetchers with DNS/robots caches; parsing and link discovery; content storage; exact or probabilistic dedup stages; inverted index and query aggregation.
**Coach only - deep dive:** Host ownership, crawl scheduling, traps and infinite URLs, near-duplicate fingerprints, index update segments, document versus term sharding.
**Coach only - failure question:** A host produces infinitely many calendar URLs, and a fetcher restarts after fetching but before marking a URL complete. How are load and repeated work bounded?
**Coach only - guardrail:** Bloom filters have false positives: skipping every "maybe present" URL can discard unseen pages. Decide whether approximate coverage is acceptable or confirm positives.

## D6. Collaborative Document Editing

**Prompt:** Design a shared document editor where multiple users see one another's changes quickly and recover their document after disconnects.
**Coach only - scope:** Plain versus rich text, editor count, offline work, history, undo, permissions, and viewer/editor ratio. Example limit: 100 simultaneous editors per document.
**Coach only - explore:** Document ownership/routing; operation stream; OT or a proven CRDT model; durable operation log with snapshots; ephemeral cursor presence.
**Coach only - deep dive:** Concurrent insertion/deletion, causality, acknowledged-version recovery, client retries, owner failover with fencing, and undo of the learner's own operations.
**Coach only - failure question:** Two disconnected clients edit the same position and reconnect after the document owner fails. What operations are durable, and how do all replicas converge?
**Coach only - guardrail:** Merely broadcasting edits or using last-writer-wins on the entire document can lose changes. Do not invent a conflict-resolution algorithm without a defined convergence model.

## D7. Maps and Routing

**Prompt:** Design map display, place lookup, and route finding with travel-time estimates informed by live traffic.
**Coach only - scope:** Driving versus transit/walking, turn-by-turn, offline maps, geographic coverage, closures, and latency goals.
**Coach only - explore:** Versioned tiles through a CDN; geocoding/spatial index; road graph; route service; aggregated location signals feeding traffic weights and ETAs.
**Coach only - deep dive:** A*/landmarks versus preprocessed shortcuts, graph partitioning, dynamic edge-weight updates, neighboring spatial cells, and privacy-preserving signal retention.
**Coach only - failure question:** A major road closes while route shortcuts were precomputed using older weights. How is correctness preserved without a full global rebuild for every request?
**Coach only - guardrail:** Explain how preprocessing remains valid under changing weights; static shortcuts plus arbitrary live adjustments do not automatically yield an exact shortest path.

## D8. Distributed Cache

**Prompt:** Design a shared network cache with fast get/put, bounded memory, eviction, and optional TTL.
**Coach only - scope:** Read/write ratio, object sizes, latency budget, staleness, durability, eviction rules, and node-loss requirements.
**Coach only - explore:** Single-node map and eviction metadata; key placement with consistent or rendezvous hashing; replicas; cache-aside loading; lazy expiry plus background cleanup.
**Coach only - deep dive:** Stampedes, request coalescing, jittered expiry, hot-key replication, eviction by bytes, warm-up, and cache/database races.
**Coach only - failure question:** A popular key expires during a node failure while a concurrent database write occurs. How do you avoid both a database overload and refilling stale data?
**Coach only - guardrail:** TTL bounds staleness; it does not make a read-fill versus invalidation race impossible. Identify versioning or an explicitly accepted staleness model. Connect to C13 only after a single-node design is understood.

## D9. Job Scheduler and Task Queue

**Prompt:** Design a service that runs immediate, delayed, or recurring jobs reliably, including worker failure and retries.
**Coach only - scope:** Timing precision, long-running jobs, tenant quotas, priorities, dependencies, time zones, and permitted duplicate execution. Example volume: millions of jobs/day.
**Coach only - explore:** Durable job/schedule state; due-job claiming; queue; leased workers with heartbeats; retry/backoff; dead-letter handling; idempotency per scheduled run.
**Coach only - deep dive:** Scheduler ownership, transactional outbox, lease expiry and fencing, fairness, top-of-hour spikes, dependency state, and recurring-run IDs.
**Coach only - failure question:** A scheduler marks a job enqueued and crashes before publishing it, or a worker completes an external action before its lease expires. How do you prevent lost work and duplicate effects?
**Coach only - guardrail:** At-least-once delivery plus a deduplication boundary can produce idempotent effects. A status update and a separate queue write need a recovery path; neither a queue nor a lease alone guarantees exactly-once effects.

## D10. Real-Time Analytics, Ads, and Telemetry

**Prompt:** Ingest a large event stream and serve fresh analytics dashboards, with accurate accounting where events affect money.
**Coach only - scope:** Event rate, freshness, dimensions, retention, schema evolution, late arrivals, duplicate IDs, and exact versus approximate outputs. Example rate: one million events/second.
**Coach only - explore:** Ingestion validation; partitioned durable log; stream processing; event-time windows; serving OLAP store; archival data and replay/reconciliation.
**Coach only - deep dive:** Watermarks, dedup retention, checkpoint/sink boundaries, hot-key two-stage aggregation, backpressure, and stream-only versus stream-plus-batch designs.
**Coach only - failure question:** A processor restarts after writing an aggregate but before checkpointing, and an event arrives after the watermark. What changes in the dashboard and in billing?
**Coach only - guardrail:** Name the exact transactional or idempotent sink boundary. A label such as "exactly once" is not a substitute for explaining replay, late correction, and external effects.

## D11. Parking Lot and Parking Payment

**Prompt:** Choose a variant: model a three-floor parking lot with small/large spots, tickets, and exit fees; or design a multi-lot payment service that starts, extends, and ends paid parking sessions.
**Coach only - scope:** Entrances, vehicle fit, reservations, pricing, app/kiosk channels, plate scanners, offline operation, and refunds. Keep object-oriented and distributed-service variants distinct.
**Coach only - explore:** Lot variant: lot/floor/spot/vehicle/ticket and a pricing strategy. Service variant: session state, pricing, tokenized gateway payments, enforcement reads, and expiry notifications.
**Coach only - deep dive:** Atomic spot assignment, idempotent payment attempts, durable intent/outbox, reconciliation, state transitions, and concurrent exits or extensions.
**Coach only - failure question:** Payment succeeds, but updating the parking session times out. What prevents another charge and lets enforcement see the eventual correct state?
**Coach only - guardrail:** Gateway tokenization reduces exposure but does not automatically remove every PCI obligation. Do not store raw payment credentials or assume independent systems commit atomically.

## D12. Warehouse and Inventory System

**Prompt:** Design inventory receiving, storage-bin tracking, reservation, picking, packing, and shipping for an online store's warehouses.
**Coach only - scope:** One versus many warehouses, SKUs, order peaks, human/robot tasks, split shipments, and stock accuracy requirements.
**Coach only - explore:** Inventory state and audit ledger; atomic reservations with expiry; fulfillment task queues; scanner events; shipping integration; physical reconciliation.
**Coach only - deep dive:** No-oversell condition, per-SKU/bin contention, replayable movements, reservation release, warehouse selection, worker assignment, and idempotent consumers.
**Coach only - failure question:** Two checkouts reserve the last unit while a scanner reports a physical discrepancy. Which state is authoritative, and how are customers and operators informed?
**Coach only - guardrail:** A slightly stale product page can be acceptable; a checkout reservation requires the chosen stronger guarantee. A ledger must be reconciled with the physical world, not assumed to eliminate drift.

## D13. URL Shortener

**Prompt:** Turn a long URL into a short link and redirect users opening that link to the original URL.
**Coach only - scope:** Custom aliases, expiration, owner controls, analytics, repeated shortening, abuse, and geographic availability. Example assumptions: 100 million new links/month and 100 reads/write.
**Coach only - explore:** Create/resolve API; code -> destination/expiry data; uniqueness strategy; cache; redirect path; analytics off the critical path. Estimate roughly 40 writes/second and 4000 reads/second under these assumptions.
**Coach only - deep dive:** Base62 capacity, random keys versus allocated ID ranges, collision retries, hot links, TTL, alias uniqueness, and cache/redirect policies.
**Coach only - failure question:** Two clients request the same custom alias concurrently while a cached link is revoked. What enforces uniqueness and bounds continued redirects?
**Coach only - guardrail:** 301 and 302 have different semantics, but temporary redirects can also be cached under some policies. Explain Cache-Control and the analytics trade-off instead of claiming every 302 click must reach the service.

## D14. E-Commerce Site at 10x Traffic

**Prompt:** Make an online store withstand ten times its usual load while protecting browsing, cart, checkout, payments, and inventory correctness.
**Coach only - scope:** Flash spike versus growth, current bottlenecks, priority flows, failure tolerance, checkout guarantees, and permitted feature degradation.
**Coach only - explore:** CDN/static content; stateless scale-out; catalog/search caches; user-keyed cart; order and order-item records with purchase-time prices; atomic inventory reservations; payment workflow; async fulfillment.
**Coach only - deep dive:** Hot products, pre-scaling, load shedding, sagas and reconciliation, circuit breakers, queue admission, and metrics such as p99 latency and queue age.
**Coach only - failure question:** Inventory is reserved, payment status is unknown, and the order API retries during a sale spike. What does the user see, and how do eventual success or compensation proceed?
**Coach only - guardrail:** Accepting an asynchronous order is not the same as confirming payment and shipment. Preserve business-state boundaries rather than treating queues as a universal correctness fix.

## D15. Package Lockers

**Prompt:** Assign delivered packages to appropriately sized lockers, notify recipients, and securely release packages at pickup or return them after expiry.
**Coach only - scope:** Size classes, reservation timing, pickup windows, offline kiosks, returns, device reliability, and number of locations.
**Coach only - explore:** Best-fit allocation; compartment state machine; delivery/pickup events; one-time expiring codes; notification; local device state and reconciliation.
**Coach only - deep dive:** Atomic assignment, expiring reservations, offline authorization, code attempt limits, door-open confirmation, jams, and fleet monitoring.
**Coach only - failure question:** A door opens, but the kiosk loses connectivity before reporting pickup. Can the code be reused, and how is physical occupancy reconciled?
**Coach only - guardrail:** Record intent and locally durable consumption/confirmation as appropriate. Offline access trades availability against timely revocation; a cloud-only state transition cannot prove a physical door action occurred.

## D16. Real-Time Leaderboard

**Prompt:** Maintain changing player scores, show the top players, and let each player query their own rank at large scale.
**Coach only - scope:** Global versus regional boards, season windows, exactness, tie policy, score authority, and update volume. Example assumptions: ten million players and 10000 updates/second.
**Coach only - explore:** Validated score updates; sorted-set-style serving index; durable score source or event log; snapshots/rebuild; separate boards by window and mode.
**Coach only - deep dive:** Hot boards, hash versus score-range shards, merging local top-K, exact global rank versus histograms, ties, and friends-only views.
**Coach only - failure question:** A serving shard disappears during rapid updates. What rank guarantees remain, and how is the index rebuilt without dropping or double-applying scores?
**Coach only - guardrail:** Merging shard top-K is not enough for every player's exact global rank. Composite numeric tie scores need precision bounds; arbitrary concatenated numbers are not automatically safe in floating-point sorted-set scores.

## D17. Food Delivery and Dispatch

**Prompt:** Design ordering, restaurant preparation, courier assignment, routing, and live delivery tracking across cities.
**Coach only - scope:** Customer/restaurant/courier flows, batching, dispatch objective, payment/refunds, food-ready estimates, GPS rate, and privacy retention.
**Coach only - explore:** Order state machine; geo-indexed couriers; dispatch with atomic claim and expiry; routing/ETA; tracking stream; isolated city or region cells.
**Coach only - deep dive:** Matching versus greedy assignment, stale locations, fairness, reassignment fencing, lunch/dinner bursts, idempotent transitions, and location bandwidth.
**Coach only - failure question:** A courier accepts just as the assignment lease expires and another courier is chosen. How do you prevent two active deliveries and recover the order safely?
**Coach only - guardrail:** One million couriers reporting every four seconds means 250000 updates/second before replication. Persisting every location forever is costly and privacy-sensitive; explain sampling and retention.

## D18. Rate Limiter and API Gateway

**Prompt:** Enforce configurable request limits across multiple API servers and return a useful rejection when a client exceeds its quota.
**Coach only - scope:** User/API-key/IP/endpoint limits, bursts, hard versus approximate guarantees, latency overhead, rule changes, multiple regions, and failure policy.
**Coach only - explore:** Fixed window, sliding log/counter, token bucket, or leaky bucket; atomic per-key state; cached rules; HTTP 429 and Retry-After.
**Coach only - deep dive:** Check-and-update atomicity, refill arithmetic/time source, window-boundary bursts, hot tenants, local reservations versus shared counters, and fail-open versus fail-closed.
**Coach only - failure question:** Two servers see one remaining token at the same time, then the shared store becomes unavailable. Which requests are accepted, and what guarantee survives?
**Coach only - guardrail:** Separate INCR and expiry calls are not automatically atomic. Define a script/transaction boundary. Async regional synchronization gives approximate global limits; exact global enforcement requires coordination or allocated quotas with stated trade-offs.

## D19. Notification Service

**Prompt:** Send push, SMS, email, and in-app notifications for internal teams, with preferences, priorities, and delivery tracking.
**Coach only - scope:** Channels, scheduled versus urgent sends, quiet hours, templates/languages, consent, provider limits, and duplicate tolerance. Example volume: ten million/day with a million/minute burst.
**Coach only - explore:** Notification API; preferences/template selection; channel and priority queues; isolated worker pools; provider adapters; delivery-status callbacks; scheduling.
**Coach only - deep dive:** Idempotency keys, retries and unknown provider outcomes, fallback, batch fan-out, rate caps, stale tokens, unsubscribe rules, and notification fatigue.
**Coach only - failure question:** The provider accepts an SMS but its response times out. What happens on retry or provider fallback, and can you honestly promise the recipient sees only one message?
**Coach only - guardrail:** Deduplicating queue work alone cannot guarantee exactly-once provider side effects. State the provider idempotency support or reconcile an unknown outcome; prioritize login codes without letting bulk traffic starve them.