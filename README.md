# Design and Simulation of a Network with Automatic IP Address Allocation

**Computer Networks Laboratory Project | Cisco Packet Tracer**

**Prepared by:** Subham Mandal  
**Program:** B.Tech — Computer Science and Engineering  
**University:** Brainware University

## 1. Abstract

This project designs and simulates a network consisting of two independent IPv4 local area networks (LANs), interconnected by a Cisco router. A centralized Dynamic Host Configuration Protocol (DHCP) server automatically allocates IPv4 addresses, subnet masks and default gateways to six client computers. A DHCP relay agent enables clients on a different subnet to communicate with the centralized server. The project demonstrates subnetting, Ethernet switching, IP routing, DHCP address allocation, ARP, ICMP connectivity testing and packet-level protocol analysis using Cisco Packet Tracer. It also provides procedures for evaluating network scalability and recovery from configuration and connectivity failures.

## 2. Aim and objectives

**Aim:** To design, configure and simulate a multi-subnet computer network that automatically assigns IPv4 configuration to end devices using a centralized DHCP server.

Objectives:
- Build a two-department network using a router, two switches, one server and six PCs.
- Design non-overlapping IPv4 subnets and DHCP address pools.
- Configure router interfaces and directly connected routing.
- Implement centralized DHCP and DHCP relay across subnets.
- Verify unique automatic IP allocation and correct default gateways.
- Test local and remote communication using ping, traceroute and Simple PDU.
- Examine ARP, MAC address tables and routing tables.
- Observe DHCP Discover, Offer, Request and Acknowledge (DORA) messages in Simulation Mode.
- Evaluate address pool capacity, network expansion and failure recovery.

## 3. Requirements and tools

| Item | Quantity | Purpose |
|---|---:|---|
| Cisco Packet Tracer | 1 installation | Network design, configuration and simulation |
| Computer with Windows, Linux or macOS | 1 | Run Packet Tracer |
| Cisco 2911 router | 1 | Inter-subnet routing and DHCP relay |
| Cisco 2960 Layer 2 switch (or equivalent) | 2 | LAN connectivity and Ethernet forwarding |
| Server-PT | 1 | Centralized DHCP service |
| PC-PT | 6 | DHCP clients and connectivity testing |
| Copper straight-through cables | 9 | Connect PCs, server, switches and router |
| Text editor / GitHub (optional) | 1 | Documentation and version management |

No physical networking equipment, internet connection, programming language or external database is required for the simulation. An installed, working Packet Tracer version with the listed device features is sufficient. Interface names and UI labels may vary by version.

## 4. Theory and background

### 4.1 Computer network and LAN
A computer network connects devices so they can exchange data and share resources. A LAN covers a limited area, such as a department or laboratory. This project uses two switched LANs in an extended star topology, connected through a router.

### 4.2 IPv4 addressing and subnetting
IPv4 addresses contain 32 bits, represented as four decimal octets. A subnet mask separates the network and host portions. A /24 prefix corresponds to 255.255.255.0 and contains 256 addresses, of which 254 are conventionally usable host addresses. The first address identifies the network and the last is the broadcast address.

| Property | Department A | Department B |
|---|---|---|
| Network | 192.168.10.0/24 | 192.168.20.0/24 |
| Subnet mask | 255.255.255.0 | 255.255.255.0 |
| First usable host | 192.168.10.1 | 192.168.20.1 |
| Last usable host | 192.168.10.254 | 192.168.20.254 |
| Broadcast | 192.168.10.255 | 192.168.20.255 |
| Usable hosts | 254 | 254 |

### 4.3 Static versus dynamic IP addressing
Static addressing is configured manually and is suitable for infrastructure such as routers and servers. Dynamic addressing is assigned automatically by DHCP, reducing repetitive configuration and the risk of conflicting manual assignments. DHCP does not guarantee protection against every conflict, particularly when unmanaged static addresses overlap its pools.

### 4.4 DHCP
DHCP is an application-layer client-server protocol that distributes IP configuration for a lease period. It uses UDP port 67 on the server and port 68 on the client. It can supply an IP address, subnet mask, default gateway, DNS server and other options. This project does not require DNS or internet access.

