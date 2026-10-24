# JMS for Steam Deck

此儲存庫供 `jim608/JMS-SteamDeck` 的安裝、操作、更新文件與後續 Deck 發行使用。App 共用 [JMS-Android 的 `jms` 分支](https://github.com/jim608/JMS-Android/tree/jms)，不另複製或分叉一套 Flutter App。

**截至 2026-10-24，尚無公開的 Steam Deck 二進位下載或自動更新 feed。** 本機可攜式測試候選已有套件校驗與隔離啟動紀錄，但原生材料／授權閉包尚未完成，也未通過 SteamOS／Steam Deck 實機驗收；不能當成可發布成品。

- [安裝與平台範圍](INSTALL.md)
- [更新方式與渠道](UPDATE.md)
- [手把操作](CONTROLLER.md)
- [目前狀態與發布條件](STATUS.md)

既有 [JMS-Linux](https://github.com/jim608/JMS-Linux) 提供 Arch／EndeavourOS 發行資訊；其 [`.44` 測試版](https://github.com/jim608/JMS-Linux/releases/tag/v0.11.1-jms.44) 與 pacman 套件不代表已完成 SteamOS 驗收，不能直接當成本庫的 Deck 安裝或更新契約。

JMS 基於 [Fladder](https://github.com/DonutWare/Fladder)，沿用 [GPLv3 LICENSE](LICENSE)。未來二進位另須保留完整第三方材料與授權聲明。
