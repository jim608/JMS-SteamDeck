# JMS for Steam Deck

[繁體中文](README.md) · English

JMS is a Jellyfin client for browsing and playing media from your own server. This repository offers a portable Linux x64 test build for handheld use. Its interface accepts keyboard input mapped through Steam Input.

## .79 Handheld playback and updates

- Handheld mode now defaults to a compatibility renderer. This build corrects widescreen sizing and handling of video textures across playback sessions. Flicker, playback and hardware decoding still need verification on a physical Steam Deck.
- The portable build still requires host libraries including `libmpv.so.2`. The new launcher can identify missing libraries on startup. Keep your last working build and avoid copying individual .so files from another system.
- Upgrading to this release requires a one-time manual extraction to a fresh directory. With JMS closed, you can copy `config` and `data` from the old `.jms-steamdeck-test` folder into the same location before first launch.
- With Python 3.10+ and the included launcher, future TEST releases support confirmed updates, restart and rollback in Settings → About. Optional downloads are off by default and run only while JMS is idle in the foreground on Wi-Fi or Ethernet.

## Download and launch

1. Open the [Steam Deck TEST 0.12.1-jms.79+90 prerelease](https://github.com/jim608/JMS-SteamDeck/releases/tag/v0.12.1-jms.79-deck-test). Under **Assets**, download the runtime archive whose name starts with `JMS-SteamDeck-TEST-` and ends in `.tar.gz`. The release notes list its size and SHA-256 checksum.
2. In SteamOS Desktop Mode, extract the entire archive into a new folder you can write to. Keep `jms`, `lib/` and `data/` together. The build uses system multimedia libraries. See the bundled `README-STEAMDECK-TEST.md` for dependencies.
3. In Steam, choose **Add a Non-Steam Game** and select the extracted `Launch-JMS-SteamDeck.sh`. The launcher enables `--handheld` automatically. When you open JMS for the first time, enter your Jellyfin server address and sign in.

## Controller and updates

In Steam Input, map the D-pad or the four directions of the left stick to keyboard arrows. Map **A** to **Enter** and **B** to **Escape**. Map **L1** and **R1** to **Page Up** and **Page Down** to switch featured titles on Home. Press Up from the first row to return to the featured title. [Controller guide (Traditional Chinese)](CONTROLLER.md)

The test build reached the server selection screen in an isolated Linux environment. Physical Steam Deck hardware, Steam Input, GPU, audio and HDR playback remain unverified. The launcher gives the test build its own settings directory. It still shares your desktop session and system keyring.

Keep the same launcher shortcut for future updates. If the new build cannot start, the launcher restores the previous build and its config and data snapshot. For a managed Flatpak with mpv, see [JMS Linux](https://github.com/jim608/JMS-Linux).

## Source and documentation

The 0.12.1-jms.79+90 release includes `JMS-Application-Source-af80076dd745.zip` and `JMS-SteamDeck-0.12.1-jms.79-native-sources.tar.gz` under **Assets**. JMS maintains the handheld interface and its own release channel. The shared app is based on [Fladder](https://github.com/DonutWare/Fladder) and distributed under [GPLv3](LICENSE). [App source for this build](https://github.com/jim608/JMS-Android/tree/af80076dd745b71eefa3da201e24af8d737d65bd)

[Installation](INSTALL.md) · [Updates and rollback](UPDATE.md) · [Test coverage](STATUS.md) (Traditional Chinese)
