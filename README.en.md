# JMS for Steam Deck

[繁體中文](README.md) · English

JMS is a Jellyfin client for browsing and playing media from your own server. This repository offers a portable Linux x64 test build for handheld use. Its interface accepts keyboard input mapped through Steam Input.

## .86 Annual recap, weekly schedule and playback fixes

- Enable viewing statistics to see monthly hours, active days and top titles in your 2026 recap. JMS estimates each item once using its last play date and runtime or resume position in Jellyfin. Save a recap card without titles or account details.
- Browse the weekly schedule by day to see posters, air times, availability and progress when your server supplies that information.
- The bottom overlay is lighter in landscape and chapter scrolling stays within bounds. Library batch actions, queue updates and offline searches take less time.

- If you use the launcher from .79 or later with Python 3.10+, confirm the update in Settings → About. Automatic downloads are off by default.
- For earlier builds, extract into a fresh directory. With JMS closed, you can copy `config` and `data` from your previous `.jms-steamdeck-test` folder into the same location before the first launch.
- The portable build needs host libraries including `libmpv.so.2`. Keep a working copy. Flicker and playback stability still need testing on a physical Steam Deck.

## Download and launch

1. Open the [Steam Deck TEST 0.12.1-jms.86+97 prerelease](https://github.com/jim608/JMS-SteamDeck/releases/tag/v0.12.1-jms.86-deck-test). Under **Assets**, download the runtime archive whose name starts with `JMS-SteamDeck-TEST-` and ends in `.tar.gz`. The release notes list its size and SHA-256 checksum.
2. In SteamOS Desktop Mode, extract the entire archive into a new folder you can write to. Keep `jms`, `lib/` and `data/` together. The build uses system multimedia libraries. See the bundled `README-STEAMDECK-TEST.md` for dependencies.
3. In Steam, choose **Add a Non-Steam Game** and select the extracted `Launch-JMS-SteamDeck.sh`. The launcher enables `--handheld` automatically. When you open JMS for the first time, enter your Jellyfin server address and sign in.

## Controller and updates

In Steam Input, map the D-pad or the four directions of the left stick to keyboard arrows. Map **A** to **Enter** and **B** to **Escape**. Map **L1** and **R1** to **Page Up** and **Page Down** to switch featured titles on Home. Press Up from the first row to return to the featured title. [Controller guide (Traditional Chinese)](CONTROLLER.md)

The test build reached the server selection screen in an isolated Linux environment. Physical Steam Deck hardware, Steam Input, GPU, audio and HDR playback remain unverified. The launcher gives the test build its own settings directory. It still shares your desktop session and system keyring.

Keep the same launcher shortcut for future updates. If the new build cannot start, the launcher restores the previous build and its config and data snapshot. For a managed Flatpak with mpv, see [JMS Linux](https://github.com/jim608/JMS-Linux).

## Source and documentation

The 0.12.1-jms.86+97 release includes `JMS-Application-Source-3fb3a976a33a.zip` and `JMS-SteamDeck-0.12.1-jms.86-native-sources.tar.gz` under **Assets**. JMS maintains the handheld interface and its own release channel. The shared app is based on [Fladder](https://github.com/DonutWare/Fladder) and distributed under [GPLv3](LICENSE). [App source for this build](https://github.com/jim608/JMS-Android/tree/3fb3a976a33ade1964f9fa0a69d2f9d18b882524)

[Installation](INSTALL.md) · [Updates and rollback](UPDATE.md) · [Test coverage](STATUS.md) (Traditional Chinese)
