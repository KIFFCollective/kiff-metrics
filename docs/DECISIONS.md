# Decisions

## Metrics decisions

From the maintainer's answer to `docs/research/analytics-and-metrics.md` on 2026-12-09.
D44 was replaced on 2026-12-16.

| ID  | Decision                                                                                                                                                                                                                                                                                                                                                   | Why                                                                                              | Cost or revisit when                                                        |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------- |
| D40 | Only deployments KIFF runs are measured. Self-hosted copies of KIFF products send nothing to KIFF, and the code has no switch for it                                                                                                                                                                                                                       | Opt-in is real only if doing nothing means no metrics path at all                                | Revisit only with a separate explicit opt-in and a published list of fields |
| D41 | Server-side events and operational counts on KIFF-run deployments go to Cloudflare Analytics Engine, behind a provider-neutral package. Logs and traces use Workers Logs                                                                                                                                                                                   | Already on Cloudflare, one dataset per app, no new product                                       | Analytics Engine billing is not live yet, so prices may change              |
| D42 | Web page analytics on KIFF-run pages use Cloudflare Web Analytics first. Traks is an optional later trial if custom events, funnels or MCP access are needed                                                                                                                                                                                               | Free, cookieless, nothing to deploy                                                              | Revisit when a question needs custom events                                 |
| D43 | Sundo is not used in KIFF products. If Traks is adopted, it is deployed from a pinned commit with wrangler into a separate Cloudflare account                                                                                                                                                                                                              | Sundo's licence forbids publishing its code. The Traks wizard asks for broad account access      | Sundo may still be looked at for the marketing website only                 |
| D44 | The package lives in its own public repository, KIFFCollective/kiff-metrics, as `@kiffcollective/metrics`, MIT, with no dependencies. Apps install it from git at a pinned commit. Replaces the 2026-12-09 D44 (`packages/metrics` in Bouncer, `@kiffcollective/bouncer-metrics`)                                                                          | Apps that do not use Bouncer can take it without it looking like part of Bouncer                 | No npm publishing is set up; revisit if git installs get in the way         |
| D45 | Off by default: no `KIFF_METRICS` means a no-op sink, no network call, no binding and no resource. Turning it on needs the variable and its resource (binding or endpoint). End-user consent is a separate layer: identifier-free server counts on; per-account browser and dashboard sharing off until an adviser confirms; `Sec-GPC` and `DNT` respected | Self-hosters get the good path by doing nothing. A deployer's choice does not replace a person's | Consent defaults revisited after legal advice (TODO)                        |
| D46 | Product events are kept 90 days and logs 7 days. Anything kept longer is aggregated first                                                                                                                                                                                                                                                                  | Matches Analytics Engine's 3 months and the Workers Logs default                                 | None expected                                                               |
| D47 | Product analytics, operational metrics and billing usage stay apart. Metrics events never carry `orgId`, principal ids or ledger keys. The billing server never reads analytics data. Product and ops events use separate datasets                                                                                                                         | Analytics is approximate and short-lived; the ledger must be exact and audited (D29, D30)        | An app that needs both makes two calls                                      |
| D48 | Better Watch Later gets no telemetry                                                                                                                                                                                                                                                                                                                       | Its manifest declares no data collection, which is part of why people install it                 | None                                                                        |

## 2026-12-16: moved out of Bouncer

- The package, its spec section, decisions, roadmap and research moved here. The git
  history of `packages/metrics` came with it.
- No build step: `exports` points at `src/index.ts`, as the KIFF UI kit does, so a git
  install runs no scripts and needs no `allowBuilds` entry in the app.

## 2026-12-13: metrics S1

- VERIFY (Cloudflare docs, Analytics Engine): it downsamples at very high volume, on write
  and on read, per index. Queries weight by `_sample_interval`. Limits per data point: 20
  blobs, 20 doubles, one index of at most 96 bytes, 16 KB of blobs; 250 points per
  invocation. `writeDataPoint` needs no `await` or `waitUntil`.
- Choices the spec left open:
  - "Never throws" and "undeclared ones throw in tests" are met by a `strict` option that
    only tests set. It also works while metrics are off.
  - `defineCatalog` checks nothing, because it runs at module load even with metrics off.
    `createMetrics` checks the catalog: live, it skips a bad event and sets `problem`;
    strict, it throws.
  - The name rule reads words in names, so it cannot see what a value holds, and it refuses
    some harmless names (`session_count`). Words for people and secrets are refused in prop
    and value names only, so that events such as `password_reset` stay usable, and not when
    the name ends in `count`, `type` and the like. A string prop over 96 bytes is dropped.
  - The 250 point limit is documented, not capped: a counter in the sink would stop for
    good in an app that keeps one sink across invocations.
  - The index is the event name, so sampling is per event name. Absent props are stored as
    empty strings to keep columns in place.
