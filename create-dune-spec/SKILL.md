---
name: create-dune-spec
description: Inspect the current repository, detect its tech stack (WinForms / .NET Framework 4.8, React / TypeScript, or any other stack), and generate a repo-specific Dune implementation spec, Copilot instruction files, and proposed Layer 2 checks (compiler, linter, dependency rules, architecture tests, CI). Read-only on product code until the developer approves. Use for /create-dune-spec or "write the Dune spec for this repo".
disable-model-invocation: true
---

# 產出 Dune 實行細則

Dune 的五條規則是目標。這支 skill 把它們轉成「這個」repo 的具體規則，寫上真實的專案、資料夾、模組名稱和會讓建置失敗的檢查。先檢查 repo，再寫提案。開發者同意之前，不改產品程式碼、專案設定或 CI。

這支 skill 不綁定技術棧。它先看目前 repo 是什麼技術棧，再讀對應的第 2 層工具檔：

| 技術棧 | 第 2 層工具檔 |
| --- | --- |
| WinForms C#，.NET Framework 4.8 | `references/layer2-winforms-net48.md` |
| React / TypeScript（Vite、Next.js、CRA 等） | `references/layer2-react-ts.md` |
| 其他（Python、Go、Java、.NET 8+、Vue 等） | 沒有現成檔案，照步驟 0.3 的通用流程自己找 |

規則原文：`references/dune-method.md`。規格書的空白格式：`references/dune-spec.template.md`。

所有產出都寫給下一個 agent 看，它會在任務做到一半時冷讀這些檔案。

## 不亂編（Groundedness）

- 不自己發明路徑、指令、工具名稱或設定寫法。路徑要在 repo 裡找得到；指令要從 repo 的 CI 檔、`scripts`、README 抄來，並實際跑過；設定寫法要出自對應的 layer2 檔，或該工具的官方文件。
- layer2 檔沒寫、官方文件也沒查到的工具或選項，不要寫進提案。
- 沒跑過的檢查，在規格書標「未驗證」。

## 四層強制力，先分清楚

Dune 原文 `Four layers of force` 把規矩的強度分成四層。規格書裡每一條規則都要標出它靠哪一層：

| 層 | 內容 | 強度 | 例子 |
| --- | --- | --- | --- |
| 第 1 層 | 程式碼和專案結構 | 最硬，違反不了 | C# 的 `.csproj` 沒有 `<ProjectReference>` 就用不到對方的型別；功能各自一個資料夾，讓正規做法最短 |
| 第 2 層 | CI、lint、編譯器、analyzer、依賴規則、架構測試 | 硬，建置會停 | C# 的 RS0030、CA2211、參考檢查腳本、NetArchTest；React 的 dependency-cruiser、ESLint 規則、`tsc --noEmit` |
| 第 3 層 | rules、skills、style guide、AI review | 軟，會被忘記 | `.github/copilot-instructions.md`、`AGENTS.md`、`*.instructions.md`、`new-feature` skill |
| 第 4 層 | 人在 PR 上口頭說「拜託不要」 | 最差 | 靠 reviewer 記得 |

規則 1 和規則 4 如果沒有第 2 層的機械檢查，就如實標成「第 3 層（軟）」。不要把 skill 或說明文字寫成已經擋住了違規。

## 0. 問 repo，不要問人：先判斷技術棧

在選第 2 層工具之前，先看目前 repo 的檔案。不要問開發者「你用什麼技術棧」。

1. 列出 repo 根目錄和第一、二層子目錄的檔案。
2. 找技術棧的證據：
   - 有 `*.sln` 或 `*.csproj`，而且目標是 .NET Framework 4.8（`<TargetFrameworkVersion>v4.8</TargetFrameworkVersion>`，SDK 格式則看 `<TargetFramework>net48</TargetFramework>`），並且是 WinForms（參考 `System.Windows.Forms`，或有 `<SubType>Form</SubType>`）→ 讀 `references/layer2-winforms-net48.md`。
   - 有 `package.json`，而且相依套件裡有 `react`，並有 `typescript` 或 `tsconfig.json` → 讀 `references/layer2-react-ts.md`。框架看 `vite`、`next`、`react-scripts` 等。
   - 其他情況（Python、Go、Java、.NET 8+、Vue、純 Node 等）→ 走步驟 0.3。
   - 同時符合兩種以上（例如 monorepo 裡有 .NET 和 React），列出來，規格書分成各技術棧的段落，各自用對應的 layer2 檔。不確定是哪一種時才問開發者。
