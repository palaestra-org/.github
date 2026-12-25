<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/palaestra-org/.github/main/profile/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/palaestra-org/.github/main/profile/logo-light.svg" alt="Palaestra logo" width="140">
  </picture>
</p>

<h1 align="center">Palaestra</h1>

<p align="center">
  An open-source dedicated server for T6, written in Rust.
</p>

---

## What is Palaestra?

Palaestra is a modern, open-source dedicated server for **T6**, built from scratch in
[Rust](https://www.rust-lang.org/). It is designed to work with the existing game
client, **without modifying it**: players keep the client they already have, and the
server speaks the protocol that client expects.

The goals are a server that is reliable, easy to operate, well documented, and
pleasant to contribute to.

## Status

The project is at a **very early stage**. There is nothing to download or run yet.
The first milestones are about laying the foundations: the architecture of the
server and the contribution workflow.

## Repository

Everything lives in a single monorepo:
[`palaestra-org/palaestra`](https://github.com/palaestra-org/palaestra).

## Disclaimer

Palaestra is an independent community project. It is **not affiliated with,
endorsed by, or sponsored by Activision Publishing, Inc.** or the Plutonium
project. All trademarks and game names belong to their respective owners and are
used here only to describe compatibility. Palaestra contains and distributes no
game files: hosts use their own copy of the game.
It will eventually hold the Rust server, an API, a web application, contracts and
the project documentation.

## Contributing

Contributions will be welcome once the repository is public. The contribution
rules are described in [CONTRIBUTING.md](https://github.com/palaestra-org/.github/blob/main/CONTRIBUTING.md). In short: fork, open a
pull request, follow Conventional Commits, pass the CI, and get a maintainer's
approval. **Never contribute game files**, the project contains no third-party game
content.

To report a security issue, see [SECURITY.md](https://github.com/palaestra-org/.github/blob/main/SECURITY.md).

## Disclaimer

Palaestra is an independent community project. It is **not affiliated with,
endorsed by, or sponsored by Activision Publishing, Inc.** or any of its
subsidiaries or licensors. All trademarks and game names mentioned belong to their
respective owners and are used here only to describe compatibility. Palaestra
does not contain, distribute, or require any copyrighted game assets other than
what players already own through their own copy of the game.
