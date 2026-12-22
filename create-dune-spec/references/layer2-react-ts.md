# Layer 2 tools for React + TypeScript (Vite, Next.js, CRA 等)

2026-12-22 對照官方文件，並在這台機器上用一個小型 React fixture 實際跑過：Node 24.24.0、TypeScript 5.9.3、ESLint 10.17.0、typescript-eslint 8.x、dependency-cruiser 18.9.1。每個範本下面都寫了實測結果。沒跑過的會標「未實測」。版本會變，鎖定版本前再查一次 repo 實際安裝的版本。

## 先看 repo 用哪一套

寫任何設定之前，先從 repo 檔案確認這幾件事，記到 inventory：

| 要確認的事 | 看哪裡 | 為什麼 |
| --- | --- | --- |
| 框架 | `package.json` 的 `dependencies` / `devDependencies`：`vite`、`next`、`react-scripts`、`@tanstack/react-router` 等 | 產生檔和建置指令不同 |
| 套件管理器 | lock 檔：`package-lock.json`、`pnpm-lock.yaml`、`yarn.lock`、`bun.lock` | 指令前綴用 repo 現有的（`npm run`、`pnpm`、`yarn`） |
| Node 版本 | `.nvmrc`、`.node-version`、`package.json` 的 `engines`、CI 檔 | ESLint 10 需要 Node 20.19、22.13 或 24 以上 |
| ESLint 版本和設定格式 | `package.json` 的 `eslint` 版本；`eslint.config.*`（flat config）或 `.eslintrc*`（舊格式） | 見下一節 |
| TypeScript 設定 | `tsconfig.json`、`tsconfig.app.json` 等，看 `strict`、`paths`、`include` | 規則 3、路徑別名 |
| 現有檢查指令 | `package.json` 的 `scripts`、CI 檔 | 照抄，不要自己編指令 |
| 現有邊界工具 | `dependency-cruiser`、`eslint-plugin-boundaries`、`eslint-plugin-import` 是否已安裝；`.dependency-cruiser.*` 是否存在 | 已有的優先沿用 |

### ESLint 設定格式

- ESLint 9 起預設用 flat config（`eslint.config.js` 等），舊的 eslintrc 格式要設 `ESLINT_USE_FLAT_CONFIG=false` 才能用。來源：ESLint v9 遷移指南。
- ESLint 10 起完全不支援舊的 eslintrc 格式。來源：ESLint v10 遷移指南。
- 所以：repo 用 ESLint 10 或用 `eslint.config.*`，就用本檔的 flat config 範本。repo 還在 `.eslintrc*`，先確認 ESLint 版本；要嘛沿用舊格式寫法（規則名稱和選項相同，只是外層格式不同），要嘛在規格書提出搬到 flat config，由開發者決定。不要在 `.eslintrc*` 的 repo 直接放 flat config 檔。
- 用 `import` 語法的 flat config 檔，`package.json` 沒有 `"type": "module"` 時要叫 `eslint.config.mjs`。實測：在沒有 `"type": "module"` 的專案放 `eslint.config.js` 並用 `import`，ESLint 10 直接報 `Cannot use import statement outside a module`，exit code 2。

## 工具對照

