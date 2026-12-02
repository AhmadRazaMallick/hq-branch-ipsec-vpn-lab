# Project 2 — HQ-to-Branch Site-to-Site IPsec VPN, Security Hardening & NOC Monitoring Lab

A Cisco Packet Tracer lab for L1/L2 network engineering and NOC practice. HQ staff and the branch exchange private traffic over IPsec. The same routers use PAT for Internet access. A separate HQ NOC VLAN collects router events and polls both sites.

**Validation status** — Configuration logic checked. Live Packet Tracer results pending.

| Test record | Value |
|---|---|
| Packet Tracer version | Pending |
| Test date | Pending |

## Topology

```text
PC-HQ (V10) ------+
NMS-SERVER (V20) -+-- SW-HQ -- 802.1Q -- R1-HQ
PC-NOC (V20) -----+                        |
                                           | 203.0.113.0/30
                                        R3-ISP -- Lo0 8.8.8.8/32
                                           | 198.51.100.0/30
                                        R2-BRANCH
                                           | DHCP-trusted switch uplink
                                        SW-BRANCH -- PC-BRANCH (V30)
```

| Segment | Addresses |
|---|---|
| HQ Staff, VLAN 10 | 192.168.10.0/24. Gateway .1, PC-HQ .10 |
| HQ NOC, VLAN 20 | 192.168.20.0/24. Gateway .1, SW-HQ .2, NMS-SERVER .50, PC-NOC .51 |
| Branch Users, VLAN 30 | 192.168.30.0/24. Gateway/DHCP .1, SW-BRANCH .2, PC-BRANCH .10 by DHCP |
| HQ WAN | R1-HQ 203.0.113.2/30, ISP 203.0.113.1/30 |
| Branch WAN | R2-BRANCH 198.51.100.2/30, ISP 198.51.100.1/30 |
| Internet test | R3-ISP loopback 8.8.8.8/32 |

## Design decisions

- Both Cisco 1941 edges run IKEv1 and ESP. The crypto map is on G0/1 at each site. R3 forwards public traffic and has no private LAN routes.
- ACL 120 selects traffic for encryption. ACL 110 excludes the same address pairs from NAT before permitting Internet overload. A separate NMS-to-branch-WAN host pair carries router-generated monitoring traffic when R2 sources it from its WAN IP.
- Named extended ACLs filter interface traffic. SSHv2 access to campus devices is restricted to PC-NOC. SNMPv2c uses a read-only community.
- SW-BRANCH trusts the router-facing Gi0/1 for DHCP replies. The client-facing Fa0/1 remains untrusted. The single-client pool makes the lease at 192.168.30.10 reproducible.

## Reproduce the lab

1. Follow the [lab build manual](docs/Project_02_HQ_Branch_VPN_Lab_Manual.pdf). Place three 1941 routers, two 2960-24TT switches, three PCs and one server.
2. Activate `securityk9` on R1-HQ and R2-BRANCH, save and reload if needed, then verify the active package with `show version`.
3. Apply the five device configurations. Replace the lab secret placeholders locally. Set the HQ host addresses and request DHCP on PC-BRANCH.
4. Enable SYSLOG on NMS-SERVER. Use the MIB Browser to GET `sysName.0` from 192.168.20.1 and 192.168.30.1 with SNMPv2c. If the server image lacks the browser, use PC-NOC for polling and record that choice.
5. Save a healthy baseline. Run one fault at a time, restore service and save the final topology.

## Verification and evidence

| Test | Action and pass condition | Live result |
|---|---|---|
| VPN recovery | Interrupt the branch WAN, restore it, then ping PC-BRANCH from PC-HQ. Capture `QM_IDLE` and rising encapsulation/decapsulation counters for the Staff–Branch pair on both peers. | Pending |
| NAT exemption vs PAT | From PC-HQ ping 192.168.30.10 and 8.8.8.8. Only the public flow creates a PAT entry. Remove HQ PAT temporarily, verify the VPN still works, restore PAT and capture the new translation. | Pending |
| DHCP snooping | Temporarily remove trust from SW-BRANCH Gi0/1 and renew the lease. Trace the blocked server Offer. Restore trust, renew again and verify the .10 binding on Fa0/1. | Pending |
| Monitoring baseline | Capture a Syslog event from each router at HQ and an SNMP GET returning each hostname. Record the actual collector and polling source. | Pending |

| Device | Useful commands |
|---|---|
| VPN routers | `show crypto isakmp sa`, `show crypto ipsec sa`, `show crypto map`, `show ip nat translations`, `show access-lists 110`, `show logging` |
| SW-BRANCH | `show ip dhcp snooping`, `show ip dhcp snooping binding` |
| R2-BRANCH | `show ip dhcp binding` |

## Repository layout

```text
README.md
docs/Project_02_HQ_Branch_VPN_Lab_Manual.pdf
lab/hq-branch-vpn.pkt
configs/
  SW-HQ.txt
  R1-HQ.txt
  R3-ISP.txt
  R2-BRANCH.txt
  SW-BRANCH.txt
screenshots/
  01-topology.png
  02-vpn-counters.png
  03-nat-exemption-and-pat.png
  04-dhcp-snooping.png
  05-noc-monitoring.png
```

Publish sanitized configuration exports and screenshots. Use disposable lab credentials in the shared Packet Tracer file. The IKEv1 and SNMPv2c settings are a simulator compatibility profile.
