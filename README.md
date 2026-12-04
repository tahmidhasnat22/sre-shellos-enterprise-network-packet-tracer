# Enterprise Network Upgrade for Shellos: Switching, Routing and Layer 2 Security

Design, configuration and verification of a four-site enterprise network in **Cisco Packet Tracer**: VLAN segmentation, 802.1Q trunking, EtherChannel, OSPF, HSRP gateway redundancy, centralised DHCP, wireless LAN controllers, an IoT RFID door system, Layer 2 security hardening and end-to-end testing across **Kuala Lumpur, Penang, Johor Bahru and Malacca**.

> **Project type:** Group assignment (team of six), module **Switching and Routing Essentials** (module code 032026-JOM), Asia Pacific University of Technology & Innovation (APU), intake APU2F2602CS(CYP), BSc (Hons) Computer Science (Cyber Security).
> **Scenario note:** "Shellos" is a fictional networking company set by the assignment, and everything runs in a Packet Tracer simulation, not on real hardware. Device passwords and test accounts from the report are intentionally **not** published here.

![Logical topology](logical-topology.png)

---

## 1. Project at a glance

| Item | Detail |
|---|---|
| Sites | KL headquarters, Penang, Johor Bahru (JB, server farm), Malacca |
| Devices | 5 routers, 5 multilayer (Layer 3) switches, 9 access switches, 2 wireless LAN controllers, a server farm and IoT devices |
| Switching | 13 VLANs, 802.1Q trunks with native VLAN 999, LACP EtherChannel (Po1 at KL, Po2 at JB), PortFast, voice VLAN 150 |
| Routing | OSPF area 0 on all five routers, default route advertised from KL, `/30` serial WAN links |
| Redundancy | HSRP on the two KL core switches, dual uplinks from access switches, EtherChannel between cores |
| Services | Central DHCP with relay agents, DNS, HTTP, HTTPS and FTP on the JB server farm |
| Wireless | Cisco 2504 WLCs at Penang and JB with WPA2 (SSIDs Shellos-Penang and Shellos-Staff) |
| IoT | RFID reader and door at KL, controlled from the JB server |
| Security | Port security (sticky MAC), DHCP snooping, Dynamic ARP Inspection, BPDU Guard, Root Guard, console and privileged-mode passwords |
| Verification | `show` command evidence per device plus ping and traceroute tests between every site |

## 2. My role

This is a six-person group report in which the sections are not individually signed. I present it as a **whole group project** and do not claim any single section as my own work. The page below explains how the full network was designed, built and tested.

---

## 3. Design

### 3.1 Topology

Each site uses a hierarchical design suited to its size:

| Site | Design | Details |
|---|---|---|
| **KL (HQ)** | Three tier, with a collapsed core and distribution | Two multilayer core switches joined by EtherChannel, three access switches, one per department |
| **Penang** | Two tier | One multilayer distribution switch, three access switches, wireless LAN controller |
| **Malacca** | Two tier | One distribution switch and one access switch |
| **JB** | Two tier with server farm | Distribution switch, two access switches (one on EtherChannel), WLC, server farm |

| KL headquarters | Malacca | Johor Bahru |
|---|---|---|
| ![KL site](site-kl.jpg) | ![Malacca site](site-malacca.jpg) | ![JB site](site-jb.jpg) |

The full Packet Tracer workspace:

![Packet Tracer topology](packet-tracer-topology.jpg)

### 3.2 IP addressing (VLSM)

Subnets were sized per department with VLSM, and every site keeps a reserved block for growth.