| 工具 | 擋住什麼 | Dune 規則 | 層 |
| --- | --- | --- | --- |
| `dependency-cruiser` 的 `forbidden` 規則 | 循環依賴、反向依賴、繞過 feature 入口檔的 import、解析不到的 import | 1, 2 | 第 2 層 |
| ESLint `no-restricted-imports` | 指定的 import 路徑，例如別的 feature 的內部檔案 | 1, 2 | 第 2 層 |
| ESLint `no-restricted-syntax` | 模組層級的 `let` / `var`、`window.localStorage` 這類寫法 | 3 | 第 2 層（只涵蓋一部分） |
| ESLint `no-restricted-globals` | 直接使用 `localStorage`、`sessionStorage` 等全域變數 | 3 | 第 2 層（只涵蓋一部分） |
| TypeScript `strict` | 隱含的 `any`、可能是 null 的值等 | 3, 5 | 第 2 層（型別，不擋狀態寫入者） |
| typescript-eslint `@typescript-eslint/no-explicit-any` | 明確寫出的 `any` | 5 | 第 2 層 |
| `tsc --noEmit` | 型別錯誤 | 2, 5 | 第 2 層 |
| ESLint `--max-warnings`、bulk suppressions（`eslint-suppressions.json`） | 棕地把舊違規壓住，新違規讓 lint 失敗 | 5 | 第 2 層 |
| `dependency-cruiser --baseline` 產生的 known violations 檔 | 同上，針對依賴規則 | 5 | 第 2 層 |
| `dependency-cruiser --output-type metrics` | 只列出資料夾的耦合度和大小，不會讓建置失敗 | 4 | 參考用，不算強制 |
| scaffold skill、`AGENTS.md`、Copilot 說明 | 新功能的資料夾結構 | 1, 4 | 第 3 層（軟） |

## 規則 2：循環依賴和分層方向

主工具用 `dependency-cruiser`。它看的是解析後的檔案路徑，所以 `@/features/...` 這種別名也對得到真實檔案（實測）。

### 設定檔 .dependency-cruiser.cjs

規則裡的路徑是正規表示式，不是 glob。路徑一律用 `/`。

```js
/** @type {import('dependency-cruiser').IConfiguration} */
module.exports = {
  forbidden: [
    {
      name: "no-circular",
      severity: "warn", // PR 1 用 warn；這條規則的 baseline 清空後改 error
      from: {},
      to: { circular: true },
    },
    {
      name: "not-to-unresolvable",
      comment: "解析不到的 import。路徑寫錯或別名沒設定時會出現，也會讓其他規則漏看這條依賴",
      severity: "warn",
      from: {},
      to: { couldNotResolve: true },
    },
    {
      name: "shared-not-to-features",
      comment: "下層不能反向依賴上層。資料夾名稱換成 inventory 裡的真實名稱",
      severity: "warn",
      from: { path: "^src/shared" },
      to: { path: "^src/(features|app)" },
    },
    {
      name: "features-not-to-app",
      severity: "warn",
      from: { path: "^src/features" },
      to: { path: "^src/app" },
    },
    {
      name: "feature-entry-point-only",
      comment: "別的 feature 只能從 features/<name>/index.ts 進入（規則 1 的入口）",
      severity: "warn",
      from: { path: "^src/features/([^/]+)/" },
      to: {
        path: "^src/features/[^/]+/.+",
        pathNot: ["^src/features/$1/", "^src/features/[^/]+/index\\.(ts|tsx)$"],
      },
    },
    {
      name: "outside-uses-feature-entry-point-only",
      comment: "feature 以外的程式（app、shared）也只能從 features/<name>/index.ts 進入",
      severity: "warn",
      from: { path: "^src/", pathNot: "^src/features/" },
      to: {
        path: "^src/features/[^/]+/.+",
        pathNot: "^src/features/[^/]+/index\\.(ts|tsx)$",
      },
    },
  ],
  options: {
    doNotFollow: { path: "node_modules" },
    exclude: { path: "(^|/)(\\.next|dist|build|out|coverage)(/|$)|\\.d\\.ts$|\\.gen\\.ts$" },
    tsPreCompilationDeps: true,
    tsConfig: { fileName: "tsconfig.json" },
  },
};
```

