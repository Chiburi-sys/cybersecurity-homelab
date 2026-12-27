# Lab setup manual

Build notes for the home lab. Employers reviewing SOC work can skip this folder unless they want to see how the lab was put together.

> Lab build supports detection practice. It is not a production network.

---

## Module 1: Network

- [Lab architecture](00_Lab_Architecture.md) — 4-VM lab topology  
- [IP address map](01_IP_Address_Map.md) — static IPs for DC01, Splunk, Win11, Kali  

## Module 2: Active Directory

- [AD DS setup](ad_setup_guide.md) — Windows Server 2022 promotion, OUs, users  

## Module 3: Splunk

- [Splunk Enterprise setup](splunk_setup.md) — Splunk on Ubuntu Server  
- [Universal Forwarder setup](splunk_forwarder_setup.md) — Windows log shipping  

## Module 4: Wazuh

- [Wazuh Docker deployment](wazuh_setup.md) — manager / indexer / dashboard and agents  

## Module 5: Vulnerable web app — planned

- [DVWA setup](dvwa_setup_guide.md) — **planned**, not deployed  

After the lab is up, SOC practice is in [`../SOC_Analyst/`](../SOC_Analyst/README.md). Attack notes exist to generate lab alerts: [`../Attack_Simulation/`](../Attack_Simulation/README.md).
