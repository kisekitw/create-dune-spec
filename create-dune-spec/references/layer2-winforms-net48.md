# Layer 2 tools for WinForms C# on .NET Framework 4.8

2026-12-21 對照 NuGet 套件內容和 Microsoft Learn 檢查過。版本是當天的最新穩定版，鎖定版本前再查一次。這台機器沒有 .NET 工具鏈，下面的範本都沒有實際編譯過。第一個加入檢查的 PR 要附上建置輸出。

## 專案格式決定設定方式

舊的 WinForms solution 通常用舊格式 `.csproj`。每個專案都要檢查（skill 步驟 0.4）。

| 項目 | 舊格式 `.csproj`（沒有 `Sdk` 屬性） | SDK 格式 `.csproj` |
| --- | --- | --- |
| .NET analyzer | 手動加 `Microsoft.CodeAnalysis.NetAnalyzers` NuGet 套件。屬性用 `<EffectiveAnalysisLevel>`，不是 `<AnalysisLevel>`。來源：https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview（"Enable code analysis in legacy projects"） | 設 `<EnableNETAnalyzers>true</EnableNETAnalyzers>`。.NET Framework 目標預設不開。同一頁。 |
| NuGet 套件 | 常是 `packages.config`。.NET Framework 專案 "currently default to packages.config"。來源：https://learn.microsoft.com/en-us/nuget/consume-packages/package-references-in-project-files | `PackageReference` |
| 共用設定 | `Directory.Build.props` 由 `Microsoft.Common.props` 匯入，對它底下資料夾的專案生效。來源：https://learn.microsoft.com/en-us/visualstudio/msbuild/customize-by-directory。舊格式專案會不會匯入 analyzer 的 `buildTransitive` 檔，沒有驗證。退路：把 `<Analyzer>` 和 `<AdditionalFiles>` 加到每個專案，或加到每個專案都會 import 的共用 `.targets`。 | 一樣，而且套件的 `build` / `buildTransitive` 會載入。 |

### packages.config 和 buildTransitive

拆開套件看過：`Microsoft.CodeAnalysis.BannedApiAnalyzers` 5.6.0、4.14.0 和 `Microsoft.CodeAnalysis.NetAnalyzers` 11.0.101 裡面都只有 `buildTransitive/`，沒有 `build/`。

NuGet 文件寫 `buildTransitive` 是 "PackageReference only"，而 `packages.config` 專案安裝套件時，NuGet 只會把 `\build` 裡的 `.props` / `.targets` 用 `<Import>` 加進專案檔。來源：https://learn.microsoft.com/en-us/nuget/concepts/msbuild-props-and-targets。

所以在 `packages.config` 專案裡：

- 套件的 `tools/install.ps1` 只會把 analyzer DLL 加進專案的 analyzer 參考（三個套件的 `install.ps1` 都看過）。
- `Directory.Build.props` 裡的 `<EffectiveAnalysisLevel>`、`<AnalysisMode>` 很可能不會生效，因為讀這些屬性的是套件的 `buildTransitive` 檔。
- 可靠的做法是在 `.editorconfig` 直接寫每條規則的嚴重度，例如 `dotnet_diagnostic.CA2211.severity = warning`。只要 analyzer DLL 有被專案參考，這樣寫就會生效。
- 建置後看輸出裡有沒有 CA2211 或 RS0030，確認 analyzer 真的有跑。

### 編譯器版本決定 analyzer 版本

拆開 analyzer DLL，讀它參考的 `Microsoft.CodeAnalysis` 版本：

| 套件 | DLL 參考的 Microsoft.CodeAnalysis | 最低 Visual Studio（來源：https://learn.microsoft.com/en-us/visualstudio/extensibility/roslyn-version-support） |
| --- | --- | --- |
| `Microsoft.CodeAnalysis.BannedApiAnalyzers` 5.6.0 | 4.12.0.0 | VS 2022 17.12 |
| `Microsoft.CodeAnalysis.NetAnalyzers` 11.0.101 | 4.14.0.0 | VS 2022 17.14 |
| `Microsoft.CodeAnalysis.BannedApiAnalyzers` 4.14.0（舊版，退路） | 3.11.0.0 | VS 2019 16.11 |

