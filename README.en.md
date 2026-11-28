# JMS for Steam Deck

[繁體中文](README.md) · English

JMS is a Jellyfin client for browsing and playing media from your own server. This repository offers a portable Linux x64 test build for handheld use. Its interface accepts keyboard input mapped through Steam Input.

## Download and launch

1. Open the [Steam Deck TEST +49 prerelease](https://github.com/jim608/JMS-SteamDeck/releases/tag/v0.11.1-jms.46-deck-test.20261024). Under **Assets**, download the runtime archive whose name starts with `JMS-SteamDeck-TEST-` and ends in `.tar.gz`. The release notes list its size and SHA-256 checksum.
2. In SteamOS Desktop Mode, extract the entire archive into a new folder you can write to. Keep `jms`, `lib/` and `data/` together. The build uses system multimedia libraries. See the bundled `README-STEAMDECK-TEST.md` for dependencies.
3. In Steam, choose **Add a Non-Steam Game** and select the extracted `Launch-JMS-SteamDeck.sh`. The launcher enables `--handheld` automatically. When you open JMS for the first time, enter your Jellyfin server address and sign in.

## Controller and updates

In Steam Input, map the D-pad or the four directions of the left stick to keyboard arrows. Map confirm to **Enter** and back to **Escape**. Use ordinary key presses and releases to move focus and open items. This build requires the keyboard mapping. [Controller guide (Traditional Chinese)](CONTROLLER.md)

The test build reached the server selection screen in an isolated Linux environment. Physical Steam Deck hardware, Steam Input, GPU, audio and HDR playback remain unverified. The launcher gives the test build its own settings directory. It still shares your desktop session and system keyring.

Deck test builds use manual updates. Check the [release list](https://github.com/jim608/JMS-SteamDeck/releases) for new versions and extract each into a new folder to keep the previous version. For installation and updates through a Flatpak source, see [JMS Linux](https://github.com/jim608/JMS-Linux).

## Source and documentation

The +49 release includes `JMS-Application-Source-8ee653a24217.zip` and `JMS-Third-Party-Sources-20261024.tar.gz` under **Assets**. The shared app is based on [Fladder](https://github.com/DonutWare/Fladder) and distributed under [GPLv3](LICENSE). [App source for this build](https://github.com/jim608/JMS-Android/tree/8ee653a242171c02d639a770a4965cf2bdc33e8d)

The earlier [installation guide](INSTALL.md), [update guide](UPDATE.md) and [status notes](STATUS.md) describe work before the first public release. The release page lists the available downloads.
