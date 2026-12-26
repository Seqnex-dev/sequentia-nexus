<p align="center">
  <img src="assets/logo/sequentia_nexus.png" alt="Sequentia Nexus" width="120">
</p>

<h1 align="center">Sequentia Nexus</h1>

<p align="center">
  Build a video processing workflow once, then run it on a whole folder of movies or TV series.<br>
  Extract, convert, fix subtitles, merge or encode, without typing a single command.
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-0.98.6-0e639c">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0e639c">
  <img alt="Status" src="https://img.shields.io/badge/status-beta-d08a1e">
</p>

<p align="center">
  <img src="docs/images/main_dark.png" alt="Sequentia Nexus main window" width="900">
</p>

---

## What it does

Sequentia Nexus is a desktop app for people who prepare their own video library. You pick the
steps you need from a catalog, set them up once, and the app runs them in the right order on
every video in a folder. The result is a clean MKV with the audio and subtitles you want.

- **Read DVDs and Blu-rays** (`.iso` files, `VIDEO_TS` / `BDMV` folders, the drive of the PC)
  into MKV files without re-encoding: the main film or the episodes of a series are proposed,
  episodes named `Show - S02E01 - Episode title` (titles from TVmaze). Only discs without
  protection.
- **Transfer audio and subtitles**: the audio and the subtitles of one version of a film (a DVD,
  a 720p...) brought onto another version (the 1080p, the 4K; DVDs and Blu-rays also straight from
  their `.iso` or folder): for example a dubbed language onto
  a film that has only the original one. Speed (PAL), delay and different cuts are found by
  comparing the two audio tracks; subtitles follow as text or as pictures (DVD, Blu-ray), in more
  languages if wanted; you choose the source and the target file of each film (or two folders paired by title and year, for a TV series). An **extended version** keeps its extra
  scenes in the original language with subtitles, or gets them cut to rebuild the shorter version:
  cuts on shot changes, a fade where needed, only a few seconds encoded again; **Review cuts**
  shows each cut with and without the fade and adds the fades you choose afterwards.
- **File information**: what a video contains (tracks, languages, HDR, 3D, fonts) and what your
  workflow will do with it, before you start; drag a video onto the window to see it.
- **Extract** the best audio track and all subtitles in your language, sorted into
  *forced*, *regular* and *SDH*; optionally **more audio languages** too, for example the
  original one next to the dubbed one, with their subtitles.
- **Convert the audio**: keep it as it is or convert it (AC3, E-AC3, AAC, FLAC, DTS, Opus,
  MP3), with 5.1 / 7.1 upmix and an optional even loudness (EBU R128) for every episode.
  The DTS core of a DTS-HD MA track is taken in a second, without re-encoding.
  Several files are converted at the same time.
- **Read image subtitles** from Blu-rays (`.sup`), DVDs (`.idx/.sub`) and TV recordings (DVB)
  and turn them into SRT text, with a smart correction that fixes the typical OCR mistakes.
- **TV recordings** (`.ts`, `.m2ts`): the teletext subtitles (page 777 and the others) become
  SRT, one per language, the one for the hearing impaired as SDH.
- **Subtitles from the audio**: a video without subtitles gets one by speech to text
  (Whisper), on the NVIDIA video card or on the CPU.
- **Movie and episode names from TMDB**: `Name.Of.The.Series.S02E05.1080p.WEB-GROUP` becomes
  `Name Of The Series - S02E05 - Episode title` and `Film.Title.2020.1080p.WEB-DL` becomes
  `Film Title (2020)`, found by themselves, with your own templates (folders for Plex, Jellyfin,
  Kodi too, and tokens such as the resolution and the codecs read from the finished file) and the
  titles in your language; series numbered differently (a Netflix release in two seasons) follow
  TMDB's alternative orders. Files of any folder can also be renamed on their own, without a
  workflow, together with their copies on your servers.
- **Films split in parts joined**: `Film CD1.avi` + `Film CD2.avi` become one MKV without re-encoding,
  recognised from the name and confirmed before the start.
- **Multi-episode files split**: `S04E01-E02` or `18-21 - Title` becomes one file per episode, re-encoding only a few seconds
  around the cuts; the opening theme and the end credits are found from the other episodes
  and copied where they are missing, every cut previewed with and without a fade.
- **Automatic chapters**: Netflix-style chapters to skip the opening theme and the end credits,
  found by comparing the episodes of a series (and from the picture in films), named for Jellyfin's
  Skip buttons or with your own names in any language, marked with the Matroska skip type, written
  without re-encoding; the uncertain ones are reviewed with the frames.
