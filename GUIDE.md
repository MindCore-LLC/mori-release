# Mori 1.0.0 alpha 3 guide

[Back to the download page](README.md)

This guide is written for macOS. Windows has [its own part](#mori-on-windows).

## Install

1. Download `Mori-1.0.0-alpha-arm64.dmg` and `SHA256SUMS` from the [release](../../releases/tag/v1.0.0-alpha.3).
2. Optional check, in the folder with both files: `shasum -a 256 -c SHA256SUMS`
3. Open the `.dmg`, drag **Mori** into **Applications**, then eject the disk image.
4. Open Mori. Click **Done** on the warning.
5. Open **System Settings > Privacy & Security**, scroll to **Security**, click **Open Anyway** and enter your password.
6. Open Mori again and click **Open**.

## First run

1. Confirm you are 18 or older and press **Start**.
2. On **What Mori may do**, allow what you want, or press **Continue** to skip. You can change it later in **Settings > Review all permissions**. **Allow all** turns on the other switches, including memory, start at login and the optional cloud model. It does not give See or Act.
3. If Mori asks to download her brain, eyes or voice, press the button and wait. The files come from Hugging Face, no account needed.
4. Allow the microphone when macOS asks.

## Talking to Mori

- Say "Mori" to start. For a short while after each turn, speech nearby also goes to Mori.
- Press **Turn off** on the listening notice to stop hands-free. It stays off after a restart.
- **Pause** stops everything.
- To type, choose **Type to Mori** in the menu bar.

## Memory and your data

- Memory is off until you turn it on in the tour, with **Allow all**, or in **Settings > Memory consent**.
- When it is on, Mori saves facts you tell her without asking, including private ones such as health. She does not save passwords, keys, card or ID numbers.
- While Memory is on, Mori can look back at your earlier chats. **Settings > Activity** shows when she did, and **Settings > Export data** includes your kept chats.
- Delete entries in **Memory**. **Settings > Export data** saves a copy. **Settings > Delete all data** erases memory and your choices.
- **Help train Affective's own models** in Settings is separate and off unless you turn it on.
- Your data is in `~/Library/Application Support/com.moricrew.mori`.

## macOS permissions

| Permission | Used for |
|---|---|
| Microphone, Speech Recognition | Talking to Mori |
| Accessibility | See and Act |
| Screen Recording | See |
| System audio recording | Hear |
| Notifications | Mori messaging you |

If a permission does not take effect, quit Mori and open it again. If a "Keychain Not Found" window appears, press **Cancel**, never **Reset To Defaults**.

## Known limits

- Voice replies take about a second or more, and can stutter on a busy Mac.
- Mori can miss indirect signs that someone needs help. Do not rely on her in an emergency.
- With **Act** allowed, Mori types into documents without asking. Text on screen could steer what she types.
- Mori stops reading a window when it moves to another desktop Space.
- The first web search after launch can fail. Press **Try again**.

## Remove Mori

1. In Mori, open **Settings > Prepare to uninstall** and follow the steps.
2. Drag `Mori.app` to the Trash.

## Mori on Windows

### Install

1. Download `Mori-1.0.0-alpha-windows-x64-setup.exe` and `SHA256SUMS-windows` from the [release](../../releases/tag/v1.0.0-alpha.3).
2. Optional check, in PowerShell: `Get-FileHash Mori-1.0.0-alpha-windows-x64-setup.exe`. The result must match the line in `SHA256SUMS-windows`.
3. Open the installer. If Windows says it protected your PC, click **More info**, then **Run anyway**.
4. Open **Mori** from the Start menu.

When there is a new version, an **Update** button appears in Mori. Press it, and she installs it and opens again. **Settings > Check for updates** asks at once. If that does not work, run the newer installer. Your models, memories and settings stay.

### First run

1. Confirm you are 18 or older and press **Start**. Mori downloads her model, then the files she needs to understand speech and to speak. You can type until they are there.
2. Allow the microphone. If it stays off, turn on **Microphone access** and **Let desktop apps access your microphone** in **Settings > Privacy & security > Microphone**.
3. Say "Mori", hold the mic button (or Space) to talk, or type.
4. To let Mori act in your apps, set up a PIN, your face or a fingerprint in Windows Hello first. Windows then asks for it before a risky step.

### What is different on Windows

| Feature | On Windows |
|---|---|
| Mori's own voice | English only, on a PC with 16 GB of memory whose Windows is in English. Otherwise she uses a Windows voice |
| Languages you can speak | English if your Windows is in English. Otherwise many languages |
| Seeing your screen | You choose one window in **See & hear**. She does not follow the window you are on |
| Acting in your apps | Not in terminals, File Explorer, Settings or most apps from the Microsoft Store |
| Web search | Needs Chrome or Edge |
| Your voice | Mori can learn your voice, during setup or in **Settings > Your voice**. In hands-free she then listens to you and not to other people |

Mori's own voice on Windows is made with [Pocket TTS](https://huggingface.co/kyutai/pocket-tts) by Kyutai, used under CC BY 4.0 and converted to GGUF by EryriLabs.

### Your data

- Everything is in `%LOCALAPPDATA%\Mori`. Your chats leave the PC only if you add a DeepSeek key and ask Mori to think harder, or if you send feedback.
- The DeepSeek key is kept in Windows Credential Manager.
- Locking the PC or switching to another account stops Mori's listening and window reading.

### Remove Mori

1. In Mori, open **Settings > Prepare to uninstall** if you also want to erase your data. This step cannot be undone.
2. Quit Mori from her icon in the notification area.
3. Open **Settings > Apps > Installed apps**, find **Mori** and choose **Uninstall**.

Without step 1, your memories and settings stay in `%LOCALAPPDATA%\Mori`. The downloaded models stay there either way: delete that folder to free the space.
