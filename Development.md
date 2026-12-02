## Development

```bash
make quality
make coverage
make audit
```

`make quality` checks `rustfmt`, runs Clippy with warnings denied, and runs the tests. Coverage uses `cargo-tarpaulin`. The security job in CI runs `cargo audit`.

CI runs on `master` and on pull requests to `master`. The workflow is `.github/workflows/ci.yml`.

A GitHub Release publishes the crate. The tag is `v0.1.0-beta.1` or `0.1.0-beta.1`, and it must match `version` in `Cargo.toml`. Pushing a tag without publishing a Release does not publish to crates.io. If that workflow does not start for a pre-release, run **Publish to crates.io** from the Actions tab, on branch `master`, and enter the existing tag.

These pages are the wiki source. From the repository root:

```bash
wiki/scripts/update-wiki.sh
```

`--push` updates the GitHub wiki after that wiki repository exists. `wiki/` is gitignored, so page edits are not part of the crate package.