- **Subtitle translation**: a subtitle in another language translated on the PC (MADLAD-400)
  or with DeepL and your own key, by whole sentences put back on the original timing; in a dubbed
  film the subtitle follows the words of the dub; the track says "(translated)".
- **Fix the subtitles**: clean tags and encoding errors, create a missing *regular* or
  *forced* subtitle, resync the timing, and add your own find-and-replace rules with a live
  preview on the real subtitles of your videos; save the rules and load them in other
  workflows, or share them as a file.
- **Merge** everything into an MKV, or **encode** the video (NVIDIA NVENC or CPU,
  H.264 / H.265 / AV1, AV1 with SVT-AV1 or on RTX 40 cards). With two NVIDIA cards, two videos are encoded at the same time, and the
  CPU converts the audio while the cards encode.
- **Automatic quality (VMAF)**: for every video the program tries a few pieces at different
  bitrates, measures them against the original with VMAF and encodes at the lowest bitrate that
  reaches the level you choose (from "visually identical" down), never far above the original's.
  The pieces sit on the demanding scenes of the film, and a video that is already efficient can
  be copied instead of re-encoded. During the encode the bar shows the size of the final file.
- **Encode preview**: a piece of a video encoded with your settings, with the size and time
  expected for the whole video, the quality (VMAF) and a frame to compare with the original.
- **Clean up the picture** before the encode: automatic deinterlacing (only when the video
  needs it, also NTSC telecine), black bars cropped, grain reduction and sharpening for old DVDs.
- **3D → 2D**: a 3D video (side by side or top and bottom) is recognised from its flag, its
  name and above all its picture, and comes out in 2D; a Blu-ray 3D gives the film in 2D.
- **Resolution and quality**: a maximum resolution (a 4K film becomes 1080p, never enlarged;
  resized on the video card when possible), constant quality (CRF, automatic by resolution) and
  two passes for the CPU encoders.
- **HDR videos**: kept as HDR in H.265 10 bit, Dolby Vision and HDR10+ included (with NVENC too;
  Blu-ray profile 7 made 8.1), or converted to SDR with natural colours (tone mapping on the video
  card) in H.264.
- **Burn subtitles into the video** (hardsub): SRT with a Blu-ray-like style, ASS with its own
  style and fonts, Blu-ray and DVD image subtitles as they are. The fonts of ASS subtitles
  stay in the final file; an episode that lacks one borrows it from the other episodes.
- **Change the aspect ratio** of the final files without re-encoding.
- **Upload the finished files to your NAS** (SFTP, FTPS or FTP), also from outside home,
  into the movies and series folders: to one or more servers (NAS home, NAS at the sea...),
  one after the other or all together, several files at once, and each file as soon as it is
  ready, while the others are still encoding. A server that does not answer keeps its files
  for *Continue upload*.
- **Movies and TV series** can have separate folders and separate settings: one workflow,
  two passes. Or **one folder** (the one of your download program): movies and episodes are
  recognised from their names, sub-folders are read at every level, samples and extras left out.
- **Watched folder**: the new videos of your download folder (JDownloader's *Extract to*, or any
  other) are processed by themselves once the downloads are over, with the workflow you chose;
  several watched folders, each with its own workflow and output; videos that need a choice wait for you, nothing is done twice, and the program can stay next to
  the clock.
- **Pause and resume** a run, see the **time left** and the encode speed, put the PC to
  **sleep, hibernate it or shut it down when done**; the workflow runs at low priority, so the PC
  stays usable.
- **Updates**: the program tells you when a new version is out and downloads it for you
  (nothing installs by itself).
- **Queues**: workflows with their own files to process (folders or single files from anywhere,
  dropped on the window; films and episodes told apart from the name), each with its own copy of
  a preset changed in a workflow editor (the preset file changes only when you save it), saved by
  name and run after the main workflow; all the checks at the start, then unattended.
