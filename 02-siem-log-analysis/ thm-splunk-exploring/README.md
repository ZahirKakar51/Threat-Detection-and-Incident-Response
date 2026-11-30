# THM — Splunk: Exploring SPL

**Platform:** TryHackMe | SOC Level 1 Path  
**Analyst:** Mohammad Zahir | (ISC)² CC

---

## Lab Overview

Advanced SPL techniques applied to Windows Sysmon logs and VPN logs —
covering process analysis, user behavior profiling, geographic enrichment,
logon type classification, and statistical anomaly detection.

---

## SPL Queries Executed

| Query | Purpose | Result |
|---|---|---|
| `index=windowslogs \| fields host User Image Hostname SourceIp \| dedup SourceIp` | Deduplicate by SourceIp — 7 unique sources | dns.exe detected on Salena.Adam |
| `index=windowslogs \| regex Image="\.exe$"` | Filter all .exe process images | 4,176 events — svchost.exe dominant at 39.32% |
| `index=windowslogs \| fields Domain SourceProcessId TargetProcessId` | Process access chain mapping | 12,256 events — Micheal.Beaven hostname |
| `index=windowslogs EventID=1 \| table _time ParentProcessId ProcessId ParentCommandLine CommandLine \| reverse` | Process creation with parent chain | WMIC creating user Alberto with password paw0rd1 |
| `index=windowslogs \| top User limit=4` | Top 4 most active users | SYSTEM: 70 · Alberto: 24 · NETWORK SERVICE: 20 · James: 5 |
| `index=windowslogs \| rare User limit=3` | Least active users | James: 5 · NETWORK SERVICE: 20 · Alberto: 24 |
| `index=windowslogs \| stats count by EventID \| sort EventID` | EventID frequency distribution | 55 distinct EventIDs — EventID 10: 1,655 · EventID 7: 1,262 |
| `index=windowslogs \| chart count by User` | User activity bar chart | Alberto and SYSTEM visually dominant |
| `index=windowslogs \| iplocation DestinationIp \| stats count by Country` | Geo-enrich destination IPs | US: 22 · Canada: 1 · Germany: 1 |
| `index=windowslogs \| eval LogonTypeDesc=case(LogonType==3,"Network Logon",LogonType==5,"Service") \| stats count by LogonType LogonTypeDesc` | Classify logon types | Network Logon: 58 · Service: 12 |
| `index="vpnlogs" \| eventstats count as logins_by_user by user \| eventstats count as logins_by_user_country by user src_country \| eval country_freq=logins_by_user_country/logins_by_user \| where country_freq < 0.1 \| table _time user src_ip src_country country_freq` | Statistical rare-country login detection | **kbrown** from AU · **jsmith** from JP — both at 0.005 frequency |

---

## Critical Finding — Unauthorized User Creation

```
EventID: 1 (Process Creation)
Time: 2022-04-15 08:06:01
Command: "C:\windows\System32\Wbem\WMIC.exe" /node:WORKSTATION6
         process call create "net user /add Alberto paw0rd1"
Parent: wmiprvse.exe (WMI Provider Host)
```

WMIC used to create local user **Alberto** with password **paw0rd1** via
WMI — a known lateral movement and persistence technique.

---

## Statistical Anomaly Detection — Rare Country Logins

| User | Source IP | Country | Frequency |
|---|---|---|---|
| kbrown | 103.224.182.5 | Australia | 0.005 |
| jsmith | 103.5.140.67 | Japan | 0.005 |

Both users authenticated from countries representing less than 1% of
their total login history — high-confidence anomalies for investigation.

---

## Skills Demonstrated

`Advanced SPL` · `Sysmon Log Analysis` · `Process Chain Investigation`  
`WMIC Abuse Detection` · `User Behavior Analytics` · `IP Geolocation Enrichment`  
`Statistical Anomaly Detection` · `eval & eventstats` · `Threat Hunting`

---

## Project Artifacts

| File | Description |
|------|-------------|
| [windows-dedup-sourceip-dns.png](./screenshots/windows-dedup-sourceip-dns.png) | dedup by SourceIp — dns.exe on Salena.Adam host |
| [windows-wmic-user-creation.png](./screenshots/windows-wmic-user-creation.png) | WMIC creating user Alberto — unauthorized account creation |
| [windows-top-users.png](./screenshots/windows-top-users.png) | Top 4 users — Alberto behavioral anomaly visible |
| [windows-eventid-distribution.png](./screenshots/windows-eventid-distribution.png) | EventID frequency baseline — 55 distinct event types |
| [windows-user-activity-chart.png](./screenshots/windows-user-activity-chart.png) | Bar chart — user activity visualization |
| [windows-iplocation-country.png](./screenshots/windows-iplocation-country.png) | Geo-enrichment — destination IPs mapped to countries |
| [windows-logontype-eval.png](./screenshots/windows-logontype-eval.png) | eval classification — Network Logon vs Service logon types |
| [vpn-rare-country-login-detection.png](./screenshots/vpn-rare-country-login-detection.png) | Statistical detection — kbrown/jsmith rare-country logins flagged |
