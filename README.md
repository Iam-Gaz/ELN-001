# ELN-001 | Enterprise Network Engineering Lab

**Version:** 2.1 · **Platform:** Cisco Packet Tracer · **Status:** In development — Milestone 04.04 completed

## Project overview

ELN-001 is a simulated four-site enterprise network designed to develop practical network engineering skills. The scenario connects a headquarters in Dar es Salaam to branch offices in Arusha, Mwanza and Dodoma. The design follows a hierarchical campus model, with separate core, distribution, access, and service networks.

My approach is to build the network in small, verifiable stages: design, configure, inspect, troubleshoot, and save a working checkpoint before proceeding.

> **Project scope:** This is an independent educational simulation, not a production network. Progress below reflects the milestones I reported completing on 9 December 2026. CLI captures and the actual Packet Tracer file will be added as supporting evidence; the planned design is not presented as an operational deployment.

## Main topology

```mermaid
flowchart TB
    INET["ISP cloud"] --- ISP["ISP-R1"]
    ISP --- FW["ASA FW1"]
    FW --- DMZ["DMZ-SW1 | VLAN 100"]
    FW --- R1["HQ-R1"]
    FW --- R2["HQ-R2"]
    R1 --- C1["CORE-SW1"]
    R2 --- C2["CORE-SW2"]
    C1 ---|"2 links; planned L3 LACP Po1"| C2
    C1 --- D1["DIST-SW1"]
    C2 --- D2["DIST-SW2"]
    D1 ---|"2 links; planned L2 LACP Po2"| D2
    C2 --- DC["DC-SW1 | VLAN 70"]
    D1 === A1["ACC-SW1 | Admin, Finance"]
    D1 === A2["ACC-SW2 | IT, HR, Corp Wi-Fi"]
    D1 === A3["ACC-SW3 | Ops, Security, Guest Wi-Fi"]
    D2 === A2
    D2 === A3
    R1 --- WAN["Cloud-PT | serial WAN"]
    R2 --- WAN
    WAN --- B1["Arusha | router + LAN"]
    WAN --- B2["Mwanza | router + LAN"]
    WAN --- B3["Dodoma | router + LAN"]
    classDef verified fill:#d8f5e5,stroke:#17844b,color:#103e2a
    class D1,D2,A1,A2,A3 verified
```

**Reading the diagram:** Thick links represent five verified distribution-to-access trunks. Thin links depict the physical design; routing, aggregation, firewall policy and WAN PVC operation are not yet confirmed. The cloud simulates serial Frame Relay transport rather than actual MPLS.

## What I have completed

| Milestone | Implementation | Reported result |
|---|---|---|
| Phase 02 | Physical topology and interface mapping | Completed; all five WAN serial links reported cabled |
| Phase 03 | Hybrid IPv4 addressing and subnet planning | Reviewed and approved |
| 04.01 | Basic device initialization | 18 IOS devices initialized, verified and saved |
| 04.02 | VLAN creation | Eight HQ and service switches configured; VTP transparent mode verified and saved |
| 04.03 | Static access ports | Eight HQ access ports configured, VLAN memberships verified and saved |
| 04.04 | IEEE 802.1Q trunks | Five physical trunk links, ten trunk interfaces, selective VLAN allowance verified; STP behavior inspected and configurations saved |

**Latest confirmed milestone:** 04.04. The next documented exercise is 04.05, Rapid PVST+ root election and redundancy testing. No successful failover or end-to-end connectivity is claimed yet.

## Engineering choices

- **Hierarchical IPv4 design:** Separate /16 allocation per location, with VLSM at HQ and /30 point-to-point routed networks.
- **Departmental segmentation:** Separate VLANs for departments, corporate and guest Wi-Fi, network management, data center and DMZ.
- **Explicit trunk policies:** Allow only the VLANs needed on each uplink.
- **Manual VLAN management:** VTP transparent mode keeps VLAN changes under local administrative control.
- **Layer 2 resilience:** Redundant physical uplinks on ACC-SW2 and ACC-SW3; ACC-SW1 has one uplink. STP remains enabled.
- **Phased implementation:** Device initialization, VLANs, access ports and trunks are completed before moving to routing and services.

## Case study: HQ trunking

The objective was to carry departmental VLANs and the management VLAN across the correct switch uplinks without extending unnecessary broadcast domains.

