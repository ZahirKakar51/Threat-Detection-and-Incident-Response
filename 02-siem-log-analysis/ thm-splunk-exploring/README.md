# THM — Splunk: The Basics

**Platform:** TryHackMe | SOC Level 1 Path  
**Analyst:** Mohammad Zahir | (ISC)² CC

---

## Lab Overview

Performed VPN log analysis in Splunk using SPL to identify suspicious
user activity and investigate connections by source IP, username, and
country filters.

---

## SPL Queries Executed

| Query | Purpose | Result |
|---|---|---|
| `index=vpn_logs \| spath \| search Source_ip="107.14.182.38" \| stats values(UserName) as UserName count` | Resolve IP to username | UserName: **Smith** — 26 events |
| `index=VPN_Logs \| spath \| search UserName="Maleena" \| stats count` | Count events for specific user | 60 events |
| `index=VPN_Logs \| spath \| search Source_Country!="France"` | Filter non-France connections | 2,814 events — full event structure visible |
| `index=VPN_Logs \| spath \| search Source_ip="107.3.206.58" \| stats count` | Count events for suspicious IP | 14 events |

---

## Key Findings

- IP `107.14.182.38` mapped to user **Smith** across 26 VPN events
- Full event fields confirmed: Company, Source_Country, Source_ip,
  UserName, action, port, protocol, source_state
- Non-France filter returned 2,814 events with structured JSON log data

---

## Skills Demonstrated

`SPL Query Writing` · `VPN Log Analysis` · `IP-to-User Resolution`  
`Field Filtering` · `spath JSON Parsing` · `Stats Aggregation`

---

## Project Artifacts

| File | Description |
|------|-------------|
| [vpn-ip-to-user-smith.png](./screenshots/vpn-ip-to-user-smith.png) | IP 107.14.182.38 resolved to user Smith — 26 events |
| [vpn-non-france-event-detail.png](./screenshots/vpn-non-france-event-detail.png) | Full VPN event structure — field reading and log parsing |
