# JMS for Steam Deck

繁體中文 · [English](README.en.md)

JMS 是 Jellyfin 用戶端，可連到自己的伺服器、瀏覽媒體庫及播放影片。這裡提供 Linux x64 掌機可攜式測試包，使用 Steam Input 的鍵盤映射操作介面。

## .76 遠端播放與一起看

- 在電影或單集詳情選擇「在其他裝置播放」，即可指定同帳號的裝置開始播放或續播，再用手機暫停、繼續或跳轉。若對方正在播放影片，會先請你確認是否換片。
- 在首頁「一起看」選片建房，或從電影、單集詳情直接建房。加入時可從清單挑選房間，也可輸入六位房號。
- 房主可在播放中換片或切到下一集。房間面板會顯示本機相對於房間的播放時間差，播放時會自動校正偏差。
- 請將兩端的 JMS 都更新到各自最新的預發行版。在接收端開啟「遠端遙控」中的「接受此帳號的遙控」，並讓 JMS 留在前景。
- 同步觀影需要同一台 Jellyfin 伺服器的房間及影片播放權限。使用「一起看」時，遠端遙控會暫停。

## 下載與啟動

1. 開啟 [Steam Deck TEST 0.12.1-jms.76+87 預發行版](https://github.com/jim608/JMS-SteamDeck/releases/tag/v0.12.1-jms.76-deck-test)。在 **Assets** 選擇以 `JMS-SteamDeck-TEST-` 開頭、`.tar.gz` 結尾的執行包。發行說明列有檔案大小與 SHA-256，可用來核對下載。
2. 在 SteamOS 桌面模式中，把整個封存檔解壓到自己可寫入的新資料夾，保留 `jms`、`lib/` 與 `data/` 的相對位置。套件使用系統的多媒體函式庫，依賴說明在包內的 `README-STEAMDECK-TEST.md`。
3. 在 Steam 選擇「新增非 Steam 遊戲」，指定解壓後的 `Launch-JMS-SteamDeck.sh`。這個啟動器會自動啟用 `--handheld`。第一次開啟 JMS 時輸入自己的 Jellyfin 伺服器網址並登入。

## 手把與更新

在 Steam Input 將方向鍵或左搖桿的四個方向映射成鍵盤方向鍵，**A** 映射成 **Enter**，**B** 映射成 **Escape**。將 **L1／R1** 映射成 **Page Up／Page Down**，就能在首頁切換主打影片。從第一排影片往上按，焦點會回到主打區。[手把操作說明](CONTROLLER.md)

這個測試包已在隔離的 Linux 環境啟動到登入前的伺服器畫面。實體 Steam Deck、Steam Input、GPU、音效與 HDR 播放仍待驗證。啟動器會為測試設定建立獨立資料夾，桌面的工作階段與系統鑰匙圈仍會共用。

Deck 測試包目前採手動更新。日後請到[發行列表](https://github.com/jim608/JMS-SteamDeck/releases)查看新版，解壓到新的資料夾以保留原本版本。需要透過 Flatpak 來源取得更新時，另可參考 [JMS Linux](https://github.com/jim608/JMS-Linux)。

## 原始碼與文件

0.12.1-jms.76+87 的 **Assets** 同時提供 `JMS-Application-Source-0a5032d9eee2.zip` 和 `JMS-SteamDeck-0.12.1-jms.76-native-sources.tar.gz`。JMS 獨立維護掌機介面與發行頻道。共用 App 基於 [Fladder](https://github.com/DonutWare/Fladder)，以 [GPLv3](LICENSE) 發布。[此版 App 原始碼](https://github.com/jim608/JMS-Android/tree/0a5032d9eee2c6d4520b64657c65f8471a590989)

[安裝](INSTALL.md) · [更新與回復舊版](UPDATE.md) · [測試範圍](STATUS.md)
