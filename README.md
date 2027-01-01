# Yuku for Windows

Collect Mandarin sentences, vocabulary and video links in a searchable study library. Listen to filtered recordings, hide text for recall, inspect words and characters, and create Anki cards.

**[Windows x64 releases](https://github.com/cwasow/yuku-releases/releases)**

## First installation

1. Download `Yuku-Windows-x64.zip` from the latest release.
2. Extract the whole ZIP into a dedicated writable folder. Keep `_internal` alongside `Yuku.exe`.
3. Open `Yuku.exe`. See `GUIDE.md` for study and editing shortcuts.

## Updates and backups

From Build 28, use **Help → Check for updates** to install published builds and choose whether Yuku checks GitHub automatically at startup. Yuku asks before installing. Earlier versions need a fresh extraction. Close your previous copy first.

**File → Open library folder** locates your data. Keep the library separate from the application. **File → Create full backup** includes recordings and images. Store the backup separately.

## What uses the internet?

The library, saved audio, dictionary and pinyin work locally. Generating speech sends Mandarin text to Microsoft Edge TTS. Video metadata lookup contacts YouTube. Optional local translation requires Ollama and a downloaded model. ChatGPT prompts are copied for you to review and paste.

Dictionary data comes from [CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cedict) under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Yuku adapts readings and definitions. See the included guide and third-party notices for details.
