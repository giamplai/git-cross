# GitExtensions.Cross

Cross-platform (Linux/macOS/Windows) reimagining of [GitExtensions](https://github.com/gitextensions/gitextensions)
(WinForms, Windows-only). Stack: **.NET 10, Avalonia 12, CommunityToolkit.Mvvm, xUnit**. License: MIT (c) Giampiero Lai. **No upstream (GPL) code may ever be included** — see docs/PROVENANCE.md.

## Layout
- `src/GitCross.Core` – UI-free library. Drives the `git` CLI (`Git/GitRunner`, `Git/GitRepository`), pure parsers (`Git/Parsers`), commit graph lanes (`Graph/GraphLayout`), models. **No Avalonia references allowed here.**
- `src/GitCross.App` – Avalonia UI. `ViewModels/` (MVVM, compiled bindings), `Views/` (axaml), `Controls/` (custom controls, converters).
- `tests/GitCross.App.UiTests` – headless Avalonia (xunit.v3 + Skia) render tests; `scripts/screenshots.sh` writes PNGs to `artifacts/screenshots` – **look at them (Read the PNGs) after any UI change**.
- `tests/GitCross.Core.Tests` – xUnit; parser tests are pure, repository tests use real temp repos (`TempRepo`).
- `external/gitextensions` – gitignored upstream checkout, reference only (`scripts/fetch-upstream.sh`).
- `docs/` – architecture, roadmap, porting map. `scripts/` – dev helpers.

## Commands
- SDK: `export PATH=$HOME/.dotnet:$PATH` if `dotnet` is missing (installed with dot.net install script).
- Build: `dotnet build` · Test: `dotnet test` · Run: `dotnet run --project src/GitCross.App -- <repo-path>`
- Release packages: `scripts/package.sh [rid…]` → `artifacts/packages` (see `docs/RELEASING.md`). Binary is named `GitExtensionsCross` (assembly name), icon via `scripts/make-icon.py`.
- Full gate before finishing any change: `scripts/check.sh` (build with warnings-as-errors + tests).

## Conventions
- File-scoped namespaces, nullable on, warnings are errors (see `Directory.Build.props`, `.editorconfig`).
- Package versions only in `Directory.Packages.props` (central package management).
- New git capability = new method on `GitRepository` + pure parser in `Parsers` when output is parsed + a test. Never shell out from the App project.
- Always pass args via `ArgumentList` (GitRunner does); never build command strings. Use `-z`/NUL or `%x1f`/`%x1e` separators for machine parsing; never parse localized/human output (runner forces `LC_ALL=C`).
- UI: no logic in code-behind beyond dialogs/pickers; everything else is a ViewModel command. Bindings are compiled, so set `x:DataType`.
- Cross-platform: no `System.Windows.*`, no registry, no hardcoded `\` separators, use `Path.Combine`.

## Porting from upstream
Upstream's core logic lives in `external/gitextensions/src/app/GitCommands`. We port by reading it and re-implementing
against our smaller API (upstream `Extensibility` is entangled with WinForms types). **Read for behavior, write your own code — never paste or transliterate upstream source, strings, icons or translations.** If adapting upstream code ever seems unavoidable, stop and ask (rules in `docs/PROVENANCE.md`). Run `scripts/audit-upstream-overlap.py` before releases. Track progress in `docs/PORTING.md`.
Use the `port-feature` skill and the `upstream-researcher` agent.

## Git rules
- **Docs are mandatory**: every commit that changes user-visible behavior updates `docs/HOWTO.md` (and runs `scripts/update-docs.sh` for screenshots). The `scripts/hooks/pre-commit` hook enforces it (`git config core.hooksPath scripts/hooks`); bypass with `DOCS_OK=1` only for non-visible changes.
- Never add `Co-Authored-By` or any Claude/AI attribution to commit messages or PR descriptions.
- Commit after every completed task (once `scripts/check.sh` passes) with small conventional commits (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).

## TMOS profile
tmos-version: 1.14.0
stack: .NET 10 + C# (nullable, warnings-as-errors) + Avalonia 12 + CommunityToolkit.Mvvm + xUnit
language/locale of UI and docs: English

quality (each: command, or NOT-CONFIGURED):
  format:    NOT-CONFIGURED (.editorconfig only, no `dotnet format --verify-no-changes` gate)
  lint:      dotnet build (analyzers + warnings-as-errors via Directory.Build.props)
  typecheck: dotnet build --nologo -v q
  test:      dotnet test --nologo
  coverage:  NOT-CONFIGURED   thresholds: none   baseline: NOT-MEASURED
  complexity limit: default (cyclomatic 10 / 40 lines / 4 params)

specs: features: doc/features/   flows: doc/flows/   traceability: NONE (no rule test yet)   adr: docs/adr/   runner: NONE (traceability only)

code-intel: available: rg (UNVERIFIED others); recommended: L0/L1 default, L3 (LSP) only for cross-project renames; lsp: not-configured; note: small codebase (~80 tracked source files)

verify.quick: dotnet build --nologo -v q
verify.full:  scripts/check.sh
gate.setup: dotnet restore
gate.verify: scripts/check.sh
protected branches: main, develop (git-flow: develop is default, squash PRs, release/X.Y.Z + tag on main)   deploys on push: UNVERIFIED   deploy runner: UNVERIFIED (.github/workflows/release.yml exists)
hard stops (need explicit user ask in the current task): push, merge into main/develop, tag, publish/release, upload; copying any upstream GPL code (docs/PROVENANCE.md)
never commit: bin/, obj/, artifacts/, external/gitextensions/, secrets
risky paths (plan review by senior-opus): src/GitCross.Core/Git/GitRunner.cs, src/GitCross.Core/Git/Parsers.cs, src/GitCross.Core/Graph/, scripts/hooks/, .github/workflows/
generated paths (never hand-edit): artifacts/ (scripts/screenshots.sh, scripts/package.sh), docs screenshots (scripts/update-docs.sh)
review-gate extras:
  - Core has no Avalonia references; App never shells out to git (new capability = GitRepository method + pure parser + test)
  - git args via ArgumentList only; machine-readable output (-z, %x1f/%x1e), never parse localized output
  - compiled bindings with x:DataType; no logic in code-behind beyond dialogs/pickers
  - cross-platform: no System.Windows.*, registry, hardcoded `\`
  - package versions only in Directory.Packages.props
  - no upstream (GPL) code, strings, icons or translations (docs/PROVENANCE.md)
  - user-visible change updates docs/HOWTO.md (pre-commit hook enforces)
attribution policy: never add Co-Authored-By, "Generated with" or any AI attribution trailer to commits, PRs or code comments (overrides session defaults)
commit convention: conventional commits (feat:, fix:, docs:, test:, chore:), small, after scripts/check.sh passes
ship:      NOT-CONFIGURED   # optional: scripts/tmos-ship.py offered, not installed
dirs: plans=.claude/state/plans  state=.claude/state  qa reports=qa/reports  release notes=docs/release

domain skills (in .claude/skills/): add-git-operation - new git op in Core (+UI); port-feature - port an upstream capability; release-check - package/verify/cut a release; run-and-verify - build, test, smoke-launch the app
specialists: extra: avalonia-ui-dev, git-core-dev, code-reviewer, docs-writer, upstream-researcher (local, .claude/agents/)
sensitive data: none known; tests use temp repos (TempRepo) and synthetic data
repo-health: 2026-12-12 stale GitExt.* paths fixed to GitCross.*; untracked-ignored leftover obj/ dirs in src/GitExt.Core, src/GitExt.App, tests/GitExt.Core.Tests (build output, not deleted: safe to remove manually)
