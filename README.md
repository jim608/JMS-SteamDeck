# JMS for Steam Deck

繁體中文 · [English](README.en.md)

JMS 是 Jellyfin 用戶端，可連到自己的伺服器、瀏覽媒體庫及播放影片。這裡提供 Linux x64 掌機可攜式測試包，使用 Steam Input 的鍵盤映射操作介面。

## .81 播放與跨裝置接力

- 改善長按方向鍵、控制器提示與進度條預覽。播放診斷可協助分辨網路延遲、轉碼及裝置掉幀。
- 可依影集記住音軌、字幕及偏移。伺服器能提供文字字幕時，可用聽到的台詞校正時間。
- 可把進度交給另一台裝置接續播放。一起看加入準備狀態和表情反應，實際操作取決於伺服器權限及雙方版本。
- 追番中心列出一週播出日期與新集數。觀看統計由這台裝置累計，可停用或清除。

- 如果已使用 .79 隨附的啟動器和 Python 3.10 以上版本，可在「設定 → 關於」確認更新。自動下載預設關閉。
- 更早版本請解壓到新資料夾。完全關閉 JMS 後，可在首次啟動前從舊版的 `.jms-steamdeck-test` 複製 `config` 和 `data` 到相同位置。
- 可攜包需要系統提供 `libmpv.so.2` 等函式庫。請保留能運作的版本，實體 Steam Deck 的閃爍和播放穩定性仍待驗證。

## 下載與啟動

1. 開啟 [Steam Deck TEST 0.12.1-jms.81+92 預發行版](https://github.com/jim608/JMS-SteamDeck/releases/tag/v0.12.1-jms.81-deck-test)。在 **Assets** 選擇以 `JMS-SteamDeck-TEST-` 開頭、`.tar.gz` 結尾的執行包。發行說明列有檔案大小與 SHA-256，可用來核對下載。
2. 在 SteamOS 桌面模式中，把整個封存檔解壓到自己可寫入的新資料夾，保留 `jms`、`lib/` 與 `data/` 的相對位置。套件使用系統的多媒體函式庫，依賴說明在包內的 `README-STEAMDECK-TEST.md`。
3. 在 Steam 選擇「新增非 Steam 遊戲」，指定解壓後的 `Launch-JMS-SteamDeck.sh`。這個啟動器會自動啟用 `--handheld`。第一次開啟 JMS 時輸入自己的 Jellyfin 伺服器網址並登入。

## 手把與更新

在 Steam Input 將方向鍵或左搖桿的四個方向映射成鍵盤方向鍵，**A** 映射成 **Enter**，**B** 映射成 **Escape**。將 **L1／R1** 映射成 **Page Up／Page Down**，就能在首頁切換主打影片。從第一排影片往上按，焦點會回到主打區。[手把操作說明](CONTROLLER.md)

這個測試包已在隔離的 Linux 環境啟動到登入前的伺服器畫面。實體 Steam Deck、Steam Input、GPU、音效與 HDR 播放仍待驗證。啟動器會為測試設定建立獨立資料夾，桌面的工作階段與系統鑰匙圈仍會共用。

日後請沿用同一個啟動器捷徑。新版若無法啟動，啟動器會自動還原原版本及設定和資料快照。若需要含 mpv 的 Flatpak，可參考 [JMS Linux](https://github.com/jim608/JMS-Linux)。

## 原始碼與文件

0.12.1-jms.81+92 的 **Assets** 同時提供 `JMS-Application-Source-d51eef29fa46.zip` 和 `JMS-SteamDeck-0.12.1-jms.81-native-sources.tar.gz`。JMS 獨立維護掌機介面與發行頻道。共用 App 基於 [Fladder](https://github.com/DonutWare/Fladder)，以 [GPLv3](LICENSE) 發布。[此版 App 原始碼](https://github.com/jim608/JMS-Android/tree/d51eef29fa4640217ebaf721c8c1b37d6cc70027)

[安裝](INSTALL.md) · [更新與回復舊版](UPDATE.md) · [測試範圍](STATUS.md)
