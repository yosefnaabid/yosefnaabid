# Yosef Naabid

**Systems Administrator, Linux and Windows** · infrastructure as code · virtualization · network security

I work on an Indra project for the banking sector, on Active Directory Tier 0. I automate what I administer, and I do not trust a backup until I have restored it.

## What I do now

* I coordinate critical changes to Active Directory Tier 0, from the change request to the overnight window, and validate health and replication before and after with PowerShell.
* After each round of patching I check that the privileged access platform is still fully working (CyberArk).
* I manage the vulnerability cycle, from security bulletins to remediation (Qualys).
* I administer hybrid identities across Active Directory and Entra ID.

## Before this

**Meridia Softworks, hosting provider.** I was the only technical lead of a 24/7 production.

* The whole stack rebuilds from scratch in 15 minutes with Ansible, Bash and Git. That let me move production to a dedicated server without clients noticing, and cut infrastructure costs by 80% (2,400 euros a year).
* More than 20 containerized services, each with its own CPU and memory limits and automatic restarts (Docker, Nginx).
* Administration happened off the internet, through a WireGuard tunnel that ended at the router, with intrusion attempts blocked automatically (MikroTik RouterOS, CrowdSec, nftables).
* The production database had a recovery time of 10 minutes, checked every month with a full restore (PostgreSQL).
* Failures were detected in under 60 seconds and services recovered on their own (Prometheus, Alertmanager, systemd).

**PgO UCAM Group and Clínicas DEA, 12 clinics and 2,000 users.**

* I migrated 50 physical servers to 140 virtual machines in high availability on VMware vSphere.
* I hardened Active Directory with LAPS, tiered admin accounts and Conditional Access in Entra ID.
* I segmented more than 1,800 devices into 12 VLANs with IPSec tunnels between sites, and handled patching with SCCM and WSUS.
* I set up immutable Veeam backups over 50 TB of clinical records for the GDPR audit, taking recovery time from 24 hours to under 2.
* Zabbix and Grafana, tied into ServiceNow, detected critical outages in under 3 minutes.
* I saved 15,000 euros a year in Microsoft 365 by auditing licence use with PowerShell.

## Projects

* [network-segmentation-lab](https://github.com/yosefnaabid/network-segmentation-lab) is a network of six VLANs on Proxmox and OPNsense where the firewall rules are compiled from one YAML policy file. A pytest suite runs in CI and proves that traffic between VLANs stays blocked after every change. Terraform and Ansible handle provisioning, with some chaos testing on top.
* [activedirectory-lab](https://github.com/yosefnaabid/activedirectory-lab) is a Windows Server domain built from PowerShell alone and hardened with the CIS Benchmark. It covers DHCP, GPOs, user lifecycle fed from CSV files, and a RHEL node joined to the domain behind a Squid proxy. Pester tests and PSScriptAnalyzer run in CI.
* [proxmox-backup-lab](https://github.com/yosefnaabid/proxmox-backup-lab) automates backup and disaster recovery on Proxmox VE with Ansible, end to end, and verifies it with real restores.
* [zabbix-lab](https://github.com/yosefnaabid/zabbix-lab) builds Zabbix 6 monitoring on Debian 12 from code. Server, agent, hosts, triggers and alerting all get registered through the API.
* [yosefnaabid.com](https://yosefnaabid.com) is my site. I host it myself on Azure.

## Stack

**Systems & virtualization**

![Debian](https://img.shields.io/badge/Debian-A81D33?logo=debian&logoColor=white)
![RHEL](https://img.shields.io/badge/RHEL-EE0000?logo=redhat&logoColor=white)
![AlmaLinux](https://img.shields.io/badge/AlmaLinux-0F4266?logo=almalinux&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4)
![Proxmox VE](https://img.shields.io/badge/Proxmox_VE-E57000?logo=proxmox&logoColor=white)
![VMware](https://img.shields.io/badge/VMware_ESXi%2FvCenter-607078)

**Network & security**

![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?logo=opnsense&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?logo=wireguard&logoColor=white)
![nftables](https://img.shields.io/badge/nftables-1A1A1A)
![MikroTik](https://img.shields.io/badge/MikroTik_RouterOS-293239)
![CrowdSec](https://img.shields.io/badge/CrowdSec-121C3A)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white)

**Automation & IaC**

![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

**Monitoring, backup & data**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-D40000)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Veeam](https://img.shields.io/badge/Veeam-00B336)

On top of those I also work with Hyper-V, Sophos XGS, SELinux, Alertmanager, Active Directory (GPO, LAPS, Tiering), Entra ID, Microsoft 365, CyberArk, Qualys, SCCM, WSUS, IPSec, VLANs, DHCP, DNS, Git, pytest and Pester.

I hold the CCNA 200-301, Azure AZ-104, ITIL Foundation and Google Cybersecurity certifications.

Spanish is my first language. I work in English as well (B2, Cambridge certified).

## Contact

Open to systems administration roles anywhere in Spain, on site or remote, and to international remote work. I work across Linux, Windows and hybrid environments.

Find me on [LinkedIn](https://www.linkedin.com/in/yosefnaabid) or at [yosefnaabid.com](https://yosefnaabid.com).
