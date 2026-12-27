# Attack simulation (lab telemetry)

**Status:** Lab exercises used to generate alerts for detection and triage practice. This is not a pentest portfolio.

These notes stay in the repo so a reviewer can see what created the Splunk/Wazuh alerts. Lead with [SOC_Analyst](../SOC_Analyst/README.md) and [Incident_Reports](../Incident_Reports/README.md).

---

## Completed lab writeups

| File | Topic | MITRE ATT&CK |
|------|-------|--------------|
| [nmap_port_scan.md](nmap_port_scan.md) | Port scan / enumeration | T1046 |
| [smb_brute_force.md](smb_brute_force.md) | SMB brute force (Win11) | T1110 |
| [brute_force_ssh.md](brute_force_ssh.md) | SSH brute force (Ubuntu) | T1110.001 |
| [ad_attacks.md](ad_attacks.md) | Kerberoasting, password spray, enumeration | T1558.003, T1110.003, T1087.002 |
| [malware_execution.md](malware_execution.md) | Payload / LOLBin lab notes | T1059 |
| [vulnerability_assessment.md](vulnerability_assessment.md) | Nmap-based lab host review | — |
| [reverse_shell_sim.md](reverse_shell_sim.md) | Reverse shell lab notes (screenshot not captured) | T1059.003 |
| [malware_behavior_lab.md](malware_behavior_lab.md) | EICAR and related lab telemetry notes | — |

## Planned

| File | Topic |
|------|--------|
| [sql_injection_dvwa.md](sql_injection_dvwa.md) | DVWA SQL injection — **planned**, not completed |

---

## Goal

Produce lab alerts that can be triaged and written up.
