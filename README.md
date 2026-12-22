# Shanling H7 firmware mod

Unofficial firmware for the Shanling H7 music player, based on the factory firmware V1.9. It seeks and starts tracks faster, plays playlists correctly and sorts folders the way you expect.

This is a personal project. It is not made, endorsed or supported by Shanling.

## Why

I love my H7, but two things kept bothering me: playlists played the wrong tracks, and album folders were sorted in a strange order. I waited for a fix from the manufacturer, but V1.9 turned out to be the last update.

So I fixed both myself. Along the way I found out why the player felt slow: it was not the hardware, it was artificial delays in the software. I removed those too.

## Faster

| | Factory V1.9 | V1.9-M1 | |
|---|---|---|---|
| Seek | 675 ms | 44 ms | 15× faster |
| Seek, DSD64 | 656 ms | 26 ms | 25× faster |
| Track start | 531 ms | 269 ms | 2× faster |
| Next or previous track, from the button to the sound | 1.06 s | 0.79 s | 0.27 s faster |
| Play and pause, from the click to the reaction | 0.5–0.7 s | about 0.02 s | |
| CPU load while playing FLAC 44.1/16 | 13.2% | 1.9% | 7× less |
| CPU wakeups while paused, per second | 418 | 165 | 2.5× fewer |

Medians, measured on my H7 with the same tracks and the same button presses for both firmwares. CPU load is the share of one core used by the interface and the player. Seek and start are measured inside the player, from the command to the sound; the seek and start rows cover FLAC 44.1/16, FLAC 192/24 and DSD64 together, unless stated otherwise.

I have not measured battery life, so I make no promises about it.

## Fixed

- **Playlists.** The track you choose is the track that plays, and the next one comes from the playlist, not from the album folder. Cyrillic names work, and so do playlists saved by Windows programs in Western European and Cyrillic encodings.
- **Folder order.** `[2016]` now comes before `[2022]`, whatever other numbers are in the name. Upper and lower case no longer matter.
- **Phone app.** The track you tap is the one that plays, not its neighbour. SACD ISO albums with accented letters in track titles show their tracks.

The full list is in [CHANGELOG.md](CHANGELOG.md).

## Install

You need an H7 (no other model), a charged battery and a microSD card.

1. Download `update.bin` from the [latest release](https://github.com/OperKH/shanling-mod/releases/latest).
2. Check the download: its SHA-256 must match the one in `SHA256SUMS`. On Windows run `certutil -hashfile update.bin SHA256`, on macOS `shasum -a 256 update.bin`, on Linux `sha256sum update.bin`.
3. Copy `update.bin` to the root of the microSD card and put the card into the player.
4. Choose System Update in the settings of the player. Do not turn it off until it has restarted.
5. The settings now show `Ver:V1.9-M1`. The phone app still shows `V1.9`.

## Back to the factory firmware

Install the factory V1.9 `update.bin` from Shanling the same way. It installs over the mod.

## If the player does not start properly

The mod can reinstall firmware from the card without the menu:

1. Put the `update.bin` you want, the mod or the factory one, in the root of the microSD card.
2. Create an empty file named `H7_REFLASH` next to it, with no extension. Windows may hide a `.txt` at the end of the name: turn on file name extensions to check.
3. Charge the player, insert the card and turn the player on.
4. Wait a few minutes. The screen shows no progress at first, then the player restarts and installs the firmware.

The file is renamed to `H7_REFLASH.done`, so this happens only once. What was done is written to `H7_REFLASH.log` on the card. It works only while the mod is installed and its system still boots far enough to read the card, so it cannot rescue every failure.

## Known limitations

- Playlists saved in the Chinese GB18030 encoding are no longer read. Save them as UTF-8.
- Folders and files with Chinese names are no longer sorted by pinyin, but by character code.
- Seeking from the phone app can still lag, as with the factory firmware.
- A double click that locks the buttons now pauses the music for a moment, because the first click acts at once.

## Problems

Please open an [issue](https://github.com/OperKH/shanling-mod/issues) and write what you did, what happened, and the format of the file if it is about one track. Please do not send reports about this mod to Shanling.

## Risk and licence

Firmware updates can go wrong. You install this at your own risk, and there is no warranty.

`update.bin` is the factory V1.9 with two of its programs modified and one start-up script added, the one that reinstalls firmware from the card. The kernel is unchanged. The factory software belongs to Shanling and its other authors and stays under their terms. The [MIT licence](LICENSE) covers only my own work: the changes, the script and the texts in this repository.

Shanling and other names are trademarks of their owners.
