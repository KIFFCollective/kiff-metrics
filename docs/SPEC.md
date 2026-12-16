# kiff-metrics Spec

This was section 19 of the [Bouncer spec](https://github.com/KIFFCollective/Bouncer/blob/main/docs/SPEC.md)
and moved here with the package on 2026-12-16. Decision numbers (D40 to D48) are kept.
Other D numbers and "SPEC 18" refer to Bouncer.

Status: accepted by the operator 2026-12-09 (D40 to D48). Not in Bouncer v1. The package
(`@kiffcollective/metrics`, stage S1) is built; no app uses it and it is not published
to npm. Apps install it from git.
Milestones in `docs/roadmap/metrics.md`; research, candidate comparison
(Sundo, Traks, Cloudflare products), code shapes and per-app events in
`docs/research/analytics-and-metrics.md`. Nothing here changes Bouncer's `verify()`, `can()`,
`Principal`, the credential formats or the usage ledger.

## Three kinds of numbers

|          | Product analytics              | Operational metrics            | Billing usage (Bouncer SPEC section 18)       |
| -------- | ------------------------------ | ------------------------------ | --------------------------------------------- |
| Question | How is it used?                | Is it healthy?                 | What does this organization owe or have left? |
| Subject  | Nobody (aggregate)             | The deployment                 | The organization (D32)                        |
| Accuracy | Sampling and loss are fine     | Approximate is fine            | Exact, idempotent, never sampled              |
| Store    | Analytics Engine or a web tool | Workers Logs, Analytics Engine | Billing server D1                             |
| Optional | Yes, deployer and user         | Deployer's choice, own account | Required wherever billing is on               |

## Package shape (not final)

- `MetricsSink { enabled; problem?; record(event); flush() }`. `record` never awaits and
  never throws; `flush` runs through `ctx.waitUntil`.
- `createMetrics(env, catalog, { consent, strict })` returns a sink that records nothing
  unless `KIFF_METRICS` names a provider, any resource that provider needs exists
  (`console` needs none), and consent is `granted`, `unknown` or not given. Any other
  consent value records nothing. A missing resource or unknown provider gives a disabled
  sink with `problem`, for the app's health route; it never crashes the app.
- An undeclared event, prop or value is dropped, as is a string over 96 bytes. An event is
  not recorded, and `problem` says so, if its definition does not match the types, breaks
  the size limits or has a refused name. In every name: id, email, IP, user, account,
  organization, session, principal, ledger and idempotency words, and four digits in a row.
  In prop and value names also: words for people (member, owner, personal and file names,
  phone, address) and for secrets (`sub`, `sid`, `jti`, token, password, secret, API key,
  cookie), unless the name ends in a describing word such as `count` or `type`. The rule
  reads names only: it cannot see values, and unlisted words pass (`name`, `key`, `jobid`).
  `strict` is for tests only: it throws instead, also while metrics are off.
- `defineCatalog` only types the catalog, so a bad one cannot stop a deployment that has
  metrics off.
- Analytics Engine keeps at most 250 data points per invocation. The package does not
  count them.
- Sinks: `console`, `analytics-engine` (binding `METRICS`), later `plausible` (endpoint
  `KIFF_METRICS_ENDPOINT`, covers Traks and Plausible).
- Each app declares a catalog of events with allowlisted props. No free text, user ids,
  emails, IPs, file names or content.

## Rules

- No KIFF default endpoint exists in the code. Every sink writes to the deployer's own
  account or to an endpoint the deployer typed in (D40).
- No Analytics Engine binding in any committed default config: a binding fails deploys on
  accounts without Analytics Engine enabled (code 10089). Apps check this in CI.
- Every app's test suite runs with metrics off and outbound fetch blocked.

## Open items (later, not now)

- Legal points to confirm with an adviser (TODO): consent for cookieless trackers and for
  a daily rotating IP and user agent hash; privacy notices for KIFF-run services; data
  processing terms with Cloudflare; browser store rules if an extension ever collected data.