### 4.5 DORA process

| Stage | Message | Purpose |
|---|---|---|
| 1 | DHCP Discover | Client searches for a DHCP server |
| 2 | DHCP Offer | Server proposes an available address and options |
| 3 | DHCP Request | Client requests the offered address |
| 4 | DHCP ACK | Server confirms the lease |

```mermaid
sequenceDiagram
    participant C as DHCP Client
    participant S as DHCP Server
    C->>S: DHCP Discover
    S->>C: DHCP Offer
    C->>S: DHCP Request
    S->>C: DHCP ACK
```

An initial Discover typically uses source IP 0.0.0.0 and destination 255.255.255.255. Offers and acknowledgements may be broadcast or unicast depending on client flags and relay behavior. A DHCP NAK rejects an invalid request; DHCP Release relinquishes a lease. Renewal may use Request and ACK without repeating the full DORA exchange.

### 4.6 DHCP relay agent
Routers normally do not forward local broadcasts. Department B clients therefore require a relay to reach Server0 in Department A. Cisco IOS `ip helper-address 192.168.10.2` on the Department B-facing interface forwards DHCP requests toward the server. The relay inserts its interface address into the DHCP gateway address (giaddr) field, enabling the server to select the appropriate subnet pool. Replies return through the relay to the client. Relay-to-server traffic normally uses UDP 67 at both ends. Department A clients communicate directly with the server and do not require a relay.

### 4.7 Switching, routing and default gateways
A Layer 2 switch learns source MAC addresses and forwards Ethernet frames using its MAC address table. A router forwards IP packets between different networks using its routing table. A default gateway is the local router interface used by hosts to reach remote subnets. Both project subnets are directly connected, so no static routes, RIP, OSPF or default route are required.

### 4.8 ARP, ICMP and traceroute
ARP resolves local IPv4 addresses to MAC addresses. For remote destinations, a host resolves its gateway's MAC address rather than the remote host's MAC. ICMP Echo Request and Echo Reply are used by ping to test reachability. Traceroute identifies Layer 3 hops using TTL behavior. Each forwarding router decrements IPv4 TTL by one; ordinary Layer 2 switches do not.

### 4.9 OSI model relevance
| Layer | Project relevance |
|---|---|
| 7 Application | DHCP service |
| 6 Presentation | Data representation; no separate configuration |
| 5 Session | No separate session-layer configuration |
| 4 Transport | UDP for DHCP |
| 3 Network | IPv4, ICMP and routing |
| 2 Data Link | Ethernet, MAC learning and ARP interaction |
| 1 Physical | Cables, ports and link status |

## 5. Network topology

```mermaid
flowchart TD
    R[MainRouter - Cisco 2911]
    R ---|G0/0: 192.168.10.1| A[Switch0 - Department A]
    R ---|G0/1: 192.168.20.1 - DHCP relay| B[Switch1 - Department B]
    A --- S[Server0 - 192.168.10.2]
    A --- P0[PC0 - DHCP]
    A --- P1[PC1 - DHCP]
    A --- P2[PC2 - DHCP]
    B --- P3[PC3 - DHCP]
    B --- P4[PC4 - DHCP]
    B --- P5[PC5 - DHCP]
```

Department A: 192.168.10.0/24. Department B: 192.168.20.0/24. Server0 serves both departments. Each switch forms a separate broadcast domain in this physical topology; no additional VLAN or trunk configuration is necessary.

## 6. IP addressing plan

| Device/interface | IPv4 address | Mask | Default gateway | Method |
|---|---|---|---|---|
| MainRouter G0/0 | 192.168.10.1 | /24 | — | Static |
| MainRouter G0/1 | 192.168.20.1 | /24 | — | Static |
| Server0 Fa0 | 192.168.10.2 | /24 | 192.168.10.1 | Static |
| PC0 | 192.168.10.10 | /24 | 192.168.10.1 | DHCP example |
| PC1 | 192.168.10.11 | /24 | 192.168.10.1 | DHCP example |
| PC2 | 192.168.10.12 | /24 | 192.168.10.1 | DHCP example |
| PC3 | 192.168.20.10 | /24 | 192.168.20.1 | DHCP example |
| PC4 | 192.168.20.11 | /24 | 192.168.20.1 | DHCP example |
| PC5 | 192.168.20.12 | /24 | 192.168.20.1 | DHCP example |

