# JMS for Steam Deck

[繁體中文](README.md) · English

JMS is a Jellyfin client for browsing and playing media from your own server. This repository offers a portable Linux x64 test build for handheld use. Its interface accepts keyboard input mapped through Steam Input.

## .87 Recap trends, episode filters and library controls

- Explore daily, weekly and monthly trends in your 2026 recap, including active dates, longest streak and favourite viewing times.
- Select a day or the full week from the date range menu in Following. Filter episodes by availability or resume progress.
- Reduced repeated reads on the home screen, in search, in the live TV guide and in offline libraries. Large lists load posters and queue entries on demand.
- Administrators can review folder additions and removals before applying them. JMS checks each change against the server.
- Fixed incorrect selection of repeated songs in playlists and stopped stale responses from updating the screen after account changes.
- Jellyfin viewing hours are estimates based on the last play date, runtime and resume position. Each item counts once. Replays can move an item to another year.

- If you use the launcher from .79 or later with Python 3.10+, confirm the update in Settings → About. Automatic downloads are off by default.
- For earlier builds, extract into a fresh directory. With JMS closed, you can copy `config` and `data` from your previous `.jms-steamdeck-test` folder into the same location before the first launch.
- The portable build needs host libraries including `libmpv.so.2`. Keep a working copy. Flicker and playback stability still need testing on a physical Steam Deck.

## Download and launch

1. Open the [Steam Deck TEST 0.12.1-jms.87+98 prerelease](https://github.com/jim608/JMS-SteamDeck/releases/tag/v0.12.1-jms.87-deck-test). Under **Assets**, download the runtime archive whose name starts with `JMS-SteamDeck-TEST-` and ends in `.tar.gz`. The release notes list its size and SHA-256 checksum.
2. In SteamOS Desktop Mode, extract the entire archive into a new folder you can write to. Keep `jms`, `lib/` and `data/` together. The build uses system multimedia libraries. See the bundled `README-STEAMDECK-TEST.md` for dependencies.
3. In Steam, choose **Add a Non-Steam Game** and select the extracted `Launch-JMS-SteamDeck.sh`. The launcher enables `--handheld` automatically. When you open JMS for the first time, enter your Jellyfin server address and sign in.

## Controller and updates

In Steam Input, map the D-pad or the four directions of the left stick to keyboard arrows. Map **A** to **Enter** and **B** to **Escape**. Map **L1** and **R1** to **Page Up** and **Page Down** to switch featured titles on Home. Press Up from the first row to return to the featured title. [Controller guide (Traditional Chinese)](CONTROLLER.md)

The test build reached the server selection screen in an isolated Linux environment. Physical Steam Deck hardware, Steam Input, GPU, audio and HDR playback remain unverified. The launcher gives the test build its own settings directory. It still shares your desktop session and system keyring.

Keep the same launcher shortcut for future updates. If the new build cannot start, the launcher restores the previous build and its config and data snapshot. For a managed Flatpak with mpv, see [JMS Linux](https://github.com/jim608/JMS-Linux).

## Source and documentation

The 0.12.1-jms.87+98 release includes `JMS-Application-Source-1cc04ea86125.zip` and `JMS-SteamDeck-0.12.1-jms.87-native-sources.tar.gz` under **Assets**. JMS maintains the handheld interface and its own release channel. The shared app is based on [Fladder](https://github.com/DonutWare/Fladder) and distributed under [GPLv3](LICENSE). [App source for this build](https://github.com/jim608/JMS-Android/tree/1cc04ea861253e0a629a378801a3ed9dbd8bce24)

[Installation](INSTALL.md) · [Updates and rollback](UPDATE.md) · [Test coverage](STATUS.md) (Traditional Chinese)
