<div align="center">

# 🔐 Authizi

**Your Bitwarden 2FA codes, one click away. A desktop alternative to phone authenticator apps.**

A small native app written in Rust.

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Rust](https://img.shields.io/badge/rust-2024-orange)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey)

<img src="docs/screenshot.jpg" width="900" alt="Authizi with made-up demo accounts: the unlock screen, the list of codes and the Google Authenticator import">

</div>

> [!NOTE]
> Unofficial project, not made or endorsed by Bitwarden. On Windows, unlocking with Windows Hello has been tried
> on Windows 11, but not every feature has. The Linux build passes CI but has not been tried on a real desktop.

## Why this exists

The free Bitwarden plan stores your authenticator keys but does not generate codes from them. Authizi does, on your
computer, through the official Bitwarden CLI, so logging in no longer means reaching for your phone.

If you want autofill, mobile support and a maintained product, [Bitwarden Premium](https://bitwarden.com/pricing/)
is worth paying for, and it supports the people who build Bitwarden.

## Features

- Unlock with your master password or through the Bitwarden desktop app (Touch ID, Windows Hello)
- Search, then click or press Enter to copy; the clipboard is cleared after 30 seconds
- Import from Google Authenticator or a website's setup QR code, by camera or image
- Lives in the menu bar or system tray, or as an ordinary window; can start at login
- Locks after 5 minutes and when the screen locks

## Setup

Authizi reads your vault through the official Bitwarden command line tool (`bw`), so set that up too.

### 1. Install Authizi

Get a build from the [Releases page](https://github.com/gwinlabs/authizi/releases). The builds are not signed by a
registered developer:

- **macOS:** drag Authizi to Applications, open it once, then allow it under System Settings > Privacy & Security > Open Anyway.
- **Windows:** if SmartScreen warns, choose More info > Run anyway.
- **Linux:** run `chmod +x authizi-linux-x86_64.AppImage` first.

### 2. Install the Bitwarden CLI

| System | How |
|---|---|
| macOS | `brew install bitwarden-cli` |
| Windows | `winget install --id Bitwarden.CLI`. The npm version (`bw.cmd`) is not supported. |
| Linux | See [Bitwarden's instructions](https://bitwarden.com/help/cli/). |

### 3. Log in

In a new terminal:

```sh
bw login
```

You do this once. Signing in to the Bitwarden desktop app or browser extension does not sign in the CLI.
If your account is on the EU server, run `bw config server https://vault.bitwarden.eu` first.

You can now open Authizi and unlock with your master password.

### 4. Unlock with Touch ID or Windows Hello (optional)

This goes through the Bitwarden desktop app (version 2026.9.0 or newer).

1. Install the desktop app:
   - **Windows:** use the installer from [bitwarden.com](https://bitwarden.com/download/) or
     `winget install --id Bitwarden.Bitwarden --source winget`. **The Microsoft Store version does not work**; uninstall it first.
   - **macOS:** keep it in the Applications folder.
   - **Linux:** use the `.deb`, `.rpm` or Snap package.
2. Sign in with the same account as in step 3.
3. In its settings, under Security, turn on unlock with Touch ID, Windows Hello or system authentication.
4. Leave it running, and check from a terminal:

   ```sh
   bw unlock
   ```

   You should be asked for your fingerprint, face or PIN. Then run `bw lock`.

### 5. Add your codes

Authizi lists every login that has an **Authenticator key**. Add one in Bitwarden, or import from Google
Authenticator or a website's setup QR code inside Authizi.

## Troubleshooting

| Problem | What to do |
|---|---|
| `Bitwarden CLI (bw) not found` | Restart Authizi after installing the CLI. If it persists, set `BW_PATH` to the full path of `bw` (`bw.exe` on Windows). |
| `The Bitwarden CLI is not logged in` | Run `bw login` (step 3). |
| `The Bitwarden desktop app did not unlock it` | Check step 4. If `bw unlock` still asks for your master password, try turning on **Allow browser integration** in the desktop app. |
| The desktop app is installed somewhere unusual | Set `BITWARDEN_DESKTOP_PROXY_PATH` to the `desktop_proxy` program in its folder. |
| Started at login, `bw` is not found | Authizi does not see your shell's `PATH` then, so set `BW_PATH`. This affects a `bw` installed through nvm. |
| No tray icon on Linux | Your desktop needs to show status icons (GNOME needs an extension). |

## Build from source

Install [Rust](https://rustup.rs), then run `./scripts/bundle-mac.sh` on macOS (the app lands in `target/`) or
`cargo build --release` on Windows and Linux. Windows also needs the Visual Studio C++ build tools.

## Security

| | |
|---|---|
| **In memory** | Names, usernames and authenticator keys. Passwords are skipped while loading. The buffers holding the CLI's output are wiped, but copies made by the UI and by parsing while saving may not be. |
| **On disk** | Nothing secret. A settings file for the tray choice, a lock file so only one copy sits in the tray, and, if you turn on starting at login, one entry telling your system to do so. |
| **Your vault** | Changed only when you confirm an import. |
| **CLI session** | The CLI is locked again after each load or save, which also ends a `bw` session you have open in a terminal. Quitting in the middle of one can leave it unlocked. |
| **Camera and images** | Read on your computer; camera pictures are not saved. Imported keys stay in memory until you press Back or the app locks. |
| **Network** | None of its own. The Bitwarden CLI syncs your vault. |
| **In the tray** | Closing the window hides it and turns off the camera. An unlocked vault stays unlocked until it locks as usual. |
| **Locking** | After 5 minutes without input in the window, including time asleep, and when the screen locks. On Linux, only if your desktop reports the lock to systemd. |
| **Clipboard** | Cleared after 30 seconds and on quit. History tools are asked not to keep it, but not all of them listen. |
| **Screen capture** | The window asks to be left out of screenshots and sharing. Newer macOS capture tools ignore this, and Linux has no such option. |
| **Finding `bw`** | From `BW_PATH`, then `PATH`. Anyone who can change those for the app can have it run their program instead. |

Keeping passwords and 2FA keys in one vault is convenient, but anyone who gets into it has both.
Use a strong master password, and keep your Bitwarden account's own recovery code somewhere else.

## Development

```sh
cargo test                           # RFC 6238 test values and a fake CLI
BW_PATH=demo/fake-bw.sh cargo run    # made-up data, master password: demo
# Add FAKE_BW_EXTRA=1 for logins that match the sample accounts of a QR export.
```

## License

[MIT](LICENSE)
