# Stacy Bostick — SOC Tier 1 portfolio

This is a **learning portfolio**. I am still learning, still employed at Gulfstream as a painter, and relocating to the Ricetown, KY area (currently based in Georgia).

**Target role:** SOC Tier 1 / junior SOC  
**Work preference:** Remote preferred; Kentucky on-site only if the commute from Ricetown is realistic  
**Certification:** [Google Cybersecurity Professional Certificate](https://coursera.org/verify/professional-cert/G1ZK71XXEX93) — completed January 20, 2026  
Verify: https://coursera.org/verify/professional-cert/G1ZK71XXEX93

Hands-on practice is home-lab SOC work: Splunk, Wazuh, Sysmon, Active Directory, triage, tickets, and incident writeups. Attack-simulation and pentest notes stay in the repo because they generate the alerts I practiced triaging. They are labeled lab or planned work and are not the lead story.

---

## Start here

| Order | What to open | Why it matters |
|------:|--------------|----------------|
| 1 | [SOC Analyst folder](SOC_Analyst/README.md) | Tier 1 lab simulation: triage, tickets, escalation, shift handoff |
| 2 | [Alert triage log](SOC_Analyst/alert_triage_log.md) | 10-alert lab shift with TP / FP / benign verdicts and SPL |
| 3 | [Tickets SOC-001 to SOC-005](SOC_Analyst/tickets/) | Lab tickets written from the practice shift |
| 4 | [SMB brute-force incident](Incident_Reports/001_brute_force_smb.md) | Lab incident writeup from detection through closure |
| 5 | [Splunk and Wazuh screenshots](Screenshots/README.md) | Dashboards, failed-logon searches, alert configuration |

**Honest labels:** the items above are lab or certificate work. Web-app testing (DVWA / Juice Shop / SQL injection) is **planned**, not complete. Lab dates in the writeups are practice dates, not job dates.

---

## Who I am

- **Name:** Stacy Bostick  
- **Current work:** Painter at Gulfstream (still employed)  
- **Goal:** Entry-level SOC analyst work while I keep learning  
- **Location:** Relocating to Ricetown, KY; currently based in Georgia  
- **GitHub:** [Chiburi-sys/cybersecurity-homelab](https://github.com/Chiburi-sys/cybersecurity-homelab)  
- **LinkedIn:** [linkedin.com/in/stacy-bostick-4403a4396](https://www.linkedin.com/in/stacy-bostick-4403a4396/)  
- **Certificate:** [Coursera verify link](https://coursera.org/verify/professional-cert/G1ZK71XXEX93)

Resume is available on request. It is not stored in this repository.

---

## Lab SOC evidence

| Evidence | Status | Path |
|----------|--------|------|
| Alert triage log (10 lab alerts) | Lab simulation, dated 2026-03-02 | [SOC_Analyst/alert_triage_log.md](SOC_Analyst/alert_triage_log.md) |
| Tickets SOC-001 to SOC-005 | Lab simulation | [SOC_Analyst/tickets/](SOC_Analyst/tickets/) |
| Shift handoff example | Lab simulation | [SOC_Analyst/shift_handoff_example.md](SOC_Analyst/shift_handoff_example.md) |
| SMB brute-force incident | Lab simulation | [Incident_Reports/001_brute_force_smb.md](Incident_Reports/001_brute_force_smb.md) |
| Other incident reports | Lab simulations | [Incident_Reports/](Incident_Reports/README.md) |
| Splunk searches, alerts, dashboards | Lab | [Splunk_SIEM/](Splunk_SIEM/README.md), [Screenshots/Splunk/](Screenshots/Splunk/) |
| Wazuh alerts, FIM, rule notes | Lab / host practice | [Wazuh_SIEM/](Wazuh_SIEM/README.md), [Screenshots/Wazuh/](Screenshots/Wazuh/) |
| Google Cybersecurity Certificate | Completed Jan 20, 2026 | [Coursera verify](https://coursera.org/verify/professional-cert/G1ZK71XXEX93) |

---

## Folder map (SOC first)

| Folder | What an employer will find |
|--------|----------------------------|
| [`SOC_Analyst/`](SOC_Analyst/README.md) | Tier 1 lab simulation: triage, tickets, IOC notes, escalation, handoff |
| [`Incident_Reports/`](Incident_Reports/README.md) | Lab incident reports and playbooks |
| [`Splunk_SIEM/`](Splunk_SIEM/README.md) | Splunk queries, alerts, Sysmon notes |
| [`Wazuh_SIEM/`](Wazuh_SIEM/README.md) | Wazuh setup notes, custom rules, tuning practice |
| [`Screenshots/`](Screenshots/README.md) | Lab captures, grouped so Splunk/Wazuh evidence is easy to find |
| [`Lab_Setup_Manual/`](Lab_Setup_Manual/README.md) | How the lab was built |
| [`Active_Directory/`](Active_Directory/README.md) | DC01 build notes plus Kerberoasting / BloodHound lab notes |
| [`Attack_Simulation/`](Attack_Simulation/README.md) | Lab telemetry generators (nmap, brute force, spray). SQL injection is **planned** |
| [`Web_App_Pentesting/`](Web_App_Pentesting/README.md) | **Planned** — DVWA / Juice Shop stubs only |
| [`Personal_Study/`](Personal_Study/) | Interview and study notes |

Attack and pentest folders stay available, labeled, after the SOC evidence.

---

## What I practiced (junior level)

- Reading Windows Security / Sysmon events in Splunk and writing basic SPL  
- Checking Wazuh alerts, including FIM events  
- Writing a verdict (true positive, false positive, or benign) and a short ticket  
- Documenting a lab incident with timeline, evidence, and next steps  
- Building the lab: VirtualBox, Windows Server AD, Ubuntu Splunk, Docker Wazuh  

I am still learning. This is home-lab practice, not paid SOC employment.

---

## Lab snapshot

- **Host:** Garuda Linux  
- **Virtualization:** VirtualBox  
- **Lab network:** LabNet, `192.168.50.0/24`, domain `cybersec.local`  
- **DC01:** Windows Server 2022 (`192.168.50.5`)  
- **Splunk:** Ubuntu Server (`192.168.50.10`) + Universal Forwarder / Sysmon  
- **Wazuh:** Docker stack on the host + agents  
- **Win11:** `192.168.50.20`  
- **Kali:** `192.168.50.30` (used to generate lab alerts)

```
                    ┌──────────────────────────┐
                    │    VirtualBox Host       │
                    │    Garuda Linux          │
                    │    + Docker (Wazuh)      │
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
│ AD DS / DNS│  │ Splunk      │     │ Sysmon +    │  │ Lab alerts  │
└────────────┘  └─────────────┘     └─────────────┘  └─────────────┘
```

Build notes: [Lab architecture](Lab_Setup_Manual/00_Lab_Architecture.md) · [IP map](Lab_Setup_Manual/01_IP_Address_Map.md)

---

## Contact

- **GitHub:** [Chiburi-sys/cybersecurity-homelab](https://github.com/Chiburi-sys/cybersecurity-homelab)  
- **LinkedIn:** [linkedin.com/in/stacy-bostick-4403a4396](https://www.linkedin.com/in/stacy-bostick-4403a4396/)  
- **Certificate:** [coursera.org/verify/professional-cert/G1ZK71XXEX93](https://coursera.org/verify/professional-cert/G1ZK71XXEX93)  
- **Resume:** Available on request (not stored in this repository)

Open to SOC Tier 1 / junior SOC roles — remote preferred — while relocating to Ricetown, KY.
