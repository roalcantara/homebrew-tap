# roalcantara/homebrew-tap

A personal [Homebrew](https://brew.sh) tap for macOS apps that the official repositories can't carry.

| Cask | App | Why it is here |
| --- | --- | --- |
| [`mark-text`](Casks/mark-text.rb) | [MarkText](https://github.com/marktext/marktext), a Markdown editor | The official cask is [disabled](#why-this-tap-exists) |

This tap is unofficial: it is not affiliated with MarkText or Homebrew.

## Install

> [!IMPORTANT]
> The `mark-text` cask removes macOS's quarantine flag from the app, so Gatekeeper does not check it.
> Read [what that means](#what-the-cask-does) first.

```bash
brew trust --cask roalcantara/tap/mark-text
brew install --cask roalcantara/tap/mark-text
```

Always use the full name. Plain `mark-text` is the disabled official cask.

Or declare it in a `Brewfile` and run `brew bundle`:

```ruby
cask "roalcantara/tap/mark-text", trusted: true if OS.mac?
```

If you already installed the same version of MarkText by hand, let Homebrew take it over:

```bash
brew install --cask --adopt roalcantara/tap/mark-text
```

`brew bundle` does this by itself.

## Why this tap exists

MarkText's macOS app is not signed with an Apple Developer ID or notarized by Apple. macOS marks downloaded apps as
quarantined, and Gatekeeper blocks a quarantined app that is not notarized.

Homebrew therefore disabled its own [`mark-text`](https://github.com/Homebrew/homebrew-cask/blob/HEAD/Casks/m/mark-text.rb)
cask on 2026-09-01:

```text
Error: mark-text: Cask 'mark-text' has been disabled because it does not pass the macOS Gatekeeper check.
```

The usual workaround is to download the disk image and clear the flag by hand:

```bash
xattr -d com.apple.quarantine /Applications/MarkText.app
```

That works, but a `Brewfile` can't reproduce it on a new machine. This tap puts the same steps in a cask.

## What the cask does

1. Downloads the disk image from
   [MarkText's GitHub releases](https://github.com/marktext/marktext/releases). Nothing is rebuilt or hosted here.
2. Checks it against the SHA-256 checksum written in the cask.
3. Moves `MarkText.app` to `/Applications`.
4. Removes the `com.apple.quarantine` flag from that app only. Gatekeeper stays on for everything else.

The checksum proves that you got the same file this cask was written for. It does not prove that the file is safe, and
Apple has not scanned it. Install it only if you trust the MarkText project and this tap.

## Everyday commands

```bash
brew info --cask roalcantara/tap/mark-text              # version and status
brew upgrade --cask roalcantara/tap/mark-text           # upgrade, once the cask has a new version
brew uninstall --cask roalcantara/tap/mark-text         # remove the app
brew uninstall --cask --zap roalcantara/tap/mark-text   # remove the app and its settings
brew untap roalcantara/tap                              # remove the tap
```

## Maintenance

New MarkText releases need a manual update here.

1. Look for a newer version:

   ```bash
   brew livecheck --cask roalcantara/tap/mark-text
   ```

2. Print the checksums of the latest macOS disk images:

   ```bash
   gh api repos/marktext/marktext/releases/latest \
     --jq '.assets[] | select(.name | test("mac.*dmg$")) | "\(.name) \(.digest)"'
   ```

3. Update `version` and both `sha256` values in [`Casks/mark-text.rb`](Casks/mark-text.rb), then commit and push.

4. Fetch the update and check it:

   ```bash
   brew update
   brew style roalcantara/tap
   brew upgrade --cask roalcantara/tap/mark-text
   ```

If MarkText is notarized one day and the official cask returns, this one should be retired.

## Credits

- **[MarkText](https://github.com/marktext/marktext)** and its
  [contributors](https://github.com/marktext/marktext/graphs/contributors), who make the editor. It is released under the
  [MIT license](https://github.com/marktext/marktext/blob/HEAD/LICENSE). Please report problems with the app there.
- **[Homebrew Cask](https://github.com/Homebrew/homebrew-cask)** and its maintainers. This cask is adapted from their
  `mark-text` cask, released under the
  [BSD 2-Clause license](https://github.com/Homebrew/homebrew-cask/blob/HEAD/LICENSE).

Problems with installing from this tap belong in [this repository's issues](https://github.com/roalcantara/homebrew-tap/issues).

## References

- [MarkText website](https://www.marktext.me) and [v0.24.0 release](https://github.com/marktext/marktext/releases/tag/v0.24.0)
- Homebrew: [Taps](https://docs.brew.sh/Taps), [Tap Trust](https://docs.brew.sh/Tap-Trust) and the
  [Cask Cookbook](https://docs.brew.sh/Cask-Cookbook)
- Apple: [Safely open apps on your Mac](https://support.apple.com/en-us/102445)