The client addresses are examples, not fixed assignments. Replace them with actual DHCP results when testing. Switch management IP addresses are not required for Layer 2 forwarding.

### DHCP pool configuration
| Parameter | Department_A | Department_B |
|---|---|---|
| Default gateway | 192.168.10.1 | 192.168.20.1 |
| DNS server | 0.0.0.0 (unused) | 0.0.0.0 (unused) |
| Start IP | 192.168.10.10 | 192.168.20.10 |
| Subnet mask | 255.255.255.0 | 255.255.255.0 |
| Maximum users | 100 | 100 |
| Last pool address | 192.168.10.109 | 192.168.20.109 |

Addresses outside these ranges are not allocated by the two configured pools. Keep infrastructure addresses outside the pools. Total configured capacity is 200 leases, not 508; 508 is the combined conventional usable host address count of the two /24 networks.

## 7. Implementation procedure

### Phase 1 — Design and device selection
1. Open Cisco Packet Tracer and create a new project.
2. Add a Cisco 2911 router, two 2960 switches, one Server-PT and six PC-PT devices.
3. Rename the router MainRouter and retain Switch0, Switch1, Server0 and PC0–PC5.
4. Arrange Department A on the left and Department B on the right. Place the router above both switches and Server0 beside Department A.
5. Add workspace notes identifying the subnets and gateways.

### Phase 2 — Physical connections
Select Connections (lightning icon) and Copper Straight-Through. The following port mapping is a suggested layout; retain your actual working ports if they differ.

| Source port | Destination port |
|---|---|
| MainRouter G0/0 | Switch0 G0/1 |
| MainRouter G0/1 | Switch1 G0/1 |
| PC0 Fa0 | Switch0 Fa0/1 |
| PC1 Fa0 | Switch0 Fa0/2 |
| PC2 Fa0 | Switch0 Fa0/3 |
| Server0 Fa0 | Switch0 Fa0/4 |
| PC3 Fa0 | Switch1 Fa0/1 |
| PC4 Fa0 | Switch1 Fa0/2 |
| PC5 Fa0 | Switch1 Fa0/3 |

Wait for switch ports to converge. Router links may remain red until enabled in Phase 4.

### Phase 3 — IP addressing and subnet planning
Use the addressing tables in Section 6. Reserve gateway and server addresses, avoid overlapping pools, and use /24 masks consistently. Do not assign static addresses to DHCP clients.

### Phase 4 — Router configuration
Open MainRouter > CLI. If the initial configuration dialog appears, answer `no`. Enter the following commands (without prompt prefixes):

```ios
enable
configure terminal
hostname MainRouter
interface GigabitEthernet0/0
 description Department_A
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
interface GigabitEthernet0/1
 description Department_B
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit
end
copy running-config startup-config
```

Press Enter to accept the default destination filename if prompted. Verify:

```ios
show ip interface brief
show ip route
```

Both G0/0 and G0/1 should be up/up. Unused G0/2 and VLAN1 may remain administratively down. The user's earlier router output confirmed the two required interfaces were up/up with the planned addresses. The current state must still be checked.

### Phase 5 — Centralized DHCP server and relay configuration
1. Open Server0 > Desktop > IP Configuration.
2. Select Static. Enter IPv4 address 192.168.10.2, subnet mask 255.255.255.0, gateway 192.168.10.1 and DNS 0.0.0.0 (unused).
3. Open Services > DHCP and set Service to On.
4. Enter Department_A and its settings from Section 6, then click Add.
5. Enter Department_B and its settings, then click Add.
6. Verify both pools in the list. Remove or correct any overlapping default pool if the interface permits; ensure no unintended pool serves either subnet. Use Save when editing an existing pool.
7. Configure the relay on MainRouter:

```ios
enable
configure terminal
interface GigabitEthernet0/1
 ip helper-address 192.168.10.2
 exit
end
copy running-config startup-config
show running-config
```

