# Contributing to kiff-metrics

Thanks for helping. This is a small volunteer project, so please open an issue before
starting anything larger than a bug fix. We cannot promise to review or merge a change, or
when.

Security problems do not go in issues. See [SECURITY.md](SECURITY.md).

## Setup

You need Node.js 24.22+ or 26.12+ and pnpm. No cloud account is needed.

```sh
pnpm install
pnpm check   # format, lint, types and tests
```

`pnpm fix` fixes formatting. The rules in [AGENTS.md](AGENTS.md) apply to people too, and
`docs/SPEC.md` is the contract. New behaviour has a test.

## License of contributions

By contributing you agree that your contribution is licensed under the MIT license. See
[LICENSE](LICENSE).
