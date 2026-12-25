# LAB-07 — Headquarters and Branch Static Routing

## Project Overview

This lab demonstrates the configuration of a network connecting a Headquarters (HQ) location and a Branch office through an ISP router.

The project focuses on static routing, WAN connectivity, DHCP configuration, and end-to-end communication between devices in two separate LAN networks.

The topology was initially developed in BuildTheNet and then recreated in Cisco Packet Tracer.

## Network Topology

The network consists of:

- 3 Cisco 2911 routers:
  - Router-1 — Headquarters
  - ISP-Router — WAN provider
  - Router-2 — Branch
- 2 Cisco 2960 switches
- 6 end devices (PCs):
  - 3 PCs in HQ
  - 3 PCs in Branch

### Network Diagram

![Network Topology](./SCREENSHOTS/01-network-topology.png)

## IP Addressing

### Router Interface Configuration

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| Router-1 | G0/0 | 192.168.10.1 | 255.255.255.0 |
| Router-1 | G0/1 | 10.0.0.1 | 255.255.255.252 |
| Router-1 | S0/3/0 | 203.0.113.2 | 255.255.255.252 |
| ISP-Router | S0/3/0 | 203.0.113.1 | 255.255.255.252 |
| ISP-Router | S0/3/1 | 203.0.113.5 | 255.255.255.252 |
| Router-2 | G0/0 | 192.168.20.1 | 255.255.255.0 |
| Router-2 | G0/1 | 10.0.0.2 | 255.255.255.252 |
| Router-2 | S0/3/0 | 203.0.113.6 | 255.255.255.252 |

### Network Subnets

| Network | Subnet | Purpose |
|---|---|---|
| HQ LAN | 192.168.10.0/24 | Headquarters local network |
| Branch LAN | 192.168.20.0/24 | Branch local network |
| Direct Router Link | 10.0.0.0/30 | Direct connection between HQ and Branch routers |
| HQ – ISP | 203.0.113.0/30 | WAN connection |
| ISP – Branch | 203.0.113.4/30 | WAN connection |

## DHCP Configuration

DHCP services are configured directly on Router-1 and Router-2.

Each router dynamically assigns IP addresses to devices within its local LAN.

### Router-1 — HQ-LAN

```cisco
ip dhcp excluded-address 192.168.10.1 192.168.10.9

ip dhcp pool HQ-LAN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
```

### Router-2 — BRANCH-LAN

```cisco
ip dhcp excluded-address 192.168.20.1 192.168.20.9

ip dhcp pool BRANCH-LAN
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
```

All six PCs are configured to obtain their IPv4 settings automatically using DHCP.

## Static Routing Configuration

Static routes provide connectivity between the Headquarters and Branch networks through the ISP router.

### Router-1

```cisco
ip route 192.168.20.0 255.255.255.0 203.0.113.1
```

### ISP-Router

```cisco
ip route 192.168.10.0 255.255.255.0 203.0.113.2
ip route 192.168.20.0 255.255.255.0 203.0.113.6
```

### Router-2

```cisco
ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 0.0.0.0 0.0.0.0 10.0.0.1
```

The Branch router uses a direct route to the HQ LAN through Router-1 and a default route pointing to Router-1.

## Connectivity Verification

Connectivity was verified using ICMP ping tests.

### Router-to-Router Connectivity

The following tests were successful:

- Router-1 → Router-2 LAN interface (`192.168.20.1`)
- Router-2 → Router-1 LAN interface (`192.168.10.1`)
- Router-1 → Router-2 direct link (`10.0.0.2`)
- Router-2 → Router-1 direct link (`10.0.0.1`)

### End-to-End Connectivity

Communication between end devices in both LAN networks was successfully verified.

- PC0 (HQ) → PC3 (Branch): `ping 192.168.20.10`
- PC3 (Branch) → PC0 (HQ): `ping 192.168.10.10`

Both directions were tested successfully.

## Screenshots

All configuration and verification screenshots are available in the [SCREENSHOTS](./SCREENSHOTS/) directory.

The screenshots document:

- Network topology
- Router interface configurations
- IP interface status
- Static routing configuration
- Routing tables
- DHCP pools
- End-to-end connectivity tests

## Key Learning Outcomes

Through this lab, I practiced:

- Configuring Cisco router interfaces.
- Establishing WAN connections using serial interfaces.
- Configuring static routes between multiple networks.
- Understanding next-hop addresses.
- Configuring default routes.
- Implementing DHCP services on Cisco routers.
- Verifying network connectivity using ICMP.
- Troubleshooting end-to-end communication.
- Recreating and documenting network topologies in Cisco Packet Tracer.

## Tools Used

- Cisco Packet Tracer
- BuildTheNet
- Cisco IOS CLI
- Git and GitHub

## Project Files

- `LAB-07-HEADQUARTERS-BRANCH-STATIC-ROUTING.pkt` — Cisco Packet Tracer project.
- `SCREENSHOTS/` — configuration and connectivity verification screenshots.

---

**Lab Status: Completed**
