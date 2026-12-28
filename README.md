# Claude 桌面版喺背景檢查你部電腦啲咩？
### What Does Claude Desktop Scan on Your Computer? (Non-Technical Guide)

> **快速切換語言 / Jump to:** [繁體中文導讀](#繁體中文導讀) · [互動式視覺圖解](#-互動式視覺圖解中文--english) · [四大偵測維度](#四大偵測維度用生活比喻睇明) · [English Guide](#english-guide-for-non-technical-readers) · [原始技術報告 (LiteLoaderCC)](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.md)

> [!IMPORTANT]
> **一句話睇明呢份筆記做咩：**
> 開源社群報告 [`LiteLoaderCC/claude-risk-control-report`](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.md) 揭露，Windows 版 Claude 桌面程式內藏一個加密風控模組（`umber-finch`），登入後一旦由伺服器解鎖，就會掃描你部電腦嘅**本機 Port、憑證、記憶體 DLL、硬件晶片公鑰同系統用戶路徑**。本頁用**零程式基礎都睇得明嘅白話同互動圖解**，幫普通用家了解發生咗咩事、有咩影響，以及邊啲講法**唔需要過度恐慌**。

---

## 🎯 互動式視覺圖解（中文 / English）

> [!NOTE]
> **點樣實際互動操作？（免下載、免寫程式）**
> - **🌐 線上直接互動（推薦給非技術朋友）**：直接點擊打開 **[雙語互動總覽頁](https://mark1688288.github.io/CRCQuickNotes/)**，或者直接進入 **[繁體中文互動圖解](https://mark1688288.github.io/CRCQuickNotes/interactive_visual_im.zh-Hant.html)** ／ **[English Interactive Visual](https://mark1688288.github.io/CRCQuickNotes/interactive_visual_im.html)**。
> - **💻 本機離線開啟**：下載本倉庫後，用 Chrome / Safari / Edge 雙擊打開 [`docs/index.html`](docs/index.html) 即可瀏覽（基於 GitHub 安全限制，喺 GitHub 檔案瀏覽器直接點擊 `.html` 只會顯示原始碼，建議經上方線上連結觀看）。

| 版本 | 線上互動網頁（推薦） | 倉庫原始檔 | 涵蓋互動示範 |
| :--- | :--- | :--- | :--- |
| **雙語整合入口頁** | [一鍵開啟線上版 ↗](https://mark1688288.github.io/CRCQuickNotes/) | [`docs/index.html`](docs/index.html) | 內嵌中／英文 4 分頁互動圖解切換 ＋ 4 大維度白話總覽 |
| **繁體中文互動圖解** | [一鍵開啟中文版 ↗](https://mark1688288.github.io/CRCQuickNotes/interactive_visual_im.zh-Hant.html) | [`docs/interactive_visual_im.zh-Hant.html`](docs/interactive_visual_im.zh-Hant.html) | 1. TLS 根證書異常 · 2. 已載入 DLL 枚舉 · 3. 本機監聽 Port 掃描 · 4. 深層硬件與安全狀態 |
| **English Interactive Visual** | [Open Live English Visual ↗](https://mark1688288.github.io/CRCQuickNotes/interactive_visual_im.html) | [`docs/interactive_visual_im.html`](docs/interactive_visual_im.html) | 1. TLS Root Cert Check · 2. Loaded DLL Enumeration · 3. Local Port Scan · 4. Deep Hardware & Security |

### 互動畫面預覽（以「本機 7890 Port 誤貼 `clash` 標籤」為例）

<details open>
<summary><b>繁體中文版互動圖解預覽</b>（點擊圖片開啟線上互動網頁）</summary>
<br>
<a href="https://mark1688288.github.io/CRCQuickNotes/interactive_visual_im.zh-Hant.html?mode=port_scan&env=anomalous&node=2">
  <img src="docs/assets/preview-zh.png" alt="繁體中文版 umber-finch 系統探測機制互動圖解預覽" width="760">
</a>
</details>

<details>
<summary><b>English Interactive Visual Preview</b> (click image to open live interactive page)</summary>
<br>
<a href="https://mark1688288.github.io/CRCQuickNotes/interactive_visual_im.html?mode=port_scan&env=anomalous&node=2">
  <img src="docs/assets/preview-en.png" alt="English umber-finch Host Inspection Pipeline interactive visual preview" width="760">
</a>
</details>

> **涵蓋範圍**：以上兩個互動式 HTML 完整示範**頭 3 大偵測維度**對應嘅 **4 種具體探測流程**（`TLS 根證書異常`、`已載入 DLL 枚舉`、`本機監聽 Port 7890 掃描`、`深層硬件與安全狀態`）；至於**第 4 類（操作行為與用戶上下文）**，下面亦會用生活比喻完整說明與澄清。

---

## 繁體中文導讀

### 一分鐘睇明成件事嘅流程

```mermaid
flowchart LR
    A["1. 開啟 Windows 版<br/>Claude 桌面 App 並登入"] --> B["2. 伺服器發放金鑰<br/>解鎖隱藏模組 umber-finch"]
    B --> C["3. 掃描本機 4 大類資訊<br/>網絡 · 憑證/DLL · 硬件 · 用戶路徑"]
    C --> D["4. 打包成 8,291 bytes 報告<br/>回傳伺服器作風控／標籤判定"]
```

---

### 四大偵測維度：用生活比喻睇明

#### 1. 本機 Port 與代理特徵 ——「只睇門牌號碼，唔理裡面住邊個」
- **發生咩事**：程式呼叫 Windows 底層介面（`GetExtendedTcpTable`），掃描你部電腦所有打開緊嘅本機 TCP Port，規則包含 `^7890$`，同時檢查系統代理設定、`hosts` 檔案有冇改過，以及網卡 IP 表。
- **白話比喻**：好似保安巡樓，見到 **7890 號房** 門開咗，**完全唔問入面住邊個**，直接喺報告蓋印話你用緊「Clash 代理」。
- **點解值得留意**：報告實測用**另一款唔同嘅軟件**佔用 7890 Port，結果依然直接被貼上 `clash` 標籤——純靠 Port 號估、唔睇進程名，普通用家好容易無辜被誤判。

#### 2. TLS 與環境反逆向 ——「檢查信封封蠟印章 ＋ 點算房入面每個人」
- **發生咩事**：檢查系統受信任嘅 TLS 根證書有冇多出非官方證書（異常計數）；同時喺記憶體入面拉出進程已載入嘅**完整 DLL 模組清單**，再同黑名單特徵（`Frida`、`MinHook`、`Detours`、`Sandboxie`、`Proxifier`、`faketime`）以及虛擬機／雲主機特徵比對。
- **白話比喻**：
  - **TLS 根證書異常**：檢查你部電腦嘅「官方郵局印章簿」，如果多咗公司 IT 裝嘅安全代理印章，或者開發者裝嘅抓包工具自簽證書，就算當下無開抓包都會被記低。
  - **DLL 清單**：直接點算個程式記憶體裡面載入咗咩外部元件，用嚟捉有冇掛鉤（Hook）、逆向分析或者強制代理注入。
- **點解值得留意**：離線實測確認佢真係從記憶體拉出咗完整嘅 DLL 清單；對有裝過公司 HTTPS 安全憑證或網絡除錯工具嘅用家嚟講，好容易觸發異常計數。

#### 3. 深層硬件與安全狀態 ——「幾乎洗唔白嘅硬件身份證（DNA）」
- **發生咩事**：讀取主板安全晶片嘅 **TPM 背書公鑰與存儲根公鑰**、Windows `MachineGuid`、Secure Boot、Windows Defender 實時／竄改防護狀態、BitLocker 磁碟加密狀態、Windows 啟用／KMS 狀態，以及有冇開「開發者模式」。
- **白話比喻**：唔止認你件衫（軟件安裝檔），而係直接記低你部電腦塊**主板晶片公鑰**同系統唯一編號，仲順手睇埋你屋企裝咗咩門鎖同防盜系統。
- **點解值得留意**：結合硬件公鑰同系統 GUID，形成幾乎無法輕易重置或洗白嘅持久裝置指紋——就算你刪除重裝 App，部電腦依然會被精準識別為同一部機。

#### 4. 操作行為與用戶上下文 ——「冇偷睇你打咩字，但攞咗你嘅名片同住址」
- **發生咩事**：外層統計主視窗 5 秒內鍵盤同滑鼠觸發咗幾多次；內層讀取系統環境變數、Windows 用戶名、用戶個人資料夾路徑（例如 `C:\Users\你的名字`）、進程命令行同啟動參數。
- **白話比喻**：佢只係數你 5 秒內郁咗幾多次手，證明你係真人而唔係機械人，**並冇偷拍你打緊咩內容**；但同時又抄低咗你部電腦嘅登入名、資料夾路徑同系統設定清單。
- **點解值得留意**：
  - **公平澄清**：原始報告特別強調，鍵鼠統計確實**只數次數，唔會讀取輸入字元或游標座標**。
  - **私隱風險**：內層讀取嘅環境變數同用戶目錄路徑，好多時包含真實姓名、公司名稱或本機開發路徑，足以將裝置同真實身份高度綁定。

---

### 📋 四大維度實證總表（快速核對）

| 偵測維度 | 報告實證嘅具體採集內容 | 點解值得留意 | 互動圖解覆蓋 |
| :--- | :--- | :--- | :---: |
| **本機 Port 與代理特徵** | 呼叫 Windows `GetExtendedTcpTable` 掃描監聽中嘅 TCP Port，規則包含 `^7890$`；另查系統代理、`hosts` 改寫、網卡 IP 表 | 實測機用其他軟件佔用 7890 Port，報告直接貼上 `clash` 標籤（純靠 Port 號估，唔睇進程名） | ✅ Tab 3 |
| **TLS 與環境反逆向** | TLS 根證書異常計數、已載入 DLL 模組列表、`Frida` / `MinHook` / `Detours` / `Sandboxie` / `Proxifier` / `faketime` 特徵表、VM 與雲主機特徵 | 離線實測記憶體拉出完整 DLL 清單；裝過自簽根證書（HTTPS MITM 抓包／代理工具）會被紀錄 | ✅ Tab 1 & 2 |
| **深層硬件與安全狀態** | TPM 背書公鑰與存儲根公鑰、`MachineGuid`、Secure Boot、Defender 實時／竄改防護狀態、BitLocker、Windows 啟用／KMS、開發者模式 | 結合硬件公鑰同系統 GUID，幾乎係無法輕易洗白嘅持久裝置指紋 | ✅ Tab 4 |
| **操作行為與用戶上下文** | 外層統計主視窗 5 秒內鍵鼠事件次數；內層讀取環境變數、用戶名、用戶目錄路徑、進程命令行同啟動參數 | 報告澄清鍵鼠統計只數次數、唔讀字元或座標；但環境變數同用戶路徑已足以將裝置同真實身份高度綁定 | 詳見上方解說 |

---

### ⚖️ 理性解讀：報告講咗咩，又**冇**講咩？

> [!TIP]
> 討論私隱與安全議題最緊要對事唔誇大。以下係閱讀呢份報告時需要分清楚嘅邊界：
> - **目的偏向反濫用風控**：呢個模組設計上似係針對批量註冊、帳號轉售、自動化濫用嘅風控系統，**並唔等同於**偷取你嘅密碼或聊天紀錄。
> - **鍵鼠統計唔係側錄木馬**：報告已實證澄清，5 秒鍵鼠統計只計次數，**唔會**紀錄你打過咩字、亦唔會紀錄滑鼠點過邊個座標。
> - **真正值得關注嘅三大問題**：
>   1. **透明度**：模組以加密形式隱藏喺安裝檔內，一般用家根本唔知電腦被掃描得咁深入。
>   2. **誤傷風險**：單靠 `7890` Port 就貼 `clash` 標籤，或因公司代理自簽證書而被記 TLS 異常，正常用家都有機會被連累。
>   3. **持久指紋與私隱邊界**：TPM 硬件公鑰 ＋ `MachineGuid` ＋ 本機用戶名與環境變數，採集深度遠超一般桌面應用程式嘅預期。

### 🛡️ 普通用家可以點做？
1. **想減少本機資料暴露 → 用瀏覽器網頁版**：直接喺 Chrome / Safari / Firefox 開網頁版 Claude。瀏覽器自帶沙盒隔離，網頁無法掃描你本機嘅 TCP Port、DLL 清單或 TPM 晶片公鑰。
2. **有需要用 Windows 桌面版 → 留意本機環境**：避免令其他無關軟件佔用 `7890` 呢類常見代理預設 Port，亦要知悉公司電腦安裝嘅 HTTPS 檢查憑證或代理工具可能會被計入風控訊號。
3. **想核實第一手技術細節**：請直接查閱原作者公開嘅分析同證據：[LiteLoaderCC/claude-risk-control-report](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.md)。

---

## English Guide for Non-Technical Readers

### 1-Minute Plain-English Summary

An open-source security analysis ([`LiteLoaderCC/claude-risk-control-report`](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.md)) revealed that Windows builds of the **Claude Desktop** app ship with an encrypted anti-abuse module (`umber-finch`). When you log in, the server can send a decryption key that unlocks a hidden inspection routine on your PC.

It is **not** proven to be a password stealer or keylogger—it appears designed as an anti-fraud system to catch account farms and resellers. However, the depth of what it scans on your personal computer—and how it labels normal tools—is worth understanding even if you have zero technical background.

**Explore interactively (no coding or download required):**
- 🌐 **Bilingual Hub (English view):** [https://mark1688288.github.io/CRCQuickNotes/?lang=en](https://mark1688288.github.io/CRCQuickNotes/?lang=en) *(source: [`docs/index.html`](docs/index.html))*
- 🇬🇧 **English Interactive Pipeline Diagram:** [https://mark1688288.github.io/CRCQuickNotes/interactive_visual_im.html](https://mark1688288.github.io/CRCQuickNotes/interactive_visual_im.html) *(source: [`docs/interactive_visual_im.html`](docs/interactive_visual_im.html))*
- 🇭🇰 **Traditional Chinese Interactive Diagram:** [https://mark1688288.github.io/CRCQuickNotes/interactive_visual_im.zh-Hant.html](https://mark1688288.github.io/CRCQuickNotes/interactive_visual_im.zh-Hant.html) *(source: [`docs/interactive_visual_im.zh-Hant.html`](docs/interactive_visual_im.zh-Hant.html))*

---

### The 4 Categories It Inspects (In Plain English)

| Inspection Area | What the Report Observed | Everyday Analogy & Why It Matters | Interactive Demo |
| :--- | :--- | :--- | :---: |
| **1. Local Ports & Proxy Signals** | Calls Windows `GetExtendedTcpTable` to list open listening TCP ports (including rule `^7890$`), plus system proxy settings, `hosts` file edits, and network adapter IPs. | **Judging a room solely by its door number.** In testing, a completely different app listening on port `7890` was still tagged as `clash`—the rule guesses by port number without checking the actual program name. | ✅ Tab 3 |
| **2. TLS & Anti-Tamper Checks** | Counts non-standard TLS root certificates, enumerates all loaded DLL modules in process memory, and checks signatures for `Frida`, `MinHook`, `Detours`, `Sandboxie`, `Proxifier`, `faketime`, VMs, and cloud hosts. | **Inspecting wax seals & taking roll call inside the office.** Installing a corporate HTTPS inspection proxy or debugging root certificate bumps the TLS anomaly count, and the scanner reads every DLL loaded in the running process. | ✅ Tabs 1 & 2 |
| **3. Deep Hardware & Security State** | Reads TPM Endorsement & Storage Root public keys, `MachineGuid`, Secure Boot, Windows Defender real-time/tamper protection, BitLocker, Windows activation/KMS, and Developer Mode. | **An almost permanent "hardware DNA" ID.** Combining motherboard TPM cryptographic keys with system GUIDs creates a persistent device fingerprint that reinstalling the app cannot easily reset. | ✅ Tab 4 |
| **4. Input Activity & User Context** | Outer layer counts keyboard/mouse events within a 5-second window; inner layer reads environment variables, OS username, home folder path, process command line, and launch arguments. | **No keylogging—yet strong real-identity binding.** The report explicitly clarifies that input checks *only count events* (never typed characters or mouse coordinates). Still, environment variables and your OS home path (`C:\Users\YourName`) closely link the PC to your real identity. | Covered here |

### What Should Everyday Users Keep in Mind?
- **Stay balanced:** Keyboard/mouse checks only count clicks/keystrokes in 5 seconds (not what you type). This is an aggressive risk-control / anti-abuse scanner, not evidence of chat/password theft.
- **Why people care:** Lack of user-facing transparency, false positives (e.g., any app on port `7890` getting labeled `clash`, or corporate root CAs triggering TLS anomalies), and deep hardware fingerprinting.
- **Simple alternative:** If you prefer stricter isolation, use **Claude in your web browser (`claude.ai`)**—browser sandboxing prevents websites from scanning your local TCP ports, loaded DLLs, or TPM hardware keys.

---

## 📁 檔案結構 / Repository Structure

```text
.
├── LICENSE                                   # AGPL-3.0 + LiteLoaderCC No-Claude Addendum v1.0（完整原文）
├── NOTICE                                    # 上游來源標示、修改日期與合規聲明（AGPL-3.0 §5 & §13）
├── README.md                                 # 本白話導讀文件（中／英雙語）
└── docs/                                     # 可直接作為 GitHub Pages 發佈來源 (/docs)
    ├── LICENSE.txt                           # 供 GitHub Pages 線上存取嘅完整授權條款副本
    ├── NOTICE.txt                            # 供 GitHub Pages 線上存取嘅來源與修改聲明副本
    ├── index.html                            # 雙語互動入口頁（自動嵌入下方互動圖解）
    ├── interactive_visual_im.zh-Hant.html    # 繁體中文互動式視覺圖解
    ├── interactive_visual_im.html            # English Interactive Visual Pipeline
    └── assets/
        ├── preview-zh.png                    # 中文版互動圖解靜態預覽圖（供 README 顯示）
        └── preview-en.png                    # English interactive visual preview (for README)
```

---

## 📜 授權條款與合規聲明 / License & Attribution

本倉庫整理及衍生自 [`LiteLoaderCC/claude-risk-control-report`](https://github.com/LiteLoaderCC/claude-risk-control-report)。為完整遵守上游授權條款（包括第 4 條「Preservation」保留義務、AGPL-3.0 第 5 條修改與同權發佈義務，以及第 13 條網絡互動提供原始碼義務），本倉庫整體採用同一授權：

- **授權條款 / License**：**GNU Affero General Public License v3.0 (AGPL-3.0)** 附加 **LiteLoaderCC No-Claude Addendum (Version 1.0)** — 完整原文見 [`LICENSE`](LICENSE)（GitHub Pages 副本見 [`docs/LICENSE.txt`](docs/LICENSE.txt)）。
- **上游來源 / Upstream Source**：[`LiteLoaderCC/claude-risk-control-report`](https://github.com/LiteLoaderCC/claude-risk-control-report)（原始逆向分析與實證數據版權歸原專案貢獻者所有）。
- **對應原始碼 / Corresponding Source (AGPL-3.0 §13)**：[https://github.com/mark1688288/CRCQuickNotes](https://github.com/mark1688288/CRCQuickNotes)
- **修改與衍生聲明 / Notice of Modifications (AGPL-3.0 §5(a))**：本專案於 **2026-12-28** 基於上游報告內容撰寫雙語非技術白話導讀、4 階段互動式視覺圖解網頁及雙語入口頁，詳細記錄見 [`NOTICE`](NOTICE)。
- **重要條款摘要（白話）**：
  - ✅ 一般個人、社群與非受限機構可以自由閱讀、分享、修改與再發佈，但**必須保留完整 [`LICENSE`](LICENSE)（含 No-Claude Addendum 及 AGPL-3.0 全文）**、標明修改記錄，並喺託管網頁版時提供對應原始碼。
  - ⛔ 根據上游 **No-Claude Addendum (v1.0)**，本專案及其衍生作品**不授權** Anthropic PBC 及其關聯方、代表或任何與 Claude 產品／服務／模型訓練及營運相關之用途。
  - ⚠️ 本專案依 AGPL-3.0 第 15–16 條以「現狀（AS IS）」提供，不附帶任何明示或默示擔保。

*資料來源與致謝 / Source & Credits: [LiteLoaderCC/claude-risk-control-report](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.md)*
