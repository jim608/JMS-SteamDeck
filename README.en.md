# JMS for Steam Deck

[繁體中文](README.md) · English

JMS is a Jellyfin client for browsing and playing media from your own server. This repository offers a portable Linux x64 test build for handheld use. Its interface accepts keyboard input mapped through Steam Input.

## .88 Skip Intro with a controller and a better fit for wide screens

- On Steam Deck and in controller mode, press A when Skip Intro appears. Fixed repeated actions on held buttons and focus or back navigation in Up Next, subtitle sync and the live TV guide.
- Continue Watching, Up Next and recently added videos now use consistent card sizes on wide screens. Carousel titles and long titles in short landscape windows wrap to fit.
- Opening a category such as Series keeps the category name in the page title and search prompt. Reduced motion applies layout changes immediately.
- Large subtitle tracks and viewing histories are processed in the background to keep navigation responsive.
- Kept the last row of titles clear of the search bar in landscape and input fields accessible above the keyboard. Selecting a song after sorting plays the displayed track.

- If you use the launcher from .79 or later with Python 3.10+, confirm the update in Settings → About. Automatic downloads are off by default.
- For earlier builds, extract into a fresh directory. With JMS closed, you can copy `config` and `data` from your previous `.jms-steamdeck-test` folder into the same location before the first launch.
- The portable build needs host libraries including `libmpv.so.2`. Keep a working copy. Flicker and playback stability still need testing on a physical Steam Deck.

## Download and launch

1. Open the [Steam Deck TEST 0.12.1-jms.88+99 prerelease](https://github.com/jim608/JMS-SteamDeck/releases/tag/v0.12.1-jms.88-deck-test). Under **Assets**, download the runtime archive whose name starts with `JMS-SteamDeck-TEST-` and ends in `.tar.gz`. The release notes list its size and SHA-256 checksum.
2. In SteamOS Desktop Mode, extract the entire archive into a new folder you can write to. Keep `jms`, `lib/` and `data/` together. The build uses system multimedia libraries. See the bundled `README-STEAMDECK-TEST.md` for dependencies.
3. In Steam, choose **Add a Non-Steam Game** and select the extracted `Launch-JMS-SteamDeck.sh`. The launcher enables `--handheld` automatically. When you open JMS for the first time, enter your Jellyfin server address and sign in.

## Controller and updates

In Steam Input, map the D-pad or the four directions of the left stick to keyboard arrows. Map **A** to **Enter** and **B** to **Escape**. Map **L1** and **R1** to **Page Up** and **Page Down** to switch featured titles on Home. Press Up from the first row to return to the featured title. [Controller guide (Traditional Chinese)](CONTROLLER.md)

The test build reached the server selection screen in an isolated Linux environment. Physical Steam Deck hardware, Steam Input, GPU, audio and HDR playback remain unverified. The launcher gives the test build its own settings directory. It still shares your desktop session and system keyring.

Keep the same launcher shortcut for future updates. If the new build cannot start, the launcher restores the previous build and its config and data snapshot. For a managed Flatpak with mpv, see [JMS Linux](https://github.com/jim608/JMS-Linux).

## Source and documentation

The 0.12.1-jms.88+99 release includes `JMS-Application-Source-d65f4b42728c.zip` and `JMS-SteamDeck-0.12.1-jms.88-native-sources.tar.gz` under **Assets**. JMS maintains the handheld interface and its own release channel. The shared app is based on [Fladder](https://github.com/DonutWare/Fladder) and distributed under [GPLv3](LICENSE). [App source for this build](https://github.com/jim608/JMS-Android/tree/d65f4b42728c3e36b0fbc694ff0bf6850df5d3b1)

[Installation](INSTALL.md) · [Updates and rollback](UPDATE.md) · [Test coverage](STATUS.md) (Traditional Chinese)