No helper is required on G0/0. The server's default gateway is essential for communicating with the remote relay and clients. Do not configure a competing IOS DHCP pool on MainRouter.

### Phase 6 — Client automatic IP allocation
For each PC0–PC5, open Desktop > IP Configuration, select DHCP and wait for a successful request. Verify the assigned IP, subnet mask and gateway. Open Desktop > Command Prompt:

```cmd
ipconfig
ipconfig /all
```

Test lease release and renewal on PC0:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

If these commands are unsupported, switch Static to DHCP in IP Configuration to initiate another allocation. This alternative does not necessarily send a Release packet. A renewed address may remain unchanged. Confirm all PCs are left in DHCP mode and no addresses are duplicated.

### Phase 7 — Network testing and verification
Use Realtime Mode. Substitute actual client addresses for the examples below.

| Source | Commands | Purpose |
|---|---|---|
| PC0 | `ping 192.168.10.11`, `ping 192.168.10.12` | Local LAN A |
| PC1 | `ping 192.168.10.12` | Local LAN A |
| PC3 | `ping 192.168.20.11`, `ping 192.168.20.12` | Local LAN B |
| PC4 | `ping 192.168.20.12` | Local LAN B |
| PC0 | `ping 192.168.20.10`, `ping 192.168.20.11`, `ping 192.168.20.12` | Inter-LAN routing |
| PC3 | `ping 192.168.10.10`, `ping 192.168.10.11`, `ping 192.168.10.12` | Reverse routing |
| PC0–PC2 | `ping 192.168.10.1` | Gateway A |
| PC3–PC5 | `ping 192.168.20.1` | Gateway B |
| All PCs | `ping 192.168.10.2` | Server reachability |
| Server0 | Ping all six client addresses | Server-to-client reachability |

A successful steady-state ping should receive four replies with zero loss. An initial timeout can occur during ARP resolution; repeat and record both observations rather than hiding persistent failures.

**Traceroute:**

```cmd
:: Run on PC0 (enter commands only, not this comment)
tracert 192.168.10.11
tracert 192.168.20.10
```

Local traceroute should reach the destination directly. Remote traceroute should normally show 192.168.10.1 followed by PC3's address. On PC3, run `tracert 192.168.10.10` to verify the reverse path through 192.168.20.1.

**ARP and switch verification:** Generate traffic first, then execute `arp -a` on PCs, `show ip arp` on MainRouter and the following on both switches:

```ios
enable
show mac address-table
show interfaces status
```

Dynamic MAC entries should correspond to active local devices and uplinks. Actual MAC addresses and ports vary. Some commands may differ by simulator version.

**Router verification:**

```ios
show ip interface brief
show ip route
show ip arp
show running-config
```

Expected routing table includes connected routes for 192.168.10.0/24 via G0/0 and 192.168.20.0/24 via G0/1. IOS versions may also show local /32 routes. No gateway of last resort is needed. `show ip dhcp binding` is not a valid way to inspect Server0's lease database because MainRouter is only the relay.

**Simple PDU:** Select the closed-envelope Add Simple PDU tool, click source and destination, then inspect the User Created PDU List. Test PC0→PC1, PC3→PC4, PC0→PC3, PC2→PC5, PC5→PC1, PC0→Server0, PC3→Server0 and Server0→PC5. Retry after initial ARP resolution if necessary.

### Phase 8 — DHCP packet analysis in Simulation Mode (planned)
1. Save a backup of the working project.
2. Release a test client's lease in Realtime Mode if supported, or use a newly added DHCP client for a fresh exchange.
3. Select Simulation Mode at the bottom of Packet Tracer.
4. Open Edit Filters, clear unnecessary protocols and select DHCP (and optionally ARP/ICMP for context).
5. Initiate DHCP on the client using IP Configuration > DHCP or `ipconfig /renew` after release.
6. Use Capture/Forward to advance events one at a time. Auto Capture/Play can advance the exchange automatically.
7. Click DHCP events or envelope icons. Inspect OSI Model, Inbound PDU Details and Outbound PDU Details where available.
8. Identify Discover, Offer, Request and ACK, recording source/destination IP, UDP ports, transaction ID, offered address and gateway/relay fields when exposed by the simulator.
9. Repeat for a fresh Department B client. Observe the path PC → Switch1 → MainRouter → Switch0 → Server0 and the reverse reply path. Verify the relay selects the Department B subnet through giaddr 192.168.20.1 where displayed.
10. Return to Realtime Mode, confirm valid DHCP configuration and ping the gateway and server.

