# Router-on-a-Stick & ACL Lab

Inter-VLAN routing with extended Access Control Lists using Cisco Packet Tracer.

![Topology](screenshots/topology.png)

---

## Overview

This lab implements a **Router-on-a-Stick (ROAS)** architecture where a single router interface handles traffic for multiple VLANs using 802.1Q subinterfaces. Extended ACLs enforce a security policy controlling what each VLAN can access.

---

## Network Design

### IP Addressing

| VLAN | Name | Subnet | Gateway | Hosts |
|------|------|--------|---------|-------|
| 10 | IT | 192.168.10.0/24 | 192.168.10.1 | PC0, PC1, PC2 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 | PC3, PC4, PC5 |
| 30 | CS | 192.168.30.0/24 | 192.168.30.1 | Server0 (192.168.30.3) |

### Devices

- **Router0** — GigabitEthernet0/0 with 3 subinterfaces (ROAS)
- **Left Switch** — Hosts IT (VLAN 10) and Server (VLAN 30); trunk uplink to router and right switch
- **Right Switch** — Hosts HR (VLAN 20); trunk uplink to left switch

---

## Security Policy (ACL Rules)

| Rule | Details |
|------|---------|
| IT → Server | FTP only (port 21) |
| HR → Server | FTP only (port 21) |
| IT ↔ HR | HTTP/HTTPS only (ports 80, 443) |
| Server → PC0 | SSH only (port 22) |
| All VLANs → Internet | HTTP/HTTPS only (ports 80, 443) |

### ACL Placement

| ACL Name | Interface | Direction | Purpose |
|----------|-----------|-----------|---------|
| IT_ACL | g0/0.10 | in | Controls IT outbound traffic |
| HR_ACL | g0/0.20 | in | Controls HR outbound traffic |
| CS_TO_PC0_SSH | g0/0.30 | in | Controls server outbound traffic |
| ALLOW_FTP_ONLY | g0/0.30 | out | Restricts access to server |
| INTERNET_ACL | g0/1 | out | Restricts internet access |

---

## Switch Configuration

### Left Switch
- Fa0/1–3 → access VLAN 10 (IT)
- Fa0/5 → access VLAN 30 (Server)
- Fa0/6 → trunk to Router (VLANs 10, 20, 30)
- Fa0/4 → trunk to Right Switch (VLANs 10, 20, 30)

### Right Switch
- Fa0/2–4 → access VLAN 20 (HR)
- Fa0/1 → trunk to Left Switch (VLANs 10, 20, 30)

> **Note:** All three VLANs must exist in the VLAN database on **both** switches even if a switch only hosts one VLAN — otherwise trunk ports won't forward transit traffic.

---

## Router Configuration

```
interface GigabitEthernet0/0
 no shutdown

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0

interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
```

Full router and switch configs are in the [`configs/`](configs/) directory.

---

## Verification

### Switch Verification

| Check | Command |
|-------|---------|
| VLAN assignments | `show vlan brief` |
| Trunk status | `show interfaces trunk` |

**Left Switch — VLAN Brief**
![Left Switch VLAN Brief](screenshots/left_switch_vlan_brief.png)

**Left Switch — Trunk**
![Left Switch Trunk](screenshots/left_switch_trunk.png)

**Right Switch — VLAN Brief**
![Right Switch VLAN Brief](screenshots/right_switch_vlan_brief.png)

**Right Switch — Trunk**
![Right Switch Trunk](screenshots/right_switch_trunk.png)

### Router Verification

**Subinterfaces up/up**
![Router IP Interfaces](screenshots/router_ip_interfaces.png)

**Routing table — 3 connected networks**
![Router IP Route](screenshots/router_ip_route.png)

**Running config**
![Running Config](screenshots/router_running_config.png)

### ACL Verification

**ACL rules and match counts**
![ACLs](screenshots/show_access_lists.png)

**ACL on g0/0.10**
![ACL g0/0.10](screenshots/acl_g00_10.png)

**ACL on g0/0.20**
![ACL g0/0.20](screenshots/acl_g00_20.png)

**ACL on g0/0.30**
![ACL g0/0.30](screenshots/acl_g00_30.png)

---

## Connectivity Tests

| Test | Expected | Result |
|------|----------|--------|
| All VLANs ping (pre-ACL) | ✅ Success | Routing works |
| IT intra-VLAN ping | ✅ Success | Normal |
| IT → Gateway (192.168.10.1) | ✅ Success | Subinterface reachable |
| IT → HR ping | ❌ Blocked | ACL enforced |
| IT → Server ping | ❌ Blocked | ACL enforced |

**All VLANs reachable via ROAS**
![All Ping Success](screenshots/all_vlans_ping_success.png)

**IT intra-VLAN ping**
![IT Pinging IT](screenshots/it_intra_vlan_ping.png)

**IT pinging gateway**
![IT Gateway Ping](screenshots/it_gateway_ping_success.png)

**IT → HR blocked (ACL working)**
![IT to HR Blocked](screenshots/it_to_hr_ping_blocked.png)

**IT → Server blocked (ACL working)**
![IT to Server Blocked](screenshots/it_to_server_ping_blocked.png)

---

## Key Lessons

- VLANs must be created on **all switches** in the path, not just the switch that hosts them
- ROAS requires the physical interface to have **no IP address** — only subinterfaces get IPs
- ACL rules are processed **top-to-bottom** — always place specific permits before broad denies
- Extended ACLs should be placed **closest to the source** (inbound on source subinterface)
- FTP uses **two ports** (20 and 21) — both must be permitted for active FTP to work

---

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

## Certifications Context

Built as part of networking and security coursework alongside ISC2 CC and Cisco Network Security (Coursera).
