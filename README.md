# 點心粵語點字輸入法（Dimsum Braille IME）

> 點字書寫我心｜香港視障人士專用的免費開源粵語輸入工具

🌐 **官方網站**：[https://www.dimsumbrl.work](https://www.dimsumbrl.work)（完整功能介紹、安裝指南與常見問題）

---

## 什麼是點心粵語點字輸入法？

點心粵語點字輸入法（Dimsum Braille IME）是一款專為香港視障人士設計的粵語點字輸入工具，提供 **Windows 版和 Mac 版**，兩個版本都可在打字時聽取候選並查詢香港粵語配詞：

- **Windows 版**支援 NVDA、JAWS、Windows 朗讀程式（Narrator）及 Windows 內置語音合成器。
- **Mac 版**可搭配 macOS 旁白（VoiceOver）或 TurnOver，透過點心報讀助手聽取候選與查配詞。

本輸入法採用 Rime（中州韻）引擎，保留港澳用家熟悉的「點寫易」候選次序並系統性清除錯別字與補充香港用字，適合日常打字、學習及工作。

---

## 快速開始

### Windows 版（v1.3.3）

1. [下載 Windows 版 v1.3.3 安裝程式](https://github.com/dimsumgroup/dimsum-braille-ime/releases/download/v1.3.3/Dimsum_Setup_v1.3.3.exe)（[發行頁](https://github.com/dimsumgroup/dimsum-braille-ime/releases/tag/v1.3.3)）。
2. 執行安裝程式並依畫面指示完成安裝。如果 NVDA 正在執行，而點心附加組件尚未安裝或版本較舊，安裝程式會邀請安裝或更新。
3. 安裝完成後，按 **Windows 鍵 + 空白鍵**，在「繁體中文（香港）」下選擇「點心粵語點字輸入法」。

如果仍保留舊點寫易的 `cb.dic`，請開啟點心管理器，在「輸入設定」按「匯入舊點寫易自訂詞庫」，選擇該檔案。

### macOS 版（v1.2.1）

適用於 macOS 13 或更新版本：

1. [下載 Mac 版 v1.2.1 磁碟映像（DMG）](https://github.com/dimsumgroup/dimsum-braille-ime/releases/download/v1.2.1/Dimsum_mac_v1.2.1.dmg)（[所有發行版本](https://github.com/dimsumgroup/dimsum-braille-ime/releases)）。
2. 打開 DMG，把 `DimsumManager` 拖到「應用程式」。
3. 打開 `DimsumManager`，依指示安裝 Squirrel 與點心方案，並啟動點心報讀助手，即可聽取候選。

詳見：[Mac 版安裝及使用說明](mac/安裝及使用說明.txt) · [Mac 版原始碼及編譯方法](mac/BUILD.md) · [完整雙平台安裝說明](INSTALL.md)

---

## 更新日誌

### Windows 版 — v1.3.3（2026-11-28）

- 候選報讀新增 JAWS、Windows 朗讀程式（Narrator）及 Windows 內置語音合成器。管理器預設自動偵測讀屏，也可手動指定報讀方式。選用語音合成器時可挑選已安裝的聲線。
- JAWS 和 Windows 朗讀程式使用者可先複製要查的報讀，再按點心查配詞快捷鍵。沒有開啟讀屏時，也可複製想查的文字，用 Windows 內置語音合成器讀配詞，並為配詞解釋獨立選擇聲線。
- 安裝程式和管理器只在偵測到 NVDA 正在執行，而附加組件尚未安裝或需要更新時提示。也可在「修復與支援」手動開啟內附的 NVDA 附加組件安裝檔。

### Mac 版 — v1.2.1（2026-11-24）

- 感謝熱心網友李俊彥製作並分享原始碼。經過測試、修改及加入新功能後，點心粵語點字輸入法 Mac 版正式面世。

---

## 核心特性與香港粵語配詞

- **標準粵語六點字並擊輸入**：左手 `F`（1 點）、`D`（2 點）、`S`（3 點）；右手 `J`（4 點）、`K`（5 點）、`L`（6 點），支援長句連打與三大輸入模式（`Control + \`` 快速切換標準模式、記憶模式、一陽指模式）。
- **候選報讀與香港粵語配詞解釋**：針對 NVDA、JAWS、Narrator 與 macOS VoiceOver / TurnOver 整理香港用家熟悉的配詞（例如讀出「日子」的「日」以辨認同音字），平日閱讀時亦可隨時按快捷鍵查字詞配詞。
- **活字庫與香港本地化**：保留舊「點寫易」肌肉記憶次序，大規模修正歷史錯別字與文字本地化，完整收錄「嘅、嘢、諗、啲、噉、𥄫、𨋢、擸、𡃁、埗、邨、駅」等香港口語與地名用字。
- **純文字設定、開源免費**：採用 MIT 授權，完全開源、永久免費，設定檔與字典均為純文字格式方便自訂。

📖 完整基本指法、切換方式、點寫易老用戶提示與字庫說明，請閱讀 **[使用指南（USAGE_GUIDE.md）](USAGE_GUIDE.md)**。

---

## 系統需求

| 項目 | Windows 版要求 | Mac 版要求 |
| --- | --- | --- |
| **作業系統** | Windows 10 或更新版本（64 位元） | macOS 13（Ventura）或更新版本 |
| **讀屏軟件** | NVDA、JAWS、Windows 朗讀程式（Narrator） | macOS 旁白（VoiceOver）、TurnOver |
| **輸入法引擎** | 內附精簡 Weasel（Rime）引擎 | Squirrel（由 DimsumManager 引導安裝） |
| **磁碟空間 / 連線** | 約 50 MB；可離線安裝（更新時需網路） | 依管理器步驟安裝；更新字庫時需網路 |

---

## 倉庫目錄與文件導覽

| 路徑 | 說明 |
| --- | --- |
| [INSTALL.md](INSTALL.md) | Windows 與 macOS 完整安裝及移除說明 |
| [USAGE_GUIDE.md](USAGE_GUIDE.md) | 六點字並擊指法、三大模式與點寫易老用戶使用指南 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 回報問題、功能建議與貢獻程式碼流程 |
| [windows/README.md](windows/README.md) | Windows 版管理器 1.3.3 技術說明與建置指南（另見 [Windows 用家說明](windows/安裝及使用說明_Win.txt)） |
| [mac/README.md](mac/README.md) | macOS 版說明（另見 [編譯與發行](mac/BUILD.md)、[Mac 用家說明](mac/安裝及使用說明.txt)） |
| [Dimsum dic and schema/](Dimsum%20dic%20and%20schema/) | Rime 粵語點字輸入方案與本地化詞庫 |
| [NVDA dic/](NVDA%20dic/) | 香港粵語配詞與讀屏字典檔 |

---

## 請團隊喝杯咖啡

成為點心團隊的後盾！我們是一群熱愛粵語的夥伴，您的每一份支持，都是我們強化輸入法體驗、擴展功能的關鍵基石。讓我們一起延續點字薪火相傳的使命，守護粵語點字的傳承，讓粵語點字在數碼時代繼續流傳。

[![請團隊喝杯咖啡](https://img.buymeacoffee.com/button-api/?text=請團隊喝杯咖啡&emoji=☕&slug=dimsumgroup&button_color=d97706&font_color=ffffff&font_family=Lato&outline_color=ffffff&coffee_color=FFDD00)](https://www.buymeacoffee.com/dimsumgroup)

---

## 貢獻與聯絡

點心粵語點字輸入法是開源專案，歡迎社群共同參與！

- **回報 Bug / 錯字漏字**：[提交 Issue](https://github.com/dimsumgroup/dimsum-braille-ime/issues/new?template=bug_report.md)
- **功能建議**：[提交 Feature Request](https://github.com/dimsumgroup/dimsum-braille-ime/issues/new?template=feature_request.md)
- **貢獻代碼**：Fork 本倉庫並提交 Pull Request，詳見 [CONTRIBUTING.md](CONTRIBUTING.md)
- **電子郵件**：[dimsumgroup@outlook.com](mailto:dimsumgroup@outlook.com)
- **授權條款**：[MIT License](LICENSE)

---

**由視障開發者用心開發**｜點字書寫我心｜開發團隊：Dimsum Group
