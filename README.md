# homebrew-tap

Homebrew casks for my terminal tools. macOS and Linux, amd64 and arm64.

[日本語](README.ja.md)

## Tools

| Tool | What it does | Install |
| --- | --- | --- |
| [asagao](https://github.com/amasok/asagao) | Asana in your terminal: a fast offline cache, with a TUI, a CLI and an MCP server for AI agents. | `brew install amasok/tap/asagao` |
| [yugao](https://github.com/amasok/yugao) | GitHub PR review in your terminal (TUI / CLI / MCP): review locally with your agent, then send only what you approve. | `brew install amasok/tap/yugao` |

Upgrade with `brew upgrade <tool>`. If Homebrew refuses because it does not trust the tap, run `brew trust --cask amasok/tap/<tool>` and install again.

Each tool's README has the rest: how to set it up, and how to verify the release binaries.

## Why casks, not formulae

These are command-line tools, so a formula would be the usual choice. They ship as casks because of how they are built and released:

- **Prebuilt binaries.** Each tool's release workflow builds the binaries with [GoReleaser](https://goreleaser.com/) and puts them on the GitHub release. Homebrew formulae are meant to build from source; a cask is the fit for installing a binary someone already built. Installing takes seconds and needs no Go toolchain.
- **GoReleaser writes casks now.** GoReleaser deprecated the `brews` section (formulae) in v2.10 in favor of `homebrew_casks`. Casks also work on Linux in current Homebrew.
The binaries are not signed or notarized, and Homebrew marks what a cask downloads as quarantined, so macOS Gatekeeper would refuse to run them the first time. Each cask removes the quarantine attribute after install (`postflight`).

`brew install amasok/tap/<tool>` finds the cask without `--cask`, because the tap has no formula of the same name.

## How the casks are updated

Pushing a `v*` tag to a tool's repository runs its release workflow, which rewrites `Casks/<tool>.rb` here. Do not edit the casks by hand; a pre-release tag (such as `v0.2.0-rc.1`) does not replace them.
