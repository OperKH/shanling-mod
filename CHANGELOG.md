# Changelog

## V1.9-M1

First public release. All comparisons are with the factory V1.9, measured on a real H7.

### Faster

- Seek: 44 ms instead of 675 ms. DSD64: 26 ms instead of 656 ms.
- Track start: 269 ms instead of 531 ms.
- Next and previous track: 0.79 s from the button to the sound instead of 1.06 s.
- Play and pause react in about 0.02 s instead of 0.5–0.7 s. A double click still locks the buttons.
- CPU load while playing FLAC 44.1/16: 1.9% of a core instead of 13.2%. The player no longer looks for MQA all through tracks that are not MQA. MQA tracks are still decoded.
- CPU wakeups while paused: 165 per second instead of 418.

### Fixed

- Playlists: the chosen track plays, and the queue follows the playlist. It used to play a track from the album folder, or show "File Not Found".
- Playlists: Cyrillic names are read correctly.
- Playlists saved by Windows programs in Windows-1251 and Windows-1252 are read correctly.
- Folders are sorted by the value of the numbers in their names, without regard to case. Cyrillic names are sorted correctly.
- Phone app: the track you tap plays, not its neighbour.
- Phone app: SACD ISO albums with accented letters in track titles show their tracks.
- If the audio player restarts after a failure, Play continues the interrupted track.

### Added

- Reinstalling firmware from the card without the menu, with a file named `H7_REFLASH`. See [README](README.md#if-the-player-does-not-start-properly).

### Changed

- Playlists in the Chinese GB18030 encoding are no longer read. Save them as UTF-8.
- Folders and files with Chinese names are sorted by character code, not by pinyin.
