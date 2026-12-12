# Week 4 – Threat Intelligence, SOAR & AI-Assisted SOC Workflow

## Overview
This week extends the Wazuh SIEM lab into threat-intelligence enrichment, local LLM-assisted alert triage using Ollama, MITRE ATT&CK coverage and gap analysis, and SOAR phishing-response playbook design.

## Tools & Technologies
- Wazuh 4.14.9 (Manager, Threat Hunting, MITRE ATT&CK Dashboard & Framework)
- VirusTotal & AbuseIPDB (manual IOC reputation lookups)
- Ollama `0.40.19` with `llama3.2:3b` (Windows host with GPU offload)
- Ubuntu Server 26.04 LTS (`wazuhserver` — `192.168.1.32`)
- Kali Linux (`kali_attacker`, agent ID `001` — `192.168.1.187`)

## Work Completed
- **Threat-Intelligence Enrichment:**
  - Verified outbound HTTPS reachability from `wazuhserver` to `https://www.virustotal.com` (`HTTP/2 302`) and confirmed `kali_attacker` active via `agent_control`.
  - Enriched the 68-byte EICAR test file (`SHA-256: 275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f`) in VirusTotal (`65/67` detections, harmless test indicator) and public Tor exit-node test IP `171.25.193.25` in AbuseIPDB (`100%` abuse confidence score, `26,811` reports, `AS198093`).
  - Classified Rule `40112` source IP `192.168.1.187` as an RFC 1918 private lab address and excluded it from external public reputation lookups.
- **Local AI-Assisted Triage (`llama3.2:3b`):**
  - Ran Ollama (`0.40.19`) on the Windows host (adapted from the Ubuntu VM due to its ~2.5 GiB available RAM) across three prompt tasks on the Week 3 Rule `40112` alert JSON: 5-bullet summary, 8 investigation questions, and an escalation email draft.
  - Audited model outputs against the human-authored Week 3 case record, catching semantic errors (e.g., misinterpreting `data.srcport` `35992` as a destination server port and `rule.frequency = 2` as total failed attempts) and missing authorization/asset-criticality context.
- **MITRE ATT&CK Coverage & Gap Analysis:**
  - Mapped the four active rules (`5763`, `40112`, `119205`, `119206`) to `T1110`, `T1078`, `T1098.004`, and `T1053.003` in the Wazuh MITRE ATT&CK Dashboard/Framework views.
  - Documented five candidate telemetry and detection gaps: Phishing (`T1566`), User Execution (`T1204.002`), Lateral Movement (`T1021.004`), Command and Control (`T1071`), and Exfiltration (`T1041`).
- **SOAR Phishing Playbook (Design-Only):**
  - Designed an 8-step, approval-gated phishing-response workflow covering alert intake, IOC extraction, enrichment, ATT&CK correlation, analyst validation, escalation, and containment prerequisites (explicitly documented as design-only with no active-response automation executed).

## Documentation
See [Week4_Threat_Intel_SOAR_AI_Assisted_Report.pdf](Week4_Threat_Intel_SOAR_AI_Assisted_Report.pdf) in this folder for full readiness checks, VirusTotal/AbuseIPDB captures, Ollama prompt evaluations, MITRE coverage tables, and the SOAR playbook diagram.
