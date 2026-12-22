# create-dune-spec

[![VS Code Copilot Skill](https://img.shields.io/badge/VS%20Code-Copilot%20Skill-007ACC)](https://code.visualstudio.com/docs/copilot/customization/custom-instructions)
[![Stacks](https://img.shields.io/badge/Stacks-WinForms%20.NET%204.8%20%7C%20React%20TS%20%7C%20Any-2EA44F)](#supported-tech-stacks)
[![Method](https://img.shields.io/badge/Method-Dune%205%20Rules-6E40C9)](create-dune-spec/references/dune-method.md)

A tech-stack-agnostic VS Code GitHub Copilot skill that inspects your repository, detects its tech stack, and generates a concrete, repo-specific **Dune** implementation spec (`docs/dune-spec.md`), Copilot instruction files, and proposed Layer 2 mechanical checks.

> **Read-only by default:** The skill never modifies product code, project files, or CI pipelines until you review and approve the generated proposal.

---

## Why `create-dune-spec`?

The [Dune method](create-dune-spec/references/dune-method.md) defines five architectural rules so that the easiest way to change a codebase is also the right way. In practice, pasting an abstract method document into an AI agent fails on real repositories:

- **Brownfield repos already have violations.** Turning on strict rules on day one breaks the build immediately unless PR 1 starts with warnings or a tracked baseline.
- **Tooling differs wildly by stack.** What enforces boundaries in a `.NET Framework 4.8` WinForms solution (`packages.config`, `.csproj` references, Roslyn analyzers, `NetArchTest`) is completely different from a React + TypeScript repo (`dependency-cruiser`, ESLint flat config, `tsc --noEmit`).
- **Soft rules get forgotten.** Rules written only in prose (Layer 3) or PR comments (Layer 4) eventually drift unless backed by compiler, linter, dependency, or CI checks (Layer 2).

`create-dune-spec` follows the **"interview the repo, not the user"** pattern: it inspects your actual repository first, grounds every path and command in real files, and outputs an actionable migration plan tailored to your codebase.

---

## How It Works

```mermaid
flowchart LR
    A["Invoke /create-dune-spec"] --> B["Step 0: Detect Stack & Repo Type\n(Brownfield vs Greenfield)"]
    B --> C["Load Matching Layer 2 Guide\n(WinForms .NET 4.8 / React TS / Generic)"]
    C --> D["Inventory Repo & Run Baseline Build\n(path:line evidence)"]
    D --> E["Map Dune 5 Rules to Layers 1-4\n& Design PR 1 / PR 2+ Migration"]
    E --> F["Write docs/dune-spec.md\n& docs/dune/proposed/"]
    F --> G["Developer Review & Approval"]
```

---

## Supported Tech Stacks

| Detected Repository Profile | Layer 2 Reference Loaded | Key Mechanical Checks Covered |
| --- | --- | --- |
| `*.sln` / `*.csproj`, WinForms, `.NET Framework 4.8` | [`references/layer2-winforms-net48.md`](create-dune-spec/references/layer2-winforms-net48.md) | Roslyn analyzers (`CA2211`, `BannedApiAnalyzers` with VS/Roslyn version matrix), `.editorconfig` / `.globalconfig` (including `.Designer.cs` handling), `.csproj` `<ProjectReference>` check script, `NetArchTest` pair-level baseline |
| `package.json`, React + TypeScript (`Vite`, `Next.js`, `CRA`, etc.) | [`references/layer2-react-ts.md`](create-dune-spec/references/layer2-react-ts.md) | `dependency-cruiser` (cycles, layer direction, entry-point imports, `--baseline` / `--ignore-known`, non-zero module guard), ESLint flat config (`no-restricted-imports`, `no-restricted-syntax`, `no-restricted-globals`, bulk suppressions), `tsc --noEmit` |
| Any other stack (Python, Go, Java, `.NET 8+`, Vue, Rust, etc.) | Built-in Step 0.3 in [`SKILL.md`](create-dune-spec/SKILL.md) | Discovers existing compiler, type checker, linter, test runner, and CI scripts in the repo, maps each Dune rule honestly across Layers 1-4, and marks unverified steps explicitly |

Monorepos with multiple stacks are handled by splitting the generated spec into per-stack sections.

---

## Quick Start

### 1. Install the skill into your target repository

Copy the `create-dune-spec/` directory into `.github/skills/` in the repository you want to govern:

**macOS / Linux:**

```bash
mkdir -p /path/to/your-repo/.github/skills
cp -R create-dune-spec /path/to/your-repo/.github/skills/create-dune-spec
```

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force -Path "C:\path\to\your-repo\.github\skills" | Out-Null
Copy-Item -Recurse -Force ".\create-dune-spec" "C:\path\to\your-repo\.github\skills\create-dune-spec"
```

After copying, your target repository should contain:

```text
<your-repo>/.github/skills/create-dune-spec/
├── SKILL.md
└── references/
    ├── dune-method.md
    ├── dune-spec.template.md
    ├── layer2-winforms-net48.md
    └── layer2-react-ts.md
```

### 2. Run it in VS Code Copilot Chat

Open your target repository in VS Code and run:

```text
/create-dune-spec
```

`SKILL.md` sets `disable-model-invocation: true`, so Copilot will only run this skill when you explicitly invoke `/create-dune-spec`.

---

## What It Generates

All outputs are written as proposals and evidence logs without touching your product code:

| Output Path | Purpose |
| --- | --- |
| `docs/dune/repo-inventory.md` | Grounded inventory of projects, entry points, shared state, generated files, and CI commands, citing exact `path:line` evidence |
| `docs/dune/baseline-build.txt` | Actual output of the baseline build and test run (or an explicit note if the current environment cannot build the repo) |
| `docs/dune-spec.md` | Repo-specific Dune spec: detected stack, target layering, Layer 1-4 enforcement matrix for all 5 rules, PR 1 / PR 2+ migration plan, atomic history & red-build policy, and product verification plan |
| `docs/dune/proposed/` | Proposed Layer 2 configuration files and Copilot instruction files (`.github/copilot-instructions.md`, `.github/instructions/*.instructions.md`, skills) ready for review |

---

## Core Design Principles

1. **Four Layers of Force, labeled honestly:**
   - **Layer 1 (Architecture / Project Structure):** Hardest; impossible to violate by construction.
   - **Layer 2 (Compiler / Linter / Dependency Rules / Arch Tests / CI):** Hard; fails the build.
   - **Layer 3 (Copilot Skills / Instructions / Style Guides):** Soft; agents can forget them.
   - **Layer 4 (Human PR Review):** Weakest; relies on reviewer memory.
   - Rules without mechanical checks (often Rules 1 and 4) are explicitly labeled as Layer 3 (soft) rather than falsely claimed as enforced.
2. **Groundedness:** Never invent paths, CLI flags, or config options. Commands are copied from the repo's real CI/scripts and marked `未驗證` if they could not be executed in the current environment.
3. **Brownfield-safe rollout:** Existing repositories start PR 1 with warnings or tracked baselines so existing code does not block adoption, and tighten in PR 2+. Baseline additions require architecture review so allowlists do not silently grow.
4. **Product verification included:** Covers both structural `doctor` checks and real product verification (headless browser/Playwright for web apps, real desktop session / UI harness for WinForms, plus a maintained Feature Map).

---

## Repository Structure

```text
.
├── README.md
└── create-dune-spec/
    ├── SKILL.md
    └── references/
        ├── dune-method.md            # Unmodified upstream Dune method specification
        ├── dune-spec.template.md     # Stack-agnostic spec template
        ├── layer2-winforms-net48.md  # Layer 2 tooling guide for WinForms / .NET Framework 4.8
        └── layer2-react-ts.md        # Layer 2 tooling guide for React / TypeScript
```

---

## Adding Support for Another Stack

Contributions adding a new `references/layer2-<stack>.md` (for example Go, Python, Java/Spring, or `.NET 8+`) are welcome:

1. Create `create-dune-spec/references/layer2-<stack>.md` covering:
   - Stack detection signals and toolchain/compiler version checks
   - Concrete Layer 2 enforcement options mapped to Dune Rules 1-5 (and honest Layer 3 labels where no mechanical check exists)
   - Brownfield baseline / warning-first strategy (with a non-empty target guard so misconfigured rules cannot pass vacuously)
   - Generated or framework-owned files that must be excluded or handled specially
   - Product verification commands and Feature Map guidance
   - Official documentation links for every rule name, CLI flag, and config option cited
2. Add the new stack row to the routing table and detection step in `create-dune-spec/SKILL.md`.
3. Verify your config snippets against a real minimal fixture and note any environment-specific items that were not runtime-tested.

---

## Credits & References

- **Dune Method:** [`Dahhrk/dark-factory/docs/dune-method.md`](https://github.com/Dahhrk/dark-factory/blob/main/docs/dune-method.md) (included unmodified in `create-dune-spec/references/dune-method.md`)
- **VS Code Copilot Customization:** [Custom instructions & Agent Skills reference](https://code.visualstudio.com/docs/copilot/customization/custom-instructions)
