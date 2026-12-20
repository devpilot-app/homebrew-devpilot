# homebrew-devpilot

Homebrew tap for the [DevPilot](https://devpilot.app) hook daemon
(`devpilot-hook`) — the companion daemon that connects coding agents
(Claude Code, Codex, OpenCode, Gemini, Grok, Antigravity, Hermes, Pi) to the
DevPilot iOS app for approvals, inbox and Direct Link.

This tap ships the compiled binary; the download is served from
`cdn.devpilot.app` (SHA-256 pinned per release). The daemon's source is
proprietary — see the license shipped in every release archive.

## Install (macOS; Linuxbrew also works)

```bash
brew tap devpilot-app/devpilot
brew install --cask devpilot-hook

# Or in one command (Homebrew clones the tap automatically)
brew install --cask devpilot-app/devpilot/devpilot-hook
```

Then follow the DevPilot app's pairing card:

```bash
devpilot-hook install   # writes agent hooks + registers the auto-start service
devpilot-hook pair      # pairs with DevPilot Cloud (prints a QR code)
devpilot-hook doctor    # checks config, hooks, gateway, relay and queue
```

> On recent Homebrew versions a third-party tap must be trusted once:
> `brew trust devpilot-app/devpilot`.

## Upgrade

```bash
brew update
brew upgrade --cask devpilot-hook
```

Upgrades are safe for a running daemon: it detects its binary was replaced
and relaunches itself (launchd `KeepAlive`). Homebrew owns the installed
binary — don't `brew uninstall` while paired; use `devpilot-hook uninstall`
first.

## Uninstall

```bash
devpilot-hook uninstall        # removes hooks + auto-start (add --purge to wipe state)
brew uninstall --cask devpilot-hook
brew untap devpilot-app/devpilot
```

## Issues

This tap doesn't track issues — use the DevPilot app's About → Report a Bug
(<https://github.com/devpilot-app/bug_report/issues>) or email
<support@devpilot.app>.

`Casks/devpilot-hook.rb` is auto-published by GoReleaser on every release;
manual edits will be overwritten.
