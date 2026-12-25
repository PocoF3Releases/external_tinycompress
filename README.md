# tinycompress

A small library that moves sound between an app's audio stream and the sound chip without going through the usual mixer. The audio driver of the POCO F3 (alioth) uses it to play compressed music and to read some recordings. This copy fixes the reading part.

[Build guide](https://github.com/PocoF3Releases) · [Telegram](https://t.me/PocoF3_Updates) · [Sound notes](https://github.com/PocoF3Releases/Agents.md/blob/main/memory/dolby-audio.md)

## What is different here

Xiaomi's audio driver asks for a full block of sound and expects to get all of it. The current library returned early with less, or with nothing, and the driver took the incomplete block for a good one.

- **Reads wait for the whole block.** The library collects the data in parts until the block is full, but never waits longer than the set limit for the next part.
- **A stop or a timeout is reported.** The driver can now tell an incomplete block from a complete one.
- **No old sound in the gaps.** If a block stays incomplete, the rest is cleared instead of keeping whatever was in memory before.

Without the fix, a recording that takes this path, such as a voice message, can have gaps or short pieces of old sound. It does not explain every failed voice message. Playback and reads that do not wait behave as before.

## Use it

Evolution X already has a checkout at this path. Switch it to our branch after syncing:

```sh
cd external/tinycompress
git fetch https://github.com/PocoF3Releases/external_tinycompress aosp-17
git checkout FETCH_HEAD
```

Full steps: [organization page](https://github.com/PocoF3Releases).

The change is in `compress_read()` in [`compress.c`](compress.c). It is useful for other phones whose closed audio driver expects full reads, but only the POCO F3 is covered by our notes.

## Credits

Based on [Evolution-X/external_tinycompress](https://github.com/Evolution-X/external_tinycompress), Android's copy of the [ALSA project's tinycompress](https://git.alsa-project.org/?p=tinycompress.git) by Intel. BSD license, see [NOTICE](NOTICE); the original [README](README) names a dual LGPL and BSD license.
