# Enterprise Campus Network Security (Packet Tracer)

## Objective

I added four security features to my campus network. I wanted to see if HR and Sales would still follow the same access rules when either multilayer switch went offline.

Open the [final lab](06-Enterprise-Campus-Network-Security.pkt) to test the full network. To follow my work from the start, use the [six lab files](#lab-files).

## Topology

![Campus network with two multilayer switches, three access switches and two disconnected test devices](images/01-topology.png)

Each access switch connects to both MLS1 and MLS2. I used the laptop and the rogue DHCP server for testing. I left both devices disconnected in the final lab.

## Device Access

When a device asks for a password, enter its hostname in lowercase. For example, the password for SW1 is `sw1`. These passwords are for this Packet Tracer lab only.

| Device | Password |
| --- | --- |
| SW1 | `sw1` |
| SW2 | `sw2` |
| SW3 | `sw3` |
| MLS1 | `mls1` |
| MLS2 | `mls2` |
| R1 | `r1` |
| R2 | `r2` |
| R3 (Edge) | No password |

## VLAN Addressing

| VLAN | Department | Subnet | HSRP gateway | Normal active switch |
| --- | --- | --- | --- | --- |
| 10 | IT | 192.168.10.0/26 | 192.168.10.1 | MLS1 |
| 20 | HR | 192.168.20.0/27 | 192.168.20.1 | MLS1 |
| 30 | Sales | 192.168.30.0/28 | 192.168.30.1 | MLS2 |
| 40 | Servers | 192.168.40.0/29 | 192.168.40.1 | MLS2 |

## What I Configured

### 1. Extended ACLs

I applied `HR-IN` to VLAN 20 and `SALES-IN` to VLAN 30, both inbound on MLS1 and MLS2. I allowed DHCP requests and replies to IT before the deny rules.

| Test | IT | HR | Sales |
| --- | --- | --- | --- |
| Start a ping to another department | Allowed | Blocked | Blocked |
| Ping SRV1 | Allowed | Blocked | Blocked |
| Open SRV1 over HTTP | Allowed | Blocked | Allowed |
| Open SRV1 over HTTPS | Allowed | Allowed | Allowed |

I tested the same server from PC2 in HR. [HTTP timed out](images/04-hr-http-denied.png), but HTTPS opened the page.

![PC2 opens the internal server at https://192.168.40.2](images/05-hr-https-allowed.png)

I checked the [HR counters](images/02-hr-acl.png) and [Sales counters](images/03-sales-acl.png). The last permit rule also allows other destinations outside the blocked networks. Its counter covers more than Internet traffic.

### 2. DHCP Snooping

I enabled DHCP Snooping on VLANs 10, 20 and 30. I trusted both uplinks on each switch so DHCP could still work after a path change. I set a limit of 10 DHCP packets per second on user ports.

| Switch | Trusted uplinks for DHCP Snooping and DAI | User ports |
| --- | --- | --- |
| SW1 | Fa0/1 and Fa0/2 | Fa0/10 to Fa0/12 |
| SW2 | Fa0/3 and Fa0/4 | Fa0/10 to Fa0/12 |
| SW3 | Fa0/5 and Fa0/6 | Fa0/10 to Fa0/12 |

Before the test, PC1 showed the wrong gateway and DNS address, both `192.168.10.59`. The DHCP server field still showed MLS2. I used Simulation Mode to check what SW1 did with the rogue offer.

![SW1 drops a DHCP offer from the untrusted port Fa0/13](images/07-rogue-offer-blocked.png)

After I renewed the leases, each switch had three bindings. [SW1 settings](images/06-dhcp-snooping.png) · [SW1 binding table](images/08-snooping-bindings.png)

### 3. Dynamic ARP Inspection (DAI)

I enabled Dynamic ARP Inspection on VLANs 10, 20, and 30 across all access switches. I configured trusted uplinks and used DHCP Snooping bindings for ARP validation.

### 4. Port Security

I allowed one sticky MAC address per user port. I checked the [learned addresses](images/10-sticky-mac.png), then replaced each PC on SW1 with the same test laptop.

| Port | Mode | Result with the laptop | Violations |
| --- | --- | --- | --- |
| Fa0/10 | [Protect](images/11-protect.png) | DHCP failed. Port stayed up. | 0 |
| Fa0/11 | [Restrict](images/12-restrict.png) | DHCP failed. Port stayed up. | 5 |
| Fa0/12 | [Shutdown](images/13-shutdown.png) | Port entered err-disabled. | 1 |

I reconnected PC3 and used `shutdown` followed by `no shutdown`. The [port returned to Secure-up](images/14-recovery.png) and PC3 could ping its gateway. I used Shutdown on all six user ports on SW2 and SW3.

## Failover Tests

I shut down the network links on one multilayer switch at a time. I restored the first switch before testing the second. I renewed the client lease and tested access to the Internet Server at `198.51.100.10`.

| Test | New gateway owner | DHCP result | ACL deny hits | Internet ping |
| --- | --- | --- | --- | --- |
| [MLS1 isolated](images/15-mls1-isolated.png) | MLS2, all VLANs | PC2 received 192.168.20.17 | HR to IT, 4 | 3 of 4 replies |
| [MLS2 isolated](images/16-mls2-isolated.png) | MLS1, all VLANs | PC3 received 192.168.30.4 | Sales to IT, 4. Sales to HR, 4. | 4 of 4 replies |

MLS2 became the STP root for VLAN 10 in the first test. MLS1 became the root for VLAN 30 in the second. After each recovery, I checked HSRP roles, the OSPF neighbor in FULL state and both LACP links in Po5.

## Troubleshooting

- Both DHCP servers started with the same address ranges. I split each pool between MLS1 and MLS2. A single switch can only offer addresses from its own range.
- On MLS1, `show ip interface vlan 20` showed no inbound ACL. I checked the running configuration and saw the deny counter increase during the HR test.
- During isolation, some HSRP groups still showed the old standby address. I checked the active switch and tested traffic from a PC.
- I tested ICMP replies to IT. I did not verify TCP `established` with a separate session. The ACLs do not track UDP sessions. I checked the DNS address from DHCP only.

### DAI blocking test

SW1 forwarded an ARP request from the test server at `192.168.10.59` even though the server had no DHCP Snooping binding. After I cleared its ARP cache, the server learned the gateway MAC address and received all four ping replies. DAI was active, but the counters stayed at zero. I could not confirm the cause.

![SW1 shows the ARP request entering Fa0/13 and leaving Fa0/1 and Fa0/10](images/09-arp-forwarded.png)

## Verification Commands

```text
show ip access-lists
show ip dhcp snooping
show ip dhcp snooping binding
show ip arp inspection
show ip arp inspection interfaces
show port-security address
show port-security interface fa0/12
show standby brief
show spanning-tree vlan 30
show ip ospf neighbor
show etherchannel summary
```

## What I Learned

After each switch failure, I checked the ACL counters on the new active switch. They showed which rules blocked traffic from HR and Sales.

## Lab Files

I used Cisco Packet Tracer and saved a separate file for each stage.

1. [Campus Network Baseline](01-Campus-Network-Baseline.pkt)
2. [Extended ACL](02-Extended-ACL.pkt)
3. [DHCP Snooping](03-DHCP-Snooping.pkt)
4. [Dynamic ARP Inspection](04-Dynamic-ARP-Inspection.pkt)
5. [Port Security](05-Port-Security.pkt)
6. [Enterprise Campus Network Security](06-Enterprise-Campus-Network-Security.pkt)