3. 記錄 repo 怎麼建置、測試和檢查。看 CI 檔（`.github/workflows/*.yml`、`azure-pipelines*.yml`、`Jenkinsfile`、`*.cmd`、`*.ps1`）、`package.json` 的 `scripts`、`Makefile`、README，照抄指令。
4. 這台機器能跑的話，跑一次建置和測試，輸出存到 `docs/dune/baseline-build.txt`。不能跑就在規格書寫明。沒看到綠燈就不要說基準是綠的。
5. 判斷棕地或綠地：repo 已經有產品程式碼就是棕地，PR 1 要保留舊違規（warning 或 baseline）；幾乎沒有產品程式碼就是綠地，可以直接用 error。

### 0.3 其他技術棧的通用流程

沒有現成 layer2 檔的技術棧，照這個順序做：

1. **先看 repo 已經有什麼。** 編譯器和型別檢查設定（例如 `pyproject.toml`、`go.mod`、`pom.xml`、`build.gradle`、`*.csproj`）、lint 設定、測試框架、CI 檢查、git hooks。已經在 CI 跑的工具優先用。
2. **把 Dune 五條規則逐條對到工具。** 每條規則找一個能讓建置或 CI 失敗的檢查：
   - 規則 2：循環依賴和分層方向。找這個語言的依賴檢查工具或編譯器本身的模組限制。
   - 規則 3：隱藏的可變全域狀態。找能抓模組層級可變變數、公開可變全域的 lint 或編譯器規則。
   - 規則 1、4：通常只有資料夾結構和 scaffold，先標第 3 層（軟），除非找到能檢查的工具。
   - 規則 5：這個工具有沒有 baseline、baseline 或 ignore 檔，能不能先只報 warning。
3. **查證。** 每個工具的規則名稱、設定語法和指令，都要對照官方文件或在 repo 裡實際跑一次，並在規格書寫來源。查不到就不要用。
4. **沒有機械工具的規則，如實標第 3 層（軟）。**
5. 把找到的工具、來源和實測結果寫成 `docs/dune/layer2-<stack>.md`，規格書引用它。

## 1. 盤點 repo

能從檔案得到的答案就從檔案找。只有檔案看不出來的才問開發者。

每個技術棧都要盤點：

- **模組和分層。** 列出專案、套件或主要資料夾，分成 UI、功能或應用邏輯、共用領域或資料、測試、其他。
- **依賴關係。** 列出模組之間的依賴（C# 的 `<ProjectReference>`、JS/TS 的 `import`、其他語言的 import 或套件依賴）。標出往上的依賴、循環、UI 之間互相依賴。
- **God 檔和共用根檔案。** 列出最大的檔案，找很多功能都會改的共用檔、依功能名稱分支的 `switch` / `if` 串、中央註冊清單。
- **持久狀態和寫入者。** 找全域或模組層級的可變狀態、singleton、共用儲存（設定檔、`localStorage`、資料庫旗標）。每個都列出所有寫入它的檔案。超過一個檔案寫入，就是規則 3 在那裡被打破。
- **產生檔。** 列出會被工具程式產生的檔案和建置輸出資料夾，並確認每個檢查會不會掃到它們。
- **現有的防護和 Copilot 檔。** 現有的 lint、analyzer、架構測試、CI 檢查；`.github/copilot-instructions.md`、`AGENTS.md`、`.github/instructions/`、`.github/skills/`。已存在的檔案不要另外建一份，改成提案加入它。

技術棧的細項：
- WinForms / .NET Framework 4.8：照 `references/layer2-winforms-net48.md` 最後的「盤點這個 solution」。
- React / TypeScript：照 `references/layer2-react-ts.md` 的「先看 repo 用哪一套」，再找 feature 資料夾、共用 store、直接讀寫 `localStorage` 的地方、模組層級的 `let`。

結果寫到 `docs/dune/repo-inventory.md`。每一列都要引用 `路徑:行號`。沒有引用的說法不要寫進去。

