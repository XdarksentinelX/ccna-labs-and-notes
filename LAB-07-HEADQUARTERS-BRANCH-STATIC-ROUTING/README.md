# LAB-07 — Headquarters and Branch Static Routing

## 1. Project Overview

This lab demonstrates the configuration of a network connecting a Headquarters (HQ) location and a Branch office through an ISP router.

The project focuses on:

- Router interface configuration.
- WAN connectivity using serial interfaces.
- Static routing.
- Default route configuration.
- DHCP services on Cisco routers.
- End-to-end connectivity verification.

The topology was initially developed in BuildTheNet and subsequently recreated in Cisco Packet Tracer.

## 2. Network Topology

The network consists of:

- 3 × Cisco 2911 routers:
  - Router-1 — Headquarters
  - ISP-Router — WAN provider
  - Router-2 — Branch
- 2 × Cisco 2960 switches.
- 6 × PCs (3 per location).

### Network Diagram

![Network Topology](./SCREENSHOTS/01-network-topology.png)

## 3. IP Addressing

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
| HQ LAN | 192.168.10.0/24 | Headquarters LAN |
| Branch LAN | 192.168.20.0/24 | Branch LAN |
| Direct Router Link | 10.0.0.0/30 | Direct HQ–Branch router connection |
| HQ–ISP WAN | 203.0.113.0/30 | WAN connection |
| ISP–Branch WAN | 203.0.113.4/30 | WAN connection |

## 4. Router Interface Configuration

### Router-1 — Headquarters

Router-1 provides connectivity between the HQ LAN, ISP WAN and the direct link to Router-2.

![Router-1 Interface Configuration](./SCREENSHOTS/02-router1-interface-config.png)

![Router-1 Interface Status](./SCREENSHOTS/02-router1-show_ip_interface_brief.png)

### ISP-Router — WAN Provider

The ISP router connects the Headquarters and Branch WAN links.

![ISP Router Interface Configuration](./SCREENSHOTS/03-router-isp-WAN-interface-config.png)

![ISP Router Interface Status](./SCREENSHOTS/03-router-isp-WAN-show_ip_interface_brief.png)

### Router-2 — Branch

Router-2 provides connectivity between the Branch LAN and the WAN network.

![Router-2 Interface Configuration](./SCREENSHOTS/04-router2-interface-config.png)

![Router-2 Interface Status](./SCREENSHOTS/04-router2-show_ip_interface_brief.png)

## 5. Static Routing Configuration

Static routes were configured to provide communication between the HQ and Branch LAN networks.

### Router-2 — Route to Headquarters

```cisco
ip route 192.168.10.0 255.255.255.0 10.0.0.1
```

![Router-2 Static Route to HQ](./SCREENSHOTS/05-router2-static_route_to_hq.png)

### Router-2 — Routing Table

![Router-2 Routing Table](./SCREENSHOTS/06-router2-show_ip_route.png)

### Router-2 — Default Route

```cisco
ip route 0.0.0.0 0.0.0.0 10.0.0.1
```

![Router-2 Default Route](./SCREENSHOTS/07-router2-default_route_to_hq.png)

### Router-2 — Final Routing Table

![Router-2 Final Routing Table](./SCREENSHOTS/08-router2-final_routing_table.png)

### Router-1 — Route to Branch

```cisco
ip route 192.168.20.0 255.255.255.0 203.0.113.1
```

![Router-1 Static Route to Branch](./SCREENSHOTS/09-router1-static_route_to_branch.png)

### Router-1 — Routing Table

![Router-1 Routing Table](./SCREENSHOTS/10-router1-show_ip_route.png)

### ISP-Router — Interface and Initial Routing Configuration

The ISP router contains routes to both local networks.

```cisco
ip route 192.168.10.0 255.255.255.0 203.0.113.2
ip route 192.168.20.0 255.255.255.0 203.0.113.6
```

![ISP Router Initial Configuration](./SCREENSHOTS/11-isp-router-interface_and_initial_routing.png)

### ISP-Router — Final Routing Table

![ISP Router Final Routing Table](./SCREENSHOTS/12-isp-router-final_routing_table.png)

## 6. DHCP Configuration

DHCP services are configured directly on Router-1 and Router-2.

Each router dynamically assigns IPv4 addresses to devices within its local LAN.

### Router-1 — HQ-LAN

```cisco
ip dhcp excluded-address 192.168.10.1 192.168.10.9

ip dhcp pool HQ-LAN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
```

![Router-1 DHCP Pool](./SCREENSHOTS/13-router1-dhcp_pool_hq.png)

### Router-2 — BRANCH-LAN

```cisco
ip dhcp excluded-address 192.168.20.1 192.168.20.9

ip dhcp pool BRANCH-LAN
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
```

![Router-2 DHCP Pool](./SCREENSHOTS/14-router2-dhcp_pool_branch.png)

All six PCs are configured to obtain their IPv4 settings automatically using DHCP.

## 7. Connectivity Verification

Connectivity was verified using ICMP ping tests between routers and end devices.

### End-to-End Test: Headquarters to Branch

Source: PC0 — Headquarters  
Destination: PC3 — Branch  
Destination IP: `192.168.20.10`

```cmd
ping 192.168.20.10
```

![PC0 to PC3 Connectivity Test](./SCREENSHOTS/15-pc0-ping-pc3-branch.png)

### End-to-End Test: Branch to Headquarters

Source: PC3 — Branch  
Destination: PC0 — Headquarters  
Destination IP: `192.168.10.10`

```cmd
ping 192.168.10.10
```

![PC3 to PC0 Connectivity Test](./SCREENSHOTS/16-pc3-ping-pc0-hq.png)

Both end-to-end connectivity tests were successful.

## 8. Key Learning Outcomes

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

## 9. Tools Used

- Cisco Packet Tracer
- BuildTheNet
- Cisco IOS CLI
- Git and GitHub

## 10. Project Files

- `LAB-07-HEADQUARTERS-BRANCH-STATIC-ROUTING.pkt` — Cisco Packet Tracer project.
- `SCREENSHOTS/` — configuration and connectivity verification screenshots.

---

**Lab Status: Completed**
