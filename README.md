# Mohammad Hassan Jalal
**SOC Detection & AppSec Engineer | Applied Cybersecurity Researcher**
Dubai, United Arab Emirates (GST / UTC+4)

[![Portfolio](https://img.shields.io/badge/Live_Portfolio-hsan001.github.io-06B6D4?style=flat&logo=githubpages&logoColor=white)](https://hsan001.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohammad_Hassan_Jalal-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/mohammad-hassan-jalal/)
[![GitHub](https://img.shields.io/badge/GitHub-hsan001-181717?style=flat&logo=github)](https://github.com/hsan001)
[![Hack The Box](https://img.shields.io/badge/Hack_The_Box-Active_Operator-9FEF00?style=flat&logo=hackthebox&logoColor=black)](https://profile.hackthebox.com/profile/01a0c923-d1a7-72e6-a5c0-60f1a225508f?utm_medium=copy_url)

---

## Executive Summary & Academic Profile

Applied Cybersecurity Engineer specializing in **SOC Detection Engineering**, **High-Throughput Telemetry Ingestion**, **Multi-Telemetry Provenance DAG Correlation**, and **Air-Gapped Sovereign AI Triage** aligned with UAE and international cybersecurity frameworks.

- **Interactive Portfolio:** **[https://hsan001.github.io/](https://hsan001.github.io/)** -- Tactical dark-mode command deck featuring interactive pipeline inspection, live Sigma v2 / Splunk SPL / Microsoft Sentinel KQL transpiler outputs, and verified CI benchmark snapshots.
- **Master of Applied Cybersecurity (Apr 2026 - Jul 2027 Expected)** -- *University of Wollongong in Dubai (UOWD)*
  - Focus: Multi-Telemetry Causal Graph Correlation, Algorithmic Noise Reduction, Secure Software Development & Penetration Testing, and Sovereign LLM Triage.
- **B.Tech in Computer Science & Engineering (Cybersecurity & Digital Forensics, 2023)** -- *UPES*
- **Regional Regulatory Alignment:** Dubai Electronic Security Center (**DESC ISR v2.0**), UAE **NESA IAS**, UAE Cybercrime Law (**Federal Decree-Law No. 34/2021**), UAE PDPL (**No. 45/2021**), and **ISO/IEC 27001:2022**.

---

## End-to-End SOC Detection & Triage Pipeline

The three flagship repositories below form a closed-loop detection, provenance correlation, and sovereign incident triage pipeline:

```mermaid
flowchart LR
    subgraph S1["1. High-Throughput Streaming Ingestion"]
        direction TB
        SENTINEL["<b>soc-log-sentinel</b><br/>23,455 EPS | 1.18 MB RAM<br/>Streaming Sysmon, EVTX, Zeek, Auth"]
        NAV["MITRE ATT&CK Navigator v4.5<br/>Layer Synthesis"]
        SENTINEL --> NAV
    end

    subgraph S2["2. Causal Provenance & Rule Synthesis"]
        direction TB
        PASTE["<b>paste-engine</b><br/>20,552 EPS | 3.43 ms MTTT<br/>O(V+E) Cycle-Safe NetworkX DAG"]
        PRUNE["Bidirectional Ancestral Pruning<br/>(69.17% Noise Reduction)"]
        SIGMA["Detection-as-Code Compiler<br/>(Sigma v2 -> Splunk SPL & Sentinel KQL)"]
        PASTE --> PRUNE --> SIGMA
    end

    subgraph S3["3. Air-Gapped Sovereign Triage & Compliance"]
        direction TB
        STCAI["<b>sovereign-triage-ai</b><br/>15,598 EPS | p50: 0.0527 ms<br/>Local Loopback LLM Inference"]
        FW["Adversarial Prompt-Injection Firewall<br/>& Immutable Telemetry Sandbox"]
        DESC["Compliance & Evidentiary Dossier<br/>(UAE DESC ISR v2.0 / ISO 27001)"]
        STCAI --> FW --> DESC
    end

    SENTINEL -->|"Normalized LogEntry Stream"| PASTE
    PASTE -->|"Causal Attack Subgraphs"| STCAI
```

---

## CI-Verified Flagship Repositories & Reproducible Benchmarks

All benchmark metrics below are extracted from reproducible harness runs in `benchmarks/results.json`, validated under non-root Docker (`UID 10001:10001`), and enforced via GitHub Actions CI/CD.

| Flagship Repository | CI/CD Gate | Core Architecture & Hardening | Test Suite | Verified Throughput | Verified Latency | Accuracy & Integrity | Peak RAM |
|---|:---:|---|:---:|:---:|:---:|:---:|:---:|
| **[soc-log-sentinel](https://github.com/hsan001/soc-log-sentinel)** | [![CI Status](https://github.com/hsan001/soc-log-sentinel/actions/workflows/ci.yml/badge.svg)](https://github.com/hsan001/soc-log-sentinel/actions/workflows/ci.yml) | **Streaming Ingestion & ATT&CK Navigator**<br/>- Memory-safe generator parser (`stream_log_file`)<br/>- Sysmon/EVTX JSON, Zeek, Linux auth, web logs<br/>- ReDoS mitigation & null-byte scrubbing<br/>- Non-root Docker (`UID 10001`) & STRIDE model | **41 / 41**<br/>Passing | **23,455 EPS**<br/>(25k events / 1.07 s) | **p50:** 21.46 ms<br/>**p95:** 24.63 ms | **Precision:** 100.0%<br/>**Recall:** 100.0%<br/>**F1:** 100.0% | **1.18 MB** |
| **[paste-engine](https://github.com/hsan001/paste-engine)** | [![CI Status](https://github.com/hsan001/paste-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/hsan001/paste-engine/actions/workflows/ci.yml) | **Cycle-Safe DAG & Detection-as-Code**<br/>- O(V + E) cycle-safe NetworkX DAG<br/>- Sysmon EID 1 (Process) & EID 3 (Network)<br/>- Bidirectional pruning (69.17% noise reduction)<br/>- Sigma v2 -> Splunk SPL & Sentinel KQL | **15 / 15**<br/>Passing | **20,552 EPS**<br/>(10k events / 486.55 ms) | **MTTT:** 3.43 ms<br/>**Transpile:** 3.54 ms | **Precision:** 100.0%<br/>**Recall:** 100.0%<br/>**FPR:** 0.0% | **8.63 MB** |
| **[sovereign-triage-ai](https://github.com/hsan001/sovereign-triage-ai)** | [![CI Status](https://github.com/hsan001/sovereign-triage-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/hsan001/sovereign-triage-ai/actions/workflows/ci.yml) | **Air-Gapped Sovereign AI Triage**<br/>- O(1) PID-reuse cycle neutralization<br/>- Pre-LLM prompt-injection firewall<br/>- Immutable `<untrusted_telemetry_sandbox>`<br/>- UAE DESC ISR v2.0 & ISO 27001 auditor | **52 / 52**<br/>Passing | **15,598 EPS**<br/>(10k events / 641.11 ms) | **p50:** 0.0527 ms<br/>**p99:** 0.0996 ms | **DAG Acyclicity:** 100%<br/>*(39 PID cycles neutralized)* | **15.77 MB** |

> **Cumulative Verified Test Suite:** **108 / 108 automated pytest cases** passing across all three repositories.

---

## Competitive Security & Technical Assessments

- **BPN Group UAE Hiring CTF (Dec 2026) -- 850 pts** *(Cleared both 500-pt and 700-pt qualification tiers)*
  - **Silent Leak** *(Forensics / Blue Team, Intermediate -- 250 pts)*: PCAPNG covert Base32 DNS exfiltration reconstruction, HTTP PowerShell extraction, DHCP hostname correlation, SHA-256 XOR & GZip decryption.
  - **Malicious Session** *(Forensics / Blue Team, Novice -- 100 pts)*: Windows Sysmon EVTX triage (Event ID 1 & Event ID 15) via Chainsaw and `jq`.
  - **Running Late** *(OSINT / Red Team, Intermediate -- 250 pts)*: Metadata audit (`exiftool`) and visual geolocation.
  - **Firmware Loader** *(Reverse Engineering / Red Team, Intermediate -- 250 pts)*: Binary reversing analysis.

---

## Core Engineering Stack

```text
SOC & Detection        : Splunk (SPL), Microsoft Sentinel (KQL), Microsoft Defender XDR, Wazuh EDR, Sigma v2 (pySigma), MITRE ATT&CK
Telemetry & Network    : Windows Sysmon, Linux auditd, Zeek, Suricata IDS/IPS, pfSense, NetworkX DAG
AppSec, DFIR & OffSec  : Burp Suite, OWASP ZAP, Autopsy, Metasploit, Bandit, Semgrep, SonarQube, x32dbg, STRIDE Threat Modeling
Systems & DevSecOps    : Python 3, Pytest, Pydantic v2, Ruff, Docker (Non-Root UID 10001), GitHub Actions
Governance & Compliance: Dubai DESC ISR v2.0 (Domains 4, 5, 6, 8, 11, 13), UAE NESA IAS, ISO/IEC 27001:2022, NIST CSF 2.0
```

---

## Verified Credentials & Active Training Tracks

**Earned (Verified):**
- **Microsoft Applied Skills: Defend Against Cyberthreats with Microsoft Defender XDR** -- Microsoft (Dec 2026)
- **Cybersecurity & Internet of Things (IoT)** -- Coursera (Dec 2026)

**In Progress / Enrolled:**
- **Hack The Box (HTB) SOC Analyst Path** -- Active Practical Operator Track
- **ISC2 Certified in Cybersecurity (CC) Track** -- Enrolled
- **IBM Cybersecurity Specialist Track** -- Enrolled

---

## Compliance & Threat Modeling Artifacts

- **[sovereign-triage-ai Threat Model](https://github.com/hsan001/sovereign-triage-ai/blob/main/docs/THREAT_MODEL.md):** STRIDE threat model mapped to UAE DESC ISR v2.0 Domains 4, 5, 6, 11, 13 and UAE Cybercrime Law No. 34/2021.
- **[paste-engine Threat Model](https://github.com/hsan001/paste-engine/blob/main/docs/THREAT_MODEL.md):** STRIDE threat model covering process spoofing, payload de-obfuscation, and automated SIEM rule verification.
- **[soc-log-sentinel Threat Model](https://github.com/hsan001/soc-log-sentinel/blob/main/docs/THREAT_MODEL.md):** STRIDE threat model covering parser differentials, ReDoS mitigations, and MITRE ATT&CK Navigator mapping.

---

## Contact & Professional Links

- **Portfolio:** [https://hsan001.github.io/](https://hsan001.github.io/)
- **Email:** [hsanjlallko@gmail.com](mailto:hsanjlallko@gmail.com)
- **LinkedIn:** [linkedin.com/in/mohammad-hassan-jalal](https://www.linkedin.com/in/mohammad-hassan-jalal/)
- **GitHub:** [github.com/hsan001](https://github.com/hsan001)