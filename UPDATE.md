# 手動更新與回復舊版

關閉 JMS，將[新版](https://github.com/jim608/JMS-SteamDeck/releases)解壓到新的資料夾，依照[安裝說明](INSTALL.md)核對檔案，再將 Steam 的捷徑指向新資料夾的 `Launch-JMS-SteamDeck.sh`。請保留原資料夾。若需要回復，關閉新版並把捷徑改回原本的啟動器。

每個版本會在解壓目錄建立自己的 `.jms-steamdeck-test` 設定資料夾。新資料夾可能需要重新登入。桌面工作階段與系統鑰匙圈仍會共用。此可攜包採用手動更新，沒有專用的自動更新來源。

重看進度隨本機設定保存，換用全新的測試目錄時不會從 Jellyfin 自動轉移。更新前請保留舊目錄。
