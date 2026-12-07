# Signal storage: append-only re-observation keyed on topic_id

**Status:** accepted (ticket 04, 2026-07-26)

A forum thread accrues replies and likes for months, so each weekly Discourse harvest
(`after:<last_run>`, which filters by post date) re-surfaces already-seen topics. We store
Signals **append-only**: the first sighting of a `topic_id` inserts a `community_signals`
row, and each later week the topic re-surfaces we insert a **new** row **only when
`reply_count` or `like_count` grew** since the last stored observation (pure `bumped_at`
churn is ignored). `first_seen` stays the earliest observation; the latest observation
carries the current `signal_score`. Consequently **`sig:<id>` (a node's evidence ref) keys
on `topic_id`, not the row PK**, and any "current signals" read must resolve to the latest
observation per topic.

## Considered options

- **(a) Once-only** — insert a topic once, never again. Rejected: freezes a thread's score
  at week-1 values; a pain that explodes into 200 replies still reads as its lonely first
  week. For a discovery corpus, *growing* pain is the strongest signal — this discards it.
- **(b) Upsert-in-place** — one row per topic, overwrite each week. Rejected: violates the
  project's append-only spirit, and breaks ticket 03's evidence-delta selection (which
  picks rows after the last snapshot) — an upserted row would re-enter the batch as "new"
  every week it changed, or need timestamp gymnastics.
- **(c) Append re-observation** — chosen. Preserves append-only ("history is the product":
  you can watch a pain intensify week over week), gives the agent a fresh evidence row
  exactly when a thread genuinely heats up, and the growth-materiality threshold stops
  unchanged threads from re-flooding the weekly batch.

## Consequences

- `community_signals` holds multiple rows per topic. Every "latest state" query resolves to
  the newest observation per `topic_id` (e.g. `MAX(harvested_at) GROUP BY topic_id`).
- The evidence-delta window (ticket 03) filters on `harvested_at`, so a grown thread's new
  observation enters the week it was recorded, independent of the underlying post date.
- Hard to reverse once weeks of history accumulate under this shape — hence this ADR.
