# Enterprise Network Design and Configuration

**Project type:** Cisco Packet Tracer enterprise LAN simulation  
**Status:** Design and configuration templates — Packet Tracer build and testing still required.

## Project objective

Design a small enterprise network that separates departments using VLANs, provides inter-VLAN communication, assigns IPv4 addresses automatically, and supports secure network-device administration.

## Proposed topology

- 1 Cisco router for router-on-a-stick inter-VLAN routing and DHCP.
- 1 Cisco access switch.
- 3 department VLANs plus a management VLAN.
- End devices for Administration, Finance, and IT.
- An 802.1Q trunk between the router and switch.

## VLAN and IPv4 plan

| VLAN | Department | Network | Default gateway |
|---:|---|---|---|
| 10 | Administration | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Finance | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |

## Suggested switch port allocation

Adjust the interface numbers to match the Packet Tracer switch model you choose.

| Switch ports | VLAN | Purpose |
|---|---:|---|
| Fa0/1–Fa0/5 | 10 | Administration devices |
| Fa0/6–Fa0/10 | 20 | Finance devices |
| Fa0/11–Fa0/15 | 30 | IT devices |
| Fa0/16 | 99 | Management workstation (optional) |
| Gi0/1 | Trunk | Router connection |

## Configuration files

- [Router configuration](router-config.txt)
- [Switch configuration](switch-config.txt)
- [Verification checklist](verification-checklist.md)

## Build instructions

1. Open Cisco Packet Tracer and create the proposed topology.
2. Connect the router to the switch using the selected Gigabit Ethernet interfaces.
3. Configure the router interface and subinterfaces using `router-config.txt`.
4. Create VLANs, assign access ports, and configure the trunk using `switch-config.txt`.
5. Add end devices to the appropriate access ports and set them to obtain IPv4 addresses through DHCP.
6. Run the tests in [verification-checklist.md](verification-checklist.md).
7. Save the completed Packet Tracer project as `enterprise-network-design.pkt` and add screenshots of your own tested topology and results.

## Important interface note

The example configuration assumes the router connects through `GigabitEthernet0/0` and the switch trunk uses `GigabitEthernet0/1`. Packet Tracer device models may use different interface names. Check your selected devices and adjust the commands before applying them.

## Security and scope

The sample uses SSH for device administration, access-port security, and basic unused-port shutdown guidance. It is a learning simulation, not a production-ready enterprise security design. Replace the example local password before using the configuration, and do not commit real credentials to GitHub.

## Evidence

Screenshots and the completed `.pkt` file should be added after you build and test the topology in Cisco Packet Tracer. No Packet Tracer simulation has been run or verified as part of publishing these documentation files.
