# 02 — SIEM & Log Analysis

**Analyst:** Mohammad Zahir | (ISC)² CC  
**Platform:** TryHackMe SOC Level 1 Path

---

## Overview

Hands-on SIEM work across three labs — alert triage, VPN log analysis,
and advanced SPL query writing against Windows Sysmon and VPN datasets.

---

## Labs

| Folder | Focus | Key Skill |
|---|---|---|
| [`thm-soc-l1-alert-reporting/`](./thm-soc-l1-alert-reporting/) | SIEM alert triage — phishing, web scanning, domain discovery | True/False Positive classification |
| [`thm-splunk-basics/`](./thm-splunk-basics/) | VPN log analysis — IP resolution, user filtering, country queries | SPL fundamentals, spath parsing |
| [`thm-splunk-exploring/`](./thm-splunk-exploring/) thm-splunk-exploring | Windows Sysmon analysis — process chains, user behavior, anomaly detection | Advanced SPL, WMIC abuse detection |
| [`thm-elastic-stack-basics/`](./thm-elastic-stack-basics/) | Kibana Discover and Lens on VPN logs — failed logins, source IP profiling | KQL, Elastic visualization |

---

## Critical Findings Across Labs

- **Phishing email** — SPF/DKIM both failed · REPORT.rar attachment · IT Manager targeted
- **WMIC user creation** — `net user /add Alberto paw0rd1` via WMI on WORKSTATION6
- **Rare-country login anomaly** — kbrown (AU) · jsmith (JP) flagged at 0.005 frequency

---

## Skills Demonstrated

`Splunk SPL` · `Alert Triage` · `VPN Log Analysis` · `Windows Sysmon Analysis`  
`WMIC Abuse Detection` · `Statistical Anomaly Detection` · `IP Geolocation Enrichment`  
`eval & eventstats` · `Phishing Email Analysis` · `SPF/DKIM Header Inspection`