| Site | VLAN | Department | Subnet | Usable hosts |
|---|---|---|---|---|
| KL | 10 | Management | 192.168.10.0/25 | 126 |
| KL | 20 | Human Resource | 192.168.10.128/27 | 30 |
| KL | 30 | Design | 192.168.10.160/27 | 30 |
| Penang | 40 | Finance | 172.16.0.0/26 | 62 |
| Penang | 50 | R&D | 172.16.0.64/26 | 62 |
| Penang | 60 | Delivery | 172.16.0.128/26 | 62 |
| Malacca | 70 | Management | 172.17.0.0/26 | 62 |
| Malacca | 80 | Development | 172.17.0.64/27 | 30 |
| JB | 90 | Server Farm | 203.0.113.0/28 | 14 |
| JB | 100 | IT | 172.18.0.0/25 | 126 |
| KL | 150 | Voice (IP phones) | KL Management subnet | n/a |
| Penang and JB | 224 | WLC management | 172.16.0.224/27 and 172.18.0.128/27 | 30 |
| All | 999 | Native VLAN | none | n/a |

WAN links use `/30` subnets from 203.0.113.16 (KL to Penang), .20 (KL to Malacca), .24 (KL-Router1 to JB) and .28 (between the two KL routers).

---

## 4. Switching

| Technology | What was configured and why |
|---|---|
| **VLANs** | One VLAN per department on every site, with names, to limit broadcasts and separate departments |
| **802.1Q trunks** | Between switches, routers and the WLC; allowed-VLAN lists per link; **native VLAN 999** on all trunks to reduce VLAN hopping |
| **EtherChannel (LACP)** | Po1 between KL-Core-1 and KL-Core-2 (Fa0/23-24) and Po2 between JB-Dist-1 and JB-Access-2 (Fa0/2-3), for bandwidth and link redundancy without spanning-tree reconvergence |
| **PortFast and BPDU Guard** | On all access ports at all four sites for fast start-up while blocking rogue switches |
| **Voice VLAN 150** | KL Management ports carry both data VLAN 10 and phones on VLAN 150 |
| **SVIs and `ip routing`** | Inter-VLAN routing on every multilayer switch |
| **Redundant uplinks** | Every access switch has a second cable to its distribution or core switch |

The report also documents real troubleshooting: port corrections on several switches (post-fix verification per device) and a VLAN mismatch fixed on three switches.

## 5. Routing and redundancy

**OSPF** runs in a single area on KL-Router0, KL-Router1, Penang-Router2, Malacca-Router4 and JB-Router3. Each router lists its neighbours as `FULL`, and KL advertises a default route to the branches (the Penang routing table below shows the learned routes and the `0.0.0.0/0` default).

![Penang router table](ospf-routes-penang.jpg)

**HSRP** gives the three KL VLANs a virtual gateway. KL-Core-1 is the active gateway (priority 110, preempt) and KL-Core-2 the standby (priority 90):

| VLAN | Virtual gateway | Active | Standby |
|---|---|---|---|
| 10 | 192.168.10.100 | KL-Core-1 | KL-Core-2 |
| 20 | 192.168.10.150 | KL-Core-1 | KL-Core-2 |
| 30 | 192.168.10.180 | KL-Core-1 | KL-Core-2 |

| KL-Core-1: `show standby brief` | KL-Core-2: `show standby brief` |
|---|---|
| ![HSRP on Core-1](hsrp-core1.jpg) | ![HSRP on Core-2](hsrp-core2.jpg) |

## 6. Centralised DHCP, wireless and IoT

- **DHCP:** one server at JB (203.0.113.2) serves all four sites. Each SVI uses `ip helper-address 203.0.113.2` as a relay, and each VLAN has its own pool with default gateway and DNS 203.0.113.2. KL pools use the HSRP virtual IP as the default gateway.
- **Wireless:** Cisco 2504 WLCs at Penang and JB manage the access points over VLAN 224; staff connect with WPA2 to **Shellos-Penang** and **Shellos-Staff**, with their own pools.
- **IoT:** an RFID reader and door on the KL Design VLAN register to the IoT server at JB, where access conditions are defined, then tested with the RFID card.

![RFID access control at KL](iot-rfid-kl.jpg)

## 7. Layer 2 security

Each control targets a specific attack:

