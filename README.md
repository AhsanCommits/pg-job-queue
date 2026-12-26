# PG Job Queue

Background jobs on plain PostgreSQL, with no Redis, built to learn how job queues fail and to prove this one doesn't.

**Status:** in progress. Design phase; nothing to install yet. Follow along in the commits.

## Prior art

[pg-boss](https://github.com/timgit/pg-boss) and [Graphile Worker](https://worker.graphile.org/) are mature Postgres queues for Node, and you should use them in production. This is a learning implementation. What it adds is the proof:

- **Chaos tests in CI:** workers killed mid-job and Postgres restarted, asserting no job is lost or run twice.
- **A fair benchmark** against pg-boss and Graphile Worker on the same machine, with the method written down.
- **Transactional enqueue:** a job created in the same transaction as your own write, so neither exists without the other.

## Planned stack

TypeScript, Node, PostgreSQL (SKIP LOCKED, LISTEN/NOTIFY), Docker, OpenTelemetry.

## Roadmap

- [ ] Design doc and decision records (`docs/`): SKIP LOCKED, leases, at-least-once vs exactly-once
- [ ] Retries with exponential backoff and jitter; dead-letter table; scheduled and cron jobs
- [ ] LISTEN/NOTIFY wake-up with polling fallback
- [ ] Idempotency keys; per-tenant fairness and rate limits
- [ ] Graceful shutdown and lease expiry
- [ ] Chaos tests and benchmark
- [ ] OpenTelemetry traces; monitoring page with a retry button
- [ ] Architecture, flows and trade-offs docs

## Contributing

Ideas and issues are welcome. Open an issue to discuss before a large pull request.

## License

MIT
