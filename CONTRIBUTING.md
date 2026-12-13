# Contributing

Thank you for helping with tug.

## Where a change belongs

This repository holds what a user starts from: the launcher, the declaration of a local ChRIS, the GitHub Action, and the documentation. tug's code (porter, stratus, chell, ARGUS) lives in [mise](https://github.com/HARBOR-Medical-AI/mise); a change to how tug behaves is a pull request there. A change to what a user reads or runs first is a pull request here.

## Making a change

A change is a pull request against `main` with its checks green. `main` takes no direct pushes.

- Keep a pull request to one change, and say in its description what it changes and why.
- Documentation says what a thing is. Plans and timelines belong in an issue, not in the docs.
- Prose in `.adoc` and `.md` files is one line per paragraph, with no hard wraps.
- A declaration (`.mise`) describes what should exist, never how it was built. Secrets are never in it: a line names a file on the machine that plays it.

## Testing a change

Before opening the pull request, bring up a ChRIS with your change on Docker or rootless podman and run one plugin end to end. If you could not, say so in the pull request and why. CI repeats this on both engines.

## Reporting a problem

Open an issue with what you ran, what you expected, and what happened. For a security problem, do not open an issue: see [SECURITY.md](SECURITY.md).

## Conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
