<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./SubZero-Main/images/siteicons/subzerowhite.png">
    <source media="(prefers-color-scheme: light)" srcset="./SubZero-Main/images/siteicons/subzero.png">
    <img alt="SubZero" src="./SubZero-Main/images/siteicons/subzero.png" width="215">
  </picture>

  <h3>看清你財富的全貌。</h3>

  <p><strong>SubZero</strong> 把隱形、被遺忘的每月訂閱，化成一張清晰的「大圖」，讓你看見自己正在漏走多少財富。</p>

  <p>
    <a href="./SubZero-Main/LICENSE"><img alt="授權：GPLv3" src="https://img.shields.io/badge/license-GPLv3-2563EB?style=flat-square"></a>
    <img alt="PHP" src="https://img.shields.io/badge/PHP-8.x-93C5FD?style=flat-square&logo=php&logoColor=white">
    <img alt="Docker" src="https://img.shields.io/badge/docker-flowthread%2Fsubzero-1D4ED8?style=flat-square&logo=docker&logoColor=white">
    <img alt="PWA" src="https://img.shields.io/badge/PWA-可安裝-2563EB?style=flat-square">
    <img alt="自架" src="https://img.shields.io/badge/資料-不出你自己的伺服器-1D4ED8?style=flat-square">
  </p>

  <p>
    <img alt="SMBP FinHack" src="https://img.shields.io/badge/SMBP%20FinHack-理財賽道-93C5FD?style=flat-square">
    <img alt="主題" src="https://img.shields.io/badge/主題-小錢大計-2563EB?style=flat-square">
    <a href="./README.md"><img alt="English" src="https://img.shields.io/badge/README-English-1D4ED8?style=flat-square"></a>
  </p>

  <sub><a href="./README.md">English version</a> · <a href="./SubZero-Main/docs/research/subscription-fatigue-2026.zh.md">完整研究報告</a> · <a href="./SubZero-Main/docs/research/subscription-fatigue-2026.md">English research</a></sub>
</div>

---

## 💸 問題所在：每個學生預算裡的 2.5 倍盲點

問一位學生每月花多少錢在訂閱上，他會說「大概 $86」。
把信用卡月結單逐項加起來，實際數字是 **$219**。

這個落差就是 **「感知落差」（perception gap）**。它不是粗心，而是現代金錢流動方式的結構性結果：

| 感覺上 | 實際上 |
| --- | --- |
| 「才 $4.99 而已。」 | **72%** 的消費者把所有訂閱設定為自動扣款，之後再沒有人重新批准過。 |
| 「這麼大一筆我會記得。」 | **74%** 說經常性收費很容易忘記；**59.9%** 目前正為超過 30 天沒用過的訂閱付錢。 |
| 「我大概知道自己花多少。」 | **89%** 低估了自己的訂閱支出；**63%** 到現在仍無法正確估算每月總額。 |
| 「真的有問題我就會取消。」 | 過去一年有 **52%** 的消費者取消過至少一個訂閱——通常是在「發現」之後。 |

```mermaid
flowchart LR
    A["🧾 11 個訂閱<br/>分散在 3 張卡"] --> B["🙈 憑記憶<br/>「大約 $86 / 月」"]
    A --> C["🔍 逐項對帳<br/>「$219 / 月」"]
    B --> D["😮 2.5 倍感知落差"]
    C --> D
    D --> E["💸 每月漏走 $133<br/>每年 $1,596"]
    E --> F["🌱 以 8% 重新投放<br/>複利滾成六位數"]
```

對學生而言，這個漏水口比任何人更痛：

- 🎓 **Z 世代每月浪費 $27（每年 $324）** 在沒用的訂閱上，比全美成人平均 $21 高出 28.6%。
- 📉 Z 世代在 2026 年 TIAA Institute–GFLEC 個人理財指數只得 **38%**，是所有世代中最低；全美整體亦跌至十年新低 47%。
- 📒 **79.9%** 大學生沒有詳細的財務紀錄（30.3% 完全沒有，49.6% 只有零碎紀錄）。
- 🚨 一次忘記取消的免費試用，平均造成 **$34.31** 意外收費；**37.8%** 受影響者因此要削減其他開支，**21.7%** 要向家人借錢。
- 🧊 **優惠懸崖**：學生價每年要重新驗證，一忘記就自動跳回全價——最典型的「殭屍訂閱」工廠。

