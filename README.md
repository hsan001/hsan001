# Mohammad Hassan Jalal
**Security Detection Engineer & Applied Cybersecurity Researcher**  
📍 Dubai, United Arab Emirates (GST / UTC+4)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohammad_Hassan_Jalal-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/mohammd-hassan-jalal-820192228)
[![GitHub](https://img.shields.io/badge/GitHub-hsan001-181717?style=flat&logo=github)](https://github.com/hsan001)
[![Hack The Box](https://img.shields.io/badge/Hack_The_Box-Active_Operator-9FEF00?style=flat&logo=hackthebox&logoColor=black)](https://profile.hackthebox.com/profile/01a0c923-d1a7-72e6-a5c0-60f1a225508f?utm_medium=copy_url)

---

## 🏛️ Executive Summary & Academic Profile

Applied Cybersecurity Engineer specializing in **Autonomous SOC Detection Engineering**, **High-Throughput Telemetry Ingestion**, **Multi-Telemetry Provenance DAG Correlation**, and **Air-Gapped Sovereign AI Triage** compliant with UAE and international cybersecurity frameworks.

* **Master of Applied Cybersecurity (Candidate, 2026–2027)** — *University of Wollongong in Dubai (UOWD)*
  * Research Focus: Multi-Telemetry Causal Graph Correlation, Algorithmic Noise Reduction, and Air-Gapped Sovereign LLM Triage for Enterprise Critical Infrastructures.
* **Bachelor of Technology (BTech) in Cybersecurity & Digital Forensics**
* **Regional Regulatory Specialization:** Dubai Electronic Security Center (**DESC**) Information Security Regulation (**ISR v2.0**), UAE National Electronic Security Authority (**NESA / SIA IAS**), UAE Cybercrimes Law (**Federal Decree-Law No. 34/2021**), and ISO/IEC 27001:2022.

---

## 📐 End-to-End SOC Detection & Triage Pipeline

The three flagship engineering repositories below form a closed-loop, enterprise-grade detection, provenance correlation, and sovereign incident triage pipeline:

```mermaid
flowchart LR
    subgraph S1["1. High-Throughput Streaming Ingestion"]
        direction TB
        SENTINEL["<b>soc-log-sentinel</b><br/>23,455 EPS · 1.18 MB RAM<br/>Streaming Sysmon, EVTX, Zeek, Auth"]
        NAV["MITRE ATT&CK Navigator v4.5<br/>Layer Synthesis (Txxxx.xxx)"]
        SENTINEL --> NAV
    end

    subgraph S2["2. Causal Provenance & Rule Synthesis"]
        direction TB
        PASTE["<b>paste-engine</b><br/>20,552 EPS · 3.43 ms MTTT<br/>O(V+E) Cycle-Safe NetworkX DAG"]
        PRUNE["Bidirectional Ancestral Pruning<br/>(69.17% Noise Reduction)"]
        SIGMA["Detection-as-Code Compiler<br/>(Sigma v2 -> Splunk SPL & Sentinel KQL)"]
        PASTE --> PRUNE --> SIGMA
    end

    subgraph S3["3. Air-Gapped Sovereign Triage & Compliance"]
        direction TB
        STCAI["<b>sovereign-triage-ai</b><br/>15,598 EPS · p50: 0.05 ms<br/>Local Loopback LLM Inference"]
        FW["Adversarial Prompt-Injection Firewall<br/>& Immutable Telemetry Sandbox"]
        DESC["Compliance & Evidentiary Dossier<br/>(UAE DESC ISR v2.0 / ISO 27001)"]
        STCAI --> FW --> DESC
    end

    SENTINEL -->|"Normalized LogEntry Stream"| PASTE
    PASTE -->|"Causal Attack Subgraphs"| STCAI
```

---

## 🔬 CI-Verified Flagship Repositories & Reproducible Benchmarks

All benchmark metrics below are extracted from live reproducible harness runs recorded in `benchmarks/results.json`, validated in containerized environments under non-root permissions (`UID 10001:10001`), and enforced on every commit via GitHub Actions CI/CD pipelines.

| Flagship Repository | CI/CD Gate | Core Architecture & Hardening | Exact Test Suite | Verified Throughput | Verified Latency | Accuracy & Detection Metrics | Peak Memory |
|---|:---:|---|:---:|:---:|:---:|:---:|:---:|
| **[soc-log-sentinel](https://github.com/hsan001/soc-log-sentinel)** | [![CI Status](https://github.com/hsan001/soc-log-sentinel/actions/workflows/ci.yml/badge.svg)](https://github.com/hsan001/soc-log-sentinel/actions/workflows/ci.yml) | **Streaming Ingestion & MITRE Navigator**<br/>• Memory-safe generator parser (`stream_log_file`)<br/>• Sysmon/EVTX JSON, Zeek (TSV/JSON), Auth<br/>• ReDoS mitigation & null-byte scrubbing<br/>• Non-root Docker (`UID 10001`) & STRIDE model | **41 / 41**<br/>Passing<br/>(100%) | **23,455 EPS**<br/>(25,000 mixed events in 1.07 s) | **p50:** 21.46 ms<br/>**p95:** 24.63 ms<br/>*(500-event batch)* | **Precision:** 100.0%<br/>**Recall:** 100.0%<br/>**F1-Score:** 100.0%<br/>**FPR:** 0.0% | **1.18 MB**<br/>RAM |
| **[paste-engine](https://github.com/hsan001/paste-engine)** | [![CI Status](https://github.com/hsan001/paste-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/hsan001/paste-engine/actions/workflows/ci.yml) | **Cycle-Safe DAG & Detection-as-Code**<br/>• $O(V + E)$ cycle-safe NetworkX DAG<br/>• Sysmon EID 1 (Process) & EID 3 (Network)<br/>• Bidirectional pruning (69.17% net noise reduction)<br/>• Dynamic Sigma v2 $\to$ Splunk SPL & Sentinel KQL | **15 / 15**<br/>Passing<br/>(100%) | **20,552 EPS**<br/>(10,000 synthetic events in 486.55 ms) | **MTTT:** 3.43 ms<br/>**Sigma Transpile:**<br/>3.54 ms mean<br/>*(p50: 3.40 ms)* | **Precision:** 100.0%<br/>**Recall:** 100.0%<br/>**F1-Score:** 100.0%<br/>**FPR:** 0.0% | **8.63 MB**<br/>RAM |
| **[sovereign-triage-ai](https://github.com/hsan001/sovereign-triage-ai)** | [![CI Status](https://github.com/hsan001/sovereign-triage-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/hsan001/sovereign-triage-ai/actions/workflows/ci.yml) | **Air-Gapped Sovereign AI Triage**<br/>• Topological $O(1)$ PID reuse cycle neutralization<br/>• Pre-LLM prompt-injection firewall<br/>• Immutable `<untrusted_telemetry_sandbox>`<br/>• UAE DESC ISR v2.0 & ISO 27001 auditor | **52 / 52**<br/>Passing<br/>(100%) | **15,598 EPS**<br/>(10,000 synthetic events in 641.11 ms) | **p50:** 0.0527 ms<br/>**p95:** 0.0646 ms<br/>**p99:** 0.0996 ms<br/>*(per event)* | **DAG Acyclicity:**<br/>100% Guaranteed<br/>*(39 PID cycles neutralized)* | **15.77 MB**<br/>RAM |

> **Cumulative Verified Test Suite:** **108 / 108 automated pytest cases** passing with zero warnings or regressions across all three repositories.

---

## 🛠️ Core Engineering Stack

```
Detection & SIEM/SOAR  : Splunk (SPL), Microsoft Sentinel (KQL), Sigma Rules, MITRE ATT&CK, Sysmon, Zeek, Autopsy
AppSec & Offensive Sec : Burp Suite, OWASP ZAP (DAST), Bandit (SAST), SonarQube, Metasploit, STRIDE Threat Modeling
Systems & DevSecOps    : Python 3.10–3.15, Pytest, Pydantic v2, NetworkX, Ruff, Docker (Non-Root UID 10001), GitHub Actions
Governance & Compliance: Dubai DESC ISR v2.0 (Domains 4, 5, 6, 8, 11, 13), UAE NESA / SIA IAS, ISO/IEC 27001:2022
```

---

## 🎯 Active Professional Certifications & Specializations

* **IBM Cybersecurity Specialist** — Enrolled / Active Specialization Track
* **ISC2 Cybersecurity Specialist** — Enrolled / Active Specialization Track
* **Hack The Box SOC Analyst Path** — Enrolled / Active Practical Operator Track

---

## 📜 Compliance & Threat Modeling Artifacts

Detailed threat modeling and architectural decisions authored across the flagship repositories:

* **[sovereign-triage-ai Threat Model](https://github.com/hsan001/sovereign-triage-ai/blob/main/docs/THREAT_MODEL.md):** STRIDE threat model mapped to UAE DESC ISR v2.0 Domains 4, 5, 6, 11, 13, and UAE Cybercrimes Law No. 34 of 2021.
* **[paste-engine Threat Model](https://github.com/hsan001/paste-engine/blob/main/docs/THREAT_MODEL.md):** STRIDE threat model covering process spoofing, payload de-obfuscation, and automated SIEM rule verification.
* **[soc-log-sentinel Threat Model](https://github.com/hsan001/soc-log-sentinel/blob/main/docs/THREAT_MODEL.md):** STRIDE threat model covering parser differentials, ReDoS mitigations, and MITRE ATT&CK Navigator mapping.

---

## 📬 Contact & Professional Inquiries

* **Email:** [hsanjlallko@gmail.com](mailto:hsanjlallko@gmail.com)
* **LinkedIn:** [linkedin.com/in/mohammd-hassan-jalal-820192228](https://www.linkedin.com/in/mohammd-hassan-jalal-820192228)
* **GitHub:** [github.com/hsan001](https://github.com/hsan001)