| Attack | Control | How it works |
|---|---|---|
| MAC flooding | **Port Security** | Sticky MAC learning, 1 MAC per data port, 2 on voice ports, **restrict** violation mode |
| Rogue DHCP server | **DHCP Snooping** | Only trusted uplinks may answer DHCP; builds a binding table |
| ARP spoofing / man-in-the-middle | **Dynamic ARP Inspection** | Checks ARP packets against the snooping table on the same VLANs |
| STP manipulation | **BPDU Guard and Root Guard** | BPDU Guard err-disables access ports that receive BPDUs; Root Guard blocks superior BPDUs on downlinks |
| CDP reconnaissance | Disable CDP on access ports | Stops device information leaking to end hosts |
| VLAN hopping | Native VLAN 999, unused ports | Keeps untagged traffic off user VLANs |

![Layer 2 security matrix](layer2-security-matrix.png)

Sample Cisco IOS configuration from the report (standard data port):

```
interface FastEthernet0/6
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
!
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,150
no ip dhcp snooping information option
!
ip arp inspection vlan 10,20,30,150
```

Device access is protected with separate enable secrets and console passwords for routers, core switches and access switches. The actual passwords are left out of this repository.

## 8. Services on the JB server farm

| Service | Port | How it was tested |
|---|---|---|
| DNS | 53 | `ping www.shellos.com` resolves to 203.0.113.2 (three A records) |
| HTTP | 80 | Browser to `http://www.shellos.com` |
| HTTPS | 443 | Browser to `https://www.shellos.com` |
| FTP | 21 | FTP login from a client PC to 203.0.113.2 |
| DHCP | 67/68 | `ipconfig` on clients at every site |

HTTP is plain text and open to interception, while HTTPS uses TLS encryption, so production traffic should use HTTPS.

| HTTP | HTTPS | FTP |
|---|---|---|
| ![HTTP](web-http.jpg) | ![HTTPS](web-https.jpg) | ![FTP](ftp-login.jpg) |

## 9. End-to-end verification

Ping tests were run inside each city, between VLANs, from each city to all the others, and between the routers. All paths to the server farm succeeded:

| Source | Path to 203.0.113.2 |
|---|---|
| KL | KL-Core, KL-Router0, KL-Router1, JB-Router3, server |
| Penang | Penang-Router2, KL-Router0, KL-Router1, JB-Router3, server |
| Malacca | Malacca-Router4, KL-Router0, KL-Router1, JB-Router3, server |
| JB | JB-Dist-1, VLAN 90, server (local) |

| Within KL | Between routers | Between routers |
|---|---|---|
| ![KL ping](ping-kl.png) | ![Router ping 1](ping-routers-1.png) | ![Router ping 2](ping-routers-2.png) |

## 10. Key takeaways

- Designing a hierarchical network and sizing subnets with VLSM before touching a switch.
- Why each Layer 2 attack works (MAC flooding, ARP poisoning, rogue DHCP, STP takeover) and which control stops it.
- How first-hop redundancy (HSRP), link aggregation (EtherChannel) and OSPF fail over without users noticing.
- Systematic verification with `show` commands, and documenting fixes honestly, including mistakes found during testing.

## 11. Skills practised

`Cisco IOS CLI` · `VLANs and 802.1Q trunking` · `EtherChannel (LACP)` · `OSPF` · `HSRP` · `DHCP relay` · `VLSM subnetting` · `Wireless LAN controllers (WPA2)` · `Port Security` · `DHCP Snooping` · `Dynamic ARP Inspection` · `BPDU Guard and Root Guard` · `Network troubleshooting` · `Packet Tracer`

## 12. References

Cisco Systems documentation on Catalyst 3560 configuration, the 2500 series wireless controller, DHCP, HSRP, OSPF, EtherChannel, and DHCP snooping with Dynamic ARP Inspection; Forouzan (2021) *Data Communications and Networking*; Lammle (2020) *CCNA Study Guide*; Odom (2020) *CCNA 200-301 Official Cert Guide*; Stallings (2022) *Data and Computer Communications*; Tanenbaum and Wetherall (2021) *Computer Networks*; OWASP, *Layer 2 network attack vectors and mitigation strategies*.

---

*Educational group project from a university module, simulated in Cisco Packet Tracer. The company and network are a scenario created for the assignment.*
