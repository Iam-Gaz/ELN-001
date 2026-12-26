# Evidence checklist

This portfolio records the milestones reported by the project owner. No raw CLI screenshots, configurations or Packet Tracer files were available when the documentation was prepared. Add actual captures below rather than copying illustrative output from training material.

## Evidence to capture from the working file

- [ ] Full Packet Tracer topology screenshot (all four sites).
- [ ] `show vlan brief` and `show vtp status` on relevant HQ/service switches.
- [ ] `show interfaces status` or switchport details demonstrating the eight access VLAN memberships.
- [ ] `show interfaces trunk` from DIST-SW1, DIST-SW2, ACC-SW1, ACC-SW2 and ACC-SW3.
- [ ] `show spanning-tree vlan 99` showing the actual current STP status.
- [ ] Sanitized startup/running configuration evidence showing configuration persistence.

Suggested names: `topology.png`, `dist-sw1-trunks.txt`, `dist-sw2-trunks.txt`, `acc-sw1-trunks.txt`, `acc-sw2-trunks.txt`, `acc-sw3-trunks.txt`.

## Next investigation: redundancy

Only after a working checkpoint is saved, use a copy of the simulated network and verify the intended Rapid PVST+ root for VLAN 99. Record the current root port, temporarily disable the preferred uplink on ACC-SW2, check the alternative STP path, restore the link, and verify its normal state. Capture three outputs: before, failure, restored. This is a Layer 2 control-plane test; do not claim end-to-end connectivity based on STP alone.

| Stage | Root bridge | Root port | Alternative path/state | Evidence file |
|---|---|---|---|---|
| Before | Pending capture | | | |
| Failure | Pending capture | | | |
| Restored | Pending capture | | | |

## Publishing precautions

Before making a repository public, review all screenshots, configurations and the simulation for credentials, private identifiers, unrelated production information and other sensitive data. Use only this simulated lab, not an employer's network. Never publish console passwords, enable secrets, tokens or private keys.
