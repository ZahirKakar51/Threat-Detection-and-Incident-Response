
# 02 — SIEM & Log Analysis

**Analyst:** Mohammad Zahir | (ISC)² CC  
**Platform:** TryHackMe SOC Level 1 Path + self-run labs

---

## Overview

Hands-on log analysis across six labs — SIEM alert triage, Splunk and Elastic
queries, command-line log analysis, and Sysmon host-based detection.

---

## Labs

| Folder | Focus | Key Skill |
|---|---|---|
| [`thm-soc-l1-alert-reporting/`](./thm-soc-l1-alert-reporting/) | SIEM alert triage — phishing, web scanning, domain discovery | True/False Positive classification |
| [`thm-splunk-basics/`](./thm-splunk-basics/) | VPN log analysis — IP resolution, user filtering, country queries | SPL fundamentals, spath parsing |
| [`thm-splunk-exploring/`](./thm-splunk-exploring/) | Windows Sysmon analysis — process chains, user behavior, anomaly detection | Advanced SPL, WMIC abuse detection |
| [`thm-elastic-stack-basics/`](./thm-elastic-stack-basics/) | Kibana Discover and Lens on VPN logs — failed logins, source IP profiling | KQL, Elastic visualization |
| [`linux-cli-log-analysis/`](./linux-cli-log-analysis/) | SSH auth log analysis with grep, awk, sort, uniq | Command-line log triage |
| [`windows-sysmon-persistence-lab/`](./windows-sysmon-persistence-lab/) | Registry Run-key persistence traced in Sysmon (Events 1, 12, 13) | Host log analysis, persistence detection |

---

## Critical Findings Across Labs

- **Phishing email** — SPF/DKIM both failed · REPORT.rar attachment · IT Manager targeted
- **WMIC user creation** — `net user /add Alberto paw0rd1` via WMI on WORKSTATION6
- **Rare-country login anomaly** — kbrown (AU) · jsmith (JP) flagged at 0.005 frequency
- **Run-key persistence (self-run lab)** — `regedit.exe` created `TestNotepad` → `notepad.exe` autostarted → entry removed

---

## Skills Demonstrated

`Splunk SPL` · `Elastic KQL` · `Alert Triage` · `VPN Log Analysis` · `Windows Sysmon Analysis`  
`WMIC Abuse Detection` · `Registry Persistence Detection` · `Statistical Anomaly Detection`  
`IP Geolocation Enrichment` · `eval & eventstats` · `grep / awk / sort / uniq`  
`Phishing Email Analysis` · `SPF/DKIM Header Inspection`
