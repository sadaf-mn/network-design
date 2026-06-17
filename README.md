# Enterprise-Grade Secure Hybrid Network Architecture

## What this is

This project showcases a secure, high-availability hybrid enterprise network design featuring a segmented multi-tier architecture. It integrates dedicated security zones via a Next-Generation Firewall (NGFW), a collapsed-core switching fabric with full backbone redundancy, a virtualized private cloud environment utilizing VMware ESXi 8.0 on HPE ProLiant G9 hardware, and secure multi-site WAN connectivity via an MPLS backbone and remote access VPNs.

## Why I built it

I designed and implemented this architecture to demonstrate modern infrastructure engineering principles, focusing on high availability, application-layer micro-segmentation, defensive posture hardening, and automated infrastructure maintenance. It serves as a sanitized, production-ready blueprint of an enterprise infrastructure optimized for secure data transit, centralized endpoint visibility, and robust disaster recovery.

## Technologies used

* **Routing & Switching:** Cisco 3750G (Core), Cisco 2960G/2960X (Access), Cisco Routers (MPLS WAN), MikroTik (Internet Edge)
* **Virtualization & Compute:** HPE ProLiant DL380 G9 Servers, VMware vSphere ESXi 8.0, VMware vCenter Server
* **Security & Edge:** Enterprise Next-Generation Firewall (with Snort IDS/IPS & OpenVPN), Cisco Port Security, Wazuh SIEM/EDR agents
* **Infrastructure Services:** Active Directory Domain Services (AD DS), Microsoft WSUS, SolarWinds Kiwi Syslog, Veeam Backup & Replication, NAS Local Storage

## Architecture

+-------------------+
                        |   MikroTik Edge   | ----> Public Internet
                        +-------------------+
                                  | (em0)
+-------------------+ (em1)  +-----------+ (em2/em3)   +--------------------+
| Cisco MPLS Router |-------|  Firewall  |------------| ESXi Hypervisors   |
+-------------------+       +-----------+            | (Server Zones /28) |
                              | (em5)  | (em4)       +--------------------+
                              |        |                       | (VLAN 180)
                        Trunk |        | Trunk                 v
                              |        +---------------+ +--------------+
                              v                        | |  NAS Storage |
                        +----------+      Trunk        v +--------------+
                        | Switch 1 |---------------->+------------------+
                        | (2960G)  |                 | Cisco 3750G Core |
                        +----------+                 +------------------+
                         (IT Users)                     |    |         |
                                      +-----------------+    |         +-----------------+
                                      |                      v                           |
                                 +----------+           +----------+                +----------+
                                 | Switch 2 |           | Switch 3 |                | Switch 4 |
                                 | (2960X)  |           | (2960G)  |                | (2960X)  |
                                 +----------+           +----------+                +----------+
                                  (Finance)              (Floor 2)                   (Floor 3)

The network relies on a collapsed-core switching topology with redundant trunking paths. The perimeter NGFW acts as the centralized policy enforcement engine for all virtual server zones and the IT management segment, while internal general campus routing is offloaded to a Layer 3 Cisco core switch. A high-availability loop between the Firewall, Switch 1, and the Core Switch is secured using Rapid Spanning Tree Protocol (RSTP) to prevent network downtime.

## Key features

* **Application-Layer Micro-Segmentation:** Compute resources and VMs are strictly isolated into distinct subnet masks (`/28` and `/29` spaces) depending on their functional requirements to limit the network blast radius.
* **Hardened Management Zone:** Hypervisor VMkernels, the central vCenter appliance, and physical network management interfaces are restricted entirely to a private, high-security `/25` segment (VLAN 500).
* **Zero-Trust Firewall Policy:** Explicit whitelist filtering strictly enforces source IP, destination IP, and specific service ports; all other traffic is blocked via default-deny rules.
* **Identity-Based Network Access:** Internet access is strictly gated behind an OpenVPN server running on the NGFW, authenticated against a centralized user accounting database.
* **Proactive Security Hardening & SIEM:** Layer 2 switch ports are protected with MAC-limiting port security. Endpoint logs and system state events are continuously shipped via Wazuh agents and Kiwi Syslog to a centralized monitoring infrastructure.
* **Automated Configuration Backup & DR:** Features automated, state-change triggered Cisco iOS configuration archives alongside automated Veeam VM backups targeting an isolated NAS storage infrastructure within a dedicated backup security zone.

## How to run it

As this represents a high-level conceptual structural design, the deployment can be replicated or simulated using the following steps:

1. **Emulation:** Import the provided network topology layout into **GNS3** or **Cisco Packet Tracer** using equivalent Cisco IOS images.
2. **Hypervisor Provisioning:** Deploy a VMware vSphere home lab environment, establishing the distributed vSwitches matching the designated VLAN IDs.
3. **Firewall Ruleset Execution:** Utilize the template configuration matrix located in the `/config` directory of this repo to seed base object groups, Snort rules, and NAT rules.

## What I learned

* **Advanced Edge Engineering:** Gained deep experience configuring multi-WAN routing topologies, carefully managing stateful inspection tracking between a standard internet breakout and a private MPLS enterprise path.
* **Backbone Redundancy & Spanning Tree Optimization:** Designed a loop-free redundant switching backbone using Per-VLAN Rapid Spanning Tree Protocol (PVRST+) to facilitate stateful interface failovers between edge firewalls and access switch rings.
* **Variable Length Subnet Masking (VLSM) Execution:** Applied precision IP planning to balance low address-wastage spaces (like small `/29` segments for critical backup targets) with highly dense `/24` or `/25` subnets for campus distribution zones.
