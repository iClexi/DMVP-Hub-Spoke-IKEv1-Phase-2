<p align="right"><a href="README.es.md">Español</a></p>

<h1 align="center">Phase 2 hub-and-spoke DMVPN with IKEv1 and EIGRP</h1>

[Video](https://youtu.be/W1ePrYkyxNs) · [Technical report (PDF)](docs/technical-report.en.pdf)

> The screenshots come from the original lab. Identifying details have been masked in this edition. The configuration files use placeholders for private fields. Use them as references.

R2-SPOKE1 and R3-SPOKE2 register with R1-HUB using NHRP. In DMVPN Phase 2, EIGRP preserves the remote spoke as the next hop so that the branches can establish a direct IPsec path.

## Contents

1. [Overview](#overview)
2. [Lab objective](#lab-objective)
3. [Topology](#topology)
4. [Repository structure](#repository-structure)
5. [IP addressing](#ip-addressing)
6. [VLANs](#vlans)
7. [VPN Parameters](#vpn-parameters)
8. [Technical Explanation](#technical-explanation)
9. [Configuration files](#configuration-files)
10. [Connectivity tests](#connectivity-tests)
11. [Verification commands](#verification-commands)
12. [Validation summary](#validation-summary)
13. [Result](#result)

## Overview

This lab implements a **Phase 2 DMVPN** in a **hub-and-spoke** topology. It contains a central router, two branch routers, an ISP router and a LAN behind each DMVPN peer.

**R1-HUB** is the hub. **R2-SPOKE1** and **R3-SPOKE2** are the spokes. The **ISP** router simulates the public network in GNS3.

The private LANs communicate across a **DMVPN** cloud protected by **IKEv1/IPsec**. The ISP provides WAN reachability between the routers. The private LANs and the IPsec configuration belong to the three sites.

## Lab objective

Configure and demonstrate a **point-to-multipoint Phase 2 hub-and-spoke DMVPN with IKEv1 and dynamic routing**.

The design calls for the following checks.

- WAN reachability between the hub and spokes through the ISP.
- A DMVPN tunnel using **multipoint GRE**.
- Spoke registration with the hub through **NHRP**.
- Protection with **IKEv1/IPsec**.
- Automatic network advertisement through **EIGRP**.
- Communication between the hub and spokes.
- Direct **spoke-to-spoke** communication, a key property of Phase 2 DMVPN.

## Topology

![DMVPN Hub and Spoke topology](images/01_topologia_general.png)

  <b>Figure 1.</b> DMVPN topology with 1 Hub, 2 Spokes, ISP router, IOSvL2 switches and VPCS.

### Devices used

| Device | Rol |
|---|---|
| **R1-HUB** | Central router of the DMVPN cloud |
| **R2-SPOKE1** | First remote router |
| **R3-SPOKE2** | Second remote router |
| **ISP** | Router simulating the public network |
| **SW-HUB** | IOSvL2 switch of the Hub's LAN |
| **SW-SPOKE1** | IOSvL2 switch on the Spoke 1 LAN |
| **SW-SPOKE2** | IOSvL2 switch on the Spoke 2 LAN |
| **PC-HUB** | VPCS of Hub LAN |
| **PC-SPOKE1** | VPCS of Spoke 1 LAN |
| **PC-SPOKE2** | VPCS of Spoke 2 LAN |

### Main Connections

| From | Interface | Toward | Interface |
|---|---:|---|---:|
| PC-HUB | e0 | SW-HUB | Gi0/1 |
| SW-HUB | Gi0/0 | R1-HUB | Gi0/1 |
| R1-HUB | Gi0/0 | ISP | Gi0/0 |
| ISP | Gi0/1 | R2-SPOKE1 | Gi0/0 |
| R2-SPOKE1 | Gi0/1 | SW-SPOKE1 | Gi0/0 |
| SW-SPOKE1 | Gi0/1 | PC-SPOKE1 | e0 |
| ISP | Gi0/2 | R3-SPOKE2 | Gi0/0 |
| R3-SPOKE2 | Gi0/1 | SW-SPOKE2 | Gi0/0 |
| SW-SPOKE2 | Gi0/1 | PC-SPOKE2 | e0 |

## Repository structure

| Folder | Lab material |
| --- | --- |
| [`configs/`](configs/) | Configurations for the hub, both branches, the ISP, three switches and three workstations. |
| [`images/`](images/) | Topology and lab evidence. The guide includes 8 images alongside the steps they illustrate. |
| `docs/` | Technical report linked at the top of the guide and a Spanish translation of the license. |

## IP addressing

### WAN Links

| Device | Interface | IP address | Connected To |
|---|---:|---:|---|
| ISP | Gi0/0 | 20.25.8.45/30 | R1-HUB |
| R1-HUB | Gi0/0 | 20.25.8.46/30 | ISP |
| ISP | Gi0/1 | 20.25.8.49/30 | R2-SPOKE1 |
| R2-SPOKE1 | Gi0/0 | 20.25.8.50/30 | ISP |
| ISP | Gi0/2 | 20.25.8.53/30 | R3-SPOKE2 |
| R3-SPOKE2 | Gi0/0 | 20.25.8.54/30 | ISP |

### LAN Networks

| Site | Gateway | PC | Network |
|---|---:|---:|---:|
| Hub | 192.168.45.1 | 192.168.45.10 | 192.168.45.0/24 |
| DMVPN Spoke 1 | 192.168.84.1 | 192.168.84.10 | 192.168.84.0/24 |
| Spoke 2 | 192.168.58.1 | 192.168.58.10 | 192.168.58.0/24 |

### DMVPN Tunnel Network

| Router | Interface | Tunnel IP |
|---|---:|---:|
| R1-HUB | Tunnel0 | 172.16.45.1/24 |
| R2-SPOKE1 | Tunnel0 | 172.16.45.2/24 |
| R3-SPOKE2 | Tunnel0 | 172.16.45.3/24 |

## VLANs

The IOSvL2 switches were used to represent each local network. Each site has its own VLAN.

| Switch | VLAN | Name | Uso |
|---|---:|---|---|
| SW-HUB | 45 | LAN_HUB | LAN behind R1-HUB |
| SW-SPOKE1 | 84 | LAN_SPOKE1 | LAN behind R2-SPOKE1 |
| SW-SPOKE2 | 58 | LAN_SPOKE2 | LAN behind R3-SPOKE2 |

## VPN Parameters

| Parameter | Value |
|---|---|
| Type of VPN | DMVPN |
| Design | Hub and Spoke |
| Phase | Phase 2 |
| Model | Point-to-multipoint |
| Hub Router | R1-HUB |
| Spoke Routers | R2-SPOKE1 and R3-SPOKE2 |
| Security Protocol | IKEv1/IPsec |
| Pre-shared key | `<LAB_KEY>` |
| IKEv1 Encryption | AES 256 |
| IKEv1 Hash | SHA |
| Diffie-Hellman | Group 5 |
| Transform-set | TS-DMVPN-IKEV1 |
| IPsec Profile | PROF-DMVPN-IKEV1 |
| IPsec Mode | Transport |
| Tunnel | GRE multipoint |
| NHRP Authentication | <NHRP_KEY> |
| NHRP Network-ID | 45 |
| Dynamic routing | EIGRP |
| EIGRP Process | 45 |

## Technical Explanation

### Hub and Spoke

The **Hub and Spoke** design has a central point, called the Hub, and several remote routers, called Spokes. In this case, **R1-HUB** functions as the center of the DMVPN cloud, while **R2-SPOKE1** and **R3-SPOKE2** register against it.

This design is common when a main office needs to connect with multiple branch offices.

### Point-to-multipoint

The VPN is point-to-multipoint because it uses a single logical interface `Tunnel0` with GRE multipoint. This avoids creating an individual tunnel for each router pair.

The main command is:

```cisco
tunnel mode gre multipoint
```

With this, the same tunnel interface can participate in communication with multiple peers.

### DMVPN Phase 2

In **DMVPN Phase 2**, the Spokes can communicate directly with each other. The Hub helps with registration and initial resolution, but traffic between R2 and R3 can travel directly.

These commands were configured on the Hub:

```cisco
no ip split-horizon eigrp 45
no ip next-hop-self eigrp 45
```

These commands allow that:

- R1 announces to a Spoke the routes learned from another Spoke.
- The next-hop remains as the real Spoke.
- R2 can reach R3's LAN via `172.16.45.3`.
- R3 can reach R2's LAN via `172.16.45.2`.

This behavior is what differentiates Phase 2 from a model where all traffic would have to pass through the Hub.

### IKEv1/IPsec

IKEv1 negotiates the initial security between the routers. IPsec protects the actual traffic that passes through the GRE tunnel.

Base configuration used:

```cisco
crypto isakmp policy 10
 encr aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 86400

crypto isakmp key <LAB_KEY> address 0.0.0.0 0.0.0.0

crypto ipsec transform-set TS-DMVPN-IKEV1 esp-aes 256 esp-sha-hmac
 mode transport

crypto ipsec profile PROF-DMVPN-IKEV1
 set transform-set TS-DMVPN-IKEV1
```

The IPsec profile is applied to the tunnel with:

```cisco
tunnel protection ipsec profile PROF-DMVPN-IKEV1
```

### NHRP

NHRP allows routers to associate a tunnel IP with a real WAN IP.

On the Hub:

```cisco
ip nhrp map multicast dynamic
ip nhrp network-id 45
```

On the Spokes:

```cisco
ip nhrp map 172.16.45.1 20.25.8.46
ip nhrp map multicast 20.25.8.46
ip nhrp nhs 172.16.45.1
```

This allows R2 and R3 to know that the Hub has tunnel IP `172.16.45.1` and WAN address `20.25.8.46`.

### EIGRP

EIGRP is used to dynamically announce LANs via the VPN.

```cisco
router eigrp 45
 no auto-summary
 network 172.16.45.0 0.0.0.255
 network 192.168.X.0 0.0.0.255
 passive-interface GigabitEthernet0/1
```

The network `172.16.45.0/24` allows forming adjacencies over the tunnel. The LAN network is announced so that other sites can reach it.

## Configuration files

All configurations are in the folder [`configs/`](configs/) and use extension `.cfg`.

| Device | File | Description |
|---|---|---|
| R1-HUB | [`configs/R1-HUB.cfg`](configs/R1-HUB.cfg) | Hub DMVPN with IKEv1, IPsec, dynamic NHRP, GRE multipoint and EIGRP |
| R2-SPOKE1 | [`configs/R2-SPOKE1.cfg`](configs/R2-SPOKE1.cfg) | Spoke 1 with NHRP towards the Hub, IKEv1, IPsec and EIGRP |
| R3-SPOKE2 | [`configs/R3-SPOKE2.cfg`](configs/R3-SPOKE2.cfg) | Spoke 2 with NHRP towards the Hub, IKEv1, IPsec and EIGRP |
| ISP | [`configs/ISP.cfg`](configs/ISP.cfg) | ISP Router with WAN links |
| SW-HUB | [`configs/SW-HUB.cfg`](configs/SW-HUB.cfg) | IOSvL2 Switch with VLAN 45 |
| SW-SPOKE1 | [`configs/SW-SPOKE1.cfg`](configs/SW-SPOKE1.cfg) | IOSvL2 Switch with VLAN 84 |
| SW-SPOKE2 | [`configs/SW-SPOKE2.cfg`](configs/SW-SPOKE2.cfg) | IOSvL2 Switch with VLAN 58 |
| PC-HUB | [`configs/PC-HUB.cfg`](configs/PC-HUB.cfg) | IP Configuration of PC-HUB |
| PC-SPOKE1 | [`configs/PC-SPOKE1.cfg`](configs/PC-SPOKE1.cfg) | IP Configuration of PC-SPOKE1 |
| PC-SPOKE2 | [`configs/PC-SPOKE2.cfg`](configs/PC-SPOKE2.cfg) | IP Configuration of PC-SPOKE2 |

## Connectivity tests

### Ping from PC-HUB to PC-SPOKE1

![Ping PC-HUB to PC-SPOKE1](images/02_ping_pc_hub_a_pc_spoke1.png)

The test shows connectivity from **PC-HUB** to **PC-SPOKE1** using the IP `192.168.84.10`. The first packets may fail while NHRP and IPsec finish negotiating, but then the traffic responds correctly.

### Active interfaces on R1-HUB

![show ip interface brief R1](images/03_r1_show_ip_interface_brief.png)

The command confirms that R1 has its WAN, LAN and `Tunnel0` interfaces active.

### NHRP Table on R1-HUB

![show ip nhrp R1](images/04_r1_show_ip_nhrp.png)

R1 shows the dynamically registered Spokes:

- `172.16.45.2` associated with `20.25.8.50`.
- `172.16.45.3` associated with `20.25.8.54`.

### IKEv1 Status on R3-SPOKE2

![show crypto isakmp sa R3](images/05_r3_show_crypto_isakmp_sa.png)

The status `QM_IDLE` indicates that IKEv1 negotiated correctly and that the security associations are active.

### IPsec Status on R2-SPOKE1

![show crypto ipsec sa part 1](images/06_r2_show_crypto_ipsec_sa_parte1.png)

The output shows encapsulated and decapsulated packets, confirming that IPsec protects traffic over `Tunnel0`.

### IPsec SAs Detail

![show crypto ipsec sa part 2](images/07_r2_show_crypto_ipsec_sa_parte2.png)

Incoming and outgoing IPsec SAs in active state, with transform-set ESP AES/SHA.

### Tunnel0 Configuration in R1-HUB

![show running-config interface Tunnel0](images/hub-tunnel-settings.png)

On R1-HUB, `Tunnel0` uses multipoint GRE and NHRP. The screenshot shows an MTU of 1400 and an MSS of 1360. Both `next-hop-self` and `split-horizon` are disabled for EIGRP 45. The last interface command applies the IPsec profile.

## Verification commands

### Interfaces

```cisco
show ip interface brief
```

### DMVPN

```cisco
show dmvpn
show dmvpn detail
```

### NHRP

```cisco
show ip nhrp
```

### IKEv1

```cisco
show crypto isakmp sa
```

Session state

```text
QM_IDLE
```

### IPsec

```cisco
show crypto ipsec sa
```

Verify that they increase:

```text
#pkts encaps
#pkts decaps
```

### EIGRP

```cisco
show ip eigrp neighbors
show ip route eigrp
```

### Phase 2 Check

On R2:

```cisco
show ip route 192.168.58.0
```

Must appear via:

```text
172.16.45.3
```

On R3:

```cisco
show ip route 192.168.84.0
```

Must appear via:

```text
172.16.45.2
```

### Final Pings

```bash
PC-HUB> ping 192.168.84.10
PC-HUB> ping 192.168.58.10
PC-SPOKE1> ping 192.168.58.10
PC-SPOKE2> ping 192.168.84.10
```

## Validation summary

| Test | Device and reading | What it establishes |
| --- | --- | --- |
| Reachability from headquarters | PC-HUB to PC-SPOKE1 | The branch responds to the central site. |
| Branch registration | `show ip nhrp` on R1-HUB | The hub knows both spokes. |
| Negotiation | `show crypto isakmp sa` on R3-SPOKE2 | The IKEv1 session shows `QM_IDLE`. |
| Protected traffic | Two views of `show crypto ipsec sa` on R2-SPOKE1 | The counters record traffic for the association. |
| Direct path between spokes | Remote LAN route and NHRP peer on R2 | Verification requires both readings at the branch. |

## Result

R1-HUB listed the spokes in NHRP, the IKEv1 session reached `QM_IDLE` and IPsec recorded traffic. A successful ping from the hub establishes branch reachability. To identify a direct spoke path, compare the next hop and the peer entries on a spoke.

### Distinguish hub reachability from a direct branch path

A reply from R1 verifies only that path. To check the link between branches, record the next hop for the R3 network and the NHRP peer on R2 before sending traffic. Read them again after the test and check for a peer corresponding to R3. If only the hub appears, document reachability through R1 until you have a branch-to-branch trace.

---

iClexi · [MIT License](LICENSE)