> 小錢大計：重點不是 $27 很多，而是 **每月 $27、隱形地漏走，等於整個職涯的 $94,257**——而沒有任何一張月結單會把這個數字給你看。

---

## ❄️ SubZero 做什麼

SubZero 是一個自架的訂閱追蹤工具，它拒絕替你隱藏真相。每一筆收費都被逐項列出、計算、複利推算，最後以 **一張「大圖」** 呈現：每月、每年，以及真正關鍵的數十年。

| | 功能 | 對感知落差的意義 |
| --- | --- | --- |
| 🧾 | **訂閱總帳**：週期、分類、付款方式、貨幣、備註 | 逐項列出是唯一能收窄落差的方法，靠記憶永遠不行 |
| 🔍 | **標誌搜尋**：自動找出服務的 logo | 摩擦夠低，總帳才會真的被填滿 |
| 📅 | **續期日曆** | 把「總有一天」變成一個看得見的日期 |
| 🔔 | **扣款前提醒**：電郵、Telegram、Discord、Pushover、Gotify、ntfy、Webhook | 讓你在錢離開之前仍有機會取消 |
| 📊 | **統計與預算** | 看清楚漏水口集中在哪個分類、哪個月 |
| 🌍 | **多貨幣＋即時匯率**（Fixer API） | 即使各服務用不同貨幣計價，也能得出一個真實總額 |
| 🤖 | **AI 建議**：ChatGPT、Gemini、OpenRouter、本機 Ollama 或任何 OpenAI 相容 API | 把一張表變成今天就能做的三個具體動作 |
| 👥 | **家庭成員** | 共享方案，也是共享盲點 |
| 📱 | **可安裝 PWA**、手機優先、深色模式 | 在續期前那 30 秒就能打開看一眼 |
| 🔐 | **2FA、OIDC/OAuth、自架 SQLite** | 財務資料永遠不離開你自己控制的伺服器 |
| 🗓️ | **iCal 訂閱源** | 續期直接出現在你真正會看的日曆裡 |
| 🌐 | **多語言** | 理財素養不應該需要先懂英文 |

---

## 🧭 運作方式

```mermaid
flowchart TD
    S["➕ 新增訂閱<br/>標誌搜尋 · 週期 · 分類"] --> L["📅 續期日曆<br/>每筆收費都有日期"]
    L --> N["🔔 扣款前提醒<br/>電郵 · 聊天工具 · Webhook"]
    L --> P["📊 大圖<br/>月 · 年 · 十年"]
    P --> C["🔮 複利視角<br/>這筆漏水投資起來會變成什麼"]
    P --> I["🤖 AI 建議<br/>削減 · 降級 · 轉年費"]
    I --> R["♻️ 收回<br/>取消閒置，把錢重新配置"]
    R --> P
```

這個循環比任何一個畫面都重要：**看見漏水 → 在扣款前行動 → 看著收回的錢複利成長。**

---

## 🖼️ 介面預覽

<div align="center">

**訂閱列表 — 淺色與深色**

<img alt="訂閱列表，淺色" src="./SubZero-Main/screenshots/subzero-subscriptions-light.png" width="49%">
<img alt="訂閱列表，深色" src="./SubZero-Main/screenshots/subzero-subscriptions-dark.png" width="49%">

**大圖 — 儀表板與統計**

<img alt="儀表板，淺色" src="./SubZero-Main/screenshots/subzero-dashboard-light.png" width="49%">
<img alt="儀表板，深色" src="./SubZero-Main/screenshots/subzero-dashboard-dark.png" width="49%">

