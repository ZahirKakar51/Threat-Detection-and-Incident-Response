# THM SOC L1 — SIEM Alert Reporting & Triage

**Platform:** TryHackMe | SOC Level 1 Path  
**Lab:** SOC L1 Alert Reporting  
**Analyst:** Mohammad Zahir | (ISC)² CC  
**Date:** 27 March 2025

---

## Lab Overview

Triaged live alerts inside a SIEM dashboard, investigated each alert using
available evidence, assigned verdicts, and documented analyst comments —
replicating real L1 SOC analyst workflow.

---

## Alerts Triaged

| Time | Alert | Severity | Verdict |
|------|-------|----------|---------|
| 19:10 | Web Scanning of Corporate Resources | Low | True Positive |
| 19:25 | Email Marked as Phishing after Delivery | Medium | True Positive |
| 19:56 | Spike of Domain Discovery Commands | Medium | Pending |

---

## Alert Investigation — Email Marked as Phishing after Delivery

| Field | Value |
|---|---|
| **Subject** | Important Update: Microsoft Teams Pricing Increase |
| **Sender** | Microsoft Support `<support@microsoft.com>` |
| **Recipient** | Eddie Huffman, IT Manager `<e.huffman@tryhackme.thm>` |
| **Body Keywords** | 600% price increase · urgent notice · download the report · read the details |
| **Attached File** | `REPORT.rar` |
| **Attached URLs** | None |
| **SPF Check** | Fail |
|