說明：
- `severity` 可填 `error`、`warn`、`info`、`ignore`。只有 `error` 會讓 exit code 不是 0。不填時預設 `warn`。來源：dependency-cruiser rules reference。
- `$1` 是 `from.path` 裡第一個括號抓到的 feature 名稱，官方叫 group matching。來源：rules reference 的 group matching 範例。
- 為什麼拆成兩條入口規則：group matching 只在 `from` 有括號時才有 `$1`。實測把 `from` 改成 `^src/` 之後，`billing` 伸進 `orders/internal` 的那筆就抓不到了。所以 feature 之間用第一條，feature 以外用第二條。
- `tsPreCompilationDeps: true` 會把 `import type` 這種編譯後會消失的依賴也算進去。實測兩個檔案只用 `import type` 互相引用，有開這個選項時 `no-circular` 有抓到。
- `tsConfig.fileName` 要指向真的有 `paths` 的那份 tsconfig。實測：tsconfig 沒有 `paths` 時，`@/features/orders/internal/helper` 解析不到，被報成 `not-to-unresolvable`，入口規則就看不到它。Next.js 或多 tsconfig 的 repo 要確認用哪一份。

執行：

```sh
npx depcruise src --config .dependency-cruiser.cjs
```

實測結果（fixture：`billing` 伸進 `orders/internal/helper`、`app` 用相對路徑和 `@/` 別名伸進同一個內部檔、`billing/index.ts` 和 `billing/legacy.ts` 互相引用、一個解析不到的 import）：五條違規都有報出來，feature 自己引用自己的內部檔、`billing` 引用 `../orders` 入口都沒有誤報。全部 `warn` 時 exit code 0；改成 `error` 時 exit code 等於 error 數量。

### 掃到 0 個模組也會綠燈

實測：`npx depcruise empty --config .dependency-cruiser.cjs` 對一個空資料夾輸出 `no dependency violations found (0 modules, 0 dependencies cruised)`，exit code 0。資料夾名稱寫錯、`exclude` 排掉全部檔案時也一樣。規則的 `from.path` 寫錯（例如 `src/featurez`）時，那條規則不會報任何東西，其他規則照常輸出。

所以 CI 不能只看 exit code。加一個檢查模組數的步驟：

```sh
npx depcruise src --config .dependency-cruiser.cjs --output-type json > .dune-depcruise.json
node -e "const s=require('./.dune-depcruise.json').summary; console.log('modules cruised:', s.totalCruised); if (!(s.totalCruised > 0)) process.exit(1)"
```

實測：空資料夾時 `summary.totalCruised` 是 0，`src` 時大於 0。第一次套用時，故意把一條規則的 `from.path` 改成不存在的資料夾，確認那條規則的違規消失，並在規格書記下每條規則在基準上各報幾筆，之後筆數突然變 0 就要查。

### 其他可以選的工具

- `eslint-plugin-import` 的 `import/no-cycle`：檢查循環依賴，會忽略 TypeScript 的 `import type`。來源：eslint-plugin-import 的 no-cycle 文件。repo 已經裝了就沿用。
- `eslint-plugin-boundaries`：用 ESLint 規則限制哪些資料夾可以依賴哪些資料夾。最新版 7.x 的主要規則是 `boundaries/dependencies`，用 `policies` 設定。舊版（5.x）的寫法不同，repo 裝的版本不同就不能照抄。來源：https://www.jsboundaries.dev/docs/rules/dependencies/ 。本檔沒有實測這個套件，要用時先在 repo 跑一次。
- 已經有其中一個的 repo，優先沿用，不要同時裝兩套做同一件事。

## 規則 1：正規做法和入口檔

規則 1 本身靠資料夾結構和 `new-feature` scaffold skill，是第 3 層（軟）。可以升到第 2 層的部分是入口檔：規定別的 feature 只能從 `features/<name>/index.ts` 進入，這樣新功能照 scaffold 建出來的結構就是最省事的路。

- `dependency-cruiser`：上面的 `feature-entry-point-only` 和 `outside-uses-feature-entry-point-only`。
- ESLint `no-restricted-imports`：只看 import 字串本身，不解析路徑。所以相對路徑、`@/` 別名、`features/...` 寫法要各寫一條 pattern。`patterns[].regex` 是正規表示式，不能和 `group` 同時用。這條規則只管靜態 import，不管動態 `import()`。來源：ESLint no-restricted-imports。