<img alt="統計" src="./SubZero-Main/screenshots/subzero-stats.png" width="49%">
<img alt="續期日曆" src="./SubZero-Main/screenshots/subzero-calendar.png" width="49%">

**新增訂閱**

<img alt="新增訂閱表單" src="./SubZero-Main/screenshots/subzero-form.png" width="70%">

**手機上 — 續期真正擊中你的地方**

<img alt="手機訂閱列表，淺色" src="./SubZero-Main/screenshots/subzero-subscriptions-mobile-light.png" width="24%">
<img alt="手機訂閱列表，深色" src="./SubZero-Main/screenshots/subzero-subscriptions-mobile-dark.png" width="24%">
<img alt="手機儀表板，淺色" src="./SubZero-Main/screenshots/subzero-dashboard-mobile-light.png" width="24%">
<img alt="手機儀表板，深色" src="./SubZero-Main/screenshots/subzero-dashboard-mobile-dark.png" width="24%">

</div>

---

## 🔮 複利視角：為什麼 $27 不只是 $27

「大圖」刻意不用月費做單位，而是把同一筆錢投射到真正重要的時間尺度上。

| 每月漏水 | 1 年 | 大學 4 年 | 以 6.5% 學貸息計 4 年 | 投資 10 年 @ 8% | 投資 40 年 @ 8% |
| --- | --- | --- | --- | --- | --- |
| $5 | $60 | $240 | $273 | $915 | **$17,455** |
| $10 | $120 | $480 | $546 | $1,829 | **$34,910** |
| $15 | $180 | $720 | $820 | $2,744 | **$52,365** |
| $21 *（全美平均浪費）* | $252 | $1,008 | $1,148 | $3,842 | **$73,311** |
| $27 *（Z 世代平均浪費）* | $324 | $1,296 | $1,476 | $4,940 | **$94,257** |
| $50 | $600 | $2,400 | $2,732 | $9,147 | **$174,550** |

把每月省下的金額重新投放，按月複利計算的未來值：

```
FV = P × ((1 + r/12)^(12t) − 1) / (r/12)
```

以上每一級，40 年的機會成本都是實際付出現金的 **5.5 倍**（7% 實質回報），或 **7.3 倍**（8% 名義回報）。

而且與「戒掉每天一杯咖啡」不同，取消殭屍訂閱的犧牲是 **零**——你本來就已經從它身上得到零效用。所以 SubZero 不是一個製造罪惡感的 App，而是一個 **零犧牲** 的財富回收工具。

---

## 🏗️ 系統架構

```mermaid
flowchart TB
    subgraph Client["用戶端"]
        PWA["可安裝 PWA<br/>手機優先 · 深色模式"]
    end

    subgraph Server["自架 PHP 8"]
        API["JSON 介面<br/>/api/*"]
        APP["頁面<br/>訂閱 · 統計 · 日曆 · 設定"]
        CRON["排程工作<br/>提醒 · 匯率同步 · AI 建議"]
        DB[("SQLite<br/>你的資料，你的硬碟")]
    end

    subgraph External["可選整合"]
        FX["Fixer API<br/>匯率"]
        LLM["LLM 供應商<br/>OpenAI · Gemini · OpenRouter · Ollama"]
        NOTIFY["電郵 · Telegram · Discord<br/>Pushover · Gotify · ntfy · Webhook"]
        LOGO["標誌搜尋"]
    end

    PWA --> APP --> API --> DB
    CRON --> DB
    CRON --> NOTIFY
    CRON --> LLM
    API --> FX
    API --> LOGO
    API --> NOTIFY
```

所有整合都是可選的。即使一個都不設定，SubZero 仍可完全依靠自己的 SQLite 檔案運作：沒有帳號、沒有遙測、沒有雲端。

---

## 🚀 快速開始

### 🐳 Docker（最快）

```bash
docker run -d --name subzero \
  -v /path/to/config/subzero/db:/var/www/html/db \
  -v /path/to/config/subzero/logos:/var/www/html/images/uploads/logos \
  -e TZ=Asia/Hong_Kong -p 8282:80 --restart unless-stopped \
  flowthread/subzero:latest
```

