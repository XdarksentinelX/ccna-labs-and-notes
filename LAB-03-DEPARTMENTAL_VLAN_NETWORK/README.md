# LAB 03 – Departmental VLAN Network

## 1. Project Overview

The objective of this laboratory was to design and configure a departmental network using VLAN segmentation in Cisco Packet Tracer.

The network consists of two Cisco Layer 2 switches and six client devices distributed across three departments.

The project focuses on creating separate VLANs for different departments, assigning switch access ports, configuring an IEEE 802.1Q trunk between switches, and implementing a dedicated Native VLAN.

The laboratory was completed using Cisco IOS command-line configuration.

### Learning Objectives

- Understand VLAN segmentation and its purpose.
- Create and configure VLANs on Cisco switches.
- Assign access ports to specific VLANs.
- Configure IEEE 802.1Q trunk links.
- Understand the purpose of Native VLANs.
- Configure a non-default Native VLAN.
- Control which VLANs are allowed across a trunk.
- Verify VLAN membership and trunk status.
- Understand Layer 2 network segmentation.
- Test connectivity between devices in the same VLAN.
- Verify communication isolation between different VLANs.
- Document network configurations and test results.

---

## 2. Network Topology

The network consists of the following devices:

| Device | Model | Role |
|---|---|---|
| Switch0 | Cisco 2960-24TT | Main Layer 2 switch |
| Switch1 | Cisco 2960-24TT | Secondary Layer 2 switch |
| PC0 | PC-PT | Management department |
| PC1 | PC-PT | IT department |
| PC2 | PC-PT | Finance department |
| PC3 | PC-PT | Management department |
| PC4 | PC-PT | IT department |
| PC5 | PC-PT | Finance department |

### Network Architecture

The network uses two interconnected Layer 2 switches.

Each switch connects three client devices, with each device assigned to a specific departmental VLAN.

The switches communicate through a GigabitEthernet trunk connection.

The trunk carries traffic from all three departmental VLANs and the dedicated Native VLAN.

No router or Layer 3 switch is used in this laboratory. Inter-VLAN routing is therefore not configured.

### Initial Network Topology

The following screenshot shows the network architecture created in Cisco Packet Tracer.

![Initial Network Topology](SCREENSHOT/1.TOPOLOGY.png)

---

## 3. VLAN Design and Network Segmentation

The network is divided into three departmental VLANs and one dedicated Native VLAN.

### VLAN Configuration Table

| VLAN ID | VLAN Name | Department / Purpose |
|---|---|---|
| 10 | MANAGEMENT | Management department |
| 20 | IT | IT department |
| 30 | FINANCE | Finance department |
| 99 | NATIVE | Native VLAN for trunk traffic |

### VLAN Architecture

Each department operates within its own logical broadcast domain.

- VLAN 10 – Management
- VLAN 20 – IT
- VLAN 30 – Finance
- VLAN 99 – Native VLAN

Devices assigned to the same VLAN can communicate across both switches through the configured trunk.

Devices assigned to different VLANs remain logically isolated because inter-VLAN routing is not implemented.

### Creating VLANs

The following configuration was performed on both switches.

```cisco
enable
configure terminal

vlan 10
name MANAGEMENT
exit

vlan 20
name IT
exit

vlan 30
name FINANCE
exit
```

Each command creates a VLAN and assigns it a descriptive name.

### VLAN Configuration Screenshot

![VLAN Configuration](SCREENSHOT/2.CONFIGURE_VLANS.png)

---

## 4. Access Port Assignment

Each client-facing switch port was configured as an Access port and assigned to its corresponding departmental VLAN.

### Port Assignment Table

| Switch | Interface | Connected Device | VLAN |
|---|---|---|---|
| Switch0 | Fa0/1 | PC0 | 10 – MANAGEMENT |
| Switch0 | Fa0/2 | PC1 | 20 – IT |
| Switch0 | Fa0/3 | PC2 | 30 – FINANCE |
| Switch1 | Fa0/1 | PC3 | 10 – MANAGEMENT |
| Switch1 | Fa0/2 | PC4 | 20 – IT |
| Switch1 | Fa0/3 | PC5 | 30 – FINANCE |

### Switch0 Configuration

```cisco
enable
configure terminal

interface fa0/1
switchport mode access
switchport access vlan 10
exit

interface fa0/2
switchport mode access
switchport access vlan 20
exit

interface fa0/3
switchport mode access
switchport access vlan 30
exit
```

