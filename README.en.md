# Windows persistence-point drill · windows-persistence-drill

A purple-team self-check kit: plant 14 inert markers on the known Windows persistence points, then measure how many your audit script / EDR / cleaner actually detects, how many it removes, and whether removal leaves side effects. Score the three numbers separately.

**Windows only · PowerShell 5.1 / 7 · no dependencies · MIT · admin required for 4 points**

Companion repo: <https://github.com/benben858588/windows-app-footprint> (audit + removal + uninstaller self-test). This repo holds only the drill probe and the method doc, split out from the main repo.

## Is this for you?

**Yes, if you** ship a Windows client with a service / autostart / watchdog and want evidence about what an uninstall really leaves behind, or you build EDR / cleaning tools and need a measurable detection-coverage number instead of "it should catch it".

**No, if you** want to attack machines you do not own. Every payload is `cmd.exe /c exit 0` (no network, no side effect) and every object carries the `PTProbe-` prefix. **Run it only on your own device or an isolated VM.** It deliberately ships no recipe for hidden scheduled tasks, COM extensions or kernel drivers (see section 3 of `red-team-drill.md`).

## Usage

```powershell
.\purple_probe.ps1 -Action plant -DryRun          # preview, writes nothing
.\purple_probe.ps1 -Action plant -IncludePrivileged   # P05/P06/P07/P14 need admin (one UAC)
.\purple_probe.ps1 -Action status                 # 14 x PRESENT/missing + the missed IDs
.\purple_probe.ps1 -Action clean                  # remove and verify each point
```

## Measured (2026-12-19, own laptop)

- First pass scored only **79%** detection: the audit matched registry *value data* only, while the marker's value name was `PTProbe-01` and its data was `cmd.exe /c exit 0`. Matching **value name OR value data** is the correct rule; that failure mode is real-world (value name = product name, command = `rundll32` / `mshta`).
- After the fix: **detection 14/14, removal 14/14, zero markers left across HKCU / HKLM / HKCR, no side effects** (the user's 14 existing `Run` entries verified name-by-name, `.htm` fallback association untouched).
- Third round drilled a real in-house tool with a watchdog; see section 9 of `red-team-drill.md`, including the non-elevated vs elevated visibility table.

MIT. Keep this section and `LICENSE` when redistributing.