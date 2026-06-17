# High-Level Design (HLD): Secure Enterprise Hybrid Network

**Document type:** Architecture documentation (reconstructed, sanitized reference design)
**Author's role in this environment:** Implemented, maintained, and hardened this architecture in production over approximately four years; this document was not part of the original design process but is written here as a formal HLD based on direct operational knowledge of the environment.
**Target Architecture:** Secure On-Premises Hybrid Corporate Infrastructure

---

## 1. Executive Summary

This document describes the architecture of a secure, micro-segmented corporate network that I operated and maintained as a Network Security Engineer. The design balances high-throughput internal switching, virtualized server infrastructure, and firewall-centric perimeter defense. Its core properties are full traffic visibility, zero-trust-style access control between zones, and layered mitigation of internal and external threats.

The architecture itself predates my involvement — my role was to implement changes within it, maintain and harden its components, and keep it operating reliably. This document reconstructs and generalizes that architecture (with all company-identifying details removed) as a way of demonstrating my understanding of enterprise network design, independent of who originally authored it.

## 2. Architectural Overview & Topology

The infrastructure uses an enterprise edge firewall as the centralized policy enforcement point across all core logical boundaries. The network is split into four macro zones:

* **The Internet/Edge WAN Zone:** A MikroTik device routing public ISP traffic.
* **The Inter-Site WAN Zone:** A Cisco router provisioning dedicated MPLS backhaul connections to remote branches.
* **The Virtual Compute Zone:** Two HPE ProLiant DL380 G9 servers running VMware ESXi 8.0, managed by vCenter.
* **The Local Campus LAN Zone:** A Layer 3 Cisco 3750G core switch cascading to Layer 2 Cisco Catalyst access switches.

---

## 3. Network Segmentation & Logical Addressing

### 3.1 VLAN & Micro-Segmentation Framework

Traffic separation is maintained through end-to-end IEEE 802.1Q tagging across virtual switches, physical trunks, and firewall sub-interfaces. Rather than a flat subnet, virtual machine assets are segmented by functional role into independent zones.

| Functional Zone / Application | VLAN ID | Network Address | Subnet Mask | Gateway Location | Purpose / Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Zone: management** | VLAN 500 | `10.150.70.0` | `/25` (`255.255.255.128`) | Firewall | Hardened in-band network & hypervisor management |
| **Zone: server_CORE** | VLAN 10 | `10.150.10.0` | `/28` (`255.255.255.240`) | Firewall | Main DC, WSUS, central syslog server |
| **Zone: server_APPS** | VLAN 20 | `10.150.20.0` | `/28` (`255.255.255.240`) | Firewall | ADD DC, Wazuh node, accounting/auth VM |
| **Zone: server_BACKUP** | VLAN 180 | `10.150.69.56` | `/29` (`255.255.255.248`) | Firewall | Veeam backup target environment (max 6 hosts) |
| **Zone: campus_IT** | VLAN 40 | `10.150.40.0` | `/24` (`255.255.255.0`) | Firewall | IT administrators & network operations |
| **Zone: campus_FINANCE** | VLAN 50 | `10.150.50.0` | `/24` (`255.255.255.0`) | Core switch | Finance department workstations |
| **Zone: campus_FLOOR2** | VLAN 60 | `10.150.60.0` | `/24` (`255.255.255.0`) | Core switch | General employee workstations (Floor 2) |
| **Zone: campus_FLOOR3** | VLAN 70 | `10.150.70.128` | `/24`* | Core switch | General employee workstations (Floor 3) |

\* *Floor 3 uses the upper half of the `10.150.70.0/24` block via VLSM, distinct from the `/25` management subnet occupying the lower half of the same `/24` range.*

### 3.2 IP Routing & Traffic Management

