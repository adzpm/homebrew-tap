# homebrew-tap

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <img src=".github/assets/banner-light.svg" width="830" alt="homebrew-tap: Install adzpm tools with Homebrew">
  </picture>
  <br>
  <a href="https://github.com/topics/homebrew"><img src="https://img.shields.io/badge/Homebrew-15803D?style=flat" alt="Homebrew"></a>
  <a href="https://github.com/topics/homebrew-cask"><img src="https://img.shields.io/badge/Casks-15803D?style=flat" alt="Casks"></a>
  <a href="Casks"><img src="https://img.shields.io/badge/brew-adzpm%2Ftap-EEEEFB?labelColor=1A1AC8&amp;style=flat" alt="brew: adzpm/tap"></a>
</p>

The Homebrew tap for the command-line tools of adzpm. Name the tap in the
install command, and `brew` installs and updates them like any other package.

```sh
brew install adzpm/tap/broom
broom
```

## What it does

Each tool has a cask in [`Casks/`](Casks), written by the tool's own
release, so the version here is the latest release.

- **[broom](https://github.com/adzpm/broom)**, a terminal cleaner for macOS
  that asks before it removes anything. macOS, Apple silicon and Intel.
  `brew install adzpm/tap/broom`
- **[edgeemu](https://github.com/adzpm/edgeemu-cli)**, a search of the ROM
  catalog at edgeemu.net. macOS and Linux, arm64 and amd64.
  `brew install adzpm/tap/edgeemu`

## Installation

The commands above tap this repository on their own; there is no separate
`brew tap`. The binaries are not notarized, so each cask clears the macOS
quarantine flag after the install and Gatekeeper does not stop them.

```sh
brew upgrade adzpm/tap/broom
brew uninstall adzpm/tap/broom
```

Use `edgeemu` in place of `broom` for the other tool.

## Contributing

Do not edit `Casks/` by hand: the release pipeline of each tool rewrites
it. To change what a cask installs, open the pull request in the
repository of the tool.

## Feedback

Questions about the tap go to
[issues](https://github.com/adzpm/homebrew-tap/issues); questions about a
tool go to the issues of its own repository.

---

[adz.pm](https://adz.pm)
