# Hybrid Infrastructure Monitoring: Zabbix 7.0 + Proxmox VE + NetBird

Reference architecture and configuration toolkit for monitoring NAT-restricted Proxmox VE hypervisors and LXC containers from a central Zabbix 7.0 LTS server over a Zero-Trust WireGuard mesh VPN (NetBird) without exposing management ports to the public internet.

## Architecture Overview
- **Central Monitoring (`192.168.56.0/24`):** `zbx-server` running Zabbix 7.0 LTS Server, PostgreSQL, Nginx, and Zabbix Agent 2.
- **Remote Branch behind NAT (`192.168.60.0/24`):** `pve-branch` running Proxmox VE 9 with unprivileged Debian 12 LXC container (`CT 101 / web-branch`).
- **Zero-Trust Overlay (`100.116.0.0/16`):** NetBird peer-to-peer WireGuard mesh connecting `zbx-server` and `pve-branch`.

## Key Features
- **Zero-Trust Transport:** All Zabbix agent traffic, ICMP checks, and API polling traverse encrypted WireGuard tunnels.
- **Least-Privilege Proxmox API Access:** Dedicated API token (`root@pam!zabbix`) scoped to the read-only `PVEAuditor` role.
- **Self-Signed TLS Workaround with Native LLD:** Custom `zabbix-agent2` `UserParameter` keys (`pve.resources`, `pve.status`) bypass Zabbix HTTP agent TLS validation errors while preserving Low-Level Discovery (LLD) for nodes, storage, and LXC containers.
- **Validated Incident Scenarios:**
  1. Remote LXC container outage (`pct stop 101`) detection and auto-recovery.
  2. VPN link failure (`netbird down`) triggering ICMP and agent unavailability alerts.
  3. CPU saturation stress testing and metric graphing.

## Quick Setup
1. Join both the Zabbix server and Proxmox VE host to the same NetBird network.
2. Create a Proxmox API token with the `PVEAuditor` role on `/`.
3. Deploy `configs/proxmox.conf` to `/etc/zabbix/zabbix_agent2.d/proxmox.conf` on the Proxmox node, replacing the placeholder token and IP.
4. Restart `zabbix-agent2` and map `Get cluster resources` / `Get cluster status` in the `Proxmox VE by HTTP` template to keys `pve.resources` and `pve.status`.

## Roadmap
- Idempotent Ansible playbooks for automated deployment.
- Native Zabbix YAML templates for NetBird WireGuard peer telemetry.
- Automated fault-injection test scripts and CI linting.
