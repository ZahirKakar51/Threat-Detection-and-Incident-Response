# THM — Elastic Stack: The Basics

**Platform:** TryHackMe | SOC Level 1 Path  
**Analyst:** Mohammad Zahir | (ISC)² CC

---

## Lab Overview

Investigated VPN connection logs (`vpn_connections` index, 31 Dec 2021 – 2 Feb 2022)
in Kibana using Discover (KQL) and Lens visualizations to identify failed
authentication activity and concentrated source IPs.

---

## Investigations

| Tool | Query / Filter | Purpose | Result |
|---|---|---|---|
| Discover | `Source_Country : "United States" and UserName : "Albert" OR "James"` | Filter VPN events by country and user | 161 hits |
| Lens (Table) | Filter `action: failed` · rows: top values of `UserName` | Identify who generates failed logins | **Simon — 274 failed records** |
| Lens (Bar horizontal) | Filter `NOT action: built` · axis: top values of `Source_ip` | Find source IPs behind non-built connections | `172.201.60.191` highest; most records fall under "Other" |

---

## Key Findings

- User **Simon** accounts for all 274 failed-action records in the table — a brute-force or credential-guessing candidate for follow-up
- `172.201.60.191` is the top source IP among non-`built` actions
- Available fields confirmed: `action`, `Company`, `EventTime`, `port`, `protocol`, `Source_Country`, `Source_ip`, `source_state`, `UserName`

---

## Skills Demonstrated

`Kibana Discover` · `KQL Querying` · `Kibana Lens Visualizations`  
`Failed Authentication Analysis` · `Source IP Profiling` · `Log Field Interpretation`

---

## Project Artifacts

| File | Description |
|------|-------------|
| [elastic-kql-us-albert-james.png](./elastic-kql-us-albert-james.png) | KQL search in Discover with expanded VPN event document |
| [elastic-failed-logins-simon.png](./elastic-failed-logins-simon.png) | Failed-action filter — Simon with 274 failed records |
| [elastic-top-source-ip.png](./elastic-top-source-ip.png) | Top source IPs for non-built VPN actions |
