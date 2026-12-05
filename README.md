# Agent Tools

## skills

| Skill | Description |
|-------|-------------|
| [herdr-takeover](skills/herdr-takeover/SKILL.md) | 透過 Herdr 接手另一個 agent 的任務：定位來源、讀取終端與專案證據、取得交接並確認原 agent 與背景工作不再修改，再於原 checkout 接續未完成的工作。支援來源失聯時重建脈絡。 |
| [herdr-spectra](skills/herdr-spectra/SKILL.md) | 透過 herdr 主導 Spectra change：開始前讓使用者選擇 worker 與 reviewer 用的 agent（Kiro、Claude Code 或 Codex，預設皆為 Kiro）與模型（當場列出該 agent 每個等級的最新版）；每個任務派給新開的 worker，完成後先存成快照（`refs/herd/…`，不動分支），再由 reviewer 以全權限審查並測試；主控（Claude）不自己審，而是逐項查證 reviewer 的發現與覆蓋證據（triage），依規則判定是否通過，通過後以 `spectra task done` 記錄完成、`scripts/land-task.ps1` 把該任務寫成一個 commit，再關閉 agent。agent 之間以 JSON 檔溝通（`schemas/`），並以 `scripts/check-report.ps1` 驗格式、`scripts/scope-sha.ps1` 防止報告過期。取自 server-install-wizard `00075ff`；以 Markdown 回報的舊版見本 repo commit `f5e5287`。 |
| [herdr-agent-skills](skills/herdr-agent-skills/SKILL.md) | 透過 herdr 執行 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) 的計畫（`tasks/spec.md`、`tasks/plan.md`、`tasks/todo.md`）。架構沿用 herdr-spectra：每個任務派給新開的 worker 實作，worker 依 `incremental-implementation` 與 `test-driven-development` 工作；完成後先 commit，再由不同廠商的 reviewer 依 `code-review-and-quality` 審查並測試；主控逐項 triage reviewer 的發現，通過才勾選 `todo.md`。遇到 checkpoint 一律停下來交給人審。agent 不得修改 spec 和 plan，由 `scripts/guard-check.ps1` 事後檢查。 |
| [show-me](skills/show-me/SKILL.md) | 用精簡的視覺化內容協助理解目前主題：依情境呈現偽程式碼、呼叫樹、元件樹、檔案結構、Mermaid 流程圖或 diff；需要呈現較複雜的 UI、版面或概念時，則產生單頁 HTML 視覺稿。 |

### herdr-spectra 工作流程

SKILL.md 只放前置檢查、工作流選擇與共用規則；選定工作流後才讀 `workflows/<name>.md`。

- `implement`：下圖的流程，遇到需要判斷的地方會停下問使用者。
- `simple`（簡易模式）：只派 worker，不派 reviewer；每個任務過了機械檢查（guard、驗證指令、型別檢查）就 land 一個 commit。全部做完再跑 `/spectra-review`、`/spectra-verify`，由使用者挑要修的發現，交給 worker 修正。
- `unattended`（長期無人模式）：選完 worker 與 reviewer 後全權交給主控，原本要問使用者的地方改由主控決定（無法安全處理的任務先擱置、繼續其他任務）；主控自己透過 auto-continue 的 `auto_continue` 工具登記，用量到 5 小時上限時在重置後自動繼續，每次恢復後再登記一次，做完就取消，避免完成後還被喊繼續；7 天上限則收尾結束。最後跑 `/spectra-review`、`/spectra-verify`，並附上一張 Q&A 表，逐條說明遇到的問題與決定。

`implement` 流程：

![herdr-spectra implement 工作流](docs/herdr-spectra-flow.svg)

原始檔：[docs/herdr-spectra-flow.html](docs/herdr-spectra-flow.html)（以 diagram-design skill 繪製）。

`simple` 流程：

![herdr-spectra simple 工作流](docs/herdr-spectra-simple.svg)

原始檔：[docs/herdr-spectra-simple.html](docs/herdr-spectra-simple.html)。

`unattended` 流程：

![herdr-spectra unattended 工作流](docs/herdr-spectra-unattended.svg)

原始檔：[docs/herdr-spectra-unattended.html](docs/herdr-spectra-unattended.html)。