### Switch1 Configuration

The same access port configuration was applied to the second switch.

```cisco
enable
configure terminal

interface fa0/1
switchport mode access
switchport access vlan 10
exit

interface fa0/2
switchport mode access
switchport access vlan 20
exit

interface fa0/3
switchport mode access
switchport access vlan 30
exit
```

### Access Port Configuration Screenshot

![Access Port Assignment](SCREENSHOT/3.ACCESS_PORT_ASSIGNMENT.png)

The configuration ensures that each connected client belongs to the correct departmental network.

---

## 5. Trunk Configuration

The two switches are interconnected using their GigabitEthernet0/1 interfaces.

A trunk connection is required to transport traffic from multiple VLANs through a single physical Ethernet link.

### Trunk Configuration

The following configuration was applied on both switches.

```cisco
enable
configure terminal

interface gigabitEthernet 0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,99
exit
```

### Allowed VLANs

The trunk was configured to carry the following VLANs:

- VLAN 10 – MANAGEMENT
- VLAN 20 – IT
- VLAN 30 – FINANCE
- VLAN 99 – NATIVE

Restricting the allowed VLAN list prevents unnecessary VLAN traffic from traversing the trunk.

### Trunk Configuration Screenshot

![Trunk Configuration](SCREENSHOT/4.CONFIGURE_TRUNK.png)

---

## 6. Native VLAN Configuration

By default, Cisco switches use VLAN 1 as the Native VLAN.

In this laboratory, VLAN 99 was introduced as a dedicated Native VLAN instead of using the default VLAN.

A Native VLAN is used to carry untagged traffic across an 802.1Q trunk.

### Step 1 – Creating VLAN 99

The following command creates VLAN 99.

```cisco
vlan 99
exit
```

### Step 2 – Assigning VLAN 99 as the Native VLAN

The Native VLAN must be configured on both ends of the trunk.

**Switch0 and Switch1:**

```cisco
configure terminal

interface gigabitEthernet 0/1
switchport trunk native vlan 99
exit
```

Both switches must use the same Native VLAN to avoid VLAN mismatches.

### Native VLAN Configuration Screenshot

![Native VLAN Configuration](SCREENSHOT/5.CREATE_NATIVE_VLANS.png)

### VLAN 99 Verification

The following command was used to verify VLAN configuration:

```cisco
show vlan brief
```

The output confirmed that VLAN 99 was created and active.

![VLAN 99 Verification](SCREENSHOT/7.VLAN 99.png)

---

## 7. Network Configuration Verification

After configuring the VLANs, access ports and trunk connection, verification commands were executed.

### 7.1 VLAN Verification

Command:

```cisco
show vlan brief
```

This command displays:

- VLAN IDs.
- VLAN names.
- VLAN status.
- Access ports assigned to each VLAN.

The output confirmed that the three departmental VLANs and Native VLAN were active.

### 7.2 Trunk Verification

Command:

```cisco
show interfaces trunk
```

This command displays:

- Active trunk interfaces.
- Trunk encapsulation.
- Trunk operational status.
- Native VLAN configuration.
- Allowed VLANs.

The GigabitEthernet0/1 interface was verified as an active trunk.

The configured Native VLAN was 99.

The allowed VLAN list included:

```text
10,20,30,99
```

### 7.3 Configuration Verification

Command:

```cisco
show running-config
```

Displays the currently active switch configuration, including interface settings and VLAN-related commands.

### Switch Configuration Screenshots

**Switch0**

![Switch0 Configuration](SCREENSHOT/8SETUP-SWITCH0.png)

**Switch1**

![Switch1 Configuration](SCREENSHOT/9.setup-switch1.png)

---

## 8. Network Connectivity Testing

After completing the configuration, ICMP connectivity tests were performed using the ping command.

The purpose of these tests was to verify communication between devices belonging to the same VLAN and demonstrate isolation between different VLANs.

### 8.1 Management Department Connectivity

Source: PC0

Destination: PC3

```bash
ping [PC3_IP_ADDRESS]
```

**Expected result:** Successful communication.

Both devices belong to VLAN 10 – MANAGEMENT, despite being connected to different switches.

### 8.2 IT Department Connectivity

Source: PC1

Destination: PC4

```bash
ping [PC4_IP_ADDRESS]
```

**Expected result:** Successful communication.

Both devices belong to VLAN 20 – IT.

