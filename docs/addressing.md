# Approved IPv4 design

The allocations below represent the approved Phase 03 addressing plan. IP configuration and connectivity remain future implementation tasks.

## HQ VLANs

| VLAN | Purpose | Subnet | Usable addresses | Planned gateway |
|---|---|---|---:|---|
| 10 | Administration | 10.10.10.0/25 | 126 | 10.10.10.1 |
| 20 | Finance | 10.10.20.0/26 | 62 | 10.10.20.1 |
| 30 | IT | 10.10.30.0/25 | 126 | 10.10.30.1 |
| 40 | Human resources | 10.10.40.0/26 | 62 | 10.10.40.1 |
| 50 | Operations | 10.10.50.0/24 | 254 | 10.10.50.1 |
| 60 | Security | 10.10.60.0/26 | 62 | 10.10.60.1 |
| 70 | Data center | 10.10.70.0/24 | 254 | 10.10.70.1 |
| 80 | Corporate Wi-Fi | 10.10.80.0/26 | 62 | 10.10.80.1 |
| 90 | Guest Wi-Fi | 10.10.90.0/25 | 126 | 10.10.90.1 |
| 99 | Management | 10.10.99.0/24 | 254 | 10.10.99.1 |
| 100 | DMZ | 10.10.100.0/24 | 254 | 10.10.100.1 |

For the nine redundant HQ VLANs (10,20,30,40,50,60,80,90,99), .1 is reserved as the HSRP virtual IP, .2 for DIST-SW1 and .3 for DIST-SW2. VLAN 70 uses CORE-SW2 and VLAN 100 uses FW1 as gateways. Planned DHCP allocations for user VLANs begin at .20.

## Branches

| Site | VLAN | Subnet | Gateway |
|---|---|---|---|
| Arusha | 110 | 10.20.10.0/24 | 10.20.10.1 |
| Arusha | 120 | 10.20.20.0/24 | 10.20.20.1 |
| Arusha | 130 | 10.20.30.0/24 | 10.20.30.1 |
| Arusha | 99 | 10.20.99.0/24 | 10.20.99.1 |
| Mwanza | 210 | 10.30.10.0/24 | 10.30.10.1 |
| Mwanza | 220 | 10.30.20.0/24 | 10.30.20.1 |
| Mwanza | 230 | 10.30.30.0/24 | 10.30.30.1 |
| Mwanza | 99 | 10.30.99.0/24 | 10.30.99.1 |
| Dodoma | 310 | 10.40.10.0/24 | 10.40.10.1 |
| Dodoma | 320 | 10.40.20.0/24 | 10.40.20.1 |
| Dodoma | 330 | 10.40.30.0/24 | 10.40.30.1 |
| Dodoma | 99 | 10.40.99.0/24 | 10.40.99.1 |

Branch router-on-a-stick subinterfaces will use Gi0/1 with VLAN-specific tagging. Each branch's VLAN 99 is a separate Layer 2 domain.

## Routed infrastructure

| ID | Subnet | Planned first endpoint | Planned second endpoint |
|---|---|---|---|
| T01 | 10.250.0.0/30 | HQ-R1 Gi0/0 .1 | CORE-SW1 Gi0/1 .2 |
| T02 | 10.250.0.4/30 | HQ-R2 Gi0/0 .5 | CORE-SW2 Gi0/1 .6 |
| T03 | 10.250.0.8/30 | CORE-SW1 Po1 .9 | CORE-SW2 Po1 .10 |
| T04 | 10.250.0.12/30 | CORE-SW1 Fa0/1 .13 | DIST-SW1 Fa0/1 .14 |
| T05 | 10.250.0.16/30 | CORE-SW2 Fa0/1 .17 | DIST-SW2 Fa0/1 .18 |
| W01 | 10.250.0.20/30 | HQ-R1 .21 | Arusha .22 |
| W02 | 10.250.0.24/30 | HQ-R1 .25 | Mwanza .26 |
| W03 | 10.250.0.28/30 | HQ-R1 .29 | Dodoma .30 |
| W04 | 10.250.0.32/30 | HQ-R2 .33 | Arusha .34 |
| W05 | 10.250.0.36/30 | HQ-R2 .37 | Mwanza .38 |
| W06 | 10.250.0.40/30 | HQ-R2 .41 | Dodoma .42 |
| Reserved | 10.250.0.44/30 | Future | Future |
| F01 | 10.250.0.48/29 | FW1 .49, HQ-R1 .50 | HQ-R2 .51 |

Endpoint suffixes use 10.250.0.x. W01–W06 are planned Frame Relay PVCs, not verified circuits. The distribution EtherChannel is planned as Layer 2, so it does not receive a routed /30.

## Service and management reservations

| Device | Planned IP |
|---|---|
| DHCP-SRV | 10.10.70.10/24 |
| FILE-SRV | 10.10.70.20/24 |
| NMS-SRV | 10.10.70.30/24 |
| WEB-SRV | 10.10.100.10/24 |
| MAIL-SRV | 10.10.100.20/24 |
| DNS-SRV | 10.10.100.30/24 |
| ACC-SW1 / ACC-SW2 / ACC-SW3 | 10.10.99.21–23/24 |
| DC-SW1 / DMZ-SW1 | 10.10.70.2/24 / 10.10.100.2/24 |
| Branch switches | 10.20.99.2/24, 10.30.99.2/24, 10.40.99.2/24 |
| Router/core management loopbacks | 10.250.2.1, .2, .11, .12, .101, .102, .103 (/32) |

Outside test network: 203.0.113.0/30 (ISP-R1 .1, FW1 .2); simulated external destination 198.51.100.1/32; reserved NAT block 203.0.113.8/29. These public-looking ranges are reserved for documentation, not live addresses.