開啟 `http://localhost:8282`，建立第一個帳號即可。

### 🧩 Docker Compose

```yaml
services:
  subzero:
    container_name: subzero
    image: flowthread/subzero:latest
    ports:
      - "8282:80/tcp"
    environment:
      TZ: 'Asia/Hong_Kong'
    volumes:
      - './db:/var/www/html/db'
      - './logos:/var/www/html/images/uploads/logos'
    restart: unless-stopped
```

```bash
cd SubZero-Main
docker compose up -d
```

### 🛠️ 直接架設

1. 安裝 **PHP 8.x**，並啟用 `curl`、`gd`、`intl`、`mbstring`、`pdo_sqlite`、`sqlite3`。
2. 把 `SubZero-Main/` 內的檔案複製到網站根目錄（以下例子為 `/var/www/html`）。
3. 讓 `db/` 與 `images/uploads/logos/` 可被網頁伺服器寫入。
4. 加入排程工作：

```cron
*/2 * * * * php /var/www/html/endpoints/cronjobs/sendcancellationnotifications.php
*/2 * * * * php /var/www/html/endpoints/cronjobs/sendnotifications.php
*/2 * * * * php /var/www/html/endpoints/cronjobs/sendverificationemails.php
*/2 * * * * php /var/www/html/endpoints/cronjobs/sendresetpasswordemails.php
0 */6 * * * php /var/www/html/endpoints/cronjobs/checkforupdates.php
30 1 * * 1 php /var/www/html/endpoints/cronjobs/storetotalyearlycost.php
30 3 * * 1 php /var/www/html/endpoints/cronjobs/generaterecommendations.php weekly
0 4 1 * * php /var/www/html/endpoints/cronjobs/generaterecommendations.php monthly
```

> 🔒 **務必保護你的資料庫。** 專案附帶的 `.htaccess`（Apache）與 `nginx.conf`（NGINX）會封鎖 `db/`、`.tmp/` 與 `*.db`。Apache 請設定 `AllowOverride All`，然後確認 `https://你的網址/db/subzero.db` 回傳 **403**——否則整個資料庫（包括密碼雜湊）都可以被下載。

### 🔑 可選金鑰

