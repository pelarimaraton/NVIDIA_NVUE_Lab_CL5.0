# NVIDIA NVUE Lab CL5.0 Simulation Guide

## Overview

**Lab Name:** NVUE Lab  
**Platform:** NVIDIA Air, Cumulus VX, Ubuntu  
**Purpose:** Instructor-led lab designed as an introduction to NVUE.

***

## Exercise 1 — VLANs and Interfaces

### Objectives

- Enable all required interfaces.
- Create a bridge on all leaf switches and add VLAN 100.
- Configure `swp1` on `leaf03` as an access port in VLAN 100.
- Configure loopback IP addresses on all leaf switches.
- Create interface `vlan100` (SVI) on all leaf switches and assign IP addresses.
- Verify interface, bridge, and IP configuration.

### IP Plan

| Device | Loopback IP | VLAN100 SVI IP |
|--------|-------------|----------------|
| leaf01 | `10.10.10.1/32` | `192.168.100.1/24` |
| leaf02 | `10.10.10.2/32` | `192.168.100.2/24` |
| leaf03 | `10.10.10.3/32` | `192.168.100.3/24` |

> Note: `leaf01` and `leaf02` access/trunk handling will be completed in later exercises.

### Configuration

#### leaf01

```bash
nv set system hostname leaf01
nv set interface swp1,48-50 link state up
nv set bridge domain br_default
nv set bridge domain br_default vlan 100
nv set interface lo ip address 10.10.10.1/32
nv set interface vlan100 ip address 192.168.100.1/24
nv set interface vlan100 vlan 100
nv config apply
```

#### leaf02

```bash
nv set system hostname leaf02
nv set interface swp1,48-50 link state up
nv set bridge domain br_default
nv set bridge domain br_default vlan 100
nv set interface lo ip address 10.10.10.2/32
nv set interface vlan100 ip address 192.168.100.2/24
nv set interface vlan100 vlan 100
nv config apply
```

#### leaf03

```bash
nv set system hostname leaf03
nv set interface swp1,48 link state up
nv set bridge domain br_default
nv set bridge domain br_default vlan 100
nv set interface swp1 bridge domain br_default access 100
nv set interface lo ip address 10.10.10.3/32
nv set interface vlan100 ip address 192.168.100.3/24
nv set interface vlan100 vlan 100
nv config apply
```

***

## Exercise 2 — MLAG and VRR

### Objectives

- Configure `leaf01` and `leaf02` as MLAG peers.
- Create `peerlink` bond with `swp49-50` as members.
- Create MLAG port `bond1` and assign `swp1` as its member.
- Configure the MLAG port in VLAN 100.
- Configure VRR on `vlan100` with virtual IP `192.168.100.254/24`.
- Verify MLAG status and VRR operation.

### Configuration

#### leaf01

```bash
nv set interface peerlink bond member swp49-50
nv set interface peerlink bridge domain br_default
nv set mlag peer-ip linklocal
nv set mlag init-delay 10
nv set mlag mac-address 44:38:39:BE:EF:BB
nv set mlag backup 10.10.10.2
nv set mlag priority 1000
nv set interface bond1 bond member swp1
nv set interface bond1 bridge domain br_default access 100
nv set interface bond1 bond mlag id 1
nv set interface bond1 bond lacp-bypass on
nv set interface bond1 link mtu 9216
nv set interface vlan100 ip vrr address 192.168.100.254/24
nv set interface vlan100 ip vrr mac-address 00:00:00:00:01:00
nv set interface vlan100 ip vrr state up
nv config apply
```

#### leaf02

```bash
nv set interface peerlink bond member swp49-50
nv set interface peerlink bridge domain br_default
nv set mlag peer-ip linklocal
nv set mlag init-delay 10
nv set mlag mac-address 44:38:39:BE:EF:BB
nv set mlag backup 10.10.10.1
nv set interface bond1 bond member swp1
nv set interface bond1 bridge domain br_default access 100
nv set interface bond1 bond mlag id 1
nv set interface bond1 bond lacp-bypass on
nv set interface bond1 link mtu 9216
nv set interface vlan100 ip vrr address 192.168.100.254/24
nv set interface vlan100 ip vrr mac-address 00:00:00:00:01:00
nv set interface vlan100 ip vrr state up
nv config apply
```