flat config 範本（只列這一段，完整檔案見規則 3 那節）：

```js
{
  files: ["src/**/*.{ts,tsx}"],
  ignores: ["src/features/orders/**"], // 這個 feature 自己可以引用自己的內部檔
  rules: {
    "no-restricted-imports": [
      "warn",
      {
        patterns: [
          { regex: "(^|/)features/orders/.+", message: "只能從 features/orders 的 index 進入。見 docs/dune-spec.md 規則 1。" },
          { regex: "^\\.\\./orders/(?!index$).+", message: "只能從 ../orders 進入。見 docs/dune-spec.md 規則 1。" },
        ],
      },
    ],
  },
},
```

限制：每個 feature 要一個設定區塊，feature 多時設定會很長。相對路徑的深度不同（`../../orders/...`）也要另外寫。所以入口規則優先用 `dependency-cruiser`，ESLint 版本當作 repo 不想加新工具時的替代。

實測：`billing/index.ts` 的 `../orders/internal/helper`、`app/deep.ts` 的 `../features/orders/internal/helper`、`app/alias.ts` 的 `@/features/orders/internal/helper` 都有報。

## 規則 3：每個持久值只有一個寫入者

沒有工具能直接證明「這個值只有一個寫入者」。能機械擋的是常見的隱藏全域狀態寫法：

- 模組層級的 `let` / `var`（包含 `export let`）。
- 直接讀寫 `localStorage`、`sessionStorage`，或 `window.localStorage`、`window.sessionStorage`。

TypeScript `strict` 只管型別，不管誰寫入狀態。它可以防止用隱含 `any` 繞過型別，但不能當成規則 3 的檢查。

`no-restricted-syntax` 的選項是 ESTree selector 字串，或 `{ selector, message }` 物件。TypeScript 的節點型別可以在 typescript-eslint Playground 查。來源：ESLint no-restricted-syntax。`no-restricted-globals` 的選項是全域變數名稱字串，或 `{ name, message }` 物件。來源：ESLint no-restricted-globals。

### eslint.config.mjs，規則先設 error

棕地怎麼讓 PR 1 不失敗，見規則 5。

```js
import { defineConfig, globalIgnores } from "eslint/config";
import tseslint from "typescript-eslint";

export default defineConfig([
  // 產生檔和建置輸出不檢查。repo 有其他產生檔就加進來，名稱以 repo 實際檔案為準。
  globalIgnores([
    "dist/**",
    "build/**",
    ".next/**",
    "out/**",
    "coverage/**",
    "next-env.d.ts",
    "**/*.d.ts",
    "**/*.gen.ts",
  ]),
  {
    files: ["src/**/*.{ts,tsx}"],
    extends: [tseslint.configs.base],
    rules: {
      "no-restricted-syntax": [
        "error",
        {
          selector: "Program > VariableDeclaration[kind=/^(let|var)$/]",
          message: "模組層級的可變變數是隱藏的全域狀態。放到擁有它的 store，或改成 const。見 docs/dune-spec.md 規則 3。",
        },
        {
          selector: "Program > ExportNamedDeclaration > VariableDeclaration[kind=/^(let|var)$/]",
          message: "匯出的模組層級可變變數是隱藏的全域狀態。見 docs/dune-spec.md 規則 3。",
        },
        {
          selector: "MemberExpression[object.name='window'][property.name=/^(localStorage|sessionStorage)$/]",
          message: "不要直接碰 window.localStorage / sessionStorage，改用擁有這個值的模組。",
        },
      ],
      "no-restricted-globals": [
        "error",
        { name: "localStorage", message: "改用擁有這個值的模組。" },
        { name: "sessionStorage", message: "改用擁有這個值的模組。" },
      ],
      "@typescript-eslint/no-explicit-any": "error",
    },
  },
]);
```

