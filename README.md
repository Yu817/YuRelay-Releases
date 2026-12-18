# YuRelay Next

在同一個專案中切換 Codex 和 Antigravity，從 Windows 桌面管理本機與 SSH 對話。

**[下載最新版 · Windows x64](https://github.com/Yu817/YuRelay-Releases/releases/latest/download/YuRelay-Next-Setup-x64.exe)**　｜　[版本與 SHA-256](https://github.com/Yu817/YuRelay-Releases/releases)

## 安裝與更新

1. 下載 `YuRelay-Next-Setup-x64.exe`。目前安裝檔尚未簽章，可在下載目錄執行 `Get-FileHash .\YuRelay-Next-Setup-x64.exe -Algorithm SHA256`，與同一版的 `SHA256SUMS.txt` 比對。
2. 執行安裝檔，在工作電腦安裝並登入需要的助手 CLI。若使用 Windows 遠端主機，請先設定 Windows OpenSSH、Node.js 和相應的助手。
3. 在側欄加入本機專案，或選「加入 SSH 專案」並從本機 OpenSSH 設定選擇主機別名，輸入遠端 Windows 資料夾路徑。

從 v0.10.2 起，安裝版會在啟動時和每 6 小時匿名檢查更新。按「一鍵更新並重啟」才會下載安裝檔。無需 GitHub 帳號或 GitHub CLI。舊版本可關閉程式後手動安裝最新版。

## 資料與授權

此處提供 Windows 發行檔與發布流程。GitHub 自動產生的原始碼壓縮檔只包含此發行倉庫內容。請從每個版本的 Assets 下載 .exe。

對話儲存在操作端。跨助手接續會將近期對話傳給下一家服務。完整存取權允許執行命令和讀寫專案外的檔案，請僅在信任的主機和專案啟用。

