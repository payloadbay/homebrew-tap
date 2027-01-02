<p align="center">
  <a href="https://payloadbay.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/payloadbay/brand/master/dist/logo/payloadbay-logo-dark-transparent.svg">
      <img src="https://raw.githubusercontent.com/payloadbay/brand/master/dist/logo/payloadbay-logo-transparent.svg" alt="Payload Bay" width="420">
    </picture>
  </a>
</p>

<p align="center">
  <strong>Install Payload Bay tools with Homebrew</strong>
</p>

<p align="center">
  <a href="https://github.com/payloadbay/crane/releases"><img src="https://img.shields.io/github/v/release/payloadbay/crane?style=flat-square&label=crane&labelColor=09182B&color=156FDE" alt="Latest Crane release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-BSD--2--Clause-156FDE?style=flat-square&labelColor=09182B" alt="License: BSD 2-Clause"></a>
</p>

<p align="center">
  <a href="https://payloadbay.dev"><strong>Website</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/payloadbay/crane"><strong>Crane</strong></a>
  &nbsp;·&nbsp;
  <a href="https://docs.payloadbay.dev"><strong>Documentation</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/orgs/payloadbay/discussions"><strong>Discussions</strong></a>
  &nbsp;·&nbsp;
  <a href="https://donate.payloadbay.dev"><strong>Donate</strong></a>
</p>

# Payload Bay Homebrew tap

[Payload Bay](https://github.com/payloadbay/payloadbay) is an open-source webhook gateway: it receives webhooks, stores them and delivers them to your app, even if the app is offline or has no public address.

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

## Contributing

Read the [contribution guidelines](https://github.com/payloadbay/.github/blob/master/CONTRIBUTING.md) before you start something larger, and [report security problems privately](https://github.com/payloadbay/.github/security/policy).

## License

The formulae and scripts are licensed under the [BSD 2-Clause License](LICENSE), like Homebrew's own formulae. Each installed tool keeps its own license.
