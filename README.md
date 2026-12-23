# Small Office Network: VLAN Segmentation, OSPF, NAT & ACL

## 1. Project Overview

A small-office network lab built in **Cisco Packet Tracer** (2026-12-23). The design segments three departments into separate VLANs with VLSM subnetting, provides inter-VLAN routing via router-on-a-stick, automatic addressing via DHCP, dynamic routing to a simulated ISP via **OSPF**, Internet access via **NAT overload (PAT)**, and guest isolation via an extended ACL.

## 2. Network Topology & Addressing

```text
PC0 (VLAN 10 Sales) ── SW1 Fa0/1
PC1 (VLAN 20 Tech)  ── SW1 Fa0/2
PC2 (VLAN 30 Guest) ── SW1 Fa0/3
SW1 Gi0/1 ── Trunk ── R1 Gi0/0
R1 Gi0/1 (10.0.0.1/30) ── R2 Gi0/0 (10.0.0.2/30)
R2 Gi0/1 (203.0.113.1/29) ── Server (203.0.113.2/29)
```

Office supernet `192.168.10.0/24` carved with VLSM, largest first:

| VLAN | Department | Hosts Needed | Subnet | Usable Range | Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `10` | Sales | 50 | `192.168.10.0/26` | `.1 – .62` | `192.168.10.1` |
| `20` | Tech | 25 | `192.168.10.64/27` | `.65 – .94` | `192.168.10.65` |
| `30` | Guest | 12 | `192.168.10.96/28` | `.97 – .110` | `192.168.10.97` |

| Device | Interface | Role | IP Address |
| :--- | :--- | :--- | :--- |
| **SW1** | `Fa0/1–Fa0/3` | Access ports, VLAN 10/20/30 | - |
| **SW1** | `Gi0/1` | Trunk, allowed VLAN 10,20,30 | - |
| **R1** | `Gi0/0.10/.20/.30` | Router-on-a-stick subinterfaces, DHCP, NAT inside | Gateways above |
| **R1** | `Gi0/1` | Uplink to ISP, NAT outside | `10.0.0.1/30` |
| **R2** | `Gi0/0` / `Gi0/1` | Simulated ISP router | `10.0.0.2/30` & `203.0.113.1/29` |
| **Server** | `Fa0` | Simulated Internet server / DNS | `203.0.113.2/29` |

## 3. Core Design & Policies

* **VLAN Segmentation + Router-on-a-Stick:** Each department sits in its own VLAN and subnet; R1 subinterfaces with `encapsulation dot1Q` provide inter-VLAN routing over a single trunk.
* **DHCP per VLAN:** Three address pools on R1 with gateway and DNS (`203.0.113.2`) options; gateway ranges excluded via `ip dhcp excluded-address` before pools are created.
* **OSPF Area 0:** R1 advertises the three office subnets and the transit `/30`; R2 advertises the transit and the server `/29`. Wildcard masks used in every `network` statement.
* **NAT Overload (PAT):** All office subnets translate to R1's uplink address. Subinterfaces marked `ip nat inside`, uplink marked `ip nat outside`, source list defined by ACL 1.
* **Guest Isolation ACL:** Extended ACL 100 inbound on the guest subinterface denies guest to Sales/Tech, then `permit ip any any` preserves Internet and DHCP access. Order matters: deny first, permit last.

## 4. Repository Files

* **Lab Topology File:** `lab-2026-12-23-small-office-vlan-ospf-dhcp-nat-acl.pkt` *(Open with Cisco Packet Tracer)*
* **Device Configurations:** [`configs/SW1.txt`](./configs/SW1.txt), [`configs/R1.txt`](./configs/R1.txt), [`configs/R2.txt`](./configs/R2.txt)
* **Cisco / Huawei eNSP Command Cheatsheet:** [`cisco-ensp-cheatsheet.md`](./cisco-ensp-cheatsheet.md)

## 5. Verification Results

| Test Case | Flow | Expected Result | Status |
| :--- | :--- | :--- | :--- |
| **DHCP Assignment** | PC0/PC1/PC2 boot | Correct subnet, gateway, DNS per VLAN | **Passed** |
| **Inter-VLAN Routing** | `PC0` to `ping PC1` | Reply received | **Passed** |
| **Internet Access** | `PC0/PC1/PC2` to `ping 203.0.113.2` | Reply via OSPF + PAT | **Passed** |
| **Guest Isolation** | `PC2` to `ping PC0 / PC1` | Request timed out (Blocked) | **Passed** |
| **OSPF Adjacency** | R1 and R2 | Neighbor state FULL, routes exchanged | **Passed** |
| **NAT Translation** | `show ip nat translations` on R1 | Active PAT entries | **Passed** |

## 6. Troubleshooting Highlights

* **Broadcast Address as Gateway:** Initial VLSM plan assigned `.63 / .95 / .111` as gateways — those are broadcast addresses. Corrected to first usable addresses `.1 / .65 / .97`. Rule: usable range = network address +1 to broadcast -1.
* **Subinterface Encapsulation Order:** Configuring an IP on a LAN subinterface fails until `encapsulation dot1Q <VLAN>` is set first. Physical interface carries no IP, only `no shutdown`.
* **Cross-Vendor CLI Adaptation:** Concepts were already familiar from Huawei eNSP; the work was translating syntax — `switchport access vlan` vs `port default vlan`, DHCP pools vs `dhcp select interface`, OSPF `network ... area 0` with wildcard masks, and Cisco's explicit `ip nat inside/outside` marking that eNSP does not have.
* **ACL Implicit Deny:** Without the trailing `permit ip any any`, the guest ACL would have killed Internet and DHCP traffic along with the blocked inter-VLAN flows.
