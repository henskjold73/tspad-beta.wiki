# Install

Builds are unsigned pre-releases published at <https://github.com/henskjold73/tspad-beta/releases>.

## macOS (Apple Silicon)

```bash
brew install --cask henskjold73/tap/tspad
```

To replace an existing install, add `--force`. Homebrew removes the quarantine flag, so the unsigned app opens normally.

Or download the `.dmg`, drag TsPad to Applications, and open it the first time with right-click → Open.

## Linux (x64)

Download `TsPad-<version>.AppImage`, then:

```bash
chmod +x TsPad-*.AppImage
./TsPad-*.AppImage
```

Saving a password needs a keyring (GNOME Keyring or KWallet). Without one, TsPad refuses to save the password rather than store it in the clear; leave it out and enter it when you connect.

Tools such as `az` are found through your login shell's PATH, so it works when started from a launcher too.

## Windows

Not available yet; it follows Linux.
