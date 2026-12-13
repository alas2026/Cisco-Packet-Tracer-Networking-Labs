# Enterprise Network Capstone

**Project type:** Integrated Cisco Packet Tracer network design based on the 13 practical labs in this repository.  
**Status:** Integration plan and documentation. The final combined topology still needs to be built and tested in Cisco Packet Tracer.

## Objective

Bring the networking skills demonstrated in the existing 13 Packet Tracer activities together into one coherent enterprise-style network. The individual lab files remain the source of the original configurations and are not replaced or modified by this capstone.

## Design approach

The capstone uses a hierarchical enterprise LAN as its organizing design:

- **Access layer:** endpoint connectivity, VLAN membership, and switch security.
- **Distribution / Layer 3 layer:** inter-VLAN routing, Layer 3 switching, redundancy, and resilient switch links.
- **Network services and management:** DHCPv4 and secure SSH administration.
- **Resilience and operations:** STP loop prevention, EtherChannel, HSRP, and structured troubleshooting.

The exact device models, interface numbers, VLAN IDs, IP subnets, port assignments, and commands must be taken from the configurations in the original activities. They are intentionally not guessed in this document.

## How the 13 labs contribute

See [Lab Integration Map](lab-integration-map.md) for the mapping from each original activity file to its role in the capstone.

## Proposed build sequence

1. Review the original VLAN and router-interface activities; record the actual VLANs, addressing, and interface details.
2. Build the access layer and apply the VLAN and switch-security configurations from the relevant activities.
3. Add the Layer 3 switching and/or router-on-a-stick design used in the original inter-VLAN routing activities. Choose a consistent routing architecture for the final topology rather than blindly combining two alternatives.
4. Add DHCPv4 using the actual pools and gateway addressing from the existing DHCP activities.
5. Add redundant links and EtherChannel using the configurations from the EtherChannel activity.
6. Apply STP settings and verify the intended loop-free forwarding topology.
7. Add HSRP where the existing activity supports a redundant default gateway design.
8. Configure SSH for secure device administration.
9. Run the verification checklist and capture evidence from the completed simulation.

## Important integration note

Some labs demonstrate alternative ways to achieve a similar outcome (for example, router-on-a-stick and Layer 3 switching). The capstone should make a deliberate design choice about where inter-VLAN routing occurs. Their concepts can both be documented, but the final topology must avoid conflicting duplicate gateways or overlapping addressing.

## Deliverables

- A combined Cisco Packet Tracer project, saved as `enterprise-network-capstone.pkt`.
- A topology screenshot with device names and link connections visible.
- A completed addressing and VLAN table based on the original labs.
- Verification screenshots for VLANs, trunks, routing, DHCP, EtherChannel, STP, HSRP (if included), SSH, and security.
- A short troubleshooting record describing faults introduced and how they were resolved.

## Current verification status

The repository contains the 13 original Packet Tracer activity files. This capstone guide maps their subject areas into a single project plan; it does **not** claim that a combined simulation has already been created or tested. The final `.pkt` file and screenshots should only be added after you build and verify them in Cisco Packet Tracer.
