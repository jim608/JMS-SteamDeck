# 狀態與發布條件

狀態日期：2026-10-24。

| 項目 | 目前狀態 |
| --- | --- |
| App 來源 | 共用 [JMS-Android／jms](https://github.com/jim608/JMS-Android/tree/jms)，本庫不維護 App fork |
| 公開 Deck 二進位／更新 feed | 尚無 |
| 本機 v3 測試候選 | `.45`、build 47，來源指紋前綴 `56b85e487e57`；不是已發布 commit 或正式版識別 |
| 本機驗證 | 來源前後 SHA、套件 CRC／成員 SHA、ELF loader 檢查與隔離空白啟動已有紀錄 |
| 原生材料／授權閉包 | `nativeLicenseClosureVerified=false`，發布阻擋尚未解除 |
| SteamOS／Deck／控制器實機 | 未驗證 |

公開二進位前，至少須完成：可核對的 App source commit 與完整對應來源、原生材料及授權閉包、實際目標平台依賴與啟動驗證、版本及校驗檔一致性，以及清楚的安裝／更新／回退說明。裝置播放、手把、字幕、休眠恢復等未驗項目須逐項列出，不能用隔離 Linux 啟動代替實體 Deck 驗收。

此文件集僅準備發行說明；不表示已上傳候選、建立 Release、提供 feed，或完成任何安裝。後續狀態以本庫正式發布說明及其對應校驗檔為準。
