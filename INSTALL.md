# 點心粵語點字輸入法 - 安裝與移除指南

歡迎使用「點心粵語點字輸入法」！以下整理 **Windows 版（v1.3.3）** 與 **macOS 版（v1.2.1）** 的安裝步驟與解除安裝說明。

---

## Windows 版安裝步驟（v1.3.3）

適用於 Windows 10 或以上版本（64 位元），支援離線安裝（約需 50 MB 磁碟空間）。

### 1. 下載並執行安裝程式

- 前往 [Windows v1.3.3 發行頁](https://github.com/dimsumgroup/dimsum-braille-ime/releases/tag/v1.3.3) 或直接下載 [`Dimsum_Setup_v1.3.3.exe`](https://github.com/dimsumgroup/dimsum-braille-ime/releases/download/v1.3.3/Dimsum_Setup_v1.3.3.exe)。
- 按 `Enter` 鍵執行安裝程式；如 Windows 彈出「使用者帳戶控制（UAC）」提示，請選擇 **「是」** 授權安裝。
- 可在安裝選項決定是否建立「Dimsum Manager - 點心粵語點字輸入法管理器」桌面捷徑。

### 2. 從舊版升級

- 若電腦已有舊版點心輸入法，安裝程式會提示升級並自動保留您原本的 Rime 學習記錄與自訂詞庫。

### 3. 安裝點心 NVDA 附加組件（如適用）

- 如果安裝時偵測到 **NVDA** 正在執行，而點心附加組件尚未安裝或版本較舊，安裝程式會邀請您安裝或更新。
- 選擇 **「是」** 並按「完成」後，依 NVDA 畫面指示確認安裝並重新啟動 NVDA 即可。
- 若使用 **JAWS**、**Windows 朗讀程式（Narrator）** 或 **Windows 內置語音合成器**，或安裝時未執行 NVDA，日後皆可隨時開啟 **Dimsum Manager** 在「輸入設定」或「修復與支援」調整報讀方式及安裝附加組件。

### 4. 完成安裝並開始打字

- 安裝完成後，按 **`Windows 鍵 + 空白鍵`**，在「繁體中文（香港）」下選擇「**點心粵語點字輸入法**」。
- 若要檢查字庫更新、調整報讀設定或閱讀內附使用說明，可在完成頁勾選「開啟 Dimsum Manager」，或於事後啟動管理器操作。
- 若仍保留舊「點寫易」的 `cb.dic` 檔案，可開啟 Dimsum Manager →「輸入設定」→ 按「**匯入舊點寫易自訂詞庫**」。

詳細 Windows 功能與快捷鍵說明，請參閱 [windows/安裝及使用說明_Win.txt](windows/安裝及使用說明_Win.txt)。

---

## macOS 版安裝步驟（v1.2.1）

適用於 macOS 13 或更新版本，可搭配 **旁白（VoiceOver）** 或 **TurnOver**。

1. 從 [GitHub Releases](https://github.com/dimsumgroup/dimsum-braille-ime/releases) 下載 [`Dimsum_mac_v1.2.1.dmg`](https://github.com/dimsumgroup/dimsum-braille-ime/releases/download/v1.2.1/Dimsum_mac_v1.2.1.dmg)。
2. 打開 DMG 檔，將 `DimsumManager` 拖移到「應用程式」資料夾。
3. 開啟 `DimsumManager`，依指示安裝 Squirrel 輸入法框架與點心方案，並啟動「點心報讀助手」，即可在輸入時聽取候選。
4. 旁白（VoiceOver）及 TurnOver 的查配詞設定方法，請參閱 DMG 內附或倉庫內的 [mac/安裝及使用說明.txt](mac/安裝及使用說明.txt)。

---

## 關於解除安裝（Windows 版）

如果您日後需要移除 Windows 版點心粵語點字輸入法：

1. 打開 Windows「設定」→「應用程式」→「已安裝的應用程式」（或控制台的「解除安裝程式」）。
2. 在清單中找到 **「點心粵語點字輸入法」**，點擊「解除安裝」（亦可透過 Dimsum Manager 的移除功能進行）。
3. 解除安裝會移除點心輸入法、內附精簡引擎及點心 NVDA 附加組件，同時**保留**您的 Rime 個人學習記錄與自訂詞庫（提醒：請避免使用早期 1.1.x 舊版解除安裝程式，該舊版會刪除 Rime 用家資料）。

---

**發行團隊**：Dimsum Group｜官方網站：[https://www.dimsumbrl.work](https://www.dimsumbrl.work)
