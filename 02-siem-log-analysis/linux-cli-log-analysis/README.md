# Linux CLI — SSH Authentication Log Analysis

**Platform:** Linux (WSL) | Practice log: `auth_practice.log`  
**Analyst:** Mohammad Zahir | (ISC)² CC

---

## Lab Overview

Analysed an SSH authentication log from the command line to identify failed
logins, targeted usernames, and the difference between legitimate and
suspicious sources. The log is a practice dataset, not production data.

---

## Commands Executed

| Command | Purpose | Result |
|---|---|---|
| `head -n 20 auth_practice.log` | Read log structure | Fields: timestamp, host, sshd PID, event, user, source IP, port |
| `grep -c "Failed password" auth_practice.log` | Count failed logins | **138** |
| `grep -ic "root" auth_practice.log` | Count lines mentioning root (case-insensitive) | **55** |
| `grep "invalid user" auth_practice.log \| awk '{print $11}' \| sort \| uniq -c \| sort -nr` | Rank usernames tried against non-existent accounts | user 17 · ubuntu 14 · postgres 13 · oracle 12 · guest 10 · admin 10 · test 7 |

---

## Key Findings

- 138 failed password lines in the log
- 83 "invalid user" lines across 7 usernames: `user`, `ubuntu`, `postgres`, `oracle`, `guest`, `admin`, `test`. These are common default or service account names, which points to username guessing.
- In the first 20 lines, `root` failed repeatedly from `198.51.100.23`, and `deploy` failed 3 times in 14 seconds from `192.0.2.77`
- In the same 20 lines, `deploy` logged in successfully only via public key from `10.0.0.5`, a different source from the failed attempts

---

## Skills Demonstrated

`grep` · `awk` field extraction · `sort` / `uniq -c` frequency analysis  
`SSH Brute-Force Pattern Recognition` · `Linux Log Analysis`

---

## Project Artifacts

| File | Description |
|------|-------------|
| [linux-auth-log-failed-password-count.png](./linux-auth-log-failed-password-count.png) | Log structure, failed-password count, root mentions |
| [linux-auth-log-invalid-user-count.png](./linux-auth-log-invalid-user-count.png) | Invalid-user frequency ranking with awk, sort, uniq |
