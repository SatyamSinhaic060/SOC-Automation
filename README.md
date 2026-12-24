# Autonomous SOC Incident Response & Threat Detection Pipeline (n8n + Multi-AI Agent)

An automated Security Operations Center (SOC) incident response and threat detection pipeline built on **n8n**. This workflow captures real-time network, host, and kernel-level alerts triggered by attack simulations (**Hydra** and **Slowloris**) using **Suricata (NIDS)**, **OSSEC (HIDS)**, and **auditd (Linux Auditing)**. It leverages three specialized AI Agents (**RAG-Powered Triage**, **Response**, and **Reporting**) operating in sequence—with a **Slack-based Human-in-the-Loop (HITL)** approval gate—to investigate SIEM events using incident response playbooks, execute approved containment actions, and report actionable threat intelligence.

---

## 🏗️ Architecture & Workflow Overview

```text
                      ┌─────────────────────────────────┐
                      │  Simulated Attacks              │
                      │  - Hydra (Brute-Force)          │
                      │  - Slowloris (DoS)              │
                      └────────────────┬────────────────┘
                                       │
                                       ▼
                      ┌─────────────────────────────────┐
                      │  Detection & Auditing Layer     │
                      │  - Suricata (NIDS)              │
                      │  - OSSEC (HIDS)                 │
                      │  - auditd (Linux Kernel Audit)  │
                      └────────────────┬────────────────┘
                                       │
                                       ▼
                      ┌─────────────────────────────────┐
                      │  Splunk SIEM Aggregation        │
                      └────────────────┬────────────────┘
                                       │
                                       ▼
                      ┌─────────────────────────────────┐
                      │  1. Triage AI Agent (RAG)       │
                      │  - Vector Store Playbook Lookup │
                      │  - Query Splunk (SIEM)          │
                      │  - HTTP Threat Intel (VT)       │
                      └────────────────┬────────────────┘
                                       │
                                       ▼
                      ┌─────────────────────────────────┐
                      │  Human-in-the-Loop (Slack)      │
                      │  - Interactive Analyst Approval │
                      └────────────────┬────────────────┘
                                       │ (Approved)
                                       ▼
                      ┌─────────────────────────────────┐
                      │  2. Response AI Agent           │
                      │  - Active Directory (LDAP)      │
                      │  - Linux iptables (SSH)         │
                      └────────────────┬────────────────┘
                                       │
                                       ▼
                      ┌─────────────────────────────────┐
                      │  3. Reporting AI Agent          │
                      │  - Jira Ticket Creation         │
                      │  - Slack Channel Alerting       │
                      └─────────────────────────────────┘
```

The pipeline decomposes complex SOC threat detection and incident handling into four stages:

### 1. Detection, Auditing & Simulation Layer
* **Attack Simulation:**
  * **Hydra:** Simulates high-frequency credential brute-force attacks against target network services (SSH, FTP, Web forms).
  * **Slowloris:** Executes Layer 7 Denial of Service (DoS) attacks by keeping HTTP connections open asynchronously.
* **Network, Host & Kernel Detection:**
  * **Suricata (NIDS):** Inspects raw network packets to identify malicious signature patterns, flood attacks, and port scans.
  * **OSSEC (HIDS):** Performs real-time host-level log analysis, file integrity monitoring (FIM), and failed login correlation.
  * **auditd (Linux Audit Daemon):** Captures granular kernel-level system calls, privilege escalations, and suspicious command execution on Linux endpoints.

### 2. Triage Agent (RAG + Investigation & Threat Intelligence)
* **RAG Playbook Retrieval (Vector Store):** Before investigating, the Triage Agent uses Retrieval-Augmented Generation (RAG) to query an indexed database of Incident Response playbooks matching the incoming alert type. This guides the agent on what specific indicators and logs to look for.
* **Splunk Integration:** Guided by the retrieved playbook steps, the agent dynamically forms and executes Search Processing Language (SPL) queries against Splunk SIEM to extract context from ingested Suricata, OSSEC, and auditd logs (Event IDs, IP addresses, user accounts, syscalls, and target services).
* **HTTP Enrichment Tool:** Queries external threat intelligence APIs (e.g., VirusTotal, AbuseIPDB) to check IP reputations and gather threat scores.
* **Analysis:** Aggregates playbook procedures, raw SIEM logs, and external intelligence to evaluate severity, malicious confidence, and recommended containment actions.

