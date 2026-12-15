# Steam Deck TEST 0.12.1-jms.71+82

| 項目 | 驗證範圍 |
| --- | --- |
| 下載 | [Linux x64 可攜式預發行版](https://github.com/jim608/JMS-SteamDeck/releases/tag/v0.12.1-jms.71-deck-test)，手動更新 |
| App 來源 | [共用程式 f9bfcdb5aeb2](https://github.com/jim608/JMS-Android/tree/f9bfcdb5aeb2747babc27f6383b57e3b54722443) |
| 啟動測試 | 在無網路、無預設 ALSA 混音器的隔離 Linux 環境解壓實際執行包，以掌機模式開啟到伺服器選擇頁 |
| 操作測試 | 以 Flutter 模擬方向鍵、搜尋建議捲動及大字排版，另在隔離 Linux 環境傳送鍵盤按鍵 |
| 套件 | 核對可執行檔與函式庫的相依性、封存檔內的 SHA-256 和啟動器的執行權限 |
| 裝置待測 | Steam Deck、SteamOS、實體手把、Steam Input、登入後播放與字幕、音效、GPU、HDR、休眠恢復 |

同一發行頁附上完整的 App 來源 ZIP 及原生依賴來源。GitHub 依標籤自動產生的原始碼封存僅含本文件庫的內容。
