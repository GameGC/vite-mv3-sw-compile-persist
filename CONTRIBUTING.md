# Contributing

Thanks for taking a look. Issues and pull requests are both welcome.

## Bug reports

Open an issue with a **minimal reproduction**: a repository, or your `vite.config.ts`, `manifest.json` and the background entry. Say what you expected and what the built `dist` contained instead.

## Pull requests

1. Fork the repository and create a branch.
2. `npm install`, then `npm test` — the full suite (66 tests) must pass.
3. Keep the change focused, and add a test for any behavior change.
4. Open the PR against `main`. Fill in what changed and why, and link any related issue.

The plugin runs entirely at build time and packages no runtime dependencies; keep it that way.

## Releasing (maintainers)

Bump `version` in `package.json`, run `npm test` and `npm run build`, tag `vX.Y.Z`, then `npm publish`.
