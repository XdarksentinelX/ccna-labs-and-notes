# LAB 01 – Small Office Network

![Cisco Networking](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue)
![Networking](https://img.shields.io/badge/Networking-IPv4%20%7C%20DHCP-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 1. Project Overview

The objective of this laboratory was to design and configure a basic Small Office Network using Cisco Packet Tracer.

The project focuses on establishing communication between two end devices through a Cisco router and switch, configuring IPv4 addressing, and implementing a DHCP server directly on the router.

The laboratory was completed using Cisco IOS command-line configuration.

### Learning Objectives

- Understand basic LAN architecture.
- Configure router interfaces using Cisco IOS.
- Configure IPv4 addressing.
- Implement DHCP services on a Cisco router.
- Understand subnet masks and default gateways.
- Verify network connectivity using ICMP (PING).
- Troubleshoot basic network connectivity issues.

---

## 2. Network Topology

The network consists of the following devices:

| Device | Model | Role |
|---|---|---|
| Router | Cisco 1941 | Default gateway and DHCP server |
| Switch | Cisco 2960-24TT | Layer 2 connectivity |
| PC0 | PC-PT | Client device |
| PC1 | PC-PT | Client device |

### Initial Network Topology

The following screenshot shows the initial network architecture created in Cisco Packet Tracer.

![Initial Network Topology](SCREENSHOTS/1.TOPOLOGY.png)

### Final Network Topology

The final topology shows the completed network after router configuration and connectivity verification.

![Final Network Topology](SCREENSHOTS/8.%20FINAL-TOPOLOGY.png)

---

## 3. Network Addressing

The network uses the private IPv4 address range `192.168.1.0/24`.

### IP Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask |
|---|---|---|---|
| Router | GigabitEthernet0/0 | 192.168.1.1 | 255.255.255.0 |
| PC0 | FastEthernet0 | 192.168.1.2 | 255.255.255.0 |
| PC1 | FastEthernet0 | 192.168.1.3 | 255.255.255.0 |

**Network parameters:**

- Network Address: `192.168.1.0`
- Subnet Mask: `255.255.255.0`
- Prefix Length: `/24`
- Broadcast Address: `192.168.1.255`
- Default Gateway: `192.168.1.1`

The router acts as the default gateway for both client devices.

---

## 4. Router Configuration

The first configuration step involved assigning an IPv4 address to the router's LAN interface.

### Step 1 – Accessing Privileged EXEC Mode

```cisco
enable
```

Enables privileged EXEC mode, allowing access to administrative commands.

### Step 2 – Entering Global Configuration Mode

```cisco
configure terminal
```

Enters global configuration mode.

### Step 3 – Selecting the Router Interface

```cisco
interface gigabitEthernet 0/0
```

Selects the GigabitEthernet0/0 interface.

### Step 4 – Assigning an IPv4 Address

```cisco
ip address 192.168.1.1 255.255.255.0
```

Assigns the IPv4 address and subnet mask to the interface.

### Step 5 – Enabling the Interface

```cisco
no shutdown
```

Enables the interface administratively.

By default, router interfaces may be administratively disabled. The `no shutdown` command activates the interface.

### Router Configuration Screenshot

![Router Configuration](SCREENSHOTS/2.ROUTER-CONFIG.png)

---

## 5. DHCP Server Configuration

The Cisco 1941 router was configured to provide automatic IPv4 address allocation using DHCP.

DHCP eliminates the need to manually configure IP addresses on every client device.

### Step 1 – Excluding the Gateway Address

```cisco
ip dhcp excluded-address 192.168.1.1
```

Excludes the router's gateway address from the DHCP allocation range.

This prevents DHCP from assigning the gateway address to another device.

### Step 2 – Creating a DHCP Pool

```cisco
ip dhcp pool LAN
```

Creates a DHCP pool named `LAN`.

### Step 3 – Defining the Network

```cisco
network 192.168.1.0 255.255.255.0
```

Defines the network and subnet mask used by the DHCP pool.

### Step 4 – Configuring the Default Gateway

```cisco
default-router 192.168.1.1
```

Provides DHCP clients with the router's IPv4 address as their default gateway.

### DHCP Verification Commands

```cisco
show ip dhcp pool
show ip dhcp binding
```

These commands display DHCP pool statistics and currently assigned IP addresses.

### DHCP Configuration Verification

The following screenshot shows the DHCP bindings created by the router.

![DHCP Binding](SCREENSHOTS/4.DHCP-BINDING.png)

### DHCP Pool Statistics

The DHCP pool verification confirms that the router has allocated addresses to both client devices.

![DHCP Pool](SCREENSHOTS/7.%20DHCP-POOL.png)

---

## 6. End Device Configuration

Both PCs were configured to obtain their IPv4 settings automatically using DHCP.

### Configuration Procedure

1. Open PC0 or PC1.
2. Navigate to the Desktop tab.
3. Open IP Configuration.
4. Select DHCP.
5. Wait for the DHCP server to assign network settings.

### Assigned Addresses

| Device | Assigned IP | Default Gateway |
|---|---|---|
| PC0 | 192.168.1.2 | 192.168.1.1 |
| PC1 | 192.168.1.3 | 192.168.1.1 |

Both devices successfully received their network configuration from the router.

### Client Configuration Screenshot

![PC IP Configuration](SCREENSHOTS/3.IP-PCS.png)

---

## 7. Network Verification

After completing the configuration, several verification commands and connectivity tests were performed.

### 7.1 Router Interface Status

Command:

```cisco
show ip interface brief
```

This command displays a summary of router interfaces, including:

- Interface names.
- Assigned IP addresses.
- Administrative status.
- Operational protocol status.

The GigabitEthernet0/0 interface was verified as:

```text
GigabitEthernet0/0
IP Address: 192.168.1.1
Status: up
Protocol: up
```

The `up/up` state confirms that the interface is operational at both the physical and data-link levels.

![Router Interface Status](SCREENSHOTS/5.INTERFACE-STATUS-ROUTER.png)

### 7.2 DHCP Verification

Command:

```cisco
show ip dhcp binding
```

The command displays the IP addresses leased to DHCP clients.

The following assignments were verified:

| IP Address | Client |
|---|---|
| 192.168.1.2 | PC0 |
| 192.168.1.3 | PC1 |

The DHCP server successfully assigned addresses to both PCs.

### 7.3 Connectivity Test – ICMP (PING)

To verify communication between the client devices, an ICMP test was performed.

Command executed on PC0:

```text
ping 192.168.1.3
```

The test returned four successful replies.

Results:

```text
Packets: Sent = 4
Received = 4
Lost = 0 (0% loss)
```

This confirms successful IP connectivity between PC0 and PC1.

![Connectivity Test](SCREENSHOTS/6.%20CONNECTIVITY-TEST.png)

---

## 8. Final Results

The laboratory was successfully completed.

### Verification Checklist

- [x] Network topology created.
- [x] Cisco 1941 router configured.
- [x] IPv4 address assigned to the router.
- [x] Router interface enabled.
- [x] DHCP server configured.
- [x] DHCP address exclusion configured.
- [x] DHCP pool created.
- [x] PC0 received an IPv4 address automatically.
- [x] PC1 received an IPv4 address automatically.
- [x] Router interface status verified.
- [x] DHCP bindings verified.
- [x] ICMP connectivity test successful.

---

## 9. Skills Acquired

During this laboratory, I practiced and developed the following skills:

- Basic Cisco IOS CLI navigation.
- Router interface configuration.
- IPv4 addressing and subnet masks.
- DHCP server configuration.
- DHCP address allocation and verification.
- Default gateway configuration.
- Network connectivity testing using ICMP.
- Basic network troubleshooting.
- Network documentation using Markdown and GitHub.

---

## 10. Project Files

```text
LAB-01-SMALL-OFFICE/
│
├── README.md
├── LAB_1_SMALL_OFFICE.pkt
│
└── SCREENSHOTS/
    ├── 1.TOPOLOGY.png
    ├── 2.ROUTER-CONFIG.png
    ├── 3.IP-PCs.png
    ├── 4.DHCP-BINDING.png
    ├── 5.INTERFACE-STATUS-ROUTER.png
    ├── 6. CONNECTIVITY-TEST.png
    ├── 7. DHCP-POOL.png
    └── 8. FINAL-TOPOLOGY.png
```

The `.pkt` file contains the Cisco Packet Tracer laboratory and allows the network configuration to be inspected and tested.

---

**Author:** DarkSentinel  
**Repository:** [CCNA Labs and Notes](https://github.com/XdarksentinelX/ccna-labs-and-notes)

*This laboratory is part of my practical networking studies and preparation for the Cisco CCNA 200-301 certification.*
