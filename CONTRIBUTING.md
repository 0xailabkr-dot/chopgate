# Contributing

Thanks for looking. This is a small project with one maintainer, so reviews may take a few days.

## Before you open a pull request

1. Run the unit tests: `cargo test --locked --lib` (47 tests).
2. If you changed the contract, the agent or the site, run the full local check: `./check.sh`. It ends with `CHECK: ALL OK`. The tools it needs are listed in the README under [Verify locally](README.md#verify-locally).
3. Keep changes small and say what you tested.

## Rules this repository follows

- Every claim in the README points to evidence: a test in this repository or a testnet transaction hash. If you add a claim, add the evidence. If something is not shown, say "not shown".
- Limits are written down, not hidden. If you find a new one, add it to [Limitations](README.md#limitations).
- No keys, seed phrases or machine-local paths in the repository. `./check.sh` scans for some of these.
- The hosted demo in `site/` has no build step: plain HTML, CSS and JavaScript modules.

## Reporting bugs

Open an issue with the steps, what you expected and what happened. For anything that could move or lock funds, read [SECURITY.md](SECURITY.md) first.

## License

By contributing you agree that your contribution is licensed under the Apache License 2.0, the license of this repository.