repo 已經有 `eslint.config.*` 時，不要另外建一份，把這些 `globalIgnores` 和 `rules` 併進現有設定。

實測結果：
- `shared/store.ts` 的 `export let currentUser`、`shared/more.ts` 的模組層級 `let hidden` 有報；函式裡的 `let local` 沒有誤報。
- `shared/more.ts` 直接用 `localStorage` 報 `no-restricted-globals`；`App.tsx` 的 `window.localStorage.setItem(...)` 報 `no-restricted-syntax`。
- `globalIgnores` 裡的 `dist/bundle.js`、`.next/x.js`、`src/gen.d.ts`、`src/routeTree.gen.ts` 都被略過。

抓不到的部分，要在規格書標出來：
- 模組層級 `const` 物件或 `Map` 的內容被改（`const cache = {}; cache[k] = v;`）。
- 寫入 `document.cookie`、IndexedDB、網址參數。
- 多個元件各自呼叫同一個 store 的 setter。這種情況工具看不出誰是擁有者，要靠 inventory 列出每個持久值的寫入點。
- 狀態管理套件（Redux、Zustand 等）的寫入點。

這些列進 inventory，沒有機械檢查的部分標第 3 層（軟）。

## 規則 4：新功能加新檔案，不改共用檔

沒有工具能判斷一個 PR 改到的共用檔是不是「不該改」。所以規則 4 是第 3 層（軟）：資料夾結構、scaffold skill、Copilot 說明。

可以加的參考資料：`dependency-cruiser` 的 metrics 報表會列出每個資料夾和模組的 Ca（有多少外部模組依賴它）、Ce、instability。官方說明 `--output-type metrics` 會隱含 `--metrics`。來源：dependency-cruiser CLI reference。實測報表可以正常輸出。它不會讓建置失敗，只能幫 inventory 找出很多人依賴的共用模組。

## 規則 5：棕地 baseline 和 PR 1

先判斷棕地或綠地：repo 已經有產品程式碼，就是棕地。

### dependency-cruiser 的 baseline

```sh
# PR 1：把目前的違規記成 baseline，寫到 .dependency-cruiser-known-violations.json
npx depcruise src --config .dependency-cruiser.cjs --baseline

# CI：忽略 baseline 裡的舊違規，只讓新違規失敗
npx depcruise src --config .dependency-cruiser.cjs --ignore-known

# 之後的 PR 修好舊違規後，只刪掉已修好的項目，不加入新違規
npx depcruise src --config .dependency-cruiser.cjs --baseline --baseline-mode shrink-only
```

- 官方文件寫：18.3.0 起建議用 `--baseline` 產生 baseline，不再建議 `depcruise-baseline` 或 `--output-type baseline`。來源：CLI reference。
- `--baseline-mode` 有 `full`（整個換掉）、`shrink-only`（只刪不增）、`format`（只重寫格式）。
- 設定檔的 `options.baseline.staleEntriesSeverity` 設成 `error` 時，baseline 裡有已修好卻沒刪的項目，exit code 會不是 0。預設是 `warn`。來源：options reference。

實測結果：
- `--baseline` 產生的檔案列出每筆違規的 `from`、`to` 和規則名稱。
- `--ignore-known` 之後舊違規被忽略，輸出 `known violations ignored`。規則是 `error` 時，baseline 之後新出現的循環依賴仍然讓 exit code 不是 0。
- 修好一筆 baseline 裡的違規後，輸出 `stale known violations in the baseline`。`staleEntriesSeverity: "error"` 時 exit code 比預設多 1。
- `--baseline --baseline-mode shrink-only` 刪掉了已修好的項目，沒有把新違規加進 baseline。

注意：baseline 只在規則是 `error` 時才有「新違規讓 CI 失敗」的效果。規則是 `warn` 時本來就不會失敗。所以上面的設定檔在 PR 1 可以先維持 `warn` 讓大家看到違規，或直接設 `error` 搭配 `--baseline` 和 `--ignore-known`，讓新違規從第一天就失敗、舊違規不擋。兩種都可以，規格書寫明選哪一種。

