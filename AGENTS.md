# AGENTS.md

Session rules for coding agents working on kiff-metrics.

## Read first, in this order

1. `docs/SPEC.md`: the contract.
2. `docs/roadmap/metrics.md`: the current milestone.
3. `docs/TODO.md`: open work. Pick **[Agent]** items only.
4. `docs/DECISIONS.md`: choices already made. Do not reopen them without asking.

## Rules

- Use `pnpm`, never `npm` or `yarn`. Commit `pnpm-lock.yaml`. Caret ranges plus the
  lockfile; exact pins only for a hold recorded in `docs/DECISIONS.md`.
- The package has no runtime dependencies. Ask before adding any dependency.
- Apps install it from git, so `src` must work as shipped: there is no build step.
- Off by default stays true: no default endpoint, and no network call or binding unless
  the deployer asks.
- Anything marked VERIFY is checked against current official docs before it is relied
  on. Record the result in `docs/DECISIONS.md` and tick it in `docs/TODO.md`.
- When simplicity and correctness conflict, flag the tradeoff in a comment and in the
  reply. Never pick silently.
- Diagrams are written in Mermaid.
- This repository is public. No personal details, private links or secrets.
- Before finishing: `pnpm check` passes.
- Commit only when asked. Do not publish to npm.
