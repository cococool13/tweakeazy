# TweakEazy (Win11 Gaming Toolkit)

PowerShell + batch toolkit for Windows 11 gaming PCs (manifest-tracked, reversible, no bundled binaries; `VERSION` is single source).

## Runtime constraint
- Developed on macOS, runs on Windows 11 only. Never claim runtime verification from macOS; mark changes "code-complete, runtime-pending" until `MANUAL-TEST-CHECKLIST.md` passes.

## Load on demand
- `GUIDE.md` (architecture/phases), `KNOWN-ISSUES.md` (open work + gaps), `CHANGELOG.md`, `MANUAL-TEST-CHECKLIST.md`, `BIOS-CHECKLIST.md`.

## Core invariants
1. **Risk tiers:** Every tweak declares `Safe`, `Advanced`, or `Security Trade-off` (exact spelling; never `Security-tradeoff`) and tags its `Run-Step`/`Phase` block in `APPLY-EVERYTHING.ps1`.
2. **Tracked writes:** All registry/service mutations use `lib/toolkit-state.ps1` helpers (`Set-ToolkitRegistryValue`, `Set-ToolkitServiceStartMode`, or `Set-Tracked*` wrappers) — raw `Set-ItemProperty` / `sc.exe config` bypasses revert.
3. **PowerShell 5.1 only:** No PS 7 syntax (no `? :`, `??`, `??=`, `&&`, `||`).
4. **No bundled binaries:** External tools (DDU, WinUtil) download at runtime and abort on SHA-256 mismatch against `versions.json`.
5. **Manifest contract:** `%ProgramData%\Win11GamingToolkit\state\manifest.json` keys populated by APPLY must be consumed by REVERT and verify. Every new opt-in tweak also ships a paired `enable-*`/`revert-*` sibling script.
6. **Self-check admin:** Every mutating `.ps1`/`.bat` calls `UI-RequireAdmin` (or `IsInRole(Administrator)`) at top. `launcher.ps1` exits 1 if not elevated.

## Scope & conventions
- Hard limits are only: PC boots after reboot and games still run. Previously declined FR33THY/Ultimate items in `KNOWN-ISSUES.md` are fair game if asked — ship opt-in only as standalone scripts (Apply All leaves `Security Trade-off` phases 9–10 off unless `-IncludeSecurityTradeoffs`).
- Anti-cheat header warning required for scripts touching VBS/HVCI/LSA-PPL/Spectre/kernel timer resolution.
- Pester invariants (`tests/invariants/`): never expand `$KnownGaps` to silence a regression; fix the script.
- `ShouldProcess` gates must sit OUTSIDE `& $UIStepAction` with `.GetNewClosure()` (reference: `5 registry tweaks/individual/configure-mmagent.ps1`).
- Never assign to PS automatic variables (`$matches`, `$pid`, `$profile`, `$error`, `$host`).
- `WaaSMedicSvc` on Win11 24H2/25H2 blocks SYSTEM `Start = 4` — warn, do not fail.
- Site deploy (Cohen-only): `just deploy-site`.
