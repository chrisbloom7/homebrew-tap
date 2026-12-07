# Contributing

Thanks for your interest in contributing. This tap holds one Homebrew formula per file in `Formula/`, for
tools I maintain (see the table in the [README](README.md)). It has no application code of its own.

## Before you start

- **A formula is broken or out of date:** search existing issues, then open one with the formula name, the
  output of `brew install` or `brew test`, and what you expected.
- **A new formula:** open an issue or a discussion first. This tap is for my own projects, so I am unlikely
  to add formulae for other people's software. Homebrew's own taps are the better home for those.
- **Questions:** use the repository's Discussions tab rather than an issue.

By participating you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Sending a pull request

1. Fork the repository and create a branch from `main`.
2. Make a focused change. Keep unrelated cleanups in separate pull requests.
3. Run the checks below for what you touched.
4. Keep the table in `README.md` in step with `Formula/` when you add or remove a formula.
5. Write clear commit messages in the imperative mood ("Add X", not "Added X").
6. Open the pull request. Mark it as a draft if it is not ready for review.

CI runs on pull requests from forks only after a maintainer approves it.

## Updating a formula for a new release

A bump changes only the formula's `url` and `sha256` (the `vX.Y.Z` tag tarball from the upstream repository).
Name the branch `<formula>-X.Y.Z` and use `<formula> X.Y.Z` as the commit and PR title. A new formula is
`<formula> X.Y.Z (new formula)`.

`script/bump-formula` rewrites those two lines for you. It downloads the tag tarball, never runs git, and
leaves the diff for you to review:

```bash
script/bump-formula X.Y.Z --formula <name>
```

See the header of the script for the optional `--repo` and `--tarball` flags.

## Adding or changing a formula

Each formula is one file, `Formula/<name>.rb`. Follow Homebrew's
[Formula Cookbook](https://docs.brew.sh/Formula-Cookbook). Formulae here install from the upstream source
tarball and carry a `test do` block. This tap publishes no bottles.

## Checks

```bash
brew style Formula/<name>.rb                         # lint (rubocop with Homebrew's config)
brew audit --strict --online chrisbloom7/tap/<name>  # formula audit
brew reinstall chrisbloom7/tap/<name> && brew test chrisbloom7/tap/<name>   # build and run the test block
bats test/                                           # tests for script/bump-formula (brew install bats-core)
```

`brew audit` and `brew test` by name act on Homebrew's own checkout of the tap
(`$(brew --repository chrisbloom7/tap)`), not on a clone elsewhere, so make your change there to have them
see it. `brew style <path>` works on any checkout.

CI runs `brew test-bot` (tap syntax on every run; build and test on macOS and Linux for pull requests),
`actionlint`, `zizmor` and `shellcheck -S warning script/*`, and gates on a single `ci-gate` check. The bats
tests run when `script/` or `test/` change. GitHub Actions are pinned by commit SHA with a version comment;
keep that when you edit a workflow.

## Review

I review pull requests as time allows and may ask for changes. A pull request that sits with no activity
for a while may be closed; you are welcome to reopen it. Changes under `.github/`, `.claude/`, `script/`,
`Formula/` and `CLAUDE.md` are routed to me by `CODEOWNERS` and need my review before they merge.

## License of contributions

Unless a file says otherwise, you agree that your contribution is licensed under the [MIT License](LICENSE)
that covers this repository.
