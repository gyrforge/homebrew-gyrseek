# homebrew-gyrseek

[![CI](https://github.com/gyrforge/homebrew-gyrseek/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/gyrforge/homebrew-gyrseek/actions/workflows/ci.yml?query=branch%3Amain)

A [Homebrew](https://brew.sh) tap for [gyrseek](https://github.com/gyrforge/gyrseek), a supply chain scanner that wraps `npm`, `pnpm`, `pip`, `uv` and `poetry`: it installs a package and two older versions in a Docker sandbox, compares what each did, and only forwards your command when nothing new shows up.

## Install

```bash
brew tap gyrforge/gyrseek
brew trust gyrforge/gyrseek
brew install gyrseek
```

Homebrew 7 and newer refuse to load formulae from a third-party tap until you trust it with `brew trust` ([Tap Trust](https://docs.brew.sh/Tap-Trust)). That is a deliberate step: read `Formula/gyrseek.rb` first, it is short. On a Homebrew without `brew trust`, skip that line. Once the tap is trusted, `brew install gyrforge/gyrseek/gyrseek` works in one go.

Then `gyrseek --version`. Every scan needs Docker installed and running (Docker Desktop on macOS); Homebrew can't install that for gyrseek, so the formula only reminds you. See the [gyrseek README](https://github.com/gyrforge/gyrseek#readme) for what to run.

| Platform | Archive the formula installs |
|---|---|
| macOS, Apple Silicon | `aarch64-apple-darwin` |
| macOS, Intel | `x86_64-apple-darwin` |
| Linux x86_64 | `x86_64-unknown-linux-gnu` |
| Linux ARM64 | `aarch64-unknown-linux-gnu` |

The Linux builds need glibc 2.35 or newer and OpenSSL 3 (Ubuntu 22.04 or newer). The macOS binaries are signed ad hoc and not notarized.

## How the formula is trusted

The formula holds the SHA-256 of each release archive and Homebrew checks every download against it. Those hashes are not typed by hand: `support/update.sh X.Y.Z` downloads the release, checks all four archives against gyrseek's `SHA256SUMS` and against their build attestations (`gh attestation verify`, signed by gyrseek's own `release.yml`), and only then writes `Formula/gyrseek.rb`. Review the hashes in the pull request: they are what Homebrew trusts. The same hashes are pinned in [gyrseek-action](https://github.com/gyrforge/gyrseek-action).

## Updating the formula for a new gyrseek release

```bash
support/update.sh X.Y.Z    # needs gh, and gh logged in
```

Open a pull request with the change. Only the formula changes, and it is generated, so change the script and not the formula.

## Development

- `.github/workflows/ci.yml` lints (ShellCheck, yamllint, zizmor) and, on Ubuntu and macOS, taps this checkout, runs `brew audit --strict --online`, installs the formula and runs `brew test`.
- Changes need a review from `@gyrforge/gyrseek-builders` (`.github/CODEOWNERS`).

## License

Copyright 2026 Gyrforge. Licensed under the [Apache License 2.0](LICENSE); the attribution is in [NOTICE](NOTICE).
