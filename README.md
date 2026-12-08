<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/payloadbay/brand/master/dist/logo/payloadbay-logo-dark-rounded.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/payloadbay/brand/master/dist/logo/payloadbay-logo-light-rounded.svg">
    <img src="https://raw.githubusercontent.com/payloadbay/brand/master/dist/logo/payloadbay-logo-light-rounded.svg" alt="Payload Bay" width="640">
  </picture>
</p>

<p align="center">
  <strong>A safe landing place for every event.</strong>
  <br>
  Receive instantly. Deliver reliably.
</p>

<p align="center">
  <a href="https://payloadbay.dev">Website</a>
  ·
  <a href="https://github.com/orgs/payloadbay/discussions">Discussions</a>
  ·
  <a href="https://github.com/payloadbay">GitHub organization</a>
</p>

# Payload Bay Homebrew tap

Homebrew formulae for Payload Bay tools on macOS and Linux.

```sh
brew install payloadbay/tap/crane
```

| Formula | Installs |
| --- | --- |
| `crane` | [Payload Bay Crane](https://github.com/payloadbay/crane), the agent that delivers webhooks from Payload Bay to a private local receiver |

Google's go-containerregistry also ships a formula called `crane`. Both install a `crane` command, so Homebrew refuses to install them side by side; use the [install script](https://github.com/payloadbay/crane#linux-and-macos) with `--name` if you need both.

## How the formula is updated

Nobody edits `Formula/crane.rb` by hand. When a Crane release is published, its release workflow verifies the release's `SHA256SUMS` against the build provenance attestation, runs [`scripts/render-crane.sh`](scripts/render-crane.sh) with it and pushes the new formula here with a deploy key. The formula follows the newest stable release; until the first stable release it follows the newest prerelease.

Every checksum in the formula comes from the release itself, and the formula installs the same binary that the release attaches.

## License

The formulae and scripts are licensed under the [BSD 2-Clause License](LICENSE), like Homebrew's own formulae. Each installed tool keeps its own license.
