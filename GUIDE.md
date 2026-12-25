# Mori 1.0.0 alpha 3 guide

[Back to the download page](README.md)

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
