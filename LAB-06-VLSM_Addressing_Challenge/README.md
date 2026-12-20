# LAB 06 – VLSM Addressing Challenge

## 1. Project Overview

The objective of this laboratory was to design and configure a multi-subnet IPv4 network using Variable Length Subnet Masking (VLSM).

The project focuses on efficient IP address allocation, subnetting, router configuration, static routing, and end-to-end communication between multiple LAN networks.

The laboratory was initially implemented in BuildTheNet and subsequently recreated in Cisco Packet Tracer.

### Learning Objectives

- Understand and implement Variable Length Subnet Masking (VLSM).
- Calculate subnet addresses and subnet masks.
- Efficiently allocate IPv4 address space.
- Configure router interfaces with static IPv4 addresses.
- Implement static routing between multiple networks.
- Configure end devices with appropriate IP addressing.
- Verify connectivity using ICMP ping.
- Analyze routing tables using Cisco IOS commands.

## 2. Network Topology

The network consists of:

- 2 × Cisco 2911 Routers
- 3 × Cisco 2960 Switches
- 3 × PC-PT End Devices

Each switch connects to one PC, creating three independent LAN networks.

R1 connects the first LAN to R2 through a dedicated point-to-point connection. R2 provides connectivity to the second and third LAN networks.

### Network Architecture

- R1 – LAN1
- R2 – LAN2
- R2 – LAN3
- R1 ↔ R2 – Point-to-point connection

![Network Topology](SCREENSHOTS/1.TOPOLOGY.png)

## 3. VLSM Addressing Plan

The original IPv4 address space was 172.16.40.0/24.

It was divided into four subnets according to the requirements of the network.

| Network | Network Address | Subnet Mask | Prefix |
|---|---|---|---|
| LAN1 | 172.16.40.0 | 255.255.255.128 | /25 |
| LAN2 | 172.16.40.128 | 255.255.255.192 | /26 |
| LAN3 | 172.16.40.192 | 255.255.255.224 | /27 |
| Router Link | 172.16.40.224 | 255.255.255.252 | /30 |

### Router Interface Addressing

| Router | Interface | IPv4 Address |
|---|---|---|
| R1 | G0/0 | 172.16.40.225/30 |
| R1 | G0/1 | 172.16.40.1/25 |
| R2 | G0/0 | 172.16.40.226/30 |
| R2 | G0/1 | 172.16.40.129/26 |
| R2 | G0/2 | 172.16.40.193/27 |

## 4. Router Configuration

### 4.1 R1 – Router Configuration

R1 was configured with two active Gigabit Ethernet interfaces.

The router provides connectivity to LAN1 and establishes a point-to-point connection with R2.

Static routes were configured to reach LAN2 and LAN3 through R2.

```cisco
enable
configure terminal
hostname R1

interface gigabitEthernet 0/0
ip address 172.16.40.225 255.255.255.252
no shutdown
exit

interface gigabitEthernet 0/1
ip address 172.16.40.1 255.255.255.128
no shutdown
exit

ip route 172.16.40.128 255.255.255.192 172.16.40.226
ip route 172.16.40.192 255.255.255.224 172.16.40.226

end
```

![R1 Configuration](SCREENSHOTS/02-R1-CONFIGURATION.png)

### 4.2 R2 – Router Configuration

R2 was configured with three active Gigabit Ethernet interfaces.

The router provides connectivity to LAN2 and LAN3 and maintains the point-to-point connection with R1.

A static route was configured to reach LAN1 through R1.

```cisco
enable
configure terminal
hostname R2

interface gigabitEthernet 0/0
ip address 172.16.40.226 255.255.255.252
no shutdown
exit

interface gigabitEthernet 0/1
ip address 172.16.40.129 255.255.255.192
no shutdown
exit

interface gigabitEthernet 0/2
ip address 172.16.40.193 255.255.255.224
no shutdown
exit

ip route 172.16.40.0 255.255.255.128 172.16.40.225

end
```

