# Enterprise Secure Hybrid Network — Architecture Documentation

## What this is

This project documents the architecture of a secure, segmented enterprise network: a Next-Generation Firewall (NGFW) acting as a zero-trust policy enforcement point, a collapsed-core switching fabric with redundant trunking, a virtualized compute environment on VMware ESXi, and multi-site WAN connectivity via MPLS and remote-access VPN.

It includes a full High-Level Design (HLD) document, an IP addressing and micro-segmentation plan, and an architecture diagram.

## Why I built it

I worked hands-on with this network infrastructure for four years as a Network Security Engineer, primarily implementing, maintaining, and hardening designs within an existing architecture — including firewall policy management, VLAN segmentation, VPN deployment, and SIEM/monitoring integration.

This repository is a sanitized, generalized reconstruction of that environment (all company-identifying details removed), written up as formal documentation. I had not previously produced this kind of High-Level Design and IP addressing documentation in a professional setting, so this project also represents my first time formally documenting infrastructure I understood operationally but had only configured, not authored as a top-down design — a skill I'm deliberately building as I move toward network design and cloud networking roles.

## Technologies represented

* **Routing & Switching:** Cisco 3750G (core), Cisco 2960G/2960X (access), Cisco router (MPLS WAN), MikroTik (internet edge)
* **Virtualization & Compute:** HPE ProLiant DL380 G9, VMware ESXi 8.0, VMware vCenter
* **Security:** Next-Generation Firewall with Snort IDS/IPS, OpenVPN, Cisco port security
* **Monitoring & Backup:** Wazuh SIEM, SolarWinds Kiwi Syslog, Veeam Backup & Replication
* **Identity & Infrastructure Services:** Active Directory Domain Services, WSUS

## Architecture

![Network Diagram](diagrams/network-diagram.png)

The network is split into four functional zones — Edge/WAN, Server/Compute, Campus/User, and Management — with the firewall acting as the central policy enforcement point for all inter-zone traffic. General campus-to-campus routing is offloaded to a Layer 3 core switch to reduce load on the firewall, while all traffic touching server zones or the management segment is routed directly through the firewall for full stateful inspection.

A redundant trunk topology between the firewall, core switch, and access switch 1 is protected with Per-VLAN Rapid Spanning Tree (PVRST+), so a single link failure does not cause an outage.

## Key architectural elements

* **Micro-segmentation:** Server and application workloads are isolated into purpose-specific VLANs and subnets (`/28` and `/29` ranges) rather than a flat network, limiting the blast radius of any single compromised host.
* **Hardened management plane:** Hypervisors, vCenter, and core switch management interfaces sit in a dedicated, restricted `/25` management subnet, separate from data-plane traffic.
* **Default-deny firewall policy:** All inter-zone traffic is explicitly whitelisted by source, destination, and port; everything else is dropped by default.
* **Identity-gated internet access:** End users have no direct route to the internet — access is only available through an authenticated OpenVPN tunnel terminating on the firewall.
* **Layer 2 hardening:** Access ports use sticky MAC port security, and all unused ports are administratively shut down and parked in an isolated VLAN.
* **Centralized monitoring:** Wazuh agents and centralized syslog provide visibility across servers, switches, and the firewall.
* **Backup and disaster recovery:** Automated Veeam backups target an isolated backup VLAN, with periodic air-gapped copies to physical media as ransomware protection.

## Documents in this repository

* [High-Level Design](designs/hld-utm-deployment.md) — full architecture rationale, zone definitions, and security controls
* [IP Addressing Plan](docs/ip-addressing-plan.md) — VLAN, subnet, and address allocation detail

## How to explore this design

This repository is documentation, not a deployable codebase — there is no live infrastructure attached to it. To explore or validate the design concepts:

1. Import the topology into **GNS3** or **Cisco Packet Tracer** using equivalent IOS images to simulate the routing and switching behavior.
2. Reference the IP addressing plan to recreate the VLAN and subnet structure in a lab environment.
3. The firewall ruleset, Snort rules, and NAT policy are described conceptually in the HLD; no actual configuration files are included, since these were tied to production infrastructure and are not reproducible as generic templates without further work.

## What I learned writing this up

Translating infrastructure I had operated for years into formal design documentation made me notice how much implicit reasoning sits behind decisions that feel routine day to day — for example, why certain traffic is allowed to route locally on the core switch while other traffic must traverse the firewall, or why specific subnet sizes were chosen for different workloads. Writing it down clearly, in English, for the first time was its own exercise — this is a skill I'm continuing to build alongside the technical content.
