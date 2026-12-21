![ADB Player for macOS](media/adb-player.svg)

[Türkçe](README.md) · [English](README.en.md) · [Releases](https://github.com/sineturk/ADB-Player-macOS/releases) · [Installation](INSTALL.md#english) · [Report an issue](https://github.com/sineturk/ADB-Player-macOS/issues/new/choose)

# ADB Player for macOS

**Movie on Google Drive, dubbed audio on Telegram, subtitles on your Mac?** Open the video, select the dub from the audio menu and add your subtitle file. You can leave the files where they are and play them together without remuxing the video.

ADB Player brings your local videos and online sources into one player. With ADB Cloud you can pick up an episode on your Mac after starting it on Windows, then check your watchlist on Android.

> **0.7.3 Beta** · Targets Apple Silicon (M1 or later) and macOS 14 Sonoma or later. Intel Macs are unsupported. Once the beta is available, choose the **arm64.dmg** and **SHA256SUMS** files under [Releases](https://github.com/sineturk/ADB-Player-macOS/releases).

## Where is your video?

| Source | What you can do |
| --- | --- |
| Mac and web links | Use **Open file** to choose a local video or **Open link** for a supported stream. |
| Google Drive | Browse My Drive, Shared with me and shared drives you can access. |
| Dropbox, pCloud and WebDAV | Connect your accounts in Sources and browse folders for videos, audio and subtitles. |
| Telegram | Search chats and channels, mark favorites and play supported media directly. |

**Playback from archives** · Select a video inside a supported uncompressed 7z or ZIP (Store) archive on Telegram. The player reads the parts it needs. This feature does not cover LZMA2 or Deflate compression.

## Add a dub and sync subtitles

1. Start playback and open an external audio file from the audio menu. Choose an AC3, EAC3 or MP3 track. Supported online sources can start streaming before the entire track downloads.
2. Try audio synchronization to align the dub with the original soundtrack. Check a few scenes, especially if the two versions have different cuts. Fine-tune the delay manually if needed.
3. Select an embedded subtitle track or open a separate file. Adjust subtitle timing independently of the audio.

## Return to the same scene

- **Continue watching** shows your progress and remaining time. If you switch devices and the source is unavailable, select the matching file on the new device.
- Browse movies and series in **Discover**. Organize favorites, watched titles and custom lists, then queue up what to play next.
- Create a free account in **ADB Cloud**. A username is optional. Sign in with your email address or username and recover your account with a six-digit email code.

## Installation and updates

[Verify the DMG](INSTALL.md#english), drag ADB Player into **Applications** and launch it from there. The beta is ad hoc signed and has no Apple notarization. macOS may block it from opening. GitHub’s automatic source archives do not contain the app.

Under **Settings → Updates**, enable automatic checks or select **Check now**. When a new version is available, review the changes and start the installation. The updater downloads the signed ZIP for you.

In **Settings → Cloud and Telegram**, open cache folders in Finder or clear cached data while active sources are skipped. The interface is available in English and Turkish.

## Feedback

Use **Settings → About ADB Player → Report an issue**. Include your macOS version, app version, Mac model, source type and steps to reproduce. Reports are public. Remove email addresses, private links and verification codes.

[AltyazıDB](https://altyazidb.com/) · [Windows](https://github.com/sineturk/ADB-Player) · [Android](https://github.com/sineturk/ADB-Player-Android)