鎖定版本前，先查 repo 實際用的 Visual Studio、MSBuild、`csc.exe` 版本（skill 步驟 0.5）。

- VS 2022 17.14 以上：可以用上面兩個最新版。
- VS 2022 17.12 或 17.13：可以用 BannedApiAnalyzers 5.6.0，NetAnalyzers 11.0.101 可能載不起來，要找參考較舊 Roslyn 的 NetAnalyzers 版本，一樣拆 DLL 確認。
- 更舊（例如 VS 2019）：BannedApiAnalyzers 用 4.14.0。
- analyzer 載不起來時，建置會出現 CS8032 之類的載入警告，或規則完全沒有輸出。看到就換舊版，不要忽略。

## 工具

| 工具 | .NET Framework 4.8 的證據 | 擋住什麼 | Dune 規則 | 層 |
| --- | --- | --- | --- | --- |
| `.csproj` 之間的 `<ProjectReference>`，加上 C# 編譯器 | 專案 A 沒有參考專案 B，A 就用不了 B 的型別，建置失敗。MSBuild 會擋循環專案依賴：`MSB4160`、`MSB4251`，見 https://github.com/dotnet/msbuild/blob/main/src/Build/Resources/Strings.resx。但它擋不住有人新增一個禁止的 `<ProjectReference>`，要靠下面的檢查腳本或架構測試。 | 專案之間的分層方向 | 2 | 第 1 層 |
| `check-project-references.ps1`（本檔範本） | 讀每個 `.csproj` 的 `<ProjectReference>`，對照允許參考表和 baseline。只用 PowerShell 內建的 XML 讀取。沒有在 Windows 上跑過。 | 新增的禁止專案參考 | 2 | 第 2 層 |
| `Microsoft.CodeAnalysis.BannedApiAnalyzers` | 沒有 runtime 檔案的 analyzer 套件。`packages.config` 安裝時 `tools/install.ps1` 加 analyzer 參考。每個專案要加 `<AdditionalFiles Include="BannedSymbols.txt" />`。來源：https://github.com/dotnet/roslyn/blob/main/src/RoslynAnalyzers/Microsoft.CodeAnalysis.BannedApiAnalyzers/BannedApiAnalyzers.Help.md。能不能在 VDI 的編譯器載入，看上一節的版本表，並用一次建置證明。 | 編譯時禁止指定的 API，例如 `Application.DoEvents()`，或某個 static 全域狀態。回報 RS0030。 | 2, 3, 5 | 第 2 層 |
| `Microsoft.CodeAnalysis.NetAnalyzers` | 官方寫明可用於舊格式 .NET Framework 專案，見上表。CA2211 抓 public 或 protected、不是 const 或 readonly 的 static 欄位。來源：https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2211 | 讓看得到的可變 static 欄位變成 warning 或 error。 | 3 | 第 2 層（只涵蓋一部分） |
| `.editorconfig` 嚴重度 | `dotnet_diagnostic.<ID>.severity = error` 等。建置時套用。來源：https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/configuration-files | 把指定的 analyzer 規則變成建置錯誤。 | 2, 5 | 第 2 層 |
| `<TreatWarningsAsErrors>` / `<WarningsAsErrors>` | "All warning messages are instead reported as errors. The build process halts"。`<WarningsAsErrors>` 接受一串 ID。來源：https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-options/errors-warnings | 讓 warning 停掉建置。棕地只升 Dune 規則的 ID，不要升全部 warning。只在 baseline 清空後才加。 | 2 | 第 2 層 |
| `NetArchTest.Rules` 1.3.2 | 套件含 `lib/netstandard2.0`。README 寫 ".Net Standard 2.0 library that is compatible with .Net Framework 4.6.1 or better"。來源：https://www.nuget.org/packages/NetArchTest.Rules、https://github.com/BenMorris/NetArchTest。最後發版 2021-05-23。DLL 裡有 `PredicateList.GetTypes`、`TestResult.FailingTypes`、`TestResult.FailingTypeNames`。 | 命名空間或組件依賴禁止目標時，單元測試失敗。 | 2, 3 | 第 2 層 |
| `TngTech.ArchUnitNET` 0.13.5 | 套件含 `lib/net462` 和 `lib/netstandard2.0`。xUnit、NUnit、MSTestV2 擴充也都含 `lib/net462`。來源：https://www.nuget.org/packages/TngTech.ArchUnitNET。DLL 裡有 `GetObjects`。 | 同樣的工作，規則種類較多，例如方法呼叫。README 建議用 Debug 建置。 | 2, 3 | 第 2 層 |
| .NET Standard 2.0 在 .NET Framework 上 | .NET Framework 4.7.2、4.8、4.8.1 支援 .NET Standard 2.0。來源：https://learn.microsoft.com/en-us/dotnet/standard/net-standard | 上面兩個測試套件的基礎。 | | |