### ESLint 的 baseline

兩種做法，擇一：

1. **先 warn。** PR 1 把 Dune 規則設成 `"warn"`。warning 不會讓 ESLint 失敗，除非加 `--max-warnings`。`--max-warnings 0` 會讓任何 warning 都失敗。來源：ESLint CLI reference。缺點：新的 warning 也不會讓 CI 失敗，除非把 `--max-warnings` 設成目前的 warning 總數，但這個數字會隨每次修正變動，不好維護。
2. **error 加 suppressions（建議棕地用）。** 規則直接設 `"error"`，PR 1 跑 `npx eslint . --suppress-all`，產生 `eslint-suppressions.json`，提交進 repo。之後舊違規不報，新違規會失敗。來源：ESLint Bulk Suppressions。

bulk suppressions 的限制（官方文件和實測）：
- 官方寫明只有設成 `"error"` 的規則會被 suppress，`"warn"` 不會。實測：規則是 `warn` 時跑 `--suppress-all`，產生的 `eslint-suppressions.json` 是 `{}`，warning 照樣全部出現。
- suppressions 是以「檔案 + 規則」為單位記錄數量。實測：在已 suppress 的檔案裡，同一條規則多加一個違規，ESLint 會報出來並失敗。
- 修好被 suppress 的違規後，ESLint 會報「There are suppressions left that do not occur anymore」，exit code 2。跑 `npx eslint . --prune-suppressions` 清掉。

實測結果（規則設 `error`）：`--suppress-all` 後 lint 通過；新增一個檔案帶模組層級 `let`，lint 失敗；修好一個舊違規後 exit code 2；`--prune-suppressions` 後通過。

### baseline 變更要審查

把新違規加進 `.dependency-cruiser-known-violations.json` 或 `eslint-suppressions.json`、用 `--baseline-mode full` 重產 baseline、在 ESLint 設定加 `ignores`、加 `eslint-disable` 註解，都是規則 5 的例外。要另一位負責架構的人審查，PR 說明寫理由。CI 可以加一步：PR 對 baseline 檔的 diff 如果有新增行，就要求架構審查標籤。這一步沒有現成工具，要寫出來並跑過才算第 2 層。

綠地：沒有舊違規，PR 1 直接用 `error`，不需要 baseline。

## 產生檔和框架檔

| 檔案 | 來源 | 處理 |
| --- | --- | --- |
| `.next/`、`.next/types/**/*.ts` | Next.js 建置和產生的路由型別 | ESLint 用 `globalIgnores([".next/**"])`；dependency-cruiser 用 `exclude`。Next.js 文件建議把 `.next/types/**/*.ts` 放進 tsconfig 的 `include`，所以 `tsc` 會讀它 |
| `next-env.d.ts` | Next.js 自動產生 | Next.js 文件說不要手動編輯，並建議加到 `.gitignore`。ESLint 略過 |
| `dist/`、`build/`、`out/` | Vite 等的建置輸出 | ESLint、dependency-cruiser 都略過 |
| `*.d.ts`、`vite-env.d.ts` | 型別宣告 | ESLint 用 `**/*.d.ts` 略過；dependency-cruiser 的 `exclude` 有 `\\.d\\.ts$` |
| `routeTree.gen.ts` 等 `*.gen.ts` | 路由產生器 | 上面範本用 `**/*.gen.ts` 和 `\\.gen\\.ts$` 略過。repo 的產生檔命名不同時，以實際檔名為準 |

Next.js 專案的 ESLint：Next.js 16 起 `next lint` 已移除，改用 ESLint CLI 和 flat config。`eslint-config-next` 預設略過 `.next/**`、`out/**`、`build/**`、`next-env.d.ts`。來源：Next.js ESLint 文件。

