# IP Addressing & Micro-Segmentation Plan

This document details the logical IP addressing schema and security zone topology implemented across the enterprise network. The architecture utilizes a meticulously partitioned `10.150.0.0/16` private address space to enforce strict application-layer micro-segmentation and robust in-band infrastructure management.

## 1. Architectural Strategy

* **Zero-Trust Micro-Segmentation:** Mission-critical services are isolated into application-specific security zones and dedicated VLAN subnets (e.g., `/29` allocations for backup systems). This limits the lateral movement of threats and forces inter-VM communication through stateful firewall inspection.
* **Consolidated Management Zone:** Core network switches, physical ESXi hypervisors, and the central vCenter appliance are consolidated into a dedicated, high-security `/25` subnet (VLAN 500) to isolate management traffic from general data planes.
* **Deterministic Gateway Allocation:** Within each subnet, default gateways terminate explicitly on the security appliance interfaces to ensure centralized policy enforcement.

---

## 2. Infrastructure & Management Zone (VLAN 500)

* **Subnet:** `10.150.70.0/25`
* **Subnet Mask:** `255.255.255.128`
* **Default Gateway:** `10.150.70.1` (Firewall Management Interface Component)
* **Firewall Zone:** `Zone: management`

| Device / Asset Name | IP Address | Assignment Type | Purpose / Description |
| :--- | :--- | :--- | :--- |
| **Default Gateway** | `10.150.70.1` | Static | Next-Gen Firewall Security Interface |
| **Core Switch** | `10.150.70.10` | Static | Cisco 3750G In-Band Management Interface |
| **Switch 1** | `10.150.70.11` | Static | Cisco 2960G (IT Access) Management Interface |
| **vCenter Server** | `10.150.70.20` | Static | VMware vCenter Management Appliance VM |
| **ESXi Host 1** | `10.150.70.22` | Static | HPE DL380 G9 Hypervisor VMkernel (Server 1) |
| **ESXi Host 2** | `10.150.70.23` | Static | HPE DL380 G9 Hypervisor VMkernel (Server 2) |

---

## 3. Segmented Server & Application Zones

To prevent general internal network discovery, virtual machines are divided into distinct functional subnets. Each environment maps directly to a matching, isolated layer 2 broadcast domain and firewall-facing interface.

### 3.1 Data Protection & Backup Environment

* **Subnet:** `10.150.69.56/29`
* **Subnet Mask:** `255.255.255.248` (Max 6 usable hosts)
* **Default Gateway:** `10.150.69.57`
* **VLAN ID:** `VLAN 180`
* **Firewall Zone:** `Zone: server_BACKUP`

| Asset Name | IP Address | Role | Description |
| :--- | :--- | :--- | :--- |
| **Default Gateway** | `10.150.69.57` | Static | Firewall Interface (`em3` sub-interface) |
| **Veeam BK VM** | `10.150.69.58` | Static | Veeam Backup & Replication target server |

### 3.2 Production Application & Security Segments

 *(Conceptual Templates)*
Following the exact design architecture proven above, other core assets utilize customized, distinct network bounds:

* **Active Directory / Identity Environment:** Isolated into a dedicated Domain Controller VLAN with strict inbound LDAP/Kerberos policy mappings (e.g., `10.150.10.0/28`).
* **SIEM / Monitoring Environment (Wazuh & Syslog):** Segmented into a distinct security logging zone, allowing only encrypted log-shipping agents to communicate inward from client spaces (e.g., `10.150.20.0/28`).
* **Accounting & Business Systems:** Placed behind a dedicated application zone, gated entirely via identity-based OpenVPN authorization policies (e.g., `10.150.30.0/28`).

## 4. Extended Network Allocations & Expansion Templates

To maintain configuration consistency across the campus LAN and virtual compute zones, all remaining access layer hardware and user subnets follow a strict, deterministic block allocation strategy.

### 4.1 Access Layer Switch Management (VLAN 500 Continuum)

Remaining campus switches occupy sequential IP allocations within the hardened management subnet (`10.150.70.0/25`):

* `10.150.70.12` — **Switch 2** (Cisco 2960X Finance Access Switch)
* `10.150.70.13` — **Switch 3** (Cisco 2960G Floor 2 Access Switch)
* `10.150.70.14` — **Switch 4** (Cisco 2960X Floor 3 Access Switch)

### 4.2 Core Virtual Machine Infrastructure (/28 Blocks)

Production VMs use structured `/28` boundaries (providing 14 usable hosts per subnet). Gateways are consistently assigned to the first usable host (`.1`), and servers are assigned sequentially:

#### Server Zone A: Core Services (`10.150.10.0/28`)

* `10.150.10.1` — Default Gateway (Firewall Sub-interface)
* `10.150.10.2` — **Main DC** (Active Directory Domain Controller & Primary DNS)
* `10.150.10.3` — **WSUS** (Windows Server Update Services Server)
* `10.150.10.4` — **Syslog** (SolarWinds Kiwi Central Logging Server)

#### Server Zone B: Security & Applications (`10.150.20.0/28`)

* `10.150.20.1` — Default Gateway (Firewall Sub-interface)
* `10.150.20.2` — **ADD DC** (Additional Domain Controller & Secondary DNS)
* `10.150.20.3` — **Wazuh** (SIEM / Endpoint Detection & Response Master Node)
* `10.150.20.4` — **Accounting** (Internal Financial Server & OpenVPN Directory Target)

---

## 5. Campus User DHCP Scopes (/24 Blocks)

User access networks leverage high-capacity `/24` subnets (254 usable addresses). Static exclusions are applied to the first 10 addresses of each pool to protect local hardware gateways, while the remaining address space is managed dynamically by the centralized DHCP engine.

* **IT Users VLAN (VLAN 40):** `10.150.40.0/24`
  * *Gateway:* `10.150.40.1` (Terminated on Firewall)
  * *DHCP Pool Range:* `10.150.40.11` to `10.150.40.254`
* **Finance VLAN (VLAN 50):** `10.150.50.0/24`
  * *Gateway:* `10.150.50.1` (Terminated on Core Switch)
  * *DHCP Pool Range:* `10.150.50.11` to `10.150.50.254`
* **Floor 2 Users (VLAN 60):** `10.150.60.0/24`
  * *Gateway:* `10.150.60.1` (Terminated on Core Switch)
  * *DHCP Pool Range:* `10.150.60.11` to `10.150.60.254`
* **Floor 3 Users (VLAN 70):** `10.150.70.128/24` *[Note: Leverages separate allocation pool]*
  * *Gateway:* `10.150.70.129` (Terminated on Core Switch)
  * *DHCP Pool Range:* `10.150.70.140` to `10.150.70.254`
