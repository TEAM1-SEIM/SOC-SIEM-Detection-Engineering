# Week 3 – Dashboards, Metrics & Alert Triage

## Overview
This week focuses on end-to-end SOC alert triage, defining and measuring SOC KPIs, documenting escalation communications, and building a custom `SOC Operations` dashboard in Wazuh 4.14.9.

## Tools & Technologies
- Wazuh 4.14.9 (Threat Hunting, Visualize, Dev Tools, Dashboard)
- OpenSearch (`soc-triage-log` custom KPI index & `wazuh-alerts-*`)
- Ubuntu Server (`wazuhserver` — `192.168.1.32`)
- Kali Linux (`kali_attacker`, agent ID `001` — `192.168.1.187`)

## Work Completed
- Triaged four live alerts generated across the Week 1/2 lab detections:
  - **Alert 1 — Rule `5763` (Level 10, `wazuhserver`):** Confirmed True Positive SSH brute force (8 failed attempts from `192.168.1.187`); merged into the correlated Alert 2 case.
  - **Alert 2 — Rule `40112` (Level 12, `wazuhserver`):** Confirmed True Positive authentication failures followed by privileged `socadmin` login within ~78 seconds; **escalated** with containment and password-rotation recommendations.
  - **Alert 3 — Rule `119205` (Level 10, `kali_attacker`):** Confirmed True Positive FIM alert on `/home/ahmed/.ssh/authorized_keys` (comment-only test line by `ahmed`); kept under **Investigating** pending owner authorization confirmation.
  - **Alert 4 — Rule `119206` (Level 8, `kali_attacker`):** Root-owned comment-only test file `/etc/cron.d/w3-benign-test`; verified and **closed as Benign**.
- Created the `soc-triage-log` OpenSearch index via Wazuh Dev Tools (`PUT soc-triage-log`) and ingested the four triaged alert records.
- Calculated and documented SOC KPIs for the session: **12.5s** average MTTD (`(48 + 2 + 0 + 0) / 4`), MTTR for the closed alert, closure rate (`33%` case-merged / `25%` per rule ID), top attackers (`192.168.1.187` plus unexplained `192.168.1.3` flagged for Week 4 follow-up), and top targets (`wazuhserver`, `kali_attacker`).
- Built and saved the **SOC Operations** Wazuh Dashboard with eight panels: Alert Volume, Top Attackers, Top Targets, MITRE Tactics, MTTD, MTTR, Closure Status, and Verdict Split.
- Drafted a structured escalation report for Rule `40112` and documented threat-intel enrichment workflow notes for RFC 1918 vs. external IPs.

## Documentation
See [Week3_Dashboards_Metrics_Alert_Triage_Week4_Style.pdf](Week3_Dashboards_Metrics_Alert_Triage_Week4_Style.pdf) in this folder for full triage logs, Document Details evidence, escalation template, Dev Tools index mappings, and dashboard screenshots.
