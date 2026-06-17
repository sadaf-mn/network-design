# High-Level Design (HLD): Secure Corporate Enterprise Infrastructure

**Author:** Network Infrastructure Engineer  
**Status:** Production-Ready Blueprint  
**Target Architecture:** Secure On-Premises Hybrid Corporate Infrastructure  

---

## 1. Executive Summary

This High-Level Design (HLD) defines the architecture for a highly secure, micro-segmented corporate network infrastructure. The architecture balances high-throughput internal switching, high-density server virtualization, and rigorous perimeter defense controls. The core objectives of this design are absolute traffic visibility, enforcement of zero-trust network access, and the mitigation of internal and external threat vectors.

## 2. Architectural Overview & Topology

The infrastructure utilizes an enterprise edge firewall to act as a centralized policy enforcement engine across all core logical boundaries. The design splits the network into four macro zones:

* **The Internet/Edge WAN Zone:** Handled by a MikroTik modem routing public ISP traffic.
* **The Inter-Site WAN Zone:** Handled by a Cisco Router provisioning dedicated MPLS backhaul connections to corporate remote branches.
* **The Virtual Compute Zone:** Two enterprise-grade HPE ProLiant DL380 G9 servers running VMware ESXi 8.0 hypervisors managed by vCenter.
* **The Local Campus LAN Zone:** A Layer 3 Cisco 3750G core switch cascading to Layer 2 Cisco Catalyst access switches providing segmented endpoint connectivity.

---

## 3. Network Segmentation & Logical Addressing

### 3.1 VLAN & Micro-Segmentation Framework

Traffic separation is maintained through end-to-end IEEE 802.1Q tagging mapped across virtual switches, physical trunks, and sub-interfaces on the security appliance. Rather than hosting servers on a singular flat subnet, virtual machine assets are strictly micro-segmented by functional profile into independent logical zones.

| Functional Zone / Application | VLAN ID | Network Address | Subnet Mask | Gateway Location | Purpose / Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Zone: management** | VLAN 500 | `10.150.70.0` | `/25` (`255.255.255.128`) | Firewall | Hardened In-Band Network & Hypervisor Management |
| **Zone: server_CORE** | VLAN 10 | `10.150.10.0` | `/28` (`255.255.255.240`) | Firewall | Main DC, WSUS, Central Syslog Server |
| **Zone: server_APPS** | VLAN 20 | `10.150.20.0` | `/28` (`255.255.255.240`) | Firewall | ADD DC, Wazuh Node, Accounting / Auth VM |
| **Zone: server_BACKUP** | VLAN 180 | `10.150.69.56` | `/29` (`255.255.255.248`) | Firewall | Veeam Backup Target Environment (Max 6 hosts) |
| **Zone: campus_IT** | VLAN 40 | `10.150.40.0` | `/24` (`255.255.255.0`) | Firewall | IT Administrators & Network Operations |
| **Zone: campus_FINANCE** | VLAN 50 | `10.150.50.0` | `/24` (`255.255.255.0`) | Core Switch | Finance Department Workstations |
| **Zone: campus_FLOOR2** | VLAN 60 | `10.150.60.0` | `/24` (`255.255.255.0`) | Core Switch | General Employee Workstations (Floor 2) |
| **Zone: campus_FLOOR3** | VLAN 70 | `10.150.70.128` | `/24` (`255.255.255.0`) | Core Switch | General Employee Workstations (Floor 3) |

### 3.2 IP Routing & Traffic Management

* **Internal Core Routing:** The Cisco 3750G Core switch manages internal Layer 3 inter-VLAN routing for trusted campus zones (VLANs 50, 60, 70) to optimize internal bandwidth and reduce performance strain on the perimeter security appliance.
* **Stateful Firewall Routing:** Critical networks—specifically the IT Users space (VLAN 40), the Management Zone (VLAN 500), and all independent server zones—terminate directly on the Firewall. This configuration forces all traffic crossing these boundaries to be statefully tracked and audited.
* **Edge Multi-WAN Routing:** Static routing combined with Policy-Based Routing (PBR) on the firewall routes standard internet traffic via the MikroTik edge interface, while securely pinning corporate automation traffic to the private Cisco MPLS circuit path.

### 3.3 Backbone Redundancy & Spanning Tree Posture