- **Guide in 11 languages**, inside the program (Help → Documentation, F1: chapters, search,
  always up to date from the site) and at
  **[sequentianexus.com/guide](https://sequentianexus.com/guide/)**.
- **Presets**, a check before every run, a live log, a progress bar that moves while
  each file is worked on, a workflow list where every working step shows a turning arrow and
  each finished step a ✓ or ✗ (for movies and TV series separately), an optional notification on screen or on Telegram when the work is
  done, dark and light themes.
- **Eleven languages**: English, Italian, French, German, Spanish, Portuguese (Portugal),
  Portuguese (Brazil), Romanian, Russian, Turkish and Simplified Chinese. Each language is one file in `languages/`, so a new one can be
  added without touching the code.

## Built-in AI

Every model runs on your PC: your videos never leave it.

**Our own models**, trained by us and shipped encrypted with your licence (not open source):

- **End credits finder**: trained on hundreds of episodes checked frame by frame, it finds where
  the end credits start by comparing each episode with the rest of its season (the chapters of
  *Automatic chapters*). Each correction you save in *Chapters to check* makes it better on your
  series; with *Preferences → Contributions* on, your corrections (only numbers, no picture or
  sound) are checked by us and help the next version.
- **Next**: a second model trained only on films, for the end credits of movies; an upscaler for
  old DVDs is in the works.

**Open models** we chose and put to work, each with its own licence (see `THIRD-PARTY-NOTICES.txt`):
Whisper (MIT, speech to subtitles), MADLAD-400 (Apache 2.0, subtitle translation), MiniLM
(Apache 2.0, meaning of sentences), Silero VAD (MIT, where people speak), Tesseract (Apache 2.0,
OCR of image subtitles).

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/images/main_light.png" alt="Light theme"><br><sub>Light theme: audio settings</sub></td>
    <td width="50%"><img src="docs/images/main_aspect_ratio.png" alt="Choose the files of a step"><br><sub>Choose which files a step applies to</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/rules.png" alt="Custom subtitle rules"><br><sub>Custom subtitle rules with a live preview</sub></td>
    <td width="50%"><img src="docs/images/prefs_ocr.png" alt="OCR preferences"><br><sub>OCR languages, downloaded with one click</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/prefs_folders.png" alt="Folder preferences"><br><sub>Folders: one set for everything, or movies and series apart</sub></td>
    <td width="50%"><img src="docs/images/requirements.png" alt="System requirements"><br><sub>Requirements checked and installed for you</sub></td>
  </tr>
</table>

## Requirements

| | |
|---|---|
| **System** | Windows 10 or 11 (macOS and Linux are planned) |
| **FFmpeg** and **MKVToolNix** | Required. Installed from the app (*Settings → System Requirements*) |
| **Tesseract OCR** | Optional: only the image subtitle step needs it |
| **NVIDIA GPU** | Optional: only for NVENC encoding. The CPU encoders work everywhere |
| **License** | Beta testers receive a license key. One license works on one PC, and starting a workflow needs an internet connection |

FFmpeg, MKVToolNix and Tesseract are separate programs with their own licenses: the app
installs them with `winget` and calls them, it does not include them. The other components
inside the program are listed, with their licenses, in `THIRD-PARTY-NOTICES.txt` in the zip.

## Getting started

1. Download `SequentiaNexus-<version>-windows.zip` from the [Releases](../../releases) page and
   unpack it in a folder of your choice.
2. Double-click **`SequentiaNexus.exe`**. The program is not signed yet: if Windows shows
   *Windows protected your PC*, click **More info** → **Run anyway**.
3. The first time, the **System Requirements** window opens by itself: press
   **Install all missing**.
4. Get your free beta key at [sequentianexus.com/beta](https://sequentianexus.com/beta), then
   open **Help → License**, paste it and press **Activate**.
5. Open **Settings → Preferences → Folders** and choose the folder with your videos and the
   folder for the finished files.
6. Double-click the steps you want in the **Script catalog**, set them up in **Parameters**,
   and press **▶ Start workflow**. An internet connection is needed to start a workflow.

During the beta the program is free: get your personal key at
**[sequentianexus.com/beta](https://sequentianexus.com/beta)**.

The full guide is in **[docs/HOW_TO_USE.md](docs/HOW_TO_USE.md)**, and in 11 languages at
**[sequentianexus.com/guide](https://sequentianexus.com/guide/)**.

## Feedback

Sequentia Nexus is in beta. Bug reports and ideas are welcome in the
[Issues](../../issues) page. Please add the log of the run (*📋 Copy log*) and say which steps
were in the workflow. Issues are public: before pasting a log, remove what you do not want to
show, such as the address, port and user name of your server (*Upload to server* step).

## License

Copyright © 2026 SeqNex. All rights reserved. The beta is free for invited testers under the
[beta terms](BETA-TERMS.txt); the source code is not public.

Built with Qt for Python (PySide6, LGPL). Uses FFmpeg, MKVToolNix and Tesseract, installed
separately under their own licenses. OCR models: Tesseract `tessdata_best` (Apache 2.0).
Word frequencies: [FrequencyWords](https://github.com/hermitdave/FrequencyWords)
(OpenSubtitles).