### CA2211 的範圍

CA2211 只檢查 `public` / `protected` 的可變 static 欄位。官方範例把 `private` static 欄位標成 "Satisfies rule"。它抓不到：

- `internal` / `private` static 欄位
- 可變的 static 屬性（例如 `public static X Current { get; set; }`）
- singleton（`static X Instance`）

這些要靠 BannedApiAnalyzers 指定成員，或架構測試找寫入點。inventory 要把它們全部列出來。

### BannedSymbols.txt 禁整個型別的問題

寫 `T:<命名空間>.<型別>` 會禁掉那個型別的所有使用，讀取也會被擋。擁有者以外的程式如果還需要讀這個值，就改成指定成員：

- 欄位：只禁 setter 不行，欄位沒有 setter，所以欄位本身被禁就連讀一起擋。比較好的做法是把欄位改成只有 getter 的屬性，再用 `P:` 或 `M:` 指定寫入的成員。
- 屬性 setter：`M:<命名空間>.<型別>.set_<屬性名>(<參數型別>)`
- 方法：`M:<命名空間>.<型別>.<方法名>(<參數型別>)`

確切的成員 ID 以建置輸出或 IDE 顯示的為準，加進去後故意寫一次違規，確認會報 RS0030，讀取不會報。

### 自動產生的檔案和 WinForms 檔案

WinForms 專案裡有 `*.Designer.cs`（Form 設計工具產生）、`Settings.Designer.cs`、`Resources.Designer.cs`、`*.resx`、`app.config`。

- BannedApiAnalyzers 預設會掃自動產生的程式碼。要關掉，在 `.globalconfig` 寫 `dotnet_banned_api_analyzer.exclude_generated_code = true`。來源：BannedApiAnalyzers 說明文件。
- 一般的 .NET code analyzer（NetAnalyzers）預設跳過自動產生的檔案，例如檔名結尾是 `.designer.cs` 的檔案。來源：https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/configuration-files，"Exclude generated code"。
- 所以同一份 `.Designer.cs`，RS0030 可能會報，CA2211 不會報。設計工具重新產生檔案時，裡面的內容也可能被改掉。
- `app.config` 和 `*.resx` 不是 C# 程式碼，analyzer 不會看。`Settings.Default` 的設定值如果是共用狀態，要在 inventory 裡另外列出讀寫它的程式碼。
- 規格書要寫明每個檢查對這些檔案的處理方式，不要預設它們會被檢查。

## 範本

把每個 `<...>` 換成 `docs/dune/repo-inventory.md` 裡的名稱。

### Directory.Build.props，PR 1（只報 warning）

適用舊格式，`packages.config` 或 `PackageReference`。PR 1 不放 `<WarningsAsErrors>`，舊程式的違規只會是 warning，建置維持綠燈。

```xml
<Project>
  <PropertyGroup>
    <!-- 舊格式用 EffectiveAnalysisLevel，不用 AnalysisLevel。packages.config 專案很可能不會讀到，見上文 -->
    <EffectiveAnalysisLevel>9</EffectiveAnalysisLevel>
  </PropertyGroup>
  <ItemGroup>
    <AdditionalFiles Include="$(MSBuildThisFileDirectory)BannedSymbols.txt" />
  </ItemGroup>
</Project>
```

### Directory.Build.props，升成 error（之後的 PR）

某個檢查的 baseline 清空後，才在另一個 PR 加上這一段，只升那個規則的 ID：

```xml
<Project>
  <PropertyGroup>
    <!-- 例：CA2211 的 baseline 清空後才加 -->
    <WarningsAsErrors>$(WarningsAsErrors);CA2211</WarningsAsErrors>
  </PropertyGroup>
</Project>
```

