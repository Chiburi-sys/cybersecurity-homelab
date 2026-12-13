# Cybersecurity Homelab — Stacy Bostick

Hands-on **SOC / detection** portfolio: attack simulation → SIEM alerts → Tier-1 triage → tickets and incident reports in a fully virtualized lab.

**Target role:** Junior / Tier-1 SOC Analyst  
**Work preference:** Remote preferred; Kentucky on-site welcome  
**Location:** Relocating to the Ricetown, KY area (currently based in Georgia while employed)

**Certification:** [Google Cybersecurity Professional Certificate](https://coursera.org/verify/professional-cert/G1ZK71XXEX93) (Coursera / Google Career Certificates) — completed January 2026  
Verify: https://coursera.org/verify/professional-cert/G1ZK71XXEX93

---

## Start here

| Doc | Why it matters |
|-----|----------------|
| [Lab Architecture](Lab_Setup_Manual/00_Lab_Architecture.md) | Full lab topology (AD, Splunk, Wazuh, Kali) |
| [Alert Triage Log](SOC_Analyst/alert_triage_log.md) | Tier-1 shift: 10 alerts with TP/FP/benign verdicts and SPL |
| [Incident Report — SMB Brute Force](Incident_Reports/001_brute_force_smb.md) | End-to-end detection, investigation, and closure writeup |

---

## Lab Overview

- **Host OS:** Garuda Linux (KDE Plasma)  
- **Virtualization:** VirtualBox  
- **Network:** Internal (LabNet, 192.168.50.0/24)  
- **Domain:** cybersec.local  
- **Domain Controller:** Windows Server 2022 (DC01)  
- **SIEM Pipeline 1 (Splunk):** Splunk Enterprise (Ubuntu Server) + Sysmon + Universal Forwarder  
- **SIEM Pipeline 2 (Wazuh):** Wazuh Manager/Indexer/Dashboard (Docker) + Wazuh Agent  
- **Attack Simulation:** Kali Linux

---

## Folder Structure

| Folder | Description |
|--------|-------------|
| `Active_Directory/` | AD DS setup, Kerberoasting attack, BloodHound analysis |
| `Lab_Setup_Manual/` | Step-by-step guides for the lab build |
| `Attack_Simulation/` | Nmap, CrackMapExec, password spraying, Kerberoasting (web SQLi: Planned) |
| `Incident_Reports/` | SOC-style incident documentation and response playbooks |
| `Screenshots/` | Visual evidence organized by OS/tool |
| `SOC_Analyst/` | Tier-1 SOC simulation — triage, tickets, escalation |
| `Splunk_SIEM/` | Splunk Enterprise setup, SPL queries, and SOC dashboards |
| `Wazuh_SIEM/` | Wazuh Manager (Docker) setup, custom XML rules, SOAR automation, and rootkit detection |
| `Web_App_Pentesting/` | **Planned** — DVWA / Juice Shop findings (stubs only) |
| `Personal_Study/` | Interview prep and lab study notes |

---

## Skills Demonstrated

- **SIEM Deployment** — Splunk Enterprise & Wazuh Manager (Docker) installation and configuration  
- **Active Directory** — Domain controller setup, user/group management, GPO basics  
- **Detection Engineering** — Custom SPL queries (Splunk), XML rules (Wazuh), and SOAR playbooks (Discord/Active Response)  
- **Attack Simulation** — Kerberoasting, password spraying, nmap, SMB brute force (for detection validation)  
- **Incident Response** — SOC-style reports, playbooks, MITRE ATT&CK mapping  
- **Forensic Investigation** — Using system-native tools (`pacman`, `stat`, `shadow`) to triage and validate security anomalies  
- **Network Architecture** — 4-VM isolated lab + Dockerized SIEM with static IP topology  
- **Documentation** — Structured markdown with screenshots for review and hiring conversations  

---

## Lab Topology

```
                    ┌──────────────────────────┐
                    │    VirtualBox Host Admin  │
                    │    Garuda Linux (KDE)     │
                    │    + Docker (Wazuh Stack) │
                    └────────────┬─────────────┘
                                 │
                      Internal Network: LabNet
                      Subnet: 192.168.50.0/24
                                 │
      ┌────────────────┬─────────┴─────────┬────────────────┐
      │                │                   │                │
┌─────┴──────┐  ┌──────┴──────┐     ┌──────┴──────┐  ┌──────┴──────┐
│ DC01       │  │ Ubuntu      │     │ Win11       │  │ Kali        │
│ .50.5      │  │ .50.10      │     │ .50.20      │  │ .50.30      │
│ AD DS / DNS│  │ Splunk SIEM │     │ Sysmon +    │  │ Attacker    │
│ Forwarder  │  │ Indexer     │     │ Forwarder   │  │ Nmap / CME  │
└────────────┘  └─────────────┘     └─────────────┘  └─────────────┘
```

---

## Key Documents

### Lab build

- [Lab Architecture Diagram](Lab_Setup_Manual/00_Lab_Architecture.md) — Full lab topology  
- [IP Address Map](Lab_Setup_Manual/01_IP_Address_Map.md) — Static IP assignments  
- [AD DS Setup Guide](Lab_Setup_Manual/ad_setup_guide.md) — Domain controller setup  
- [`splunk_setup.md`](Lab_Setup_Manual/splunk_setup.md) — Splunk Linux installation  
- [`wazuh_setup.md`](Lab_Setup_Manual/wazuh_setup.md) — Wazuh Docker deployment  

### SIEM / detection

- [`wazuh_detection_engineering.md`](Wazuh_SIEM/wazuh_detection_engineering.md) — Wazuh rules & SOAR logic  
- [`vulnerability_assessment.md`](Wazuh_SIEM/vulnerability_assessment.md) — Wazuh vulnerability reporting  
- [`rootkit_anomaly_detection.md`](Wazuh_SIEM/rootkit_anomaly_detection.md) — Rootkit/anomaly detection report  
- [`walkthrough_anomaly_tuning.md`](Wazuh_SIEM/walkthrough_anomaly_tuning.md) — SIEM tuning & forensic triage  

### SOC / incident response

- [`alert_triage_log.md`](SOC_Analyst/alert_triage_log.md) — Tier-1 shift: 10 alerts with TP/FP/benign verdicts and SPL  
- [`hands_on_lab_walkthrough.md`](SOC_Analyst/hands_on_lab_walkthrough.md) — Step-by-step SOC lab guide  
- [`001_brute_force_smb.md`](Incident_Reports/001_brute_force_smb.md) — SMB brute force incident  
- [`002_ad_password_spray.md`](Incident_Reports/002_ad_password_spray.md) — AD password spray incident  
- [`002_wazuh_fim_alert.md`](Incident_Reports/002_wazuh_fim_alert.md) — Wazuh FIM alert incident  

### Planned (not complete)

- [DVWA Setup Guide](Lab_Setup_Manual/dvwa_setup_guide.md) — Web application target (**Planned**)  
- [`Web_App_Pentesting/`](Web_App_Pentesting/) — Juice Shop / DVWA findings (**Planned**)  

---

## Contact

- **GitHub:** [Chiburi-sys/cybersecurity-homelab](https://github.com/Chiburi-sys/cybersecurity-homelab)  
- **Resume / cover letter:** Available on request (not stored in this repository)  
- **LinkedIn:** [linkedin.com/in/stacy-bostick-4403a4396](https://www.linkedin.com/in/stacy-bostick-4403a4396/)  
- **Cert verify:** [Google Cybersecurity Professional Certificate](https://coursera.org/verify/professional-cert/G1ZK71XXEX93)

Open to Junior / Tier-1 SOC Analyst roles — remote or Kentucky on-site — while relocating to the Ricetown, KY area.

---

Thanks for visiting.
