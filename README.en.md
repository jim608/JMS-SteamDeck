# JMS for Steam Deck

[繁體中文](README.md) · English

JMS is a Jellyfin client for browsing and playing media from your own server. This repository offers a portable Linux x64 test build for handheld use. Its interface accepts keyboard input mapped through Steam Input.

## Interface updates in .72

- Press **Down** in the library grid to bring the selected cover, title and year into view together, even when you prefer large covers.
- The navigation bar stays at the top of Home, clear of the **Resume** button.
- Library lists make room for larger text. In the masonry view, items without artwork show the title once.

## Download and launch

1. Open the [Steam Deck TEST 0.12.1-jms.72+83 prerelease](https://github.com/jim608/JMS-SteamDeck/releases/tag/v0.12.1-jms.72-deck-test). Under **Assets**, download the runtime archive whose name starts with `JMS-SteamDeck-TEST-` and ends in `.tar.gz`. The release notes list its size and SHA-256 checksum.
2. In SteamOS Desktop Mode, extract the entire archive into a new folder you can write to. Keep `jms`, `lib/` and `data/` together. The build uses system multimedia libraries. See the bundled `README-STEAMDECK-TEST.md` for dependencies.
3. In Steam, choose **Add a Non-Steam Game** and select the extracted `Launch-JMS-SteamDeck.sh`. The launcher enables `--handheld` automatically. When you open JMS for the first time, enter your Jellyfin server address and sign in.

## Controller and updates

In Steam Input, map the D-pad or the four directions of the left stick to keyboard arrows. Map **A** to **Enter** and **B** to **Escape**. Map **L1** and **R1** to **Page Up** and **Page Down** to switch featured titles on Home. Press Up from the first row to return to the featured title. [Controller guide (Traditional Chinese)](CONTROLLER.md)

The test build reached the server selection screen in an isolated Linux environment. Physical Steam Deck hardware, Steam Input, GPU, audio and HDR playback remain unverified. The launcher gives the test build its own settings directory. It still shares your desktop session and system keyring.

Deck test builds use manual updates. Check the [release list](https://github.com/jim608/JMS-SteamDeck/releases) for new versions and extract each into a new folder to keep the previous version. For installation and updates through a Flatpak source, see [JMS Linux](https://github.com/jim608/JMS-Linux).

## Source and documentation

The 0.12.1-jms.72+83 release includes `JMS-Application-Source-6ff29bb9ec06.zip` and `JMS-SteamDeck-0.12.1-jms.72-native-sources.tar.gz` under **Assets**. JMS maintains the handheld interface and its own release channel. The shared app is based on [Fladder](https://github.com/DonutWare/Fladder) and distributed under [GPLv3](LICENSE). [App source for this build](https://github.com/jim608/JMS-Android/tree/6ff29bb9ec06a57daeea8ca95ca678e704b6792a)

[Installation](INSTALL.md) · [Updates and rollback](UPDATE.md) · [Test coverage](STATUS.md) (Traditional Chinese)