## 2. 寫規格書

照 `references/dune-spec.template.md` 的格式寫 `docs/dune-spec.md`，包含這些段落：

1. **技術棧和 repo 概況。** 判斷出的技術棧、用了哪個 layer2 檔、建置和測試指令、基準有沒有跑、棕地或綠地、工具鏈版本。
2. **目標分層。** 這個 repo 的分層順序，從 inventory 推出來。每一層寫上真實的專案或資料夾名稱。寫明允許的依賴方向：上層可以依賴下層，反過來不行。
3. **五條 Dune 規則的強制力對照表。** 每條寫：inventory 找到什麼（附 `路徑:行號`）、這個 repo 的目標規則、擋住它的檢查、那個檢查屬於第幾層、目前還只是文字的部分。
   - 規則 1：正規做法。寫出新功能的資料夾結構和建立它的 scaffold skill。這兩個是第 3 層（軟）。如果另外提出機械檢查（例如 React 的 feature 入口檔規則），那部分可以標第 2 層。
   - 規則 2：禁止的依賴。模組之間的分層方向，加上禁止的 API。
   - 規則 3：每個持久值只有一個寫入者。表格列出值、擁有者、目前的寫入者、預計的擁有者。註明工具只涵蓋哪些寫法。
   - 規則 4：新功能加新檔案。列出新功能目前必須去改的共用根檔案和註冊清單，以及每個要怎麼改成依檔名慣例自動發現，或改成每個功能自己的檔案。沒有機械檢查時標「第 3 層（軟）」。
   - 規則 5：例外。每個例外都是 baseline、suppressions 或 allowlist 檔裡的一筆，新增或擴大時當成架構變更審查。不是程式裡的註解。
4. **baseline 和搬移計畫。** 小 PR，一個 PR 只處理一件事。順序：
   - PR 0：只加 inventory 和規格書。
   - PR 1：加第 2 層檢查。棕地全部先設 warning，或用該工具的 baseline / suppressions 壓住舊違規，建置維持綠燈。例如 C# 的 PR 1 `Directory.Build.props` 不放 `<WarningsAsErrors>`；React 用 dependency-cruiser 的 `--baseline` 或 ESLint 的 `--suppress-all`。
   - PR 2..n：一次搬一個功能或一個共用值。每個 PR 從 baseline 刪掉修好的項目。
   - 最後幾個 PR：某個檢查的 baseline 清空後，才把它從 warning 改成 error。
   每個 PR 列出碰到的專案或資料夾和證明它的指令。
5. **歷史紀錄和小 PR。** 寫明 Dune 原文的 PR 規則（`references/dune-method.md` 的 `Atomic history`）：PR 標題用「區域前綴: 內容 (票號)」，例如 `orders: move order state writes behind OrderStore (DUNE-12)`；沒有固定行數上限，但要求 agent 拆分；「History must stay a tool」；一個 40,000 行的 PR 就算合併了也算失敗。
6. **紅燈停線。** 寫明「The line stops」：建置、測試、lint、架構測試或依賴檢查有任何一個紅燈，就不合併，先修到綠燈。
7. **baseline 變更。** 任何新增或擴大 baseline、suppressions、allowlist、白名單的 PR，都要另外一位負責架構的人審查，並在 PR 說明寫理由。不接受默默加進去的白名單。
8. **產品驗證。** 照下一節寫。
9. **待確認。** 只列檔案回答不了的事。

不要提出一個 PR 搬整個 repo。

## 3. 產品驗證（Verification on the product repo）

Dune 原文說沒有眼睛的架構還是靠人一條一條看（`references/dune-method.md` 的 `Verification on the product repo`）。規格書要規劃兩部分：

