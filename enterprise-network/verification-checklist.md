# Enterprise Network Verification Checklist

Complete these checks in Cisco Packet Tracer after building the topology. Record the actual results and add screenshots as evidence.

## Layer 2 checks

- [ ] Confirm VLANs 10, 20, 30, and 99 exist: `show vlan brief`
- [ ] Confirm access ports are assigned to the intended VLANs.
- [ ] Confirm the router-facing switch port is trunking: `show interfaces trunk`
- [ ] Confirm port-security status: `show port-security`

## Router and DHCP checks

- [ ] Confirm router interfaces and subinterfaces are up: `show ip interface brief`
- [ ] Confirm DHCP pools and leases: `show ip dhcp pool` and `show ip dhcp binding`
- [ ] Confirm each test PC receives an address from its correct VLAN subnet.
- [ ] Confirm each PC receives the correct default gateway.

## Connectivity checks

- [ ] Ping the local VLAN default gateway from each test PC.
- [ ] Ping between test PCs in different VLANs to verify inter-VLAN routing.
- [ ] Ping the switch management address from an authorized management host.
- [ ] If an external network or DNS server is added, test those services separately.

## SSH and security checks

- [ ] From an authorized host, test SSH access to the router.
- [ ] From an authorized host, test SSH access to the switch management SVI.
- [ ] Confirm Telnet is not accepted on the VTY lines.
- [ ] Confirm access-port security is enabled on the intended endpoint ports.
- [ ] Confirm unused ports are shut down.

## Evidence to capture

1. Full Packet Tracer topology.
2. VLAN table and trunk status.
3. DHCP leases for at least one client in each department.
4. Successful gateway and inter-VLAN ping tests.
5. SSH login test.
6. Port-security status.

Only mark a check complete after you have run it and observed the result. Record any failures and the troubleshooting steps used.
