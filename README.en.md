# JMS for Steam Deck

[繁體中文](README.md) · English

JMS is a Jellyfin client for browsing and playing media from your own server. This repository offers a portable Linux x64 test build for handheld use. Its interface accepts keyboard input mapped through Steam Input.

## .82 Ambient lighting, bookmarks and device sync

- Turn off the top and bottom glow while keeping the side glow. Each device remembers its own setting.
- Preview how a movie or episode might play on its details page. Supported players can save scene bookmarks locally and adjust ASS or SSA timing using a line of dialogue.
- Opt in to syncing followed shows, rewatch progress and series track preferences through Jellyfin. Sync is off by default. During SyncPlay, you can share latency, drift and buffering for the current video.
- Follow shows to see this week’s schedule and new episodes. Watch statistics are local to this device and can be turned off or cleared.

- If you use the launcher from .79 or later with Python 3.10+, confirm the update in Settings → About. Automatic downloads are off by default.
- For earlier builds, extract into a fresh directory. With JMS closed, you can copy `config` and `data` from your previous `.jms-steamdeck-test` folder into the same location before the first launch.
- The portable build needs host libraries including `libmpv.so.2`. Keep a working copy. Flicker and playback stability still need testing on a physical Steam Deck.

## Download and launch

1. Open the [Steam Deck TEST 0.12.1-jms.82+93 prerelease](https://github.com/jim608/JMS-SteamDeck/releases/tag/v0.12.1-jms.82-deck-test). Under **Assets**, download the runtime archive whose name starts with `JMS-SteamDeck-TEST-` and ends in `.tar.gz`. The release notes list its size and SHA-256 checksum.
2. In SteamOS Desktop Mode, extract the entire archive into a new folder you can write to. Keep `jms`, `lib/` and `data/` together. The build uses system multimedia libraries. See the bundled `README-STEAMDECK-TEST.md` for dependencies.
3. In Steam, choose **Add a Non-Steam Game** and select the extracted `Launch-JMS-SteamDeck.sh`. The launcher enables `--handheld` automatically. When you open JMS for the first time, enter your Jellyfin server address and sign in.

## Controller and updates

In Steam Input, map the D-pad or the four directions of the left stick to keyboard arrows. Map **A** to **Enter** and **B** to **Escape**. Map **L1** and **R1** to **Page Up** and **Page Down** to switch featured titles on Home. Press Up from the first row to return to the featured title. [Controller guide (Traditional Chinese)](CONTROLLER.md)

The test build reached the server selection screen in an isolated Linux environment. Physical Steam Deck hardware, Steam Input, GPU, audio and HDR playback remain unverified. The launcher gives the test build its own settings directory. It still shares your desktop session and system keyring.

Keep the same launcher shortcut for future updates. If the new build cannot start, the launcher restores the previous build and its config and data snapshot. For a managed Flatpak with mpv, see [JMS Linux](https://github.com/jim608/JMS-Linux).

## Source and documentation

The 0.12.1-jms.82+93 release includes `JMS-Application-Source-f692b244de93.zip` and `JMS-SteamDeck-0.12.1-jms.82-native-sources.tar.gz` under **Assets**. JMS maintains the handheld interface and its own release channel. The shared app is based on [Fladder](https://github.com/DonutWare/Fladder) and distributed under [GPLv3](LICENSE). [App source for this build](https://github.com/jim608/JMS-Android/tree/f692b244de9307c272501ae834303418808a854f)

[Installation](INSTALL.md) · [Updates and rollback](UPDATE.md) · [Test coverage](STATUS.md) (Traditional Chinese)