| Observation | Expected local DHCP | Expected remote DHCP |
|---|---|---|
| Initial Discover | Local broadcast | Local broadcast to relay |
| Router forwarding | Not required | Relay forwards toward server |
| Pool selection | Department A subnet | Department B via relay information |
| Final result | 192.168.10.10–109 | 192.168.20.10–109 |

Packet Tracer may simplify fields or reuse an existing lease. If a full DORA exchange is not visible, use a new client rather than assuming renewal must always produce four messages.

### Phase 9 — Expansion and failure testing (planned)
Perform experiments on a backup and restore the original configuration afterward.

| Experiment | Procedure | Expected behavior | Recovery |
|---|---|---|---|
| Add client | Connect a new PC to a free switch port and select DHCP | Unique address from correct pool | Remove temporary PC if desired |
| DHCP service outage | Turn Server0 DHCP Off; initiate fresh DHCP on a test PC | New lease fails; existing valid leases may continue | Turn service On and renew |
| Relay outage | Remove helper on G0/1; request fresh lease on Department B | Remote allocation fails; local allocation remains available | Restore helper and renew |
| Link failure | Disconnect a test client cable | Client loses network reachability | Reconnect, wait for link, retest |
| Router interface failure | Shut down G0/1 | Inter-LAN traffic and remote DHCP fail; local LAN B switching may continue | Enable interface and retest |
| Pool exhaustion (optional) | In a separate copy, create a small non-overlapping test pool or reduce a pool before allocating fresh clients | Requests beyond capacity cannot receive a new lease | Restore original pool and clean up temporary clients |

Relay outage and restoration commands:

```ios
enable
configure terminal
interface GigabitEthernet0/1
 no ip helper-address 192.168.10.2
end
```

```ios
configure terminal
interface GigabitEthernet0/1
 ip helper-address 192.168.10.2
 no shutdown
end
```

For the interface failure experiment, use `shutdown` under G0/1 and restore with `no shutdown`. Existing leases do not necessarily disappear immediately when DHCP is unavailable. Use fresh requests to test DHCP outages. Save only the restored working configuration as the final project.

### Phase 10 — Final documentation and presentation (planned)
1. Verify both router interfaces, both DHCP pools and the relay.
2. Confirm all six original PCs receive valid unique addresses and pass connectivity tests.
3. Capture topology, configuration, DORA events, testing and recovery screenshots.
4. Record actual results in the tables below.
5. Save router configuration using `copy running-config startup-config` and save the Packet Tracer file using Ctrl+S.
6. Prepare the project report and demonstrate automatic allocation, remote DHCP and inter-LAN ping during the viva.

## 8. Results and observations

### 8.1 Actual DHCP allocation record
Fill in after inspecting each PC. Do not present example addresses as measured results.

| Device | Actual IP | Actual mask | Actual gateway | DHCP status |
|---|---|---|---|---|
| PC0 | Pending | Pending | Pending | Not recorded |
| PC1 | Pending | Pending | Pending | Not recorded |
| PC2 | Pending | Pending | Pending | Not recorded |
| PC3 | Pending | Pending | Pending | Not recorded |
| PC4 | Pending | Pending | Pending | Not recorded |
| PC5 | Pending | Pending | Pending | Not recorded |

### 8.2 Test matrix
| Test | Expected result | Actual result |
|---|---|---|
| Router G0/0 and G0/1 | Up/up | Confirmed in earlier screenshot |
| DHCP LAN A | 3 unique valid addresses | Pending verification |
| DHCP LAN B | 3 unique valid addresses | Pending verification |
| Local ping LAN A | Successful | Pending |
| Local ping LAN B | Successful | Pending |
| Inter-LAN ping A→B | Successful | Pending |
| Inter-LAN ping B→A | Successful | Pending |
| Gateway reachability | All six PCs successful | Pending |
| Server reachability | All six PCs successful | Pending |
| Server-to-client ping | All six successful | Pending |
| Remote traceroute | One forwarding router | Pending |
| ARP and MAC tables | Appropriate learned entries | Pending |
| Simple PDU | Successful after convergence | Pending |
| DORA local and remote | Successful allocation | Planned |
| Expansion and recovery | Expected behavior and restoration | Planned |

