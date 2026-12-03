# SSH Panel

**Manage your Linux servers from one app: files, terminal, resources, Docker and settings, over the SSH you already have.**

Nothing to install on the server, nothing left running there. If you can log in with SSH, SSH Panel works.
For Windows, macOS, Linux and Android.

![The command palette opening Settings sections and the Resources app](images/command-palette.gif)

## Download

Open **[Releases](../../releases)** and pick the newest one for your system:

| System | File |
|---|---|
| Windows (installer) | `SSH-Panel-X.Y.Z-windows-x64-setup.exe` (or the `.msi`) |
| Windows (portable, no install, no administrator rights) | `SSH-Panel-X.Y.Z-windows-x64-portable.zip`: unzip anywhere and run `SSH Panel.exe`; its data stays in `data\` next to it |
| Debian, Ubuntu, Mint… | `SSH-Panel-X.Y.Z-linux-amd64.deb` |
| Fedora, RHEL, openSUSE… | `SSH-Panel-X.Y.Z-linux-x86_64.rpm` |
| Any Linux | `SSH-Panel-X.Y.Z-linux-amd64.AppImage` (portable: create `<name>.AppImage.home` and `<name>.AppImage.config` folders next to it) |
| macOS (Apple silicon and Intel) | `SSH-Panel-X.Y.Z-macos-universal.dmg` |
| Android 7.0 or later (64-bit ARM) | `SSH-Panel-X.Y.Z-android.apk` |
| Chromebook | The `.deb` in ChromeOS's Linux environment, or the Android app on an ARM Chromebook |

Each system's app has its own version, so the newest release for your system may not be the newest release overall.

The apps aren't code-signed yet, so the first start shows a warning:

- **Windows:** SmartScreen says it "protected your PC": choose *More info*, then *Run anyway*.
- **macOS:** right-click the app, choose *Open*, then *Open* again.
- **Android:** allow your browser or file manager to install apps when asked.

**Updates:** Settings → About → *Check for updates* tells you when a newer version is out and links to it.

## What it does

| | |
|---|---|
| ![Settings → Overview: services, open ports, updates and security issues on one page](images/at-a-glance.png) | ![Files: browsing the server's directories](images/files.png) |
| ![Resources → History: CPU and memory over 24 hours, with alerts](images/resources-history.png) | ![Docker overview in the dark theme](images/docker-dark.png) |

- **Files:** browse, upload and download (resumed after an interruption), edit, a trash you can restore from, compress and extract,
  permissions, search, previews of images, video and PDF.
- **Terminal:** a full terminal, and sessions that keep running on the server after you disconnect.
- **Resources:** live CPU, memory, network, disk and GPU; processes; with the Server Helper, a year of history and alerts.
- **Docker** (optional): containers, images, volumes, networks and Compose.
- **Settings:** an overview of what needs a look, services, software updates, users and SSH keys, disks, logs, scheduled tasks, the
  firewall, open ports, and a security check with one-click fixes (key-only login, fail2ban, automatic security updates…).
- **Your servers in one place:** a dashboard with each server's status and usage, groups and notes; several servers open at once.
- **Only in the apps:** unlock saved logins with your device's own lock (a fingerprint or your face on Android, Windows Hello, Touch ID), open a server's port
  on your device through SSH, wake a server on your network (Wake-on-LAN), system notifications.
- **Sync** your saved servers, logins and settings between devices through your own WebDAV, FTP or SFTP storage, encrypted with a
  passphrase only you know.
- **Twelve languages:** English, 简体中文, 繁體中文, Español, Català, Français, Deutsch, Italiano, Português (Brasil), Русский, 日本語, 한국어.

On a phone it has a layout of its own, not a smaller desktop:

| | | |
|---|---|---|
| ![Home on a phone: the apps as icons, CPU / memory / disk, what needs a look](images/phone-home.png) | ![Files on a phone](images/phone-files.png) | ![Settings → Services on a phone: each service a card](images/phone-services.png) |

<sub>Screenshots taken in the offline demo mode: no real server's data.</sub>

## Getting started

1. Install and open the app.
2. Enter your server's address, port and user name, and choose a password or a private key (OpenSSH or PEM; RSA, ECDSA and Ed25519).
3. Tick *Remember login* to keep the server in your list, then *Connect*.

Want to look around first? The **Offline demo** link at the bottom of the login screen opens a pretend server, with no connection.

Your logins stay on your device, encrypted. The app talks only to your servers, directly over SSH: there is no SSH Panel account and
no SSH Panel server in between.

## The Server Helper (optional)

A small program you can install on a server from the app (App Store → Server Helper) for faster status, resource history, alerts by
email or webhook, and terminal sessions that survive a disconnect. It opens no ports and runs on any Linux (kernel 3.2 or later).

You don't need to download it yourself: the app picks the right build for the server and checks its SHA-256 before installing it.
The builds are here, in the releases tagged `sspd-vX.Y.Z` (`sspd-linux-<arch>` for every architecture, with `SHA256SUMS`).

## latest.json

[`latest.json`](latest.json) lists the newest version of each package (its release, file, size and SHA-256). The apps read it to check
for updates; it is updated automatically with every release. Don't edit it by hand.

## License

This repository holds only the releases; the code isn't published.

Copyright © 2026 rivenhere. All rights reserved.
