# Contributing to Palaestra

Thank you for your interest in Palaestra. This document describes how to contribute
to any repository of the [`palaestra-org`](https://github.com/palaestra-org) organization.

By participating, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## No game content, ever

Palaestra contains **no content from Activision or any other third party**. You must
never contribute, attach, paste, or link to:

- game executables or libraries (`.exe`, `.dll`, and similar);
- fastfiles (`.ff`) or any other game asset;
- GSC scripts extracted from the game;
- leaked files, debug symbols (`.pdb`, `.map`) or internal builds;
- decompiled or disassembled code, or code translated from it;
- decryption keys of game files;
- network captures of game traffic (`.pcap`, `.pcapng`, hex dumps of captured packets).

This applies to pull requests, issues, discussions, and comments. Such content will be
removed, and repeated violations lead to a ban. Describe what you observed in your own
words instead, and write original code and tests. Say where each fact about a format or
a behaviour comes from: a measurement, an observation or a public document.

## Workflow

1. **Open an issue first** for anything non-trivial, so we can agree on the approach
   before you spend time on it.
2. **Fork** the repository and create a branch from `main`.
3. Make your change, with tests and documentation where relevant.
4. **Open a pull request** against `main` and fill in the template.
5. A maintainer reviews it. Please respond to review comments and keep the PR focused.

Direct pushes to `main` are not allowed: every change goes through a pull request.

## Merge requirements

Every pull request must:

- **pass the CI** (all required checks green);
- be **approved by a maintainer**, with all conversations resolved;
- keep a linear history: pull requests are merged with **squash merge**, and the PR
  title becomes the commit message.

## Commit messages and PR titles

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <short description>

<optional body>
```

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`,
  `build`, `revert`.
- The subject line is lowercase, has no trailing period, and is at most 72 characters.

Examples:

```
feat(net): parse the connection handshake
fix(server): handle empty player names
docs: describe the release process
```

Because PRs are squash-merged, the **PR title** must follow this format too.

## Reporting bugs and requesting features

Use the issue forms. For security vulnerabilities, do **not** open a public issue: see
[SECURITY.md](SECURITY.md).

## License

Contributions are made under the license of the repository they target. By submitting a
pull request, you confirm that you wrote the code yourself or have the right to submit it
under that license.
