# 安裝與平台範圍

目前沒有本庫公開的 Deck 安裝包，因此暫不提供安裝命令。已產生的本機測試候選仍受 [發布條件](STATUS.md) 限制。

SteamOS／Linux 與在 Steam Deck 上使用 Android 環境是不同目標。Linux x86-64 封裝不能當成 Android APK；Android 版本請參考 [JMS-Android](https://github.com/jim608/JMS-Android) 的對應說明，不推定任何特定 Android 環境已相容。

未來有公開 Deck 候選時，請先確認版本明列 SteamOS／Linux x86-64、所需依賴及驗證範圍，再核對同版 SHA256。完整解壓到使用者可寫入的獨立資料夾，保留啟動器、資料與授權結構；勿混用不同平台或版本的檔案。這是後續交付要求，不表示目前已有可下載成品。

保留 SteamOS 的唯讀保護與既有系統安全設定。此文件不要求停用唯讀模式、修改系統分區或以系統管理權限執行 App。

[JMS-Linux `.44`](https://github.com/jim608/JMS-Linux/releases/tag/v0.11.1-jms.44) 是既有 Arch／EndeavourOS 渠道的參考；不要把它的 pacman 安裝流程直接套用到 SteamOS。