RS0030 的 baseline 清空後，再加 `;RS0030`。加完故意留一個違規，確認建置失敗。

analyzer 套件照 repo 現在加套件的方式加到每個專案。`packages.config` 用 Visual Studio 的 `Install-Package` 或 repo 的 restore 指令。`PackageReference` 加：

```xml
<ItemGroup>
  <PackageReference Include="Microsoft.CodeAnalysis.NetAnalyzers" Version="<依版本表選>" PrivateAssets="all" />
  <PackageReference Include="Microsoft.CodeAnalysis.BannedApiAnalyzers" Version="<依版本表選>" PrivateAssets="all" />
</ItemGroup>
```

如果 `Directory.Build.props` 沒有套到某個舊格式專案，或那裡的 `AdditionalFiles` 被忽略，就把同樣的內容加到每個 `.csproj`，放在最後的 import 之前，並記在規格書裡。

### .editorconfig

PR 1 全部 warning：

```ini
root = true

[*.cs]
# RS0030：用到禁用 API。先 warning，baseline 清空後改 error。
dotnet_diagnostic.RS0030.severity = warning
# CA2211：看得到的可變 static 欄位。先 warning，baseline 清空後改 error。
dotnet_diagnostic.CA2211.severity = warning
```

`packages.config` 專案一定要寫這兩行，不能只靠 `<EffectiveAnalysisLevel>`。

repo 已經有根目錄的 `.editorconfig` 就不要再寫 `root = true`，把這些行加進去。

### .globalconfig

```ini
is_global = true

# 只有在決定不檢查 Designer 檔時才加。預設會檢查。
# dotnet_banned_api_analyzer.exclude_generated_code = true
```

`.globalconfig` 要被專案當成 `<AdditionalFiles>` 或 `<EditorConfigFiles>` 讀到才生效。舊格式 `packages.config` 專案要確認這點，沒讀到就在規格書寫明。

### BannedSymbols.txt

```txt
// 格式：documentation comment ID ; 建置時顯示的訊息
M:System.Windows.Forms.Application.DoEvents();Use the feature's own async or timer path. See docs/dune-spec.md rule 2.
```

repo 自己的型別等 inventory 找出來再加。能指定寫入的成員就指定成員，例如 `M:<RootNamespace>.AppState.set_CurrentUser(System.String)`。只有確定連讀取都不允許時才寫 `T:<RootNamespace>.GlobalState`。

### 專案參考檢查腳本 tools/dune/check-project-references.ps1

允許參考表 `tools/dune/allowed-project-references.json`，key 是來源專案檔名（不含副檔名），值是它可以參考的專案：

```json
{
  "<UiProject>": ["<FeatureLib>", "<DataLib>"],
  "<FeatureLib>": ["<DataLib>"],
  "<DataLib>": []
}
```

baseline `tools/dune/project-reference-baseline.txt`，一行一筆目前已存在的違規，格式 `來源 -> 目標`：

```txt
<DataLib> -> <UiProject>
```

```powershell
param(
    [string]$Root = (Resolve-Path (Join-Path $PSScriptRoot "..\..")).Path,
    [switch]$FailOnBaseline
)
$ErrorActionPreference = "Stop"
$map = Get-Content (Join-Path $PSScriptRoot "allowed-project-references.json") -Raw | ConvertFrom-Json
$baselinePath = Join-Path $PSScriptRoot "project-reference-baseline.txt"
$baseline = @()
if (Test-Path $baselinePath) {
    $baseline = Get-Content $baselinePath | Where-Object { $_.Trim() -ne "" -and -not $_.StartsWith("#") } | ForEach-Object { $_.Trim() }
}

$newViolations = @()
$baselineHits = @()
Get-ChildItem -Path $Root -Recurse -Filter *.csproj | Where-Object { $_.FullName -notmatch "[\\/]packages[\\/]" } | ForEach-Object {
    $from = $_.BaseName
    if ($null -eq $map.PSObject.Properties[$from]) {
        $newViolations += "$($_.FullName): project '$from' is not in allowed-project-references.json"
        return
    }
    [xml]$xml = Get-Content $_.FullName
    $refs = $xml.SelectNodes("//*[local-name()='ProjectReference']")
    foreach ($r in $refs) {
        $to = (($r.GetAttribute("Include") -split '[\\/]')[-1]) -replace '\.csproj$', '' 
        if (@($map.$from) -contains $to) { continue }
        $pair = "$from -> $to"
        if ($baseline -contains $pair) { $baselineHits += $pair } else { $newViolations += "$($_.FullName): $pair" }
    }
}

$baselineHits | ForEach-Object { Write-Host "baseline: $_" }
$newViolations | ForEach-Object { Write-Host "NEW forbidden reference: $_" }
if ($newViolations.Count -gt 0) { exit 1 }
if ($FailOnBaseline -and $baselineHits.Count -gt 0) { exit 1 }
exit 0
```

