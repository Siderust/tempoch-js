# Contributing

Use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) in English, with optional scopes and breaking-change markers. Preserve the PR title and meaningful body when squash merging.

Install `uv tool install commitizen==4.20.1` and use `cz commit` locally. CI validates PR titles.

Commitizen is the sole supported public JavaScript release-version and changelog generator. Do not edit release version fields or generated changelog sections manually. From a clean release branch with all tags:

```sh
cz bump --dry-run --check-consistency
cz bump --yes --check-consistency
```

The hook synchronizes the public Node and Web package.json versions and tracked npm lockfile metadata. Internal Rust transport crates retain their own implementation versions; vendored backends, dependencies and generated WASM package metadata are not public npm release authorities.

Review the generated commit and tag. Run existing Node/Web builds and tests and verify the npm registry versions before publishing either package. Publish from the validated release commit on main. If squash merging, recreate the tag on the validated merged commit using `cz version --project --tag`. No separate manual version/changelog procedure is supported.

Initialize the shared DevOps tooling with `git submodule update --init --recursive` before using Commitizen. Preserve the Conventional Commit PR title as the merge commit subject.