***

## Exercise 3 — BGP Underlay

### Objectives

- Configure BGP underlay fabric connectivity.
- Use AutoBGP.
- Use BGP unnumbered.
- Use the switch loopback as the BGP router ID.
- Redistribute directly connected networks into IPv4 unicast.
- Verify BGP peering and IPv4 route advertisements.

> Note: `spine01` is already preconfigured.

### Configuration

#### leaf01

```bash
nv set router bgp autonomous-system leaf
nv set router bgp router-id 10.10.10.1
nv set vrf default router bgp neighbor swp48 remote-as external
nv set vrf default router bgp address-family ipv4-unicast redistribute connected enable on
nv config apply
```

#### leaf02

```bash
nv set router bgp autonomous-system leaf
nv set router bgp router-id 10.10.10.2
nv set vrf default router bgp neighbor swp48 remote-as external
nv set vrf default router bgp address-family ipv4-unicast redistribute connected enable on
nv config apply
```

#### leaf03

```bash
nv set router bgp autonomous-system leaf
nv set router bgp router-id 10.10.10.3
nv set vrf default router bgp neighbor swp48 remote-as external
nv set vrf default router bgp address-family ipv4-unicast redistribute connected enable on
nv config apply
```

***

## Exercise 4 — L2 Stretch with EVPN/VXLAN

### Objectives

- Set the NVE source IP address.
- Map VLAN 100 to VNI `1000100` on all leaf switches.
- Enable EVPN on all switches.
- Configure BGP EVPN address family and enable EVPN peers.
- Verify BGP-EVPN neighborship and route exchange.
- Test server-to-server connectivity with ping.
- Verify remote MAC learning.

### Configuration

#### leaf01

```bash
nv set bridge domain br_default vlan 100 vni 1000100
nv set nve vxlan source address 10.10.10.1
nv set nve vxlan mlag shared-address 10.10.10.12
nv set evpn enable on
nv set vrf default router bgp address-family ipv4-unicast route-export to-evpn
nv set vrf default router bgp address-family l2vpn-evpn enable on
nv set vrf default router bgp neighbor swp48 address-family l2vpn-evpn enable on
nv config apply
```

#### leaf02

```bash
nv set bridge domain br_default vlan 100 vni 1000100
nv set nve vxlan source address 10.10.10.2
nv set nve vxlan mlag shared-address 10.10.10.12
nv set evpn enable on
nv set vrf default router bgp address-family ipv4-unicast route-export to-evpn
nv set vrf default router bgp address-family l2vpn-evpn enable on
nv set vrf default router bgp neighbor swp48 address-family l2vpn-evpn enable on
nv config apply
```

#### leaf03

```bash
nv set bridge domain br_default vlan 100 vni 1000100
nv set nve vxlan source address 10.10.10.3
nv set evpn enable on
nv set vrf default router bgp address-family ipv4-unicast route-export to-evpn
nv set vrf default router bgp address-family l2vpn-evpn enable on
nv set vrf default router bgp neighbor swp48 address-family l2vpn-evpn enable on
nv config apply
```

***

## Verification Checklist

- Confirm all required interfaces are up.
- Confirm `br_default` exists on all leaf switches.
- Confirm VLAN 100 is present in the bridge domain.
- Confirm `vlan100` SVI and loopback IPs are configured correctly.
- Confirm MLAG peer relationship is established between `leaf01` and `leaf02`.
- Confirm VRR is active on `vlan100`.
- Confirm BGP IPv4 sessions are established toward `spine01`.
- Confirm EVPN sessions are up and routes are exchanged.
- Confirm end-to-end ping between Ubuntu servers.
- Confirm remote MAC addresses are learned across VXLAN.

***

## Lab Summary

This lab introduces core NVUE workflows for configuring modern data center networking features on Cumulus VX, including VLANs, SVIs, MLAG, VRR, BGP underlay, and EVPN/VXLAN overlay using a structured Leaf-Spine topology.
