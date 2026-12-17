# LAB 05 – Routing-Capable Switch Network

## 1. Project Overview

The objective of this laboratory was to design and configure a Routing-Capable Switch Network using Cisco Packet Tracer.

The project focuses on implementing Layer 3 switching, creating multiple VLANs, configuring Switched Virtual Interfaces (SVIs), and enabling Inter-VLAN Routing on a multilayer switch.

The network consists of one Cisco Catalyst 3650 multilayer switch, two Cisco Catalyst 2960 access switches, and six end devices.

All configurations were performed using the Cisco IOS command-line interface.

### Learning Objectives

- Understand Layer 3 switching.
- Configure and manage multiple VLANs.
- Create and configure Switched Virtual Interfaces (SVIs).
- Enable Inter-VLAN Routing using `ip routing`.
- Configure IEEE 802.1Q trunk links.
- Assign access ports to specific VLANs.
- Verify network connectivity using ICMP.

## 2. Network Topology

The network uses a hierarchical design with a central multilayer switch connected to two access switches.

**Network Devices:**
- 1x Cisco Catalyst 3650-24PS (CORE-SW)
- 2x Cisco Catalyst 2960 (Access Switches)
- 6x PC-PT End Devices

### Topology Diagram

![Network Topology](SCREENSHOTS/TOPOLOGY.png)

### Network Architecture

- CORE-SW performs Layer 3 switching and Inter-VLAN Routing.
- Switch0 and Switch1 operate as Layer 2 access switches.
- Trunk links carry traffic between the core and access switches.
- End devices are assigned to separate VLANs based on their departments.

## 3. VLAN Configuration

Four VLANs were created across the network.

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | MANAGEMENT | Management |
| 20 | IT | IT Department |
| 30 | FINANCE | Finance Department |
| 99 | NATIVE-MGMT | Native VLAN |

VLANs 10, 20, and 30 separate departmental traffic, while VLAN 99 is configured as the native VLAN on trunk links.

### CORE-SW VLAN Configuration

![CORE-SW VLAN Configuration](SCREENSHOTS/01-core-switch-vlan-and-routing-configuration.png)

## 4. Layer 3 Switching and Inter-VLAN Routing

The Cisco Catalyst 3650 was configured as a multilayer switch.

IP routing was enabled using:

```bash
ip routing
```

This allows the multilayer switch to route traffic between different VLANs without requiring an external router.

### SVI Configuration

A Switched Virtual Interface was configured for each departmental VLAN.

| Interface | IP Address | Subnet Mask |
|---|---|---|
| VLAN 10 | 192.168.10.1 | 255.255.255.0 |
| VLAN 20 | 192.168.20.1 | 255.255.255.0 |
| VLAN 30 | 192.168.30.1 | 255.255.255.0 |

Each SVI serves as the default gateway for devices within its respective VLAN.

### SVI Configuration Screenshot

![SVI Configuration](SCREENSHOTS/02-core-switch-svi-configuration.png)

## 5. Trunk Configuration

Trunk links were configured between the multilayer switch and both access switches.

IEEE 802.1Q encapsulation is used to carry traffic from multiple VLANs over a single physical connection.

### Trunk Configuration

The following settings were applied:

- Trunk mode enabled.
- Native VLAN set to 99.
- Allowed VLANs: 10, 20, 30, 99.

### Access Switch Trunk Configuration

**Switch0:**

![Switch0 Trunk Configuration](SCREENSHOTS/03.1-switch0-trunk-configuration.png)

**Switch1:**

![Switch1 Trunk Configuration](SCREENSHOTS/03-switch1-trunk-configuration.png)

### CORE-SW Trunk Verification

The trunk configuration was verified using:

```bash
show interfaces trunk
```

![CORE-SW Trunk Verification](SCREENSHOTS/04-core-switch-trunk-verification.png)

## 6. Access Port Configuration

Access ports were assigned to their respective VLANs on both access switches.

