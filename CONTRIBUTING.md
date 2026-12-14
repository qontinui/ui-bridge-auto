# Contributing

Thanks for your interest in contributing to qontinui. This document explains how to submit changes and what you're agreeing to when you do.

**Outside pull requests are not accepted at present.** Every change to this repository comes from a branch of this repository, pushed by the maintainer or the maintainer's automation, and a pull request from a fork will not be merged. The terms and steps below are the ones that apply if outside contributions open.

## License: MIT

This project is licensed under the **MIT License** (`MIT`). The full text is in [`LICENSE`](LICENSE).

## Developer Certificate of Origin (DCO)

Contributions are accepted under the **[Developer Certificate of Origin (DCO) 1.1](https://developercertificate.org)** — there is no Contributor License Agreement to sign. Certify that you wrote (or otherwise have the right to submit) your contribution by adding a `Signed-off-by` trailer to every commit:

```bash
git commit -s -m "your message"
```

`-s` appends `Signed-off-by: Your Name <your@email>` from your `git config user.name` / `user.email`. Your contributions are licensed under the same MIT License as the project (inbound = outbound), and you retain copyright in them.

## Code style

This repository follows the conventions documented in `CLAUDE.md` (project root). Highlights:

- Edit existing files in preference to creating new ones; keep changes scoped to the task.
- No comments unless the *why* is non-obvious. Don't narrate what well-named code already says.
- No backwards-compatibility shims unless explicitly requested.
- Install dependencies with `npm ci`, then type-check with `npm run typecheck` (`tsc --noEmit`, strict, configured in `tsconfig.json`), lint with `npm run lint` (ESLint on `src/`, configured in `eslint.config.js`), build with `npm run build` (tsup, then `scripts/check-dts-completeness.js`) and test with `npm test` (Vitest with jsdom, configured in `vitest.config.ts`). `CLAUDE.md`'s Building & Testing section lists these commands too, except `npm ci` and lint. `npm run format` runs Prettier over `src/**/*.ts`, but Prettier is not a declared dependency and the repository has no Prettier config, so formatting is not enforced.
- The `qontinui CI` workflow (`.github/workflows/qontinui-ci.yml`, job `build`) runs `npm ci`, `npm run typecheck`, `npm run lint`, `npm run build` and `npm test` on every pull request, and a failing step fails the check. No format check runs on a pull request automatically.

## Submitting a change

1. Fork the repository and create a feature branch.
2. Make your change. Add tests where appropriate.
3. Run the local checks (type-check, lint, build, tests) — the Code style section above names the commands.
4. Open a pull request against `master`. Describe the *why* in the PR body, not the *what* — the diff already shows the *what*.
5. Sign off every commit (`git commit -s`) — see the DCO section above.
6. A maintainer will review. Expect feedback; we keep the bar high because every change becomes part of the shipped product.

## Reporting bugs / requesting features

Open a GitHub issue. For security vulnerabilities, please email the maintainers directly rather than filing a public issue.

## Code of conduct

Be kind. Be specific. No harassment. Discussions stay on the technical merits.