## 產品驗證（React）

1. **doctor（結構檢查）。** 一條指令依序跑 repo 現有的檢查，每個指令都從 `package.json` 的 `scripts` 或 CI 檔抄來，並實際跑過：
   - 型別：`npx tsc --noEmit`。Vite 官方說明 Vite 只轉譯 TypeScript，不做型別檢查，正式建置時可以另外跑 `tsc --noEmit`。有多份 tsconfig 時（例如 `tsc -b`）照 repo 的寫法。
   - lint：repo 的 lint 指令，加上 Dune 規則。
   - 依賴：`npx depcruise src --config .dependency-cruiser.cjs --ignore-known`，加上面的模組數檢查。
   - 單元和元件測試：repo 現有的 Vitest 或 Jest 指令。
   - 建置：repo 的 build 指令。Next.js 的 `next build` 預設會做型別檢查，除非設了 `typescript.ignoreBuildErrors`。
2. **Feature Map（畫面）。** 產出 `verify-<app>` skill：CLI `control-<app>` 加上 `references/features/`，每個功能一張卡。React 網頁可以用 Playwright 這類無頭瀏覽器操作：開頁面、點擊、讀畫面上的文字，留下截圖或 trace。Playwright 預設 headless 執行。啟動方式用 repo 的 dev 或 preview 指令。
3. **維護。** 定期跑 `/maintain-verification-skill`，原文寫至少每天一次。

## 參考資料

- ESLint no-restricted-imports：https://eslint.org/docs/latest/rules/no-restricted-imports
- ESLint no-restricted-syntax：https://eslint.org/docs/latest/rules/no-restricted-syntax
- ESLint no-restricted-globals：https://eslint.org/docs/latest/rules/no-restricted-globals
- ESLint CLI（`--max-warnings`、`--suppress-all`、`--prune-suppressions`）：https://eslint.org/docs/latest/use/command-line-interface
- ESLint Bulk Suppressions：https://eslint.org/docs/latest/use/suppressions
- ESLint Ignore Files（`globalIgnores`）：https://eslint.org/docs/latest/use/configure/ignore
- ESLint v9 遷移指南（flat config 成為預設）：https://eslint.org/docs/latest/use/migrate-to-9.0.0
- ESLint v10 遷移指南（不再支援 eslintrc）：https://eslint.org/docs/latest/use/migrate-to-10.0.0
- typescript-eslint no-explicit-any：https://typescript-eslint.io/rules/no-explicit-any/
- TypeScript `strict`：https://www.typescriptlang.org/tsconfig/#strict
- dependency-cruiser CLI（`--baseline`、`--baseline-mode`、`--ignore-known`、metrics）：https://github.com/sverweij/dependency-cruiser/blob/main/doc/cli.md
- dependency-cruiser rules reference（`severity`、`circular`、`couldNotResolve`、group matching）：https://github.com/sverweij/dependency-cruiser/blob/main/doc/rules-reference.md
- dependency-cruiser options reference（`tsPreCompilationDeps`、`tsConfig`、`exclude`、`baseline.staleEntriesSeverity`）：https://github.com/sverweij/dependency-cruiser/blob/main/doc/options-reference.md
- eslint-plugin-import no-cycle：https://github.com/import-js/eslint-plugin-import/blob/main/docs/rules/no-cycle.md
- eslint-plugin-boundaries dependencies：https://www.jsboundaries.dev/docs/rules/dependencies/
- Vite Features（不做型別檢查，另外跑 `tsc --noEmit`）：https://vite.dev/guide/features
- Next.js ESLint Plugin：https://nextjs.org/docs/app/api-reference/config/eslint
- Next.js TypeScript（`next-env.d.ts`、`.next/types`、`ignoreBuildErrors`）：https://nextjs.org/docs/app/api-reference/config/typescript
- Vitest Getting Started：https://vitest.dev/guide/
- Playwright Installation：https://playwright.dev/docs/intro
