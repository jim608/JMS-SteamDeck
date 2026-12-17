# 安裝 Steam Deck 測試版

1. 從 [JMS Steam Deck 預發行版](https://github.com/jim608/JMS-SteamDeck/releases/tag/v0.12.1-jms.79-deck-test) 下載 `JMS-SteamDeck-TEST-*.tar.gz`，比對發行說明所列的 SHA-256。
2. 在 SteamOS 桌面模式解壓到新的可寫入資料夾，保留所有子目錄。在該目錄執行 `sha256sum -c SHA256SUMS.txt` 可逐檔核對。
3. 依照 `README-STEAMDECK-TEST.md` 確認系統有 GTK 3、libsecret、mpv 等依賴。在 Steam 新增非 Steam 遊戲，選擇 `Launch-JMS-SteamDeck.sh`，再設定[按鍵映射](CONTROLLER.md)。

請保留 SteamOS 的唯讀保護。這個 Linux x64 可攜包需要系統多媒體函式庫。需要連同多媒體依賴一起安裝時，請參考 [JMS Linux Flatpak](https://github.com/jim608/JMS-Linux)。

- 掌機模式預設使用相容繪圖路徑，修正部分寬銀幕影片尺寸異常及切換影片後的畫面問題。實體 Steam Deck 的閃爍、播放和硬體解碼仍待驗證。
- 可攜包仍需系統提供 `libmpv.so.2` 等函式庫。若啟動時缺少函式庫，新版啟動器會嘗試列出檔名。請保留原本能運作的版本，避免自行複製其他系統的 .so 檔案。
- 從舊版升級到這版需手動解壓到新資料夾。完全關閉 JMS 後，可在首次啟動前從舊版的 `.jms-steamdeck-test` 複製 `config` 和 `data` 到新資料夾的相同位置。
- 使用 Python 3.10 以上和隨附的啟動器，日後可在「設定 → 關於」確認更新、重啟及回復上一版。自動下載預設關閉，開啟後只會在前景閒置且透過 Wi-Fi 或有線網路時預先下載。