![R2 Configuration](SCREENSHOTS/03-R2-CONFIGURATION.png)

### 4.3 Interface Verification

The following command was used to verify interface status and assigned IP addresses:

```cisco
show ip interface brief
```

The interfaces were verified to ensure that the required interfaces were operational.

![R2 Interface Verification](SCREENSHOTS/03.1-R2-CONFIGURATION.png)

## 5. End Device Configuration

Three PCs were configured with static IPv4 addresses.

Each PC was connected to its dedicated access switch and assigned an address from the corresponding VLSM subnet.

### IPv4 Addressing Table

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 172.16.40.2 | 255.255.255.128 | 172.16.40.1 |
| PC2 | 172.16.40.130 | 255.255.255.192 | 172.16.40.129 |
| PC3 | 172.16.40.194 | 255.255.255.224 | 172.16.40.193 |

### 5.1 PC1 Configuration

![PC1 IP Configuration](SCREENSHOTS/06-PC1-IP-CONFIG.png)

### 5.2 PC2 Configuration

![PC2 IP Configuration](SCREENSHOTS/07-PC2-IP-CONFIG.png)

### 5.3 PC3 Configuration

![PC3 IP Configuration](SCREENSHOTS/08-PC3-IP-CONFIG.png)

## 6. Routing Verification

The routing tables were inspected using the following Cisco IOS command:

```cisco
show ip route
```

Both routers contain directly connected networks and static routes to remote LAN networks.

### 6.1 R1 Routing Table

R1 contains connected routes to LAN1 and the point-to-point network, together with static routes to LAN2 and LAN3.

![R1 Routing Table](SCREENSHOTS/04-R1-ROUTING-TABLE.png)

### 6.2 R2 Routing Table

R2 contains connected routes to LAN2, LAN3 and the point-to-point network, together with a static route to LAN1.

![R2 Routing Table](SCREENSHOTS/05-R2-ROUTING-TABLE.png)

## 7. Connectivity Testing

Network connectivity was verified using ICMP echo requests with the `ping` command.

Tests were performed between all three end devices to verify communication across different subnets.

### 7.1 PC1 Connectivity Tests

- PC1 → PC2 (172.16.40.130)
- PC1 → PC3 (172.16.40.194)

![PC1 Ping Tests](SCREENSHOTS/09-PC1-PING-TESTS.png)

### 7.2 PC2 Connectivity Tests

- PC2 → PC1 (172.16.40.2)
- PC2 → PC3 (172.16.40.194)

![PC2 Ping Tests](SCREENSHOTS/10-PC2-PING-TESTS.png)

### 7.3 PC3 Connectivity Tests

- PC3 → PC1 (172.16.40.2)
- PC3 → PC2 (172.16.40.130)

![PC3 Ping Tests](SCREENSHOTS/11-PC3-PING-TESTS.png)

All final connectivity tests completed successfully with 0% packet loss.

## 8. Results

The laboratory was completed successfully.

The following objectives were achieved:

- Designed a network using VLSM.
- Divided the original IPv4 address space into four subnets.
- Configured two routers with appropriate IPv4 addresses.
- Established a point-to-point connection between routers.
- Implemented static routing between three LAN networks.
- Configured three end devices with static IPv4 addressing.
- Verified router interfaces and routing tables.
- Successfully tested communication between all three LAN networks.

## 9. Skills Practiced

- IPv4 Addressing
- VLSM Subnetting
- CIDR Notation
- Cisco IOS Configuration
- Static Routing
- Router Interface Configuration
- Network Topology Design
- Network Troubleshooting
- ICMP Connectivity Testing
- Routing Table Analysis
- Cisco Packet Tracer

## 10. Tools Used

- Cisco Packet Tracer
- BuildTheNet – PacketSim Pro
- Cisco IOS CLI
- IPv4 Subnet Calculator