### 8.3 Performance and capacity analysis

- Packet loss (%) = (packets sent − replies received) / packets sent × 100.
- Ping success (%) = replies received / packets sent × 100.
- Test pass rate (%) = passed tests / completed tests × 100.
- Example: 4 packets sent and 4 replies received gives 0% loss and 100% ping success.
- Configured DHCP capacity: 100 + 100 = 200 addresses.
- Expected active leases: 6 (assuming only the original clients hold leases).
- Expected remaining pool capacity: 194 addresses.
- Expected utilization: 6 / 200 × 100 = 3%.

These are design calculations and target values, not measured simulation results. Packet Tracer latency is not a real-world performance benchmark.

## 9. Troubleshooting

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Red router link | Interface disabled or cable issue | Verify cable and apply `no shutdown` |
| 0.0.0.0 or 169.254.x.x on PC | DHCP response unavailable | Check DHCP service, pool, links and relay |
| Only Department B fails DHCP | Missing/wrong helper or server gateway | Check G0/1 helper and Server0 gateway |
| Wrong subnet assigned | Incorrect or overlapping pool | Verify pool start address and mask |
| Duplicate IP | Static overlap or conflicting DHCP service | Remove conflict and renew |
| Local ping works, remote fails | Incorrect gateway or routing | Check masks, gateways and `show ip route` |
| Server ping works but DHCP fails | DHCP service/pool problem | Check service and available addresses |
| First ping/PDU fails | Possible ARP resolution | Retry; investigate repeated failure |
| Empty MAC/ARP table | No recent traffic or aged entries | Generate ping traffic and recheck |
| DORA not visible | Existing lease or event filter | Use fresh client and enable DHCP filter |

Troubleshoot in order: physical links → IP configuration → gateway → local/remote ping → routing → DHCP service and relay → packet inspection.

## 10. Expected outcomes and learning outcomes

After successful completion, all six PCs should obtain unique IPv4 addresses automatically, use the correct gateways, communicate within and across departments, and access the centralized server. The simulation should demonstrate DHCP relay and DORA behavior, support additional clients within available capacity, and recover after controlled failures are corrected.

Learning outcomes include IPv4 subnet planning, Cisco IOS interface configuration, DHCP pool management, relay operation, Ethernet switching, routing, ARP, ICMP, simulation analysis and systematic troubleshooting.

## 11. Advantages, limitations and future scope

**Advantages:** centralized management, reduced manual configuration, scalable address pools, consistent network options, and simplified troubleshooting.

**Limitations:** single router and DHCP server are potential single points of failure; no internet, DNS resolution, redundancy, access control or DHCP snooping is implemented. The two LANs are separate broadcast domains but can communicate freely through the router. Packet Tracer models only supported protocol behavior and does not replace real hardware testing.

**Future scope:** VLAN segmentation, router-on-a-stick or Layer 3 switching, DHCP snooping and trusted uplinks, ACLs, redundant DHCP infrastructure, DNS and web services, NAT/internet access, IPv6 SLAAC/DHCPv6 and network monitoring. These are extensions, not existing project features.

## 12. Conclusion

The proposed design demonstrates how centralized DHCP can simplify IP address management across multiple LANs. The router provides inter-subnet connectivity and relays DHCP requests from the remote department, while switches provide local Ethernet communication. Successful completion of the prescribed verification, simulation and recovery tests will establish that the design meets its objectives. Final claims of success should be supported by the actual Packet Tracer outputs and screenshots.

---
**Project status:** Implementation guide through Phase 7; Phase 8–10 procedures included for completion. Only the earlier router interface output has been independently observed in the conversation. Client allocation, packet-level simulation and test outcomes require actual verification.
