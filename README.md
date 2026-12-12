# SOC Lab | SIEM Detection Engineering & Operations

![Wazuh 4.14.9](https://img.shields.io/badge/Wazuh-4.14.9-315672)

This hands-on Security Operations Center (SOC) portfolio follows the end-to-end progression from collecting endpoint logs to detection engineering, alert triage, SOC metrics, threat-intelligence enrichment, AI-assisted triage, and SOAR workflow design using Wazuh.

- **Week 1:** [View Week 1 Report](Week-01/W1-SIEM-Architecture-Onboarding-Report-SOC-Theme.pdf) · [Read the Week 1 summary](Week-01/README.md)
- **Week 2:** [View Week 2 Report](Week-02/Wazuh_Week2_Detection_Rules_Report.pdf) · [Read the Week 2 summary](Week-02/README.md)
- **Week 3:** [View Week 3 Report](Week-03/Week3_Dashboards_Metrics_Alert_Triage_Week4_Style.pdf) · [Read the Week 3 summary](Week-03/README.md)
- **Week 4:** [View Week 4 Report](Week-04/Week4_Threat_Intel_SOAR_AI_Assisted_Report.pdf) · [Read the Week 4 summary](Week-04/README.md)

## Weekly progress

| Week | Lab | Verified result | Documentation |
| --- | --- | --- | --- |
| 01 | SIEM Architecture & Log Onboarding | One Kali endpoint enrolled. Its events were searchable in Wazuh. | [Summary](Week-01/README.md) · [Full report (PDF)](Week-01/W1-SIEM-Architecture-Onboarding-Report-SOC-Theme.pdf) |
| 02 | Detection Rules & Use Cases | Four active detections (`5763`, `40112`, `119205`, `119206`) validated with `wazuh-logtest`, live SSH brute-force traffic, live FIM alerts, and three negative checks. | [Summary](Week-02/README.md) · [Full report (PDF)](Week-02/Wazuh_Week2_Detection_Rules_Report.pdf) |
| 03 | Dashboards, Metrics & Alert Triage | Four live alerts triaged end-to-end, ingested into `soc-triage-log`, and visualized on the 8-panel `SOC Operations` dashboard (`12.5s` avg MTTD). | [Summary](Week-03/README.md) · [Full report (PDF)](Week-03/Week3_Dashboards_Metrics_Alert_Triage_Week4_Style.pdf) |
| 04 | Threat Intelligence, SOAR & AI-Assisted SOC Workflow | Enriched EICAR and Tor test IOCs, evaluated `llama3.2:3b` AI triage against human Rule `40112` triage, mapped MITRE ATT&CK coverage/gaps, and designed a phishing playbook. | [Summary](Week-04/README.md) · [Full report (PDF)](Week-04/Week4_Threat_Intel_SOAR_AI_Assisted_Report.pdf) |

## Project objectives

- Design a SIEM collection pipeline and verify coverage for each onboarded source.
- Build and evaluate detections using events with known origins, negative checks, and documented fields.
- Practice alert triage, KPI measurement, threat-intelligence enrichment, and threat hunting by tracing rule matches back to the activity that generated them.
- Evaluate AI-assisted triage boundaries and formalize approval-gated SOC response workflows.

## Tools and technologies

| Technology | Role in the lab |
| --- | --- |
| Wazuh 4.14.9 | The Manager decodes events, runs Syscheck FIM and custom/built-in rules, and provides Threat Hunting and MITRE ATT&CK views in the Dashboard. |
| OpenSearch and Filebeat | Filebeat forwards alerts to the OpenSearch-based Wazuh Indexer for storage, custom `soc-triage-log` KPI indexing, and dashboard visualization. |
| Ubuntu Server 26.04 LTS and VirtualBox | Guest operating system and hypervisor for the all-in-one Wazuh deployment (`wazuhserver`). |
| Kali Linux | Monitored endpoint (`kali_attacker`) used to generate authentication, SSH brute-force, privilege-use, and FIM test events. |
| `wazuh-logtest` & `wazuh-analysisd` | Validates custom and built-in detection rules against synthetic syslog sequences before and alongside live testing. |
| VirusTotal & AbuseIPDB | Used for controlled manual IOC reputation enrichment (`EICAR` SHA-256 and public Tor exit-node test IP). |
| Ollama 0.40.19 (`llama3.2:3b`) | Local LLM run on the Windows host to benchmark AI-assisted alert summarization, investigation prompts, and escalation drafting. |

## SOC skills demonstrated

- **Collection validation.** Checked agent enrollment, generated test activity, and located the resulting PAM and sudo events in Threat Hunting.
- **Detection engineering & rule tuning.** Authored custom FIM rules (`119205`, `119206`), validated built-in SSH rules (`5763`, `40112`), verified negative edge cases, and retired redundant rule candidates.
- **Alert interpretation & triage.** Traced SSH and FIM alerts through decoding, rule evaluation, and `syscheck` metadata to reach documented Escalated, Investigating, Merged, and Benign Closed verdicts.
- **Metrics & retention management.** Applied a 90-day OpenSearch index lifecycle policy and built the 8-panel `SOC Operations` dashboard tracking MTTD, MTTR, closure rate, top attackers, and MITRE tactics.
- **Threat intel, AI review & SOAR design.** Applied RFC 1918 vs. public IOC triage rules, audited LLM triage errors against authoritative alert fields, identified ATT&CK visibility gaps, and designed an approval-gated phishing playbook.

## Practical learning approach

Each completed lab pairs a concise summary with a detailed PDF report containing the configuration, verification evidence, screenshots, limitations, and results. Across Weeks 1–4, each capability is validated directly against controlled lab telemetry and documented transparently without overstating unexecuted automation.
