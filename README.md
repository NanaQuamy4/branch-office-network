# Branch office network

A two-site company network built in Cisco Packet Tracer 9.0. A head office and a branch share routes and internet access, guests are kept away from staff, and only the IT team can manage the routers.

Built as a guided learning lab while studying for the CCNA. It is a simulation, not a live network.

![Network diagram](screenshots/network-diagram.png)

The diagram shows the network before the guest Wi-Fi was added. [See the Wi-Fi](screenshots/stage6-wifi-connected.png).

## What it does

| Feature | How | Proof |
| --- | --- | --- |
| Separate networks for staff, IT, guests and management | VLANs and 802.1Q trunks | [VLAN table](screenshots/stage1-vlan-brief.png), [no route between VLANs yet](screenshots/stage1-ping-tests.png) |
| Traffic between networks | Router-on-a-stick | [Router ports](screenshots/stage2-router-interfaces.png) |
| Automatic addresses | DHCP on each router | [Ping between VLANs](screenshots/stage2-routing-ping.png) |
| Two offices that learn each other's networks | OSPF, area 0 | [Before](screenshots/stage3-before-ospf.png), [after](screenshots/stage3-after-ospf.png), [routes](screenshots/stage3-ospf-routes.png) |
| Internet access through one public address | NAT overload (PAT) | [NAT table](screenshots/stage4-nat-table.png), [website](screenshots/stage4-website.png) |
| Guests get internet but cannot reach staff | Extended access lists | [Head office](screenshots/stage5-guest-blocked-hq.png), [branch](screenshots/stage5-guest-blocked-branch.png) |
| Only IT can log in to the routers | SSH version 2 with an access class | [IT allowed](screenshots/stage5-ssh-it-allowed.png), [staff refused](screenshots/stage5-ssh-staff-refused.png) |
| Unknown devices are shut out | Port security with sticky MAC addresses | [Violation log](screenshots/stage5-port-security-violation.png), [blocked link](screenshots/stage5-intruder-blocked.png) |
| Guest Wi-Fi | WPA2-PSK with AES, in the guest VLAN | [Guest tests](screenshots/stage6-wifi-guest-tests.png) |

## Design

| Device | Model |
| --- | --- |
| R1 (head office), R2 (branch), ISP | 2911 router |
| SW1 (head office), SW2 (branch) | 2960 switch |
| GuestWiFi | Access point on SW1 Fa0/12 |

| Router | G0/0 | G0/1 | G0/2 |
| --- | --- | --- | --- |
| R1 | SW1 | R2 | ISP |
| R2 | SW2 | R1 | unused |
| ISP | R1 | Web server | unused |

| Network | VLAN | Subnet | Gateway |
| --- | --- | --- | --- |
| HQ Staff | 10 | 10.10.10.0/24 | 10.10.10.1 |
| HQ IT | 20 | 10.10.20.0/24 | 10.10.20.1 |
| HQ Guest | 30 | 10.10.30.0/24 | 10.10.30.1 |
| HQ Management | 99 | 10.10.99.0/24 | 10.10.99.1 |
| Branch Staff | 10 | 10.20.10.0/24 | 10.20.10.1 |
| Branch Guest | 30 | 10.20.30.0/24 | 10.20.30.1 |
| Branch Management | 99 | 10.20.99.0/24 | 10.20.99.1 |
| R1 to R2 | - | 10.255.0.0/30 | R1 .1, R2 .2 |
| R1 to ISP | - | 203.0.113.0/30 | ISP .1, R1 .2 |
| Web server | - | 198.51.100.0/24 | 198.51.100.1 |

## Faults found and fixed

### While building

| Problem | How it was found | Fix |
| --- | --- | --- |
| No PC could reach the web server | Pinged one hop at a time from R1. The ISP router replied and the server did not, while the server could reach the ISP router | Corrected the server's IP settings (the exact setting was not recorded). [Before and after](screenshots/stage4-fault-before-after.png) |
| A branch guest was blocked, but by a timeout and not by the access list | Compared it with the head office guest, where the router itself sent the refusal | Corrected the PC's IP settings (the exact setting was not recorded), then retested |
| SSH asked for a password and rejected it | Read back the commands: the admin user still had a placeholder password | Recreated the user on R1 and R2 |

### Practice faults

These were added on purpose to a copy of the network. The files are in [faults](faults).

| Complaint | How it was found | Fix |
| --- | --- | --- |
| IT lost all access, others were fine | Only VLAN 20 was affected. `show interfaces trunk` listed [10,30,99](screenshots/stage7-faultA-trunk.png) | `switchport trunk allowed vlan add 20`. [Before and after](screenshots/stage7-faultA-before-after.png) |
| The branch lost head office and the internet | The link still answered pings, but R2 had no OSPF routes. Gig0/1 was [listed as passive](screenshots/stage7-faultB-passive-interface.png) | `no passive-interface gigabitEthernet 0/1`. [After](screenshots/stage7-faultB-fixed.png) |
| Head office staff lost the internet only | Staff could reach the branch, and IT could reach the internet. Staff's gateway was [missing from the NAT inside list](screenshots/stage7-faultC-nat-inside.png) | `ip nat inside` on Gig0/0.10. [Before and after](screenshots/stage7-faultC-before-after.png) |

## Files

- `branch-office-network.pkt`: the network. Open it in Packet Tracer 9.0 or later.
- `configs`: the commands for each stage. Run them in file-name order (stage3a to stage3d must go in that order). Replace `CHANGE-ME` with your own password.
- `faults`: three faults to practise on.
- `screenshots`: test results.

## Limits

- The internet is one router and one web server.
- The switches have no login password yet, and staff can still reach the IT and management networks.
- There is one link between the offices, so it has no backup.