用法：CI 跑 `powershell -ExecutionPolicy Bypass -File tools/dune/check-project-references.ps1`。PR 1 先把目前的違規寫進 baseline，之後每修一筆就刪一筆。baseline 清空後加 `-FailOnBaseline`。

限制：
- 只看 `<ProjectReference>`。用 `<Reference>` 加 `<HintPath>` 直接指向別的組件輸出的情況看不到，那種要用架構測試補。
- 允許參考表沒列到的新專案會被當成違規，這是故意的，逼新專案先決定它屬於哪一層。
- 把一筆加進 baseline 或允許參考表，就是規則 5 的例外，要走架構審查。
- 這支腳本沒有在 Windows PowerShell 上跑過。

### 架構測試骨架，NetArchTest.Rules，MSTest

```csharp
using System.Collections.Generic;
using System.Linq;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using NetArchTest.Rules;

[TestClass]
public class LayerRules
{
    // 換成 inventory 裡的真實命名空間。
    private static readonly string[] UiNamespaces = { "<UiRootNamespace>" };
    private static readonly string[] LowerNamespaces = { "<DataRootNamespace>" };

    // PR 1 記錄的目前違規。每一筆是「來源型別 -> 禁止目標」，不是只有型別名。
    // 之後的 PR 修好一筆就刪一筆。新增或擴大 baseline 要走架構審查（規則 5）。
    private static readonly HashSet<string> Baseline = new HashSet<string>
    {
        // "<DataRootNamespace>.OldRepository -> <UiRootNamespace>",
    };

    [TestMethod]
    public void LowerLayersDoNotDependOnUi()
    {
        foreach (var lower in LowerNamespaces)
        {
            var selected = Types.InAssembly(typeof(<TypeInLowerAssembly>).Assembly)
                .That().ResideInNamespace(lower)
                .GetTypes()
                .ToList();

            // 命名空間或組件寫錯時，選到 0 個型別，測試要失敗，不能默默通過。
            Assert.IsTrue(selected.Count > 0,
                "No types selected in namespace " + lower + ". Check the namespace and assembly.");

            foreach (var ui in UiNamespaces)
            {
                var result = Types.InAssembly(typeof(<TypeInLowerAssembly>).Assembly)
                    .That().ResideInNamespace(lower)
                    .ShouldNot().HaveDependencyOn(ui)
                    .GetResult();

                // 每個禁止目標分開檢查，baseline 用成對的 key。
                var failing = (result.FailingTypeNames ?? Enumerable.Empty<string>())
                    .Select(n => n + " -> " + ui)
                    .ToList();

                var newViolations = failing.Where(k => !Baseline.Contains(k)).ToList();
                Assert.AreEqual(0, newViolations.Count, "New violations: " + string.Join(", ", newViolations));

                // baseline 裡已經修好的項目要刪掉，否則 baseline 只會越積越多。
                var stale = Baseline.Where(k => k.EndsWith(" -> " + ui) && !failing.Contains(k)).ToList();
                Assert.AreEqual(0, stale.Count, "Fixed baseline entries, remove them: " + string.Join(", ", stale));
            }
        }
    }
}
```

用 repo 現有的測試框架和斷言寫法。測試專案要參考它檢查的組件，那些組件要先建置。

