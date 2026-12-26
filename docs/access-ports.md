# HQ access interface register

The eight HQ access ports were reported configured and verified in Milestone 04.03.

| Switch | Interface | Endpoint | VLAN |
|---|---|---|---|
| ACC-SW1 | Fa0/1 | PC-ADMIN | 10 |
| ACC-SW1 | Fa0/2 | PC-FINANCE | 20 |
| ACC-SW2 | Fa0/1 | PC-IT | 30 |
| ACC-SW2 | Fa0/2 | PC-HR | 40 |
| ACC-SW2 | Fa0/3 | AP1 (corporate Wi-Fi) | 80 |
| ACC-SW3 | Fa0/1 | PC-OPS | 50 |
| ACC-SW3 | Fa0/2 | PC-SECURITY | 60 |
| ACC-SW3 | Fa0/3 | AP2 (guest Wi-Fi) | 90 |

Static access mode is used for these interfaces. PortFast was planned only for PC-facing interfaces. The table documents VLAN membership; it does not prove routing, DHCP or Wi-Fi operation.
