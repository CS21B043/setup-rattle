# Contributing

Contributions are welcome. This is a personal project, not affiliated with Anthropic, and upstream Rattle itself doesn't accept contributions; this repository does.

## Useful contributions

- **A bootstrap report.** If you bootstrapped Rattle yourself, open an issue with your compiler's SHA-256, the upstream commit, the machine, and a link to where you published it. Matches are added to the table in the README; a mismatch matters even more.
- **Bugs.** Open an issue with a link to the failing workflow run, or its log.
- **Improvements** to the action, its caching, its documentation or its example, as a pull request. The **Test** workflow must pass on your fork; say in the pull request which run.

## Changes to the pinned hashes

The action only installs a compiler whose hash matches the one pinned in `action.yml`. A pull request that adds or changes a pinned hash must link at least one bootstrap of that upstream commit, by someone other than the person who built the release asset, that reports the same SHA-256 publicly.

## License

By contributing, you agree that your contribution is licensed under the repository's [Apache-2.0 license](LICENSE).
