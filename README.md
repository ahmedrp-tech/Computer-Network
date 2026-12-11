# Campus network design for four Helwan National University buildings

A Computer Networks (COM204) design project: one campus network covering the Administration building, the Faculty of Engineering, the Faculty of Computer Science and Information Technology, and the Faculty of Medicine, built and verified in Cisco Packet Tracer.

The Packet Tracer file `Network Project .pkt` is the deliverable; this README explains the design decisions behind it.

## Design

- One router per building and one access switch per building, with the four routers forming the campus backbone.
- Workstations per building represent departments (IT, HR, student affairs), each department in its own VLAN so broadcast traffic stays inside the building segment.
- **VLSM addressing.** Subnets are sized to the department that uses them instead of carving equal blocks, so a /24 is not wasted on small departments.
- **Routing.** RIPv2 between the routers, with static routes where a dynamic route adds nothing. Inter-VLAN traffic is routed, not bridged.
- **Remote management.** Telnet to routers and switches with line passwords and privilege levels.
- **DHCP pools** per department, so workstations do not need static configuration.

Example allocation from the addressing plan (the full plan is in the `.pkt` file):

| Department | VLAN | Subnet | Usable hosts |
| --- | --- | --- | --- |
| HR (Administration) | 10 | 10.0.0.0/26 | 10.0.0.1 to 10.0.0.62 |
| IT (Engineering) | 20 | 10.0.0.64/26 | 10.0.0.65 to 10.0.0.126 |
| Student affairs (CSIT) | 30 | 10.0.0.128/26 | 10.0.0.129 to 10.0.0.190 |

## Verification

Checked inside Packet Tracer rather than asserted from the design:

- ICMP between buildings, and between departments across a router.
- Inter-VLAN routing, confirmed by ping from one department subnet to another.
- Telnet from an administrator workstation to a router and a switch.
- DHCP lease allocation in each department.
- `show ip route` on each router, checked for the expected RIP-learned and static entries.

Problems found and fixed during the build: incorrect port-to-VLAN assignments, inconsistent RIP configuration between two routers, overlapping addresses in a DHCP pool, and Telnet blocked by an incomplete `line vty` configuration.

## Files

| File | Contents |
| --- | --- |
| `Network Project .pkt` | Packet Tracer topology with all device configurations |
| `README.md` | This design note |

## Open it

Install Cisco Packet Tracer, then open the `.pkt` file and use the CLI tab on any device to inspect the running configuration. A newer Packet Tracer version will offer to convert the file.

## Limits

- Telnet only: no SSH, no ACL policy between buildings, no redundancy. A failed router splits the campus. The brief asked for connectivity and segmentation, not resilience.
- The passwords in the file are lab passwords.
- Phase 1 of the design; additional faculties were out of scope.