### 8.3 Finance Department Connectivity

Source: PC2

Destination: PC5

```bash
ping [PC5_IP_ADDRESS]
```

**Expected result:** Successful communication.

Both devices belong to VLAN 30 – FINANCE.

### 8.4 Inter-VLAN Isolation Test

Source: PC0

Destination: PC1

```bash
ping [PC1_IP_ADDRESS]
```

**Expected result:** Request timed out.

PC0 belongs to VLAN 10, while PC1 belongs to VLAN 20.

Since no Layer 3 routing mechanism is configured, communication between these VLANs is not possible.

### Connectivity Test Results

| Test | Source | Destination | VLAN | Result |
|---|---|---|---|---|
| 1 | PC0 | PC3 | 10 | Successful |
| 2 | PC1 | PC4 | 20 | Successful |
| 3 | PC2 | PC5 | 30 | Successful |
| 4 | PC0 | PC1 | 10 → 20 | Blocked |

### Connectivity Test Screenshots

**Management VLAN – PC0 to PC3**

![Management VLAN Ping Test](SCREENSHOT/10.ping_test_pc0-pc3.png)

**IT VLAN – PC1 to PC4**

![IT VLAN Ping Test](SCREENSHOT/10.ping_test_pc1-pc4.png)

**Finance VLAN – PC2 to PC5**

![Finance VLAN Ping Test](SCREENSHOT/10.ping_test_pc2-pc5.png)

The successful tests confirmed that devices belonging to the same VLAN can communicate across the trunk connection.

The failed inter-VLAN test demonstrated logical network isolation.

---

## 9. Final Results

The laboratory was successfully completed.

### Verification Checklist

- [x] Network topology created.
- [x] Two Cisco 2960 switches configured.
- [x] Six client devices connected.
- [x] VLAN 10 – MANAGEMENT created.
- [x] VLAN 20 – IT created.
- [x] VLAN 30 – FINANCE created.
- [x] VLAN 99 – NATIVE created.
- [x] Access ports assigned to departmental VLANs.
- [x] Trunk connection established between switches.
- [x] Allowed VLAN list configured.
- [x] Native VLAN changed from VLAN 1 to VLAN 99.
- [x] Native VLAN configured on both switches.
- [x] VLAN configuration verified.
- [x] Trunk configuration verified.
- [x] Switch configurations inspected.
- [x] Management VLAN connectivity tested.
- [x] IT VLAN connectivity tested.
- [x] Finance VLAN connectivity tested.
- [x] Inter-VLAN isolation verified.

---

## 10. Skills Acquired

During this laboratory, I practiced and developed the following skills:

- Cisco IOS CLI navigation and configuration.
- Layer 2 switching fundamentals.
- VLAN creation and management.
- Departmental network segmentation.
- Access port configuration.
- IEEE 802.1Q trunk configuration.
- Native VLAN configuration.
- VLAN traffic management.
- Allowed VLAN list configuration.
- VLAN membership verification.
- Trunk status verification.
- ICMP connectivity testing.
- Understanding broadcast domains.
- Understanding inter-VLAN isolation.
- Basic Layer 2 troubleshooting.
- Technical documentation using Markdown and GitHub.

---

## 11. Project Files

```text
LAB-03-DEPARTMENTAL_VLAN_NETWORK/
│
├── README.md
│
├── LAB-03-DEPARTMENTAL_VLAN_NETWORK.pkt
│
└── SCREENSHOT/
    │
    ├── 1.TOPOLOGY.png
    ├── 2.CONFIGURE_VLANs.png
    ├── 3.ACCESS_PORT_ASSIGNMENT.png
    ├── 4.CONFIGURE_TRUNK.png
    ├── 5.CREATE_NATIVE_VLANS.png
    ├── 7.VLAN 99.png
    ├── 8SETUP-SWITCH0.png
    ├── 9.setup-switch1.png
    │
    ├── 10.ping_test_pc0-pc3.png
    ├── 10.ping_test_pc1-pc4.png
    └── 10.ping_test_pc2-pc5.png
```

The `.pkt` file contains the Cisco Packet Tracer laboratory and allows the network configuration to be inspected and tested.

---

**Author:** DarkSentinel  
**Repository:** [CCNA Labs and Notes](https://github.com/XdarksentinelX/ccna-labs-and-notes)

*This laboratory is part of my practical networking studies and preparation for the Cisco CCNA 200-301 certification.*
