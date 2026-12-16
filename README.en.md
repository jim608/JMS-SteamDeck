# JMS for Steam Deck

[繁體中文](README.md) · English

JMS is a Jellyfin client for browsing and playing media from your own server. This repository offers a portable Linux x64 test build for handheld use. Its interface accepts keyboard input mapped through Steam Input.

## Remote playback and SyncPlay in .76

- Choose “Play on another device” on a movie or episode page to start or resume playback on a device signed in to your account. Use your phone to pause, resume or seek. JMS asks before replacing a video already playing there.
- Start a SyncPlay room from Home or a movie or episode page. Pick a room from the list or enter its six-digit code to join.
- Hosts can switch titles or play the next episode together. The room panel shows how far ahead or behind you are, and JMS corrects drift during playback.
- Update both devices to their latest JMS prereleases. On the receiving device, enable “Allow this account to control this device” in Remote Control and keep JMS in the foreground.
- SyncPlay requires access to the room and the video on the same Jellyfin server. Remote control pauses while you are in a room.

## Download and launch

1. Open the [Steam Deck TEST 0.12.1-jms.76+87 prerelease](https://github.com/jim608/JMS-SteamDeck/releases/tag/v0.12.1-jms.76-deck-test). Under **Assets**, download the runtime archive whose name starts with `JMS-SteamDeck-TEST-` and ends in `.tar.gz`. The release notes list its size and SHA-256 checksum.
2. In SteamOS Desktop Mode, extract the entire archive into a new folder you can write to. Keep `jms`, `lib/` and `data/` together. The build uses system multimedia libraries. See the bundled `README-STEAMDECK-TEST.md` for dependencies.
3. In Steam, choose **Add a Non-Steam Game** and select the extracted `Launch-JMS-SteamDeck.sh`. The launcher enables `--handheld` automatically. When you open JMS for the first time, enter your Jellyfin server address and sign in.

## Controller and updates

In Steam Input, map the D-pad or the four directions of the left stick to keyboard arrows. Map **A** to **Enter** and **B** to **Escape**. Map **L1** and **R1** to **Page Up** and **Page Down** to switch featured titles on Home. Press Up from the first row to return to the featured title. [Controller guide (Traditional Chinese)](CONTROLLER.md)

The test build reached the server selection screen in an isolated Linux environment. Physical Steam Deck hardware, Steam Input, GPU, audio and HDR playback remain unverified. The launcher gives the test build its own settings directory. It still shares your desktop session and system keyring.

Deck test builds use manual updates. Check the [release list](https://github.com/jim608/JMS-SteamDeck/releases) for new versions and extract each into a new folder to keep the previous version. For installation and updates through a Flatpak source, see [JMS Linux](https://github.com/jim608/JMS-Linux).

## Source and documentation

The 0.12.1-jms.76+87 release includes `JMS-Application-Source-0a5032d9eee2.zip` and `JMS-SteamDeck-0.12.1-jms.76-native-sources.tar.gz` under **Assets**. JMS maintains the handheld interface and its own release channel. The shared app is based on [Fladder](https://github.com/DonutWare/Fladder) and distributed under [GPLv3](LICENSE). [App source for this build](https://github.com/jim608/JMS-Android/tree/0a5032d9eee2c6d4520b64657c65f8471a590989)

[Installation](INSTALL.md) · [Updates and rollback](UPDATE.md) · [Test coverage](STATUS.md) (Traditional Chinese)
