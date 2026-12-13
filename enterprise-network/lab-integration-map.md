# Mapping the 13 Existing Labs into the Enterprise Capstone

This capstone is built around the 13 Packet Tracer activities already stored in the repository. Each original `.pka` file is retained as an individual lab and serves as the reference for its corresponding part of the combined design.

| No. | Existing activity | Capstone role |
|---:|---|---|
| 01 | [Configure DHCPv4](../configure-dhcpv4.pka) | Address allocation and DHCP service |
| 02 | [Configure EtherChannel](../configure-etherchannel.pka) | Resilient bundled switch links |
| 03 | [Configure Layer 3 Switching and Inter-VLAN Routing](../configure-layer-3-switching-and-inter-vlan-routing.pka) | Layer 3 distribution and VLAN routing option |
| 04 | [Configure Router Interfaces](../configure-router-interfaces.pka) | Routed connectivity and interface setup |
| 05 | [Configure Router-on-a-Stick Inter-VLAN Routing](../configure-router-on-a-stick-inter-vlan-routing.pka) | Alternative inter-VLAN routing option |
| 06 | [Configure SSH](../configure-ssh.pka) | Secure network-device administration |
| 07 | [HSRP Configuration Guide](../hsrp-configuration-guide.pka) | Default-gateway redundancy |
| 08 | [Implement DHCPv4](../implement-dhcpv4.pka) | DHCP deployment and client addressing |
| 09 | [Investigate STP Loop Prevention](../investigate-stp-loop-prevention.pka) | Loop prevention and redundant Layer 2 paths |
| 10 | [Switch Security Configuration](../switch-security-configuration.pka) | Access-layer switch security |
| 11 | [Troubleshoot EtherChannel](../troubleshoot-etherchannel.pka) | Diagnose and repair bundled-link faults |
| 12 | [Troubleshoot Inter-VLAN Routing](../troubleshoot-inter-vlan-routing.pka) | Diagnose and repair VLAN routing faults |
| 13 | [VLAN Configuration](../vlan-configuration.pka) | Department or service segmentation |

## Integration decisions

- **Inter-VLAN routing:** Labs 03 and 05 demonstrate different routing approaches. Select one for the final topology based on the actual activity configurations. Do not configure competing gateways for the same VLAN.
- **DHCPv4:** Labs 01 and 08 should be compared so the final topology uses a consistent DHCP service and correct gateway options.
- **Redundancy:** EtherChannel, STP, and HSRP address different availability needs. Integrate them with a clear Layer 2/Layer 3 design and verify the resulting topology.
- **Security and management:** Apply the SSH and switch-security practices from Labs 06 and 10 to the devices and ports where they are appropriate.
- **Troubleshooting:** Use Labs 11 and 12 to create documented fault-and-recovery tests in the capstone.

## Configuration accuracy

The original activity files are Packet Tracer `.pka` files. Their exact device configurations and addressing must be inspected in Cisco Packet Tracer before producing final combined configuration files. This map does not invent VLAN IDs, IP ranges, device models, or interface numbers.