### 3. Human-in-the-Loop (HITL) Approval & Response Agent
* **Slack Approval Gate (HITL):** To prevent unintended disruptions or false-positive lockouts, the workflow pauses after triage and sends a summary of the findings and proposed containment steps to a Slack channel. Active containment only executes once a human analyst explicitly approves the action.
* **LDAP Node (Active Directory):** Upon approval, disables compromised domain user accounts, revokes active privileges, or moves targeted objects to quarantined Organizational Units (OUs).
* **SSH Node (Network Firewall Enforcement):** Connects to target Linux hosts or firewall gateways via SSH to dynamically insert `iptables` drop rules, blocking malicious IP addresses at the host/network level (e.g., mitigating active Hydra brute-force IPs or Slowloris connections).

### 4. Reporting Agent (Communication & Ticket Lifecycle)
* **Jira Node:** Automatically creates structured incident tickets containing triage findings, referenced playbook steps, analyst approval records, executed containment actions, IOC lists, and timeline details.
* **Slack Node:** Formats rich markdown summaries and posts final incident status notifications to designated SOC channels (`#soc-alerts`) for ongoing team visibility.

---

## 🛠️ Prerequisites & Connected Integrations

| Tool / Layer | Component Category | Function in Pipeline |
| :--- | :--- | :--- |
| **Hydra** | Attack Simulation | Executes credential brute-force testing against target services. |
| **Slowloris** | Attack Simulation | Simulates Layer 7 HTTP Denial-of-Service (DoS) connection flooding. |
| **Suricata** | NIDS | Deep packet inspection for network-based anomaly and attack detection. |
| **OSSEC** | HIDS | Host log analysis, rootkit detection, and file integrity monitoring. |
| **auditd** | Kernel Auditing | Records Linux syscalls, authentication events, and file access telemetry. |
| **Splunk Enterprise** | SIEM Ingestion | Aggregates logs from Suricata, OSSEC, auditd, and system event logs. |
| **Vector Store (RAG)** | Knowledge Base | Stores modular IR playbooks queried by the Triage Agent per alert. |
| **n8n** | SOAR / AI Agent | Multi-agent workflow orchestration, HITL gating, and automated response. |
| **VirusTotal / Threat APIs** | HTTP / REST | IOC reputation scoring and threat intelligence enrichment. |
| **Active Directory** | LDAP / LDAPS | Account containment and user status modification. |
| **Linux Endpoint / Gateway** | SSH / iptables | Dynamic host firewall rule insertion and connection dropping. |
| **Jira Software** | REST API | Incident tracking and ticket lifecycle management. |
| **Slack** | Webhook / API | Human-in-the-loop containment approvals and real-time incident alerts. |

---

## 🚀 Setup & Installation

### 1. Import Workflow into n8n
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/soc-automation-n8n.git
   ```
2. In your n8n web interface, go to **Workflows** → **Import from File**.
3. Select the provided `workflow.json` file from this repository.

### 2. Configure Credentials in n8n
Ensure the following credentials are set up under your n8n environment:
* **Splunk API:** Server URL, API token, or username/password.
* **Vector Store:** API keys/connection string for your chosen vector database (e.g., Qdrant, Pinecone, Supabase, or PGVector).
* **HTTP Request Header Auth (VirusTotal):** API Key passed as `x-apikey`.
* **LDAP Credentials:** Bind DN, password, and LDAPS host connection.
* **SSH Credentials:** Host IP, Port (`22`), Username, and Private Key / Password.
* **Jira & Slack OAuth / API Tokens:** Authorized workspace API tokens.

### 3. Environment Variables
If running via Docker, ensure your target agent LLM model keys (e.g., OpenAI, Anthropic, Gemini, or local Ollama endpoint) are defined in your n8n environment variables.

---

## 🛡️ Security Considerations & Safety Controls

* **Least-Privilege SSH Access:** The SSH credential utilized by n8n should be restricted using `sudoers` rules to only execute specific `iptables` commands rather than granting full root shell access:
  ```bash
  # Example sudoers entry for n8n SSH user
  n8n_user ALL=(ALL) NOPASSWD: /sbin/iptables
  ```
* **Controlled Attack Simulation:** Always ensure **Hydra** and **Slowloris** scripts are executed exclusively within authorized lab environments or isolated subnet segments.
* **Human-in-the-Loop Protection:** Active containment (`iptables` drops and LDAP account modifications) is strictly gated behind interactive **Slack approval** so analysts retain final control over production-impacting actions.
* **LDAP Scope:** Restrict the service account's LDAP modify permissions to specific test or non-critical domain user accounts during testing.

---

## 📄 License
This project is open-source and available under the [MIT License](LICENSE).