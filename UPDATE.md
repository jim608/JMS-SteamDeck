# 更新方式與渠道

本庫目前沒有公開 Deck 二進位或自動更新 feed，不能在 App 中宣稱已有 Deck 自動更新。

後續發行須明確綁定平台、架構、版本、App source commit、Build ID 與 SHA256，並附完整對應來源及原生材料／授權。此文件庫的 GitHub 自動產生 Source code 封存只包含文件，不能代替 App 完整對應來源。

可攜式候選的手動更新、設定保留與回退流程仍待驗證；在發布說明明列之前，不提供自動覆蓋或資料遷移命令。

[JMS-Linux](https://github.com/jim608/JMS-Linux) 的 Arch／pacman 更新渠道與未來 Deck 渠道分開。不得把其 feed 改名當作 Deck feed，也不能用 Android／Windows 套件作為 Deck 更新備援。測試版與穩定版的切換須有明確版本說明，不默默切換渠道。