The same port allocation was used on Switch0 and Switch1.

| Interface | Mode | Assigned VLAN |
|---|---|---|
| Fa0/2 | Access | VLAN 10 |
| Fa0/3 | Access | VLAN 20 |
| Fa0/4 | Access | VLAN 30 |

PortFast was enabled on end-device interfaces to allow connected hosts to transition to the forwarding state more quickly.

### Switch0 – Access Port Configuration

![Switch0 Access Ports](SCREENSHOTS/05-switch0-access-port-configuration.png)

### Switch1 – Access Port Configuration

![Switch1 Access Ports](SCREENSHOTS/06-switch1-access-port-configuration.png)

## 7. IP Addressing Scheme

Each end device was assigned a static IPv4 address according to its VLAN.

| Device | VLAN | IP Address | Default Gateway |
|---|---|---|---|
| PC0 | 10 | 192.168.10.10 | 192.168.10.1 |
| PC1 | 20 | 192.168.20.10 | 192.168.20.1 |
| PC2 | 30 | 192.168.30.10 | 192.168.30.1 |
| PC3 | 10 | 192.168.10.11 | 192.168.10.1 |
| PC4 | 20 | 192.168.20.11 | 192.168.20.1 |
| PC5 | 30 | 192.168.30.11 | 192.168.30.1 |

**Subnet Mask:** 255.255.255.0

## 8. Connectivity Testing

Network connectivity was verified using ICMP Echo Requests with the `ping` command in Cisco Packet Tracer.

Three connectivity tests were performed to verify communication within the same VLAN and between different VLANs.

### Test 1 – Same VLAN Communication

**Source:** PC0 – VLAN 10  
**Destination:** PC3 – VLAN 10

```bash
ping 192.168.10.11
```

**Result:** 4 packets sent, 4 received, 0% packet loss.

![Same VLAN Ping Test](SCREENSHOTS/07-icmp-test-same-vlan.png)

### Test 2 – Inter-VLAN Routing (VLAN 10 to VLAN 20)

**Source:** PC0 – VLAN 10  
**Destination:** PC1 – VLAN 20

```bash
ping 192.168.20.10
```

**Result:** 4 packets sent, 4 received, 0% packet loss.

![VLAN 10 to VLAN 20 Ping Test](SCREENSHOTS/08-icmp-test-vlan10-to-vlan20.png)

### Test 3 – Inter-VLAN Routing (VLAN 10 to VLAN 30)

**Source:** PC0 – VLAN 10  
**Destination:** PC2 – VLAN 30

```bash
ping 192.168.30.10
```

**Result:** 4 packets sent, 4 received, 0% packet loss.

![VLAN 10 to VLAN 30 Ping Test](SCREENSHOTS/09-icmp-test-vlan10-to-vlan30.png)

## 9. Results and Conclusion

The laboratory was successfully completed.

The implemented network demonstrates the use of a multilayer switch to perform Inter-VLAN Routing without requiring an external router.

The following objectives were achieved:

- Created and configured VLANs 10, 20, 30, and 99.
- Enabled Layer 3 routing on the Catalyst 3650.
- Configured SVIs for all departmental VLANs.
- Established trunk connections between the core and access switches.
- Assigned access ports to the appropriate VLANs.
- Verified connectivity between devices within the same VLAN.
- Successfully tested Inter-VLAN Routing between VLANs 10, 20, and 30.

All three final ICMP connectivity tests completed successfully with 0% packet loss.

**Note:** This laboratory focuses on internal network communication and Inter-VLAN Routing. No external router or Internet connectivity was configured.

The project provided practical experience with Layer 3 switching, VLAN segmentation, trunk links, and routing between multiple network segments.

---

**Technologies Used:**
- Cisco Packet Tracer
- Cisco IOS
- VLAN
- IEEE 802.1Q
- Layer 3 Switching
- SVI
- Inter-VLAN Routing
- IPv4
- ICMP