* **Internal core routing:** The Cisco 3750G core switch handles Layer 3 inter-VLAN routing for trusted campus zones (VLANs 50, 60, 70), reducing load on the perimeter firewall.
* **Stateful firewall routing:** The IT users zone (VLAN 40), the management zone (VLAN 500), and all server zones terminate directly on the firewall, so traffic crossing these boundaries is statefully tracked and logged.
* **Edge multi-WAN routing:** Static routing combined with Policy-Based Routing (PBR) on the firewall sends standard internet traffic via the MikroTik edge interface, while pinning specific corporate traffic to the private MPLS circuit.

### 3.3 Backbone Redundancy & Spanning Tree Posture

* **Redundant trunking:** Uplinks connecting the firewall (`em4`, `em5`), the core switch, and Switch 1 are configured as 802.1Q trunks carrying all relevant VLANs.
* **Loop prevention & failover:** Per-VLAN Rapid Spanning Tree (PVRST+) runs across the switching fabric, so if the primary core-to-firewall link degrades, campus traffic reroutes through the Switch 1 path without dropping sessions.

---

## 4. Security Architecture & Threat Management

### 4.1 Edge Security & Access Control Policy

The firewall enforces a default-deny posture. Inter-zone communication requires an explicit rule defined by source IP, destination IP, and Layer 4 port (HTTP/HTTPS, LDAP, SMB, SSH, etc.).

### 4.2 Intrusion Detection & Prevention (IDS/IPS)

An integrated Snort engine inspects packet payloads on public-facing interfaces, running rule sets to drop known malicious patterns, scanning attempts, and anomalous handshake behavior.

### 4.3 Identity-Gated Internet Access

To prevent unauthorized or untracked internet use:

1. End users sit in an isolated VLAN with no direct default route to the internet.
2. Users authenticate via an OpenVPN client connection terminating on the firewall.
3. Authorization, session accounting, and bandwidth allocation are managed through an internal accounting server.

### 4.4 Switch-Level Hardening

* **Port security:** Access ports are locked to sticky MAC addresses to limit rogue device connections and MAC flooding.
* **Unused interfaces:** Unassigned switch ports are administratively shut down and placed into an isolated black-hole VLAN.

---

## 5. Compute, Storage & Virtualization

The private compute environment consists of two HPE ProLiant DL380 G9 servers running VMware ESXi 8.0, managed by a central vCenter instance.

```
                    VMware vCenter Server (10.150.70.20)
                                |
            +-------------------+-------------------+
            |                                       |
  ESXi Host 1: 10.150.70.22              ESXi Host 2: 10.150.70.23
  - Main DC      10.150.10.2             - ADD DC       10.150.20.2
  - vCenter      10.150.70.20            - Veeam BK     10.150.69.58
  - WSUS         10.150.10.3             - Wazuh        10.150.20.3
  - Syslog       10.150.10.4             - Accounting   10.150.20.4
```

* **Directory services & DNS:** A redundant Active Directory design (Main DC and ADD DC) with split DNS — internal queries resolve via domain controllers, while edge name resolution runs through the firewall's DNS forwarder.
* **Patch management:** An internal WSUS instance serves as the upstream update source for Windows servers and endpoints, reducing WAN bandwidth use.

---

## 6. Monitoring, Logging & Disaster Recovery

### 6.1 Security Information & Event Management

* **Wazuh agents** run on domain controllers, application servers, and endpoints, tracking file integrity, vulnerabilities, and host behavior.
* **Centralized syslog** (Kiwi Syslog) ingests state messages, login audits, and rule triggers from switches and the firewall.

### 6.2 Disaster Recovery & Configuration Archiving

* **Veeam Backup & Replication** runs scheduled snapshots of critical directory and accounting VMs, writing to an isolated NAS target in the backup zone.
* **Switch configuration archiving:** Scripts dump running configuration to timestamped files when a change is detected.
* **Air-gapped redundancy:** Critical configurations and backup files are periodically copied to offline physical media as ransomware protection.

---

## A note on this document

This HLD reflects my operational understanding of an architecture I worked within, not a design I authored from a blank page. I've written it up in this format deliberately, as practice for the kind of design documentation expected in network design and cloud networking roles — areas I'm actively moving toward after four years focused primarily on implementation and maintenance.