為什麼不用只記型別名的 baseline：如果 baseline 只寫 `"OldRepository"`，這個型別之後再新增另一個禁止依賴，還是會被當成舊違規放行。改成「來源型別 -> 禁止目標」成對記錄，並且每個禁止目標分開跑一次，新的目標就會被抓到。剩下的限制：同一個目標命名空間裡，舊型別再多依賴幾個新型別，成對 baseline 也看不出來。要更嚴，就把目標寫到型別層級，或改用 ArchUnitNET 列出實際依賴的型別。

故意把 `LowerNamespaces` 改成不存在的命名空間跑一次，確認測試失敗。

ArchUnitNET 也一樣：先用 `ArchRuleDefinition.Types().That()...GetObjects(architecture)` 取得選到的型別，斷言數量大於 0，再檢查規則。

### 規則 1 和規則 4

這份檔案沒有能機械檢查「新功能有沒有放在自己的資料夾」或「新功能有沒有改共用根檔案」的工具。所以規則 1、4 目前靠 scaffold skill、資料夾慣例和 Copilot 說明，屬於第 3 層（軟）。規格書要如實標出來。可以考慮的第 2 層做法，例如 CI 比對 PR 有沒有修改列出的共用根檔案，要先寫出來並跑過才算。

## 盤點這個 solution（skill 步驟 1 的 WinForms 細項）

- **專案。** 每個 `.csproj` 記：路徑、`<AssemblyName>`、`<RootNamespace>`、`<TargetFrameworkVersion>`、`<OutputType>`。分成：WinForms UI（參考 `System.Windows.Forms`，或有 `<SubType>Form</SubType>` / `UserControl` 檔）、library、沒有畫面的執行檔、測試專案（參考 MSTest、NUnit 或 xUnit）、其他。
- **專案格式。** 舊格式：根元素 `<Project>` 沒有 `Sdk` 屬性，並 import `$(MSBuildToolsPath)\Microsoft.CSharp.targets`。SDK 格式：`<Project Sdk="Microsoft.NET.Sdk...">`。NuGet 格式：專案旁邊有 `packages.config`，或專案檔裡有 `<PackageReference>`。
- **建置環境版本。** Visual Studio 版本、MSBuild 版本、`csc.exe` 版本。analyzer 套件版本照上面的版本表選。查不到就寫「未知」。
- **參考關係圖。** 列出每個 `<ProjectReference>`，以及透過 `<HintPath>` 指向 solution 內其他組件的 `<Reference Include="X">`。做成表格：來源、目標、種類。標出往上的參考（library 參考 UI 專案或 UI 組件）、循環（MSBuild 會擋循環專案依賴 `MSB4160`，還是檢查一下）、UI 專案參考其他 UI 專案。
- **God Form 和共用根檔案。** 每個 Form 算 `.cs` 的行數（不算 `.Designer.cs`），列出最大的 10 個。找很多功能都會改的共用檔：名稱像 `Global`、`Common`、`AppState`、`Helper`、`Util`、`Manager` 的 `static` 類別；依畫面名稱、選單 id 或 Form 型別分支的 `switch` / `if` 串；註冊 Form 或選單項目的中央清單。
- **持久狀態和寫入者。** 找不是 `readonly` 或 `const` 的 `public static`、`internal static`、`private static` 欄位和 static 屬性、static singleton（`static X Instance`）、寫入 `Settings.Default` 的地方、寫入共用設定或資料庫旗標的地方。每個都列出所有寫入它的檔案。超過一個檔案寫入，就是規則 3 在那裡被打破。
- **容易寫壞的寫法。** 算 `Application.DoEvents()`、`dynamic`、非 UI 類別直接碰 UI 控制項（library 專案裡用到 `System.Windows.Forms` 型別）的次數。每個專案分別報。
- **自動產生的檔案。** 列出 `*.Designer.cs`、`Settings.Designer.cs`、`Resources.Designer.cs`、`*.resx`、`app.config`，並記下哪些裡面有寫入共用狀態或呼叫 `DoEvents`。
- **現有的防護。** 現有的 `Directory.Build.props`、`Directory.Build.targets`、`.editorconfig`、`.globalconfig`、`BannedSymbols*.txt`、`<Analyzer>` 項目、analyzer 套件、`<TreatWarningsAsErrors>`、`<WarningsAsErrors>`、架構測試專案。
