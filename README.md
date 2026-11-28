# JMS for Steam Deck

繁體中文 · [English](README.en.md)

JMS 是 Jellyfin 用戶端，可連到自己的伺服器、瀏覽媒體庫及播放影片。這裡提供 Linux x64 掌機可攜式測試包，使用 Steam Input 的鍵盤映射操作介面。

## 下載與啟動

1. 開啟 [Steam Deck TEST +49 預發行版](https://github.com/jim608/JMS-SteamDeck/releases/tag/v0.11.1-jms.46-deck-test.20261024)。在 **Assets** 選擇以 `JMS-SteamDeck-TEST-` 開頭、`.tar.gz` 結尾的執行包。發行說明列有檔案大小與 SHA-256，可用來核對下載。
2. 在 SteamOS 桌面模式中，把整個封存檔解壓到自己可寫入的新資料夾，保留 `jms`、`lib/` 與 `data/` 的相對位置。套件使用系統的多媒體函式庫，依賴說明在包內的 `README-STEAMDECK-TEST.md`。
3. 在 Steam 選擇「新增非 Steam 遊戲」，指定解壓後的 `Launch-JMS-SteamDeck.sh`。這個啟動器會自動啟用 `--handheld`。第一次開啟 JMS 時輸入自己的 Jellyfin 伺服器網址並登入。

## 手把與更新

在 Steam Input 將方向鍵或左搖桿的四個方向映射成鍵盤方向鍵，確認映射成 **Enter**，返回映射成 **Escape**。使用一般的按下、放開事件，便能移動焦點和開啟項目。目前版本需要這套鍵盤映射。[手把操作說明](CONTROLLER.md)

這個測試包已在隔離的 Linux 環境啟動到登入前的伺服器畫面。實體 Steam Deck、Steam Input、GPU、音效與 HDR 播放仍待驗證。啟動器會為測試設定建立獨立資料夾，桌面的工作階段與系統鑰匙圈仍會共用。

Deck 測試包目前採手動更新。日後請到[發行列表](https://github.com/jim608/JMS-SteamDeck/releases)查看新版，解壓到新的資料夾以保留原本版本。需要透過 Flatpak 來源取得更新時，另可參考 [JMS Linux](https://github.com/jim608/JMS-Linux)。

## 原始碼與文件

+49 的 **Assets** 同時提供 `JMS-Application-Source-8ee653a24217.zip` 和 `JMS-Third-Party-Sources-20261024.tar.gz`。共用 App 基於 [Fladder](https://github.com/DonutWare/Fladder)，以 [GPLv3](LICENSE) 發布。[此版 App 原始碼](https://github.com/jim608/JMS-Android/tree/8ee653a242171c02d639a770a4965cf2bdc33e8d)

較早的[安裝](INSTALL.md)、[更新](UPDATE.md)與[測試狀態](STATUS.md)文件記錄首次公開發行前的情況。目前可下載的檔案以該版發行頁為準。
