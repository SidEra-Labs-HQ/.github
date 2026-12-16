# Contributing to SidEra Labs projects

Every SidEra Labs project is free and open source, and help is welcome: bug reports, fixes, new features, tests,
docs and translations all count. You don't need to ask before you start.

This guide applies to every repository in the organisation that doesn't have its own `CONTRIBUTING.md`. If a
repository has one, follow that instead.

## Find something to work on

- Issues labelled [`good first issue`](https://github.com/search?q=org%3ASidEra-Labs-HQ+label%3A%22good+first+issue%22+state%3Aopen&type=issues)
  are small and well described. They're a good place to start.
- Issues labelled [`help wanted`](https://github.com/search?q=org%3ASidEra-Labs-HQ+label%3A%22help+wanted%22+state%3Aopen&type=issues)
  are bigger pieces of work that nobody is doing yet.
- Each project's page on [sidera-labs-hq.github.io](https://sidera-labs-hq.github.io/contribute/) lists its known
  limits. Any of them is fair game.

If you want to take an issue, leave a comment so two people don't do the same work. If you have an idea that isn't
in an issue yet, open one first for anything bigger than a small fix, so we can agree on the approach.

## Make a change

1. Fork the repository and create a branch from `main`.
2. Follow the project's README to set it up and run its tests.
3. Keep the change focused: one fix or feature per pull request.
4. Add or update tests for what you changed, and make sure the full test suite and the linter pass.
5. Update the README or docs if behaviour changes, and add a line to `CHANGELOG.md` if the project has one.
6. Open a pull request that says what changed, why, and how you tested it.

A maintainer will review it. Small follow-up changes are normal; they're not a sign that something is wrong.

## Report a bug

Use the **Bug report** form when you open an issue. Include the version, your operating system, what you ran, what you
expected and what happened. Paste error text rather than a screenshot of it.

**Never paste API keys, passwords or tokens** into an issue, even in logs. Remove them first.

## Security problems

Please don't report security problems in a public issue. See [SECURITY.md](SECURITY.md).

## Licence

By contributing, you agree that your contribution is released under the same licence as the project you're
contributing to (shown in its `LICENSE` file).

## Conduct

Be kind and assume good faith. See the [Code of Conduct](CODE_OF_CONDUCT.md).