```mermaid
flowchart TB
    D1["DIST-SW1 · 3560"]
    D2["DIST-SW2 · 3560"]
    A1["ACC-SW1 · 2960"]
    A2["ACC-SW2 · 2960"]
    A3["ACC-SW3 · 2960"]
    D1 ---|"Fa0/2 - Gi0/1 · VLAN 10,20,99"| A1
    D1 ---|"Fa0/3 - Gi0/1 · VLAN 30,40,80,99"| A2
    D1 ---|"Fa0/4 - Gi0/1 · VLAN 50,60,90,99"| A3
    D2 ---|"Fa0/3 - Gi0/2 · VLAN 30,40,80,99"| A2
    D2 ---|"Fa0/4 - Gi0/2 · VLAN 50,60,90,99"| A3
```

| Distribution switch port | Access switch port | Allowed VLANs |
|---|---|---|
| DIST-SW1 Fa0/2 | ACC-SW1 Gi0/1 | 10, 20, 99 |
| DIST-SW1 Fa0/3 | ACC-SW2 Gi0/1 | 30, 40, 80, 99 |
| DIST-SW1 Fa0/4 | ACC-SW3 Gi0/1 | 50, 60, 90, 99 |
| DIST-SW2 Fa0/3 | ACC-SW2 Gi0/2 | 30, 40, 80, 99 |
| DIST-SW2 Fa0/4 | ACC-SW3 Gi0/2 | 50, 60, 90, 99 |

Trunking standard: static 802.1Q, explicit allowed VLAN list, native VLAN 1 retained temporarily, and STP enabled. Native VLAN hardening is deferred.

**Verification approach:** inspect VLAN presence, operational trunking, allowed/active lists and STP port role/state. My milestone report confirms all five trunks and ten interfaces were verified and saved.

## Addressing plan

| Location | Reserved allocation |
|---|---|
| Dar es Salaam HQ | 10.10.0.0/16 |
| Arusha branch | 10.20.0.0/16 |
| Mwanza branch | 10.30.0.0/16 |
| Dodoma branch | 10.40.0.0/16 |
| Routed transit / WAN | 10.250.0.0/24 |
| Loopback pool | 10.250.2.0/24 |

Full approved design: [IPv4 addressing register](docs/addressing.md). Access VLAN and interface mapping: [HQ access ports](docs/access-ports.md).

## Verification record

| Verification | Command examples | Status |
|---|---|---|
| Device baseline | `show running-config`, `show startup-config` | Reported complete |
| VLAN definitions and VTP | `show vlan brief`, `show vtp status` | Reported complete |
| Access membership | `show interfaces switchport`, `show vlan brief` | Reported complete |
| Trunk operation and VLAN lists | `show interfaces trunk` | Reported complete |
| STP inspection | `show spanning-tree vlan 99` | Inspected; controlled failover not yet evidenced |
| End-to-end IPv4 reachability | `ping`, routing-table inspection | Not yet claimed |

See [evidence checklist](evidence/README.md) for the actual outputs to add. The table is a summary of reported milestone results, not reconstructed command output.

## Roadmap

- [x] Physical topology and interface mapping
- [x] IPv4 addressing design
- [x] IOS initialization, VLANs, access ports and distribution trunks
- [ ] Rapid PVST+ root bridge and uplink failover verification
- [ ] Layer 2 and Layer 3 EtherChannel
- [ ] Inter-VLAN routing and gateway redundancy
- [ ] Branch routing, including single-area OSPF; EIGRP and BGP learning scenarios
- [ ] DHCP, DNS, ACLs, NAT/PAT, firewall and device hardening
- [ ] Network monitoring and integrated troubleshooting
- [ ] Final evidence and end-to-end acceptance tests

Future features depend on the capabilities of the Packet Tracer device models. The single WAN cloud, single-uplink access switch and local service uplinks remain potential single points of failure.

## Repository contents

- `docs/addressing.md` — approved logical IPv4 design (not operational configuration)
- `docs/access-ports.md` — eight configured HQ access ports
- `evidence/` — capture checklist and test record template
- `packet-tracer/` — place a sanitized copy of the verified simulation here

## Skills demonstrated

Enterprise network planning, IPv4 subnet allocation, Cisco IOS baseline setup, VLAN segmentation, VTP transparent mode, static access ports, selective 802.1Q trunking, switch verification and staged change control.