* **Redundant Trunking Fabric:** The uplinks connecting the perimeter firewall (`em4`, `em5`), the Core Switch, and Switch 1 are configured as IEEE 802.1Q trunks allowing all enterprise VLAN configurations.
* **Loop Prevention & Failover:** Per-VLAN Rapid Spanning Tree Protocol (PVRST+) is enabled across the physical switching fabric. This topology guarantees a deterministic backup path; if the primary Core-to-Firewall link degrades, campus traffic dynamically reroutes through the Switch 1 transit path without session loss.

---

## 4. Security Architecture & Threat Management

### 4.1 Edge Security & Access Control Policy

The firewall operates on a strict **Default-Deny All** posture. Inter-zone communications require explicit firewall rules defined by Source IP, Destination IP, and Layer 4 Port protocols (e.g., HTTP/HTTPS, LDAP, SMB, SSH).

### 4.2 Intrusion Detection & Prevention (IDS/IPS)

An integrated Snort engine inspects packet payloads across public-facing interfaces. It runs curated, structural deep-packet inspection rule sets to actively drop malicious traffic patterns, scanning attempts, and anomalous handshake behaviors.

### 4.3 Identity-Gated Internet Access (Zero Trust Access)

To prevent unauthorized or untracked internet consumption:

1. End-users occupy an isolated VLAN with no direct default route to the internet.
2. Users must authenticate via an **OpenVPN** client configuration terminating directly on the firewall.
3. User authorization, session accounting, and bandwidth allocations are managed securely through the internal Accounting Server infrastructure.

### 4.4 Switch-Level Hardening

Layer 2 network access points run rigorous security controls:

* **Cisco Port Security:** Ports are locked down to sticky MAC addresses to prevent rogue endpoint installations and MAC flooding attacks.
* **Unused Interfaces:** All unassigned physical switch ports are structurally shut down (`shutdown`) and assigned to an isolated black-hole VLAN.

---

## 5. Compute, Storage, & Virtualization

The private cloud environment consists of two bare-metal HPE ProLiant DL380 G9 servers running VMware ESXi 8.0 hypervisors, managed dynamically by a central VMware vCenter Server instance.

+-------------------------------------------------------------------------+
|                    VMware vCenter Server (10.150.70.20)                 |
+-------------------------------------------------------------------------+
|                               |
+-------------------------+     +-------------------------+
| ESXi Host 1: 10.150.70.22 |   | ESXi Host 2: 10.150.70.23 |
+-------------------------+     +-------------------------+
| [Main DC]   10.150.10.2 |     | [ADD DC]    10.150.20.2 |
| [vCenter]   10.150.70.20|     | [Veeam BK]  10.150.69.58|
| [WSUS]      10.150.10.3 |     | [Wazuh]     10.150.20.3 |
| [Syslog]    10.150.10.4 |     | [Accounting]10.150.20.4 |
+-------------------------+     +-------------------------+

* **Directory Services & DNS:** Built on a redundant Active Directory design (Main DC and ADD DC) utilizing a split DNS configuration. Local directory queries resolve via the Domain Controllers, while network edge name resolution runs securely via the firewall's DNS forwarder.
* **Patch Management:** An internal Microsoft Windows Server Update Services (WSUS) platform acts as a centralized upstream source for all Windows servers and client endpoints to optimize WAN usage.

---

## 6. Monitoring, Logging, & Disaster Recovery

### 6.1 Security Information & Event Management (SIEM)

* **Wazuh Agents:** Installed across all domain controllers, functional servers, and end-user workstations to track file integrity, check system vulnerabilities, and monitor host behaviors.
* **Centralized Syslog:** A Kiwi Syslog server acts as a centralized log repository, ingesting continuous state messages, login audits, and rule triggers directly from the switches and firewall.

### 6.2 Disaster Recovery & Configuration Archiving

* **Veeam Backup & Replication:** Configured with daily automated snapshot schedules targeted at mission-critical directory and accounting VMs. Backup targets write securely to a dedicated, network-isolated physical NAS environment within `Zone: server_BACKUP`.
* **Switch Configuration Archiving:** Access and core switches use automated scripts to dump running configurations into time-stamped text files immediately upon tracking a physical configuration change.
* **Air-Gapped Redundancy:** All critical configurations and raw Veeam backup files are manually copied to external physical hard disks at regular intervals to safeguard against potential ransomware scenarios