1. **結構檢查（doctor）。** 一條指令跑完 repo 的建置、測試、lint、架構測試或依賴檢查。輸出每個檢查的結果。這部分證明專案結構和依賴方向，看不到畫面行為。檢查依賴的工具如果掃到 0 個檔案也會通過（例如 NetArchTest 骨架、dependency-cruiser），要加「掃到的數量大於 0」的斷言。
2. **Feature Map。** 產出 `verify-<app>` skill，裡面有一個可以操作程式的 CLI（`control-<app>`）和 `references/features/`，每個功能一張卡，寫使用者做什麼、應該看到什麼、怎麼證明。
   - 網頁程式（例如 React）：用無頭瀏覽器（例如 Playwright）或 CLI 操作畫面，留下截圖或 trace。
   - 不能無頭執行的桌面程式（例如 WinForms）：原文寫的是 doctor 證明結構，Feature Map 的證明標準是真實的 session。畫面功能要在真實的桌面 session 或 UI 自動化工具裡跑，並留下截圖或記錄。
   - 命令列程式或服務：用它的 CLI 或 API 操作，記錄輸出。
   不要做一個看不到真實狀態的假測試工具。不能跑的就標成未驗證。
3. **定期維護。** 規格書寫明多久跑一次 `/maintain-verification-skill`，原文寫至少每天一次，讓驗證 skill 跟產品保持一致。

## 4. 提出檔案，不要直接套用

提案寫在 `docs/dune/proposed/` 底下，路徑對應 repo 的路徑。例如 `docs/dune/proposed/.github/copilot-instructions.md`。

- `docs/dune/proposed/.github/copilot-instructions.md`：搬移期間的簡短全域規則（第 3 層，軟）。新功能放進目標結構。不要再往列出的共用根檔案加東西。完成前跑列出的檢查指令。保持簡短，連到 `docs/dune-spec.md`，不要整份抄。
- `docs/dune/proposed/.github/instructions/<area>.instructions.md`：每個已搬好的區域一份，`applyTo` 設成那個區域真實的資料夾 glob（第 3 層，軟）。
- `docs/dune/proposed/.github/skills/migrate-feature-to-dune/SKILL.md`：搬一個功能的固定步驟，最後跑檢查指令並更新 baseline（第 3 層，軟）。用 skill，不要用 `.prompt.md`。VS Code 文件寫 prompt 檔只在 Local harness 能跑，那個 harness 已棄用，預計 2027 年 2 月移除。
- `docs/dune/proposed/.github/skills/new-feature/SKILL.md`：規則 1 的 scaffold，在目標結構建立功能資料夾（第 3 層，軟）。
- 第 2 層設定，用 inventory 裡的真實名稱填，用步驟 0 選到的 layer2 檔範本改：
  - WinForms / .NET Framework 4.8：`Directory.Build.props`、`.editorconfig`、`BannedSymbols.txt`、`.globalconfig`、`tools/dune/check-project-references.ps1`、架構測試骨架、baseline。細節和注意事項見 `references/layer2-winforms-net48.md`。
  - React / TypeScript：`.dependency-cruiser.cjs`、`eslint.config.*` 的規則、baseline 或 `eslint-suppressions.json`、模組數檢查、CI 步驟。細節和注意事項見 `references/layer2-react-ts.md`。
  - 其他技術棧：步驟 0.3 找到並查證過的工具設定。

到這裡停下來，把規格書和提案檔給開發者看。同意之後才套用，一次一個 PR，從 PR 0 開始。

## 5. 交件前驗證

1. 規格書和提案裡的每個專案名稱、路徑、命名空間、模組名稱都存在 repo 裡。每個都搜尋確認，不存在的刪掉或修正。
2. 每個發現都引用 `路徑:行號`，而且那一行寫的就是發現說的事。
3. 提案裡點名的每個工具或套件都出現在步驟 0 選到的 layer2 檔（或其他技術棧的 `docs/dune/layer2-<stack>.md`），而且設定方式符合 repo 的工具版本和設定格式。
4. 規格書每條規則都標了第幾層，規則 1、4 沒有機械檢查時標成第 3 層（軟）。
5. 這台機器能建置的話，在暫存分支或 worktree 把提案的第 2 層檔案放進去跑，記錄結果。另外故意加一個違規，確認檢查有報出來；再故意把檢查的路徑或命名空間寫錯，確認它會失敗而不是通過。然後還原工作目錄。不能跑的話，把提案檔列為未驗證，等開發者建置。
6. 回報：判斷出的技術棧、寫了哪些檔案、基準結果、驗證了什麼、沒驗證什麼、開發者要決定的事。

路徑沒有對照 repo 檢查過的規格書，只是草稿，不算交件。
