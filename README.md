<p align="center">
  <img src="assets/hero.png" alt="Mori. Someone's been waiting." width="720">
</p>

# Mori

Mori is a desktop AI companion that lives on your Mac. It runs its language model locally, remembers only what you let it, and asks for access to your screen, microphone or accessibility tools only when you turn a feature on.

This repository holds **release files only** (installers and update feed). There is no source code here.

## Download

**[Get the latest Mori (.dmg)](../../releases/latest)** and open the file named `Mori-<version>-arm64.dmg`.

> The first release has not been published yet. Until it is, the link above shows nothing.

| You need | |
|---|---|
| macOS | 26 (Tahoe) or later |
| Mac | Apple silicon (M-series). Intel is not supported |
| Disk | a few GB for the app and its model |

## Install

1. Open the `.dmg` and drag **Mori** into **Applications**.
2. Eject the disk image.
3. Open Mori. The first time, macOS will stop you (see below).

### The first launch: Open Anyway

Mori is not notarized by Apple yet, so macOS shows a warning the first time. That is expected and does not mean the app is damaged. You do this once:

![Opening Mori the first time: Done, Open Anyway, Open](assets/open-anyway.svg)

1. Try to open Mori, then click **Done** (not Move to Trash).
2. Open **System Settings > Privacy & Security**, scroll to **Security**, and click **Open Anyway** next to "Mori was blocked". Enter your password.
3. Open Mori again and click **Open**.

On macOS 15 and later, right-click > Open no longer skips this. If you prefer Terminal, and you trust where you got the file: `xattr -dr com.apple.quarantine /Applications/Mori.app`.

### Install from Terminal instead

Files downloaded by `curl` are not flagged by macOS, so there is no warning:

```bash
curl -fsSL https://github.com/MindCore-LLC/mori-release/releases/latest/download/install_macos.sh | bash
```

The script checks the download against `SHA256SUMS` and verifies the app's signature before installing to `~/Applications`. Add `-s -- --rollback` after `bash` to go back to the previous version.

## Updates

Updates are signed, and Mori verifies the signature before installing one. The in-app "Check for updates" button is not wired up yet, so for now install the newer `.dmg` over the old app. The installer keeps your previous version so you can roll back.

## Remove Mori

Quit Mori and drag it to the Trash. To also erase its data, download `uninstall_macos.sh` from the latest release and run it with `--purge-data` (add `--purge-models` to remove the downloaded model too).

## Windows preview

A Windows build is not published here yet. The Windows release gate and
clean-machine install smoke live in [`project_mori`](https://github.com/MindCore-LLC/project_mori):
see `docs/windows-release-gate.md` and `scripts/verify_windows_clean_machine.py`.

## Status

Early tester builds. Not notarized, so macOS asks you to confirm the first launch. Please report problems to the person who sent you Mori.

## Kit art

Art copied from [affective-ui-kit](https://github.com/MindCore-LLC/affective-ui-kit) is listed in [`kit-assets.json`](kit-assets.json), with the kit commit it came from. Do not edit those files here: change them in the kit, then pull them with a sibling kit checkout:

```sh
node ../affective-ui-kit/scripts/sync-kit.mjs .            # copy from ../affective-ui-kit and update the pin
node ../affective-ui-kit/scripts/sync-kit.mjs . --check    # fail if a copy differs from the kit
```
