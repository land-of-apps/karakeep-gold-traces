# karakeep gold trace examples

<!-- cover:start -->
## The issues in this repository

Each issue has its own folder with its own README and `reproduce.sh`. Pick one, open its folder, and follow "Reproduce it". The pictures are drawn from the recordings in that folder.

### [Karakeep: hourly feed refreshes collapse into one job under a constant idempotency key](controls/karakeep-hourly-feed-refresh-collapses-on-idempotency-key/)

Karakeep is a self-hosted bookmark manager that refreshes RSS feeds every hour. Each refresh job is queued with the feed id as its de-duplication key. While a feed's previous refresh is still pending, retrying or running, the next hour's refresh has the same key and is silently dropped, so slow or failing feeds miss refreshes with no error. PR 2013 adds the hour to the key. **Resiliency, background jobs, SQL.** Control case (fixed upstream); captured, not reproduced.

[![What goes wrong](controls/karakeep-hourly-feed-refresh-collapses-on-idempotency-key/diagrams/issue-flow.svg)](controls/karakeep-hourly-feed-refresh-collapses-on-idempotency-key/)

This case was captured from the upstream fix and has not been reproduced or recorded with AppMap yet. The issue graph is drawn from the code at the commit before the fix.

Details: [controls/karakeep-hourly-feed-refresh-collapses-on-idempotency-key/](controls/karakeep-hourly-feed-refresh-collapses-on-idempotency-key/).
<!-- cover:end -->

AppMap gold trace review cases for karakeep: each case folder holds the setup files Devin wrote (appmap.yml, the gold trace manifest, focused tests, setup scripts), the recordings, the review, and a `reproduce.sh` that rebuilds it.

How every case is built is in [PROTOCOL.md](PROTOCOL.md). Folder layout is the same as the original `evlawler/goldtrace-examples` repository, so relative paths in the scripts still work.

## Cases

- [`controls/karakeep-hourly-feed-refresh-collapses-on-idempotency-key`](controls/karakeep-hourly-feed-refresh-collapses-on-idempotency-key) — from `devin/1790200099-controls-crawl-fix-cases`

Copied from `evlawler/goldtrace-examples` on 2026-11-23. That repository is unchanged and still holds the full history and Devin's original branches.
