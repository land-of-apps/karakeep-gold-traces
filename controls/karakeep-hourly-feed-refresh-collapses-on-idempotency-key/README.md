# Karakeep: hourly feed refreshes collapse into one job under a constant idempotency key

<!-- cover:start -->
## At a glance

Karakeep is a self-hosted bookmark manager that refreshes RSS feeds every hour. Each refresh job is queued with the feed id as its de-duplication key. While a feed's previous refresh is still pending, retrying or running, the next hour's refresh has the same key and is silently dropped, so slow or failing feeds miss refreshes with no error. PR 2013 adds the hour to the key. **Resiliency, background jobs, SQL.** Control case (fixed upstream); captured, not reproduced.

![What goes wrong](diagrams/issue-flow.svg)

## Recordings

This case was captured from the upstream fix and has not been reproduced or recorded with AppMap yet. The issue graph is drawn from the code at the commit before the fix.

## Where to look

The defect and the fix are quoted from the code in the sections below; the fix itself is in [`files/fix.diff`](files/fix.diff).

---
<!-- cover:end -->

upstream       karakeep-app/karakeep
    what it is     Self-hosted bookmark manager. A workers process runs an hourly cron that
                   enqueues one "refresh this RSS feed" job per enabled feed; a feed worker
                   consumes the queue, fetches the feed and creates bookmarks
    stack          TypeScript, Node 22, pnpm 9 monorepo (turbo), Drizzle on SQLite, the
                   queue is liteque (SQLite-backed, in the same process), node-cron
    BASE           57d731ba18357cdcbeddd540b0488bc210995bf3   parent of the fix
    HEAD           bae8386d36855c8a8bbe77ccd6f4e67618eb2a9a   "fix: round feed refresh hour for
                                                              idempotency (#2013)", 2025-10-06
    pull request   https://github.com/karakeep-app/karakeep/pull/2013
    taxonomy       AI-H16  deduplication key too broad, two different legitimate actions
                   collapse into one and the second is dropped
    crawl record   files/crawl-record.json (agent: OpenAI_Codex, kind: fixes, confidence: high)
    status         captured, not reproduced

HEAD is the fix. The defect is on BASE.

## The defect, read from the code at BASE

`apps/workers/workers/feedWorker.ts`:

```ts
export const FeedRefreshingWorker = cron.schedule("0 * * * *", () => {
  db.query.rssFeedsTable.findMany({ columns: { id: true }, where: eq(rssFeedsTable.enabled, true) })
    .then((feeds) => {
      for (const feed of feeds) {
        FeedQueue.enqueue({ feedId: feed.id }, { idempotencyKey: feed.id });
      }
    });
}, { runOnInit: false, scheduled: false });
```

The key is the feed id and nothing else, so every hourly tick presents the queue with the
same key for the same feed. What the queue does with that is in
`packages/plugins-queue-liteque` → liteque 0.6.2 (`dist/index.js`):

- the `tasks` table has `unique(queue, idempotencyKey)`.
- `enqueue` does `insert ... onConflictDoNothing({target: [queue, idempotencyKey]})` and
  returns `undefined` when the row already exists. The karakeep wrapper passes that
  `undefined` back. The cron callback ignores the return value, so the drop is silent.
- `finalize` deletes the row on `completed`, and on `failed` too because `FeedQueue` is
  created with `keepFailedJobs: false`. A row lives while the job is `pending`,
  `pending_retry` or `running`.

So the collapse is not "forever after the first job", which is what the crawl record says.
It is "whenever the previous refresh of that feed is still in the table". That happens when
the feed worker is behind or stopped (jobs stay `pending`), when the previous fetch failed
once and is waiting in `pending_retry` (`numRetries: 1`), or when a fetch is still `running`.
In each of those states the next hourly tick is dropped, and the feed silently skips an
hour, or more. The manual refresh path (`packages/trpc/routers/feeds.ts`) enqueues with no
idempotency key and is not affected.

## The fix

```ts
const currentHour = new Date();
currentHour.setMinutes(0, 0, 0);
const hourlyWindow = currentHour.toISOString();
for (const feed of feeds) {
  const idempotencyKey = `${feed.id}-${hourlyWindow}`;
  FeedQueue.enqueue({ feedId: feed.id }, { idempotencyKey });
}
```

Same feed, different hour, different key. The full diff is `files/fix.diff` (one file,
+6 −1).

## Why nothing names it

There is no CWE for "the idempotency key is coarser than the action". CWE-837 (improper
enforcement of a single unique action) is the inverse, an action that should happen once
happening twice. Static tools see a string passed to an option named `idempotencyKey`. The
queue's behaviour is correct by its own contract. Only a recording that shows two
`enqueue` calls with the same key an hour apart, the second returning `undefined` with the
table unchanged, puts the two facts next to each other.

## Reproduction plan (not run)

Everything needed is already in the repository. `pnpm install --frozen-lockfile` on Node
22 succeeds on BASE (checked). No containers.

1. `DATA_DIR=<tmp>`. Run `pnpm --filter @karakeep/db migrate` to create `db.db`, and
   `prepareQueue()` from `@karakeep/shared-server` to create `queue.db` (liteque
   migrations).
2. A vitest probe in `apps/workers` (the package has no vitest config. The root
   `vite-tsconfig-paths` config from `packages/trpc/vitest.config.ts` resolves the
   `metrics`/`trpc`/`utils` baseUrl imports). It imports `FeedRefreshingWorker`, inserts
   one user and one enabled row in `rssFeedsTable`, and drives the cron by hand:
   `FeedRefreshingWorker.now()` (node-cron 3 `ScheduledTask.now()` runs the task function
   directly). Fake only `Date` (`vi.useFakeTimers({toFake: ["Date"]})`), so the queue's own
   timers stay real. Set the clock to 10:00, tick, wait for `FeedQueue.stats().pending`
   to reach 1. Set it to 11:00, tick again.
3. Assert on the queue table read with better-sqlite3:
   `SELECT idempotencyKey, status FROM tasks WHERE queue = 'feed_queue'`.
   BASE: one row, key `<feedId>`. HEAD: two rows, keys `<feedId>-…T10:00:00.000Z` and
   `<feedId>-…T11:00:00.000Z`.
4. Control in the same file: `cancelAllNonRunning()` between the ticks (empties the table
   the way a completed job would). Both sides then accept the second tick, which pins the
   mechanism to "previous row still present" rather than to the key alone.
5. Record with `npx appmap-node pnpm vitest run <probe>` from `apps/workers`. `appmap.yml`
   records `apps/workers` and `packages/plugins-queue-liteque/src`, liteque shallow. The
   trace to keep is the second tick: `FeedRefreshingWorker` task → `FeedQueue.enqueue` →
   `LitequeQueueWrapper.enqueue` → liteque `SqliteQueue.enqueue` → the `INSERT ... ON
   CONFLICT DO NOTHING`, returning `undefined` on BASE and a job id on HEAD.

Expected: probe step 3 fails on BASE and passes on HEAD. Step 4 passes on both.

## What is in this folder

    README.md                 this file
    files/crawl-record.json   the AI-H16 crawl record, verbatim
    files/fix.diff            the fix, apps/workers/workers/feedWorker.ts only
