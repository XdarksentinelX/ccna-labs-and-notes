# LAB 04 – Router-on-a-Stick Office Network

## 1. Project Overview

The objective of this laboratory was to design and configure a Router-on-a-Stick network using Cisco Packet Tracer.

The project focuses on implementing inter-VLAN routing using a single physical router interface with multiple logical subinterfaces.

Two separate VLANs were created to represent different departments within an office network. A Cisco switch handles VLAN segmentation, while the router enables communication between the two networks.

The laboratory was completed using Cisco IOS command-line configuration.

### Learning Objectives

- Understand VLAN segmentation in enterprise networks.
- Configure VLANs on a Cisco switch.
- Configure access ports and trunk ports.
- Understand IEEE 802.1Q VLAN tagging.
- Implement Router-on-a-Stick architecture.
- Configure router subinterfaces.
- Configure IPv4 addressing and default gateways.
- Verify inter-VLAN connectivity using ICMP (ping).

## 2. Network Topology

The network consists of:

- 1x Cisco Router (2911)
- 1x Cisco Switch (2960-24TT)
- 2x End Devices (PCs)

The router is connected to the switch through a single trunk link.

Each PC belongs to a separate VLAN.

![Network Topology](SCREENSHOTS/TOPOLOGY.png)

## 3. VLAN Configuration

Two VLANs were created to separate office departments.

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | ADMIN | Administration Department |
| 20 | IT | IT Department |

### Switch Port Assignment

| Interface | Mode | VLAN |
|---|---|---|
| Fa0/1 | Trunk | 10, 20 |
| Fa0/3 | Access | 10 |
| Fa0/2 | Access | 20 |

The trunk port allows tagged traffic from both VLANs to reach the router.

## 4. IP Addressing Scheme

Each VLAN uses a separate IPv4 subnet.

| Device | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC0 | 10 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 20 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |

**DNS Server:** 8.8.8.8

### Network Subnets

- VLAN 10: 192.168.10.0/24
- VLAN 20: 192.168.20.0/24

## 5. Switch Configuration

### Creating VLANs

```bash
enable
configure terminal

vlan 10
name ADMIN
exit

vlan 20
name IT
exit
```

### Configuring the Trunk Port

```bash
interface fastEthernet 0/1
switchport mode trunk
exit
```

### Configuring Access Ports

VLAN 10 – Administration:

```bash
interface fastEthernet 0/3
switchport mode access
switchport access vlan 10
exit
```

VLAN 20 – IT:

```bash
interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
exit
```

## 6. Router Configuration – Router-on-a-Stick

The router uses one physical GigabitEthernet interface divided into two logical subinterfaces.

Each subinterface handles traffic belonging to a specific VLAN.

### Enabling the Physical Interface

```bash
enable
configure terminal

interface gigabitEthernet 0/0
no shutdown
exit
```

### Configuring VLAN 10 Subinterface

```bash
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
```

### Configuring VLAN 20 Subinterface

```bash
interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit
```

The `encapsulation dot1Q` command associates each subinterface with its corresponding VLAN ID.

The router uses these subinterfaces as default gateways for the two networks.

## 7. Configuration Verification

After completing the configuration, several verification commands were used.

### Verifying Router Interfaces

```bash
show ip interface brief
```

Both subinterfaces were operational:

- GigabitEthernet0/0.10 – 192.168.10.1
- GigabitEthernet0/0.20 – 192.168.20.1

![Router Configuration Verification](SCREENSHOTS/ROUTER_CONFIGURATION_VERIFICATION.png)

### Verifying VLAN Configuration

```bash
show vlan brief
```

The output confirmed that both VLANs were created and that the access ports were assigned correctly.

![Switch Configuration Verification](SCREENSHOTS/SWITCH_CONFIGURATION_VERIFICATION.png)

### Verifying Trunk Configuration

```bash
show interfaces trunk
```

The output confirmed that Fa0/1 was operating in trunk mode and that VLANs 10 and 20 were allowed and active.

## 8. End Device Configuration

Both PCs were configured with static IPv4 addresses.

### PC0 – VLAN 10

![PC0 Configuration](SCREENSHOTS/SETUP_PC0.png)

### PC1 – VLAN 20

![PC1 Configuration](SCREENSHOTS/SETUP_PC1.png)

## 9. Connectivity Testing

ICMP tests were performed to verify communication between the devices and their respective gateways.

### Test 1 – VLAN 10 Default Gateway

From PC0:

```bash
ping 192.168.10.1
```

Expected result: Successful communication with the VLAN 10 gateway.

### Test 2 – VLAN 20 Default Gateway

From PC1:

```bash
ping 192.168.20.1
```

Expected result: Successful communication with the VLAN 20 gateway.

### Test 3 – Inter-VLAN Communication

From PC0:

```bash
ping 192.168.20.10
```

From PC1:

```bash
ping 192.168.10.10
```

Both tests verify communication between devices located in different VLANs.

![Ping Test](SCREENSHOTS/PING_TEST.png)

## 10. Results

The laboratory demonstrated successful implementation of Router-on-a-Stick architecture.

The following objectives were achieved:

- Created and configured VLAN 10 and VLAN 20.
- Assigned access ports to the appropriate VLANs.
- Configured an 802.1Q trunk between the switch and router.
- Created router subinterfaces for both VLANs.
- Configured IPv4 addresses and default gateways.
- Verified VLAN and trunk configurations.
- Established inter-VLAN communication between end devices.

## 11. Conclusion

This laboratory demonstrated how Router-on-a-Stick enables communication between multiple VLANs using a single physical router interface.

VLAN segmentation provides logical separation between departments, while inter-VLAN routing allows controlled communication between different network segments.

This architecture is commonly used in small and medium-sized networks where network segmentation and centralized routing are required.

The laboratory provided practical experience with VLAN configuration, trunking, IEEE 802.1Q encapsulation, router subinterfaces, and network troubleshooting.
