# Windows Sysmon — Registry Run Key Persistence (Self-Run Lab)

**Platform:** Windows 10 + Sysmon (SwiftOnSecurity config)  
**Analyst:** Mohammad Zahir | (ISC)² CC

---

## Lab Overview

Created a registry Run-key entry for Notepad on my own machine, restarted, and
traced the full chain in Sysmon logs: entry created → program autostarted → entry
removed. Notepad is a harmless stand-in for the autostart persistence technique
attackers use. This is a self-run lab, not malware analysis.

---

## Steps

1. Installed Sysmon with the SwiftOnSecurity config
2. Added a Run-key entry named `TestNotepad` pointing to Notepad, using Regedit
3. Restarted the computer — Notepad opened automatically
4. Reviewed Sysmon → Operational in Event Viewer
5. Removed the entry

---

## Timeline

Times are Event Viewer local time (UTC+05:00). Sysmon's `UtcTime` field shows the same events in UTC.

| Time | Event | What it shows |
|---|---|---|
| 29 Dec 2026 06:04:19 | **Event 13** — Registry value set | `regedit.exe` wrote `TestNotepad` = `C:\Windows\System32\notepad.exe` |
| 30 Dec 2026 03:44:01 | **Event 1** — Process Create | `notepad.exe` started as `ZAHIRKAKAR\dell` with command line `"C:\Windows\System32\notepad.exe"` |
| 30 Dec 2026 03:44:51 | **Event 12** — Registry value deleted | `regedit.exe` removed `TestNotepad` |

---

## Creation Event — Key Fields

| Field | Value |
|---|---|
| RuleName | `T1060,RunKey` (older ATT&CK label; Run keys are now T1547.001) |
| EventType | SetValue |
| Image (who wrote it) | `C:\Windows\regedit.exe` |
| TargetObject | `HKU\<SID>\SOFTWARE\Microsoft\Windows\CurrentVersion\Run\TestNotepad` |
| Details (what will run) | `C:\Windows\System32\notepad.exe` |
| User | `ZAHIRKAKAR\dell` |

---

## Analyst Notes

- The Run-key write (Event 13) is the detection point. Event 1 confirms execution.
- A per-user Run key can be written by a normal user, so it is a common low-effort persistence spot.
- Legitimate software also writes Run entries, so compare the value name, the writing process and the target path.
- Detection ideas (not tested in a SIEM):
  - Alert on Event 12/13 where `TargetObject` contains `\CurrentVersion\Run` and `Image` is `regedit.exe`, `reg.exe` or `powershell.exe`
  - Correlate the registry write with a later Event 1 from the same path

---

## Limitations

- Single machine, one manual method (Regedit). `reg.exe` or PowerShell would also leave a command line in Event 1.
- About 21 h 40 min passed between creating the entry and the autostart captured here. The entry stayed in place until it was removed.
- The parent process of `notepad.exe` is not shown in the screenshot.

---

## Skills Demonstrated

`Sysmon Log Analysis` · `Windows Event Viewer` · `Registry Run Key Persistence (T1547.001)`  
`Event 1 / 12 / 13 Interpretation` · `Timeline Reconstruction`

---

## Project Artifacts

| File | Description |
|------|-------------|
| [sysmon-runkey-create-event13.png](./sysmon-runkey-create-event13.png) | Event 13 — Regedit creates `TestNotepad` Run entry |
| [sysmon-notepad-autostart-event1.png](./sysmon-notepad-autostart-event1.png) | Event 1 — `notepad.exe` starts automatically |
| [sysmon-runkey-delete-event12.png](./sysmon-runkey-delete-event12.png) | Event 12 — entry deleted (cleanup) |
