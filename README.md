<p align="center">
  <img src="assets/hero.png" alt="Mori. Someone's been waiting." width="720">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0%20alpha%203-e59db1" alt="Version 1.0.0 alpha 3">
  <img src="https://img.shields.io/badge/macOS-26.2%2B-black?logo=apple" alt="macOS 26.2 or later">
  <img src="https://img.shields.io/badge/chip-Apple%20silicon-black" alt="Apple silicon">
  <img src="https://img.shields.io/badge/Windows-11%20x64-0078D4" alt="Windows 11, 64-bit">
  <img src="https://img.shields.io/badge/notarized-not%20yet-orange" alt="Not notarized yet">
  <img src="https://img.shields.io/badge/runs-on%20your%20computer-2ea44f" alt="Runs on your computer">
</p>

# Mori

Mori is a desktop companion that lives on your Mac or Windows PC. You talk to her or type, her model runs on your computer, and you choose what she may see, hear and do.

## Download

### [Get Mori 1.0.0 alpha 2 for Mac (.dmg)](../../releases/tag/v1.0.0-alpha.2)

> [!IMPORTANT]
> **macOS will block Mori the first time you open it.** Mori is not notarized by Apple yet. The app is not damaged.
> Click **Done**, open **System Settings > Privacy & Security**, and click **Open Anyway**. You do this once.

![Opening Mori the first time: Done, Open Anyway, Open](assets/open-anyway.svg)

| You need | |
|---|---|
| Mac | Apple silicon (M1 or newer). Intel does not run it |
| macOS | 26.2 or later. Tested on 27.2 only; macOS 26 is untested |
| Memory | 16 GB or more. 8 GB is unproven |
| Disk | 12 GB free. The models are about 7 GB |

This is an early build for developers. Expect bugs.

### [Get Mori 1.0.0 alpha 3 for Windows (.exe)](../../releases/tag/v1.0.0-alpha.3-windows)

> [!IMPORTANT]
> **Windows will warn you the first time.** Mori is not code-signed yet. On "Windows protected your PC", click **More info**, then **Run anyway**.
> If **Smart App Control** is on, Windows blocks Mori and gives no such button. Mori cannot run on that PC until it is signed.

1. Download `Mori-1.0.0-alpha-windows-x64-setup.exe` and open it. It needs no administrator rights.
2. Open **Mori** from the Start menu.

| You need | |
|---|---|
| Windows | 11, 64-bit Intel or AMD. Windows 10 and Arm are untested |
| Memory | 16 GB recommended, 8 GB at least. She has not been tried on a real 8 GB PC |
| Processor | Quickest with at least 4 cores and AVX2. She works on less, but slowly |
| Graphics card | Not needed |
| Disk | 8 GB free. The smaller model is about 3.4 GB, the larger 5.2 GB. The speech file adds 0.15 GB |

Some things work differently on Windows: see [the list](GUIDE.md#what-is-different-on-windows).

## Screenshots

| Meet Mori | What Mori may do | Guided tour |
|:---:|:---:|:---:|
| <img src="assets/screenshots/01-welcome.png" width="260" alt="Welcome screen"> | <img src="assets/screenshots/02-permissions.png" width="260" alt="Permissions screen"> | <img src="assets/screenshots/03-tour.png" width="260" alt="Guided tour"> |
| **Chat** | **See & hear** | **Settings** |
| <img src="assets/screenshots/04-chat.png" width="260" alt="Chat screen"> | <img src="assets/screenshots/05-see-and-hear.png" width="260" alt="See and hear screen"> | <img src="assets/screenshots/06-settings.png" width="260" alt="Settings screen"> |

## What you get

This table is about macOS. For Windows, see [what is different](GUIDE.md#what-is-different-on-windows).

| Feature | What it does | How it turns on |
|---|---|---|
| Talk | Hands-free: say "Mori". Or hold to talk | On after setup, once macOS allows the microphone |
| Type | Chat from the window | Always available |
| Desktop character | Mori on your screen. Drag her or hide her from the menu bar | Always available |
| Memory | She remembers facts about you. View and delete them | Off until you turn it on |
| See your screen | Reads the window you are on when you chat | You allow it with Touch ID |
| Act on your Mac | Clicks and types in your apps. Paying, sending, deleting and unknown buttons ask again | You allow it with Touch ID |
| Hear | Listens to your Mac's audio | You start it in See & hear |
| Reminders, drawings, web search | Ask in chat. Web search needs Chrome, Edge or Brave | Ask; web search asks before it runs |
| Goals and journal | Set goals and routines, and read the journal Mori writes. Set quiet hours | **Settings > Routines** |
| Activity | See what Mori did | **Settings > Activity** |
| Your data | Export a copy or delete everything | **Settings** |
| Cloud model (optional) | "Think harder" sends that message to DeepSeek with your own key | Off unless you add a key |

**Not in this alpha:** watching Reels, sending social messages, a mobile app.

## Guide

Setup, talking to Mori, privacy, troubleshooting and removal: **[GUIDE.md](GUIDE.md)**. Changes in each version: **[CHANGELOG.md](CHANGELOG.md)**.

## Before you rely on it

- Mori can be wrong, and can say she did something she did not.
- Do not rely on Mori in an emergency. She can miss signs that someone needs help.
- While **Act** is allowed, content in a web page or app could mislead Mori. Keep private things off screen while she works.
- Mori checks for new versions and shows an **Update** button. If no Update button appears, install the newer `.dmg` over it. On Windows, download and run the newer installer instead.

## Report a problem

In Mori, open **Settings > Send feedback**. **Settings > Problems** lists recent errors, each with **Report this**. You see what will be sent before you send it.

## About this repository

Release files only. There is no source code here.

Art copied from [affective-ui-kit](https://github.com/MindCore-LLC/affective-ui-kit) is listed in [`kit-assets.json`](kit-assets.json). Change it in the kit, not here.
