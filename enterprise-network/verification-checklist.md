# Enterprise Network Capstone — Verification Checklist

Use this checklist after integrating the original lab configurations into one Cisco Packet Tracer topology. Only tick an item after testing it in Packet Tracer. Record the actual command output or observed result; do not assume a lab's settings without checking its activity file.

## 1. VLANs and access layer

- [ ] All VLANs from the selected original lab design are present.
- [ ] End-device switch ports are assigned to the correct VLANs.
- [ ] Trunk links carry only the VLANs required by the design.
- [ ] Switch-security settings behave as expected on selected access ports.

## 2. Inter-VLAN routing and addressing

- [ ] The capstone uses one consistent inter-VLAN routing design.
- [ ] Each VLAN has the correct gateway and subnet from the original configurations.
- [ ] Hosts in each VLAN can reach their own default gateway.
- [ ] Inter-VLAN communication works where permitted by the design.
- [ ] No duplicate IP addresses or conflicting default gateways exist.

## 3. DHCPv4

- [ ] DHCP pools match the actual VLAN networks and gateways.
- [ ] Clients receive the expected IPv4 address, mask, gateway, and DNS settings.
- [ ] Excluded or reserved addresses are not assigned to clients.
- [ ] DHCP leases can be verified on the device providing the service.

## 4. EtherChannel and STP

- [ ] EtherChannel member links use matching settings at both ends.
- [ ] The expected port-channel forms and carries the intended traffic.
- [ ] STP identifies the intended root bridge and blocks redundant paths as designed.
- [ ] A link or port-channel fault does not create a switching loop.
- [ ] Connectivity recovers as expected after a controlled link failure.

## 5. HSRP and availability

- [ ] HSRP is configured only where the selected topology requires redundant gateways.
- [ ] The intended active and standby roles are visible.
- [ ] Hosts use the correct virtual default gateway.
- [ ] Gateway failover is tested and documented, if HSRP is part of the final topology.

## 6. SSH and switch security

- [ ] SSH access works from the intended management host.
- [ ] Telnet is not enabled on device VTY lines where SSH-only access is intended.
- [ ] Switch-security settings are enabled on the intended ports.
- [ ] Unused ports are disabled only after confirming they are not required.

## 7. Troubleshooting evidence

- [ ] At least one EtherChannel fault is diagnosed using the troubleshooting lab's approach.
- [ ] At least one inter-VLAN routing fault is diagnosed using the troubleshooting lab's approach.
- [ ] The cause, corrective action, and successful retest are documented.

## Evidence to capture

1. Full capstone topology.
2. VLAN and trunk verification.
3. Inter-VLAN routing and IP addressing verification.
4. DHCP client addressing.
5. EtherChannel and STP status.
6. HSRP status and failover test, if used.
7. SSH access and switch-security status.
8. Troubleshooting before-and-after evidence.

**Completion rule:** The capstone is complete only when the combined `.pkt` file opens, the planned tests pass, and the evidence is captured. The separate original `.pka` activity files should remain unchanged.