| 用途 | 需要什麼 |
| --- | --- |
| 即時匯率換算 | [Fixer](https://fixer.io/) API 金鑰 |
| AI 建議 | 任何 OpenAI 相容端點與金鑰（OpenAI、Gemini、OpenRouter、Ollama） |
| 通知 | SMTP、Telegram Bot、Discord Webhook、Pushover、Gotify、ntfy 或通用 Webhook |

---

## 🧪 測試

```bash
cd SubZero-Main
php tests/run.php
node tests/csv_export.test.js
node tests/theme_body_classes.test.js
```

---

## 🎯 SubZero 如何對應評分準則

| 準則 | 比重 | SubZero 的回應 |
| --- | --- | --- |
| 👥 **用戶需要與問題理解** | 25% | 感知落差是有數據的，不是口號：自覺 $86、實際 $219；59.9% 持有殭屍訂閱；Z 世代每月浪費 $27、理財指數僅 38%。以學生為目標，因為漏水相對於收入最大。 |
| 🧩 **原型與使用體驗** | 30% | 一個真正能運作、可安裝、可自架的作品：用標誌搜尋幾秒完成新增，立即看到大圖，扣款前收到提醒，手機深色模式下隨時查看。 |
| 💰 **可行性與成本** | 25% | 一台小型 VPS 或家用伺服器即可：PHP 8 + SQLite，無付費牆、無按用戶收費、無第三方託管財務資料；整合功能免費或自備金鑰。 |
| ✨ **原創與學習成果** | 20% | 把訂閱追蹤由「列出帳單」重新定義為「計算一生的漏水價值」——複利視角本身就是產品，而不是設定頁裡的一個選項。 |

---

## 🤖 AI 工具及用途

按比賽要求完整披露：

| 工具 | 用途 |
| --- | --- |
| **OpenHands**（AI 軟件工程代理） | 品牌重塑與程式碼重構、SVG 標誌設計與資產產生流程、文件與研究整理、對運行中的應用進行視覺驗證 |
| **產品內 AI 建議** | 可選功能：應用會把你訂閱的摘要傳送給 **你自己** 設定的 LLM 供應商（OpenAI、Gemini、OpenRouter、Ollama 或任何 OpenAI 相容 API），回傳具體的減費建議。未加入金鑰時不會啟用。 |
| **金錢計算不使用 AI** | 總額、預測與複利全部由 SQL 與 PHP 確定性計算，每個數字都可稽核。 |

---

## 🔐 私隱與安全

- 🏠 **自架為本。** 訂閱、預算與結餘都存在你自己電腦上的一個 SQLite 檔案。
- 🚫 **沒有遙測、沒有分析、不需要向我們註冊帳號。**
- 🔑 登入支援 **2FA 與 OIDC/OAuth**。
- 🛡️ **預設加固**：資料庫與暫存路徑在網頁伺服器層被封鎖。
- 🔌 **整合全部自願開啟**、自備金鑰；在你設定之前，不會有任何資料外送。

---

## 📊 背後的市場研究

SubZero 建立在一份關於訂閱疲勞、殭屍訂閱與學生財務脆弱性的市場分析之上。完整報告（含方法說明、各地基準、法規時間線與資料來源）已收錄於儲存庫：

- 🇭🇰 **[完整研究報告（繁體中文）](./SubZero-Main/docs/research/subscription-fatigue-2026.zh.md)**
- 🇬🇧 **[Full research report (English)](./SubZero-Main/docs/research/subscription-fatigue-2026.md)**

核心數據：

| 指標 | 數字 |
| --- | --- |
| 全球核心訂閱經濟規模 | **$5,650 億 – $7,390 億**（連訂閱電商為 $3.09 萬億） |
| 持有至少一個付費訂閱的成人比例 | **78%**（平均 5.6 個服務；全類別計 8.2 個） |
| 表示有訂閱疲勞的消費者 | **約 41%**，Z 世代串流用戶最高達 87% |
| 超過 30 天未使用仍付費的美國訂閱者 | **59.9%**（平均 2.6 個閒置服務） |
| 每位美國訂閱者年均浪費 | **$252 – $321** |
| 感知落差（自覺 vs 實際） | **每月 $86 vs $219**，2.5 倍 |
| Z 世代未使用訂閱浪費 | **每月 $27，每年 $324** |
| Z 世代理財素養得分 | **38%**，所有世代最低 |
| 英國不需要的訂閱 | **約 1,000 萬份合約，每年 £16 億** |

---

## 🗺️ 發展路線

- [x] 逐項總帳、日曆、統計、預算、多貨幣
- [x] 跨電郵與聊天平台的扣款前通知
- [x] AI 減費建議
- [x] 可安裝 PWA、深色模式、2FA 與 OIDC
- [ ] 🧊 **大圖 v2**：以「一生漏水預測」作為預設首頁
- [ ] 📈 重新投資計劃：把收回的錢變成可追蹤的目標
- [ ] 🎓 校園模式：學生優惠懸崖（重新驗證日期）警告
- [ ] 🤝 家庭共享方案的拆分檢視
- [ ] 🧾 月結單匯入（CSV），由銀行匯出快速建立總帳

---

## 📄 授權

以 **[GNU General Public License v3](./SubZero-Main/LICENSE)** 發佈。

SubZero 建基於開源的 Wallos 程式碼庫。Wallos 及其貢獻者仍是原作品的作者；本發行版本沿用同一 GPLv3 授權，也沿用同一個承諾：軟件保持開放、可檢視，並免費給予它本來要幫助的人。

<div align="center">
  <sub>❄️ <strong>SubZero</strong> — 小錢大計。在扣款擊中你之前，先看清大圖。</sub>
</div>