## mods

Claude Code mods（以 hooks module 改變 Claude Code 介面或行為的 plugin）。

| Mod | Description |
|-----|-------------|
| [usage-box](mods/usage-box/hooks/register.tsx) | 在輸入框上方顯示 5 小時與本週方案用量、context 用量：圓角進度條、時間進度刻度、重置倒數，70% 轉橘、90% 轉紅；用量到 80%、90% 時以 toast 提醒並預估用完時間。按「收合」改在狀態列顯示一行小字，`/usage-box` 叫回。需 Pro / Max 訂閱。 |
| [auto-continue](mods/auto-continue/hooks/register.tsx) | `/auto-continue` 記錄目前 session；只有在該 session 確實因用量停止（API 回報 rate limit，或 usage-sentinel 因 5 小時視窗停止）時，才會在 5 小時用量重置後 1 分鐘輸入一次「繼續」，否則不動作；送出後紀錄即清除，不會重複。支援多個 session：pane 列出所有會被呼叫「繼續」的 session（id、工作目錄、預定時間），可逐一取消。`/auto-continue off` 取消本 session。Claude 也能用 `auto_continue` 工具（`on`／`off`／`status`）替自己登記或取消，例如 herdr-spectra 的無人模式。 |
| [usage-sentinel](mods/usage-sentinel/README.md) | 用量守衛：接近 5 小時或 7 天用量上限時，依分段提醒 Claude 收尾、停下並詢問是否繼續。`/usage-sentinel:usage-sentinel` 管理設定與移除。需 Node.js。 |

## 本地安裝

每個 skill 與 mod 都是獨立的 plugin，可只裝需要的。直接讀這個資料夾，改檔後 `/reload-plugins` 即生效。

```
claude plugin marketplace add <agent-tools 資料夾路徑>

claude plugin install usage-box@agent-tools
claude plugin install auto-continue@agent-tools
claude plugin install usage-sentinel@agent-tools
claude plugin install show-me@agent-tools
claude plugin install herdr-spectra@agent-tools
claude plugin install herdr-agent-skills@agent-tools
claude plugin install herdr-takeover@agent-tools
```

停用或移除單一功能：`claude plugin disable <名稱>@agent-tools`、`claude plugin uninstall <名稱>@agent-tools`。

### 更新

```
git -C <agent-tools 資料夾路徑> pull
claude plugin marketplace update agent-tools
```

然後在 Claude Code 裡執行 `/reload-plugins`。第二行重讀 `.claude-plugin/marketplace.json`，新增或改名的 plugin 才看得到；新的 plugin 還要再 `claude plugin install <名稱>@agent-tools`。`claude plugin list` 可查看已安裝的版本。

### 外部

| Skill | Description |
|-------|-------------|
|[obra/superpowers](https://github.com/obra/superpowers)|提供 AI agent 技能框架與軟體開發方法論，協助以結構化流程執行開發任務。|
|[mattpocock/skills](https://github.com/mattpocock/skills)|Matt Pocock 整理的工程實務技能集，涵蓋日常軟體開發工作的指引。|
|[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)|為 AI coding agent 設計的生產級工程技能，協助提升實作與交付品質。|
|[QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html)|以單頁 HTML 呈現複雜問題的回答，讓內容更易閱讀與理解。|
|[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)|以 YAGNI 原則引導 AI agent 只實作任務真正需要的內容，避免不必要的程式碼，同時保留驗證、錯誤處理、安全性與無障礙要求。|
|[vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)|為 AI agent 提供瀏覽器環境，使其能夠與 Web 內容進行互動。|
|[tt-a1i/archify](https://github.com/tt-a1i/archify)|將任何想法、計畫或程式碼庫轉化為精美的互動式圖表。適用於 Claude Code、Codex 等平台的代理技能。|

## 工具

|Tool|Description|
|------|-------------|
|[impeccable.style](https://impeccable.style)|提供一致的設計系統和樣式指南，協助開發者快速建立美觀且一致的用戶界面。|
|[openui](https://www.openui.com/)|提供豐富的 UI 元件和設計資源，幫助開發者快速建構現代化的用戶界面。|

