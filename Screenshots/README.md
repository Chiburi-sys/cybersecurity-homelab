# Screenshots

Lab captures for the portfolio. Start with Splunk and Wazuh if you are reviewing SOC evidence. Setup screenshots (IPs, installs) are further down.

---

## SOC / SIEM evidence (look here first)

### Splunk — `Splunk/`

| File | What it shows |
|------|----------------|
| `Splunk_SOC_dashboard_with_data.png` | SOC dashboard with lab data |
| `splunk_soc_dashboard_overview.png` | Dashboard overview |
| `Splunk_SOC_dashboard_edit_mode.png` | Dashboard edit mode |
| `Splunk_DC01_log_sources_verified.png` | DC01 log sources in Splunk |
| `Splunk_Running.png` | Splunk running |
| `Splunk_failed_logins_4625_table.png` | Failed logon table (4625) |
| `splunk_failed_logins_4625_brute_force.png` | Failed logons tied to brute-force lab activity |
| `Splunk_failed_logins_timechart.png` | Failed logons over time |
| `Splunk_attack_timeline_fail_to_success.png` | Fail-then-success timeline |
| `Splunk_attack_events_by_source_ip.png` | Events grouped by source IP |
| `splunk_alert_brute_force_config.png` / `Splunk_alert_brute_force_config_v2.png` | Brute-force alert setup |
| `splunk_alert_port_scan_config.png` / `Splunk_alert_port_scan_config_v2.png` | Port-scan alert setup |
| `splunk_alert_suspicious_process_config.png` / `Splunk_alert_suspicious_process_config_v2.png` | Suspicious-process alert setup |

### Wazuh — `Wazuh/`

| File | What it shows |
|------|----------------|
| `Wazuh_dashboard_active_agent.png` | Dashboard with an active agent |
| `Wazuh_docker_deployment.png` | Docker deployment |
| `wazuh_ssh_brute_force_test.png` | SSH brute-force lab test |
| `wazuh_incident_investigation_history.png` | Investigation history |
| `wazuh_rootkit_detection_passwd.png` | Rootcheck / passwd anomaly |
| `wazuh_pacman_integrity_check.png` | Package integrity check |
| `wazuh_vulnerability_dashboard.png` | Vulnerability dashboard |
| `wazuh_vulnerability_events.png` | Vulnerability events |
| `wazuh_virustotal_eicar_detection.png` | EICAR / VirusTotal lab test |
| `discord_soar_interactive_bot.png` | Lab Discord alert bot (not a production SOAR) |

### Win11 Splunk / Sysmon — `Win11/`

`Win11_Splunk_Logged_in.png`, `Win11_Splunk_Health.png`, `Win11_Splunk_Search_and_Reporting.png`, `Win11_Splunk_creating_dashboard.png`, `Win11_Editing_input_for_splunk.png`, `Win11_Sysmon_conf.png`

---

## Lab build screenshots

### Windows 11 — `Win11/`

- `win11_static_ip_config.png` — adapter static IP  
- `Win11_ipconfig_output.png` — `ipconfig` confirmation  
- `Win11_ping_other_vm.png` — ping check  
- `Windows_VM_Firewall.png` — firewall view  
- `Win11_restarting_services.png` — service restart  
- `W11_Transfer_host_files.png` / `W11_VM_Transfer_with_Host.png` — file transfer with host  

There is no `Win11_checking_static_ip.png` in this folder. Use `win11_static_ip_config.png` and `Win11_ipconfig_output.png`.

### Windows Server 2022 / DC01 — `Win_Server22/`

AD DS install, OUs, users, static IP, SPN for `svc_sql`, Splunk forwarder install and `inputs.conf` / `outputs.conf`.

### Ubuntu Server / Splunk install — `Ubuntu_Server/`

Static IP, Splunk download/install/start, certificate steps.

Renamed for readability (same captures):

- `Ubuntu_Server_Making_files_dir_and_changing_permissions.png`
- `Ubuntu_Server_changing_owner_permissions.png`

### Kali — `Kali_Linux/`

Connectivity checks and tool setup. Attack screenshots used as **telemetry for detection practice**:

- `Kali_pinging_Windows.png` — ping to Windows  
- `Kali_pinging_Windows_alt.png` — second Windows ping capture  
- `Kali_pinging_ubuntu.png` — ping to Ubuntu  
- `Kali_Pinging_Other_VMs.png` — ping sweep  
- `Kali_pinging_other_vms_same_capture.png` — same image as the ping sweep (old name had a space)  
- `Kali_nmap_enum4linux_with_splunk.png` — nmap / enum4linux with Splunk nearby  
- `Updating_Kali.png`, `Editing_static_ip.png`, `Restarting_network.png`  
- `AD_Attacks/` — Impacket/CrackMapExec install, password spray, Kerberos clock-skew error/retry, ntpdate  

### Other

- `GitHub/GitHub_portfolio_repo.png` — repository screenshot  
- `Attack_Simulations/` — not present in this repo; reverse-shell capture was not saved  

There is no `virtualbox.png` in this folder.

---

## Goal

Let a reviewer find alert, dashboard, and investigation screenshots without opening every setup image.
