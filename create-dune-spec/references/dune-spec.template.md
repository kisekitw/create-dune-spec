# Dune 實行細則範本（不限技術棧）

這份是空白範本。裡面沒有真實的專案名稱。
把 `create-dune-spec` 資料夾整個放進 repo 的 `.github/skills/create-dune-spec/`，在 Copilot Chat 執行 `/create-dune-spec`，它會先判斷這個 repo 的技術棧，讀對應的第 2 層工具檔，把每個 `<...>` 換成真實名稱，產出 `docs/dune-spec.md`。

層的意思（Dune 原文 `Four layers of force`）：第 1 層是程式碼和專案結構，最硬；第 2 層是編譯器、lint、analyzer、依賴規則、架構測試、CI，硬；第 3 層是 Copilot 說明和 skill，軟，會被忘記；第 4 層是人在 PR 上口頭提醒，最差。每條規則都要標層。

## 1. 技術棧和 repo 概況
- 判斷出的技術棧：`<WinForms / .NET Framework 4.8 | React / TypeScript (Vite / Next.js / CRA) | 其他>`，判斷依據：`<檔案:行號>`
- 使用的第 2 層工具檔：`<references/layer2-winforms-net48.md | references/layer2-react-ts.md | docs/dune/layer2-<stack>.md>`
- 棕地或綠地：`<棕地 / 綠地>`，判斷依據：`<...>`
- 建置指令：`<CI 或 scripts 裡的建置指令>`
- 測試指令：`<CI 或 scripts 裡的測試指令>`
- lint / 型別檢查指令：`<...>`
- 工具鏈版本：`<編譯器、SDK、Node、lint 工具的版本，以及設定格式>`
- 基準建置結果：`docs/dune/baseline-build.txt`，或寫明「這台機器無法建置」
- 產生檔和建置輸出：`<這個 repo 的產生檔>`，每個檢查對它們的處理：`<略過 / 會掃到>`

## 2. 目標分層（Dune 規則 2，模組之間的界線）
| 層 | 專案、套件或資料夾 |
| --- | --- |
| UI / 進入點 | `<...>` |
| 功能或應用邏輯 | `<...>` |
| 共用領域或資料 | `<...>` |

規則：上層可以依賴下層，下層不能依賴上層。共用層不能依賴 UI。

## 3. 五條規則的強制力對照（Layer 1 到 4）
| Dune 規則 | 目前狀況（路徑:行號） | 這個 repo 的目標規則 | 用什麼擋住 | 強制層 | 目前還只是文字的部分 |
| --- | --- | --- | --- | --- | --- |
| 1 正規做法比捷徑省事 | | 新功能放 `<目標資料夾>` | `new-feature` scaffold skill、資料夾慣例；可選：入口檔的依賴規則 | 第 3 層（軟），有機械檢查的部分才標第 2 層 | |
| 2 禁止的依賴要讓建置失敗 | `<反向依賴、循環依賴的地方>` | 下層不依賴上層，沒有循環 | `<專案參考方向、依賴規則、架構測試、禁用 API>` | `<第 1、2 層>` | |
| 3 每個持久值只有一個寫入者 | `<全域或模組層級可變狀態、singleton、多處寫入>` | 每個值列一個擁有者 | `<能抓到的 lint / analyzer 規則，並註明涵蓋範圍>` | 第 2 層，沒被工具涵蓋的部分標第 3 層（軟） | |
| 4 新功能加新檔案，不改共用檔 | `<God 檔、共用 switch、中央註冊清單>` | 新功能不改共用根檔案 | 資料夾結構、scaffold、說明檔 | 第 3 層（軟），除非另外做出機械檢查 | |
| 5 例外要窄、明確、當架構變更審查 | | 例外只寫在 baseline、suppressions 或 allowlist 檔 | baseline 檔的架構審查 | 第 4 層（軟），搭配 baseline 清空後升成 error 的第 2 層檢查 | |

## 4. baseline 和搬移 PR 計畫
| PR | 內容 | 碰到的專案或資料夾 | 證明方式 |
| --- | --- | --- | --- |
| 0 | 只加 inventory 和規格書 | 無程式碼 | 檔案存在 |
| 1 | 加第 2 層檢查。棕地先用 warning，或用該工具的 baseline / suppressions 記錄目前違規，建置維持綠燈 | 設定檔、測試、工具腳本 | 建置和測試仍綠燈，故意加一個違規看得到 warning 或失敗 |
| 2..n | 一次搬一個功能或一個共用值，並從 baseline 刪掉修好的項目 | `<一個功能>` | 建置、測試、lint、架構測試或依賴檢查 |
| 最後 | baseline 清空的檢查改成 error | 設定檔 | 故意加一個違規，確認建置失敗 |

綠地沒有舊違規，PR 1 可以直接用 error。

## 5. 歷史紀錄和紅燈停線（Dune 原文 `Atomic history`）
- PR 標題用「區域前綴: 內容 (票號)」，例如 `orders: move order state writes behind OrderStore (DUNE-12)`。
- 沒有固定行數上限，但要求 agent 拆分。「History must stay a tool」。一個 40,000 行的 PR 就算合併了也算失敗。
- 「The line stops」：建置、測試、lint、架構測試或依賴檢查任何一個紅燈，就不合併。
- 新增或擴大 baseline、suppressions、allowlist 的 PR，要另外一位負責架構的人審查，並寫理由。不接受默默加進去的白名單（規則 5）。

## 6. 產品驗證和 Feature Map（Dune 原文 `Verification on the product repo`）
| 部分 | 做法 | 證明什麼 |
| --- | --- | --- |
| doctor（結構檢查） | 一條指令跑 `<建置>`、`<測試>`、`<lint>`、`<架構測試或依賴檢查>`。依賴檢查要確認掃到的檔案數大於 0 | 專案結構和依賴方向 |
| Feature Map（產品行為） | `verify-<app>` skill：CLI `control-<app>` 加上 `references/features/`，每個功能一張卡 | 產品行為。網頁程式用無頭瀏覽器或 CLI 操作；不能無頭執行的桌面程式在真實 session 或 UI 自動化工具裡跑，留下截圖或記錄。跑不到就標未驗證 |
| 維護 | 定期跑 `/maintain-verification-skill`，原文寫至少每天一次 | 驗證 skill 跟產品一致 |

## 7. 待確認
- `<只有檔案看不出來的事>`
