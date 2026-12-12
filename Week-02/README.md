# Week 2 – Detection Rules & Use Cases

## Overview
This week focuses on building, validating, and refining SIEM detection rules in Wazuh 4.14.9, combining built-in SSH detections with custom File Integrity Monitoring (FIM) rules and validating both positive matches and negative controls.

## Tools & Technologies
- Wazuh 4.14.9 (All-in-One Manager, Indexer, and Dashboard)
- `wazuh-logtest` & `wazuh-analysisd`
- Wazuh Syscheck (real-time FIM)
- Ubuntu Server (`wazuhserver` — `192.168.1.32`)
- Kali Linux (`kali_attacker`, agent ID `001`)

## Work Completed
- Defined and validated an active set of four detection use cases:
  - **Rule `5763` (Built-in, Level 10):** SSH brute-force detection (8 failed SSH events from the same source IP within 120 seconds, 60-second ignore interval; MITRE `T1110`).
  - **Rule `40112` (Built-in, Level 12):** Active correlation rule for authentication failures followed by success from the same source IP within 240 seconds (MITRE `T1078`, `T1110`).
  - **Rule `119205` (Custom FIM, Level 10):** Monitors `/.ssh/authorized_keys` and `/.ssh/authorized_keys2` for additions, modifications, and deletions (parents `550`, `553`, `554`; MITRE `T1098.004`).
  - **Rule `119206` (Custom FIM, Level 8):** Monitors cron locations (`/etc/crontab`, `/etc/cron.d`, `cron.hourly`, `cron.daily`, `cron.weekly`, `cron.monthly`, `/var/spool/cron`) for additions, modifications, and deletions (parents `550`, `553`, `554`; MITRE `T1053.003`).
- Validated built-in SSH rules in `wazuh-logtest` and confirmed rule `5763` against live SSH brute-force traffic from `kali_attacker` to `wazuhserver`.
- Verified live FIM dashboard alerts on `kali_attacker` across initial tests, post-update rule coverage (`553` deletion + `cron.daily` path-filtered verification), and agent health (`wazuh-syscheckd -t`, `wazuh-agentd -t`).
- Conducted three negative validation tests (7 failed SSH events below threshold, non-target file `/home/ahmed/.ssh/negtest.txt`, and accepted SSH login without prior failures).
- Refined the custom rule inventory in `/var/ossec/etc/rules/week2_detection_rules.xml` by retiring six duplicate/low-specificity candidate rules (`119201`–`119204`, `119207`, `119208`).

## Documentation
See [Wazuh_Week2_Detection_Rules_Report.pdf](Wazuh_Week2_Detection_Rules_Report.pdf) in this folder for full rule definitions, `wazuh-logtest` outputs, negative validation evidence, dashboard captures, and retired rule rationale.
