# LAB 02 – Small Business Office Network

## 1. Project Overview

The objective of this laboratory was to design and configure a basic Small Business Office Network using Cisco Packet Tracer.

The network consists of one Cisco router, two Layer 2 switches, four client devices, and one server.

The project focuses on configuring a single office LAN, implementing DHCP services directly on the router, assigning a static IPv4 address to the server, and verifying end-to-end network connectivity.

The laboratory was completed using Cisco IOS command-line configuration.

### Learning Objectives

- Understand basic small business network architecture.
- Configure Cisco router interfaces using IOS.
- Configure IPv4 addressing and subnet masks.
- Implement DHCP services on a Cisco router.
- Configure DHCP address exclusions.
- Assign a static IPv4 address to a server.
- Understand default gateways and DNS configuration.
- Verify connectivity using ICMP (PING).
- Verify DHCP leases and router interface status.
- Document network configurations and test results.

---

## 2. Network Topology

The network consists of the following devices:

| Device | Model | Role |
|---|---|---|
| Router0 | Cisco 1941 | Default gateway and DHCP server |
| Switch0 | Cisco 2960-24TT | Layer 2 connectivity |
| Switch1 | Cisco 2960-24TT | Layer 2 connectivity |
| PC0 | PC-PT | Client device |
| PC1 | PC-PT | Client device |
| PC2 | PC-PT | Client device |
| PC3 | PC-PT | Client device |
| Server0 | Server-PT | Server with static IPv4 address |

### Network Architecture

The network uses two interconnected switches to provide connectivity for all office devices.

Both switches belong to the same LAN and are connected through a direct Ethernet link.

The router provides the default gateway and DHCP services for the office network.

The router's GigabitEthernet0/0 interface is used as the active LAN connection. GigabitEthernet0/1 remains administratively disabled.

### Initial Network Topology

The following screenshot shows the initial network architecture created in Cisco Packet Tracer.

![Initial Network Topology](SCREENSHOTS/TOPOLOGY.png)

### Final Network Topology

The final topology shows the completed network after configuration and connectivity verification.

![Final Network Topology](SCREENSHOTS/FINAL_TOPOLOGY.png)

---

## 3. Network Addressing

The network uses the private IPv4 address range `192.168.10.0/24`.

All client devices and the server belong to the same IPv4 subnet.

### IP Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Router0 | GigabitEthernet0/0 | 192.168.10.1 | 255.255.255.0 | — |
| Server0 | FastEthernet0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC0 | FastEthernet0 | DHCP | 255.255.255.0 | 192.168.10.1 |
| PC1 | FastEthernet0 | DHCP | 255.255.255.0 | 192.168.10.1 |
| PC2 | FastEthernet0 | DHCP | 255.255.255.0 | 192.168.10.1 |
| PC3 | FastEthernet0 | DHCP | 255.255.255.0 | 192.168.10.1 |

**Network parameters:**

- Network Address: `192.168.10.0`
- Subnet Mask: `255.255.255.0`
- Prefix Length: `/24`
- Broadcast Address: `192.168.10.255`
- Default Gateway: `192.168.10.1`
- DNS Server: `8.8.8.8`
- Server IPv4 Address: `192.168.10.10`

The router acts as the default gateway for all devices in the office LAN.

---

## 4. Router Interface Configuration

The first configuration step involved assigning an IPv4 address to the router's LAN interface.

### Step 1 – Accessing Privileged EXEC Mode

```bash
enable
```

Enables privileged EXEC mode, allowing access to administrative commands.

### Step 2 – Entering Global Configuration Mode

```bash
configure terminal
```

Enters global configuration mode.

### Step 3 – Selecting the LAN Interface

```bash
interface gigabitEthernet 0/0
```

Selects the GigabitEthernet0/0 interface.

### Step 4 – Assigning an IPv4 Address

```bash
ip address 192.168.10.1 255.255.255.0
```

Assigns the IPv4 address and subnet mask to the interface.

### Step 5 – Enabling the Interface

```bash
no shutdown
```

Enables the interface administratively.

### Step 6 – Disabling the Unused Interface

```bash
interface gigabitEthernet 0/1
shutdown
```

Administratively disables GigabitEthernet0/1 because it is not used as an active routed interface in this laboratory.

### Router Configuration Screenshot

![Router Configuration](SCREENSHOTS/CONFIGURE_ROUTER.png)

### Router Interface Verification

Command:

```bash
show ip interface brief
```

The command displays the status and IPv4 addressing information of router interfaces.

The GigabitEthernet0/0 interface was verified as operational:

```text
GigabitEthernet0/0
IP Address: 192.168.10.1
Status: up
Protocol: up
```

GigabitEthernet0/1 remains administratively down.

![Router Interface Status](SCREENSHOTS/ROUTER_INTERFACES.png)

---

## 5. DHCP Server Configuration

The Cisco 1941 router was configured to provide automatic IPv4 address allocation using DHCP.

DHCP allows client devices to obtain their network configuration automatically instead of requiring manual IP configuration.

### Step 1 – Excluding Reserved IP Addresses

```bash
ip dhcp excluded-address 192.168.10.1 192.168.10.20
```

Excludes the address range from `192.168.10.1` to `192.168.10.20` from DHCP allocation.

This range is reserved for infrastructure devices and manually configured addresses.

The server uses the static address `192.168.10.10`.

### Step 2 – Creating a DHCP Pool

```bash
ip dhcp pool OFFICE
```

Creates a DHCP pool named `OFFICE`.

### Step 3 – Defining the Network

```bash
network 192.168.10.0 255.255.255.0
```

Defines the network and subnet mask used by the DHCP pool.

### Step 4 – Configuring the Default Gateway

```bash
default-router 192.168.10.1
```

Provides DHCP clients with the router's IPv4 address as their default gateway.

### Step 5 – Configuring the DNS Server

```bash
dns-server 8.8.8.8
```

Provides DHCP clients with the DNS server address.

### Complete DHCP Configuration

```bash
enable
configure terminal

ip dhcp excluded-address 192.168.10.1 192.168.10.20

ip dhcp pool OFFICE
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8

end
write memory
```

### DHCP Configuration Screenshot

![DHCP Configuration](SCREENSHOTS/CONFIGURE_DHCP.png)

### DHCP Verification Commands

```bash
show ip dhcp pool
show ip dhcp binding
```

These commands display DHCP pool statistics and currently assigned IPv4 addresses.

### DHCP Bindings

The following screenshot shows the IPv4 addresses dynamically assigned to client devices.

![DHCP Bindings](SCREENSHOTS/DHCP_BINDINGS.png)

The router successfully assigned addresses to all four client devices.

---

## 6. Server Configuration

Unlike the client devices, Server0 was configured with a static IPv4 address.

A static address ensures that the server remains accessible through the same IP address.

### Server Network Configuration

| Parameter | Value |
|---|---|
| IPv4 Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |
| Address Assignment | Static |

The server's default gateway points to the router's LAN interface.

### Server Configuration Screenshot

![Server Configuration](SCREENSHOTS/SERVER0_CONFIG_IP.png)

### Server Connectivity Verification

The server was verified using the `ipconfig` command.

The output confirmed the configured IPv4 address, subnet mask, and default gateway.

![Server IP Configuration](SCREENSHOTS/DHCP_CLIENTS_SERVER.png)

---

## 7. End Device Configuration

All four client PCs were configured to obtain their IPv4 settings automatically using DHCP.

### Configuration Procedure

1. Open a PC device.
2. Navigate to the Desktop tab.
3. Open IP Configuration.
4. Select DHCP.
5. Wait for the router to assign the network settings.

### Assigned Address Range

The DHCP server uses the following address range for dynamic allocation:

| Parameter | Value |
|---|---|
| First available address | 192.168.10.21 |
| Last available address | 192.168.10.254 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |
| DNS Server | 8.8.8.8 |

The actual client assignments are confirmed by the DHCP bindings and client configuration screenshots.

### Client Configuration Screenshots

**PC0 and PC1**

![PC0 and PC1 DHCP Configuration](SCREENSHOTS/DHCP_CLIENTS_PC0+PC1.png)

**PC2 and PC3**

![PC2 and PC3 DHCP Configuration](SCREENSHOTS/DHCP_CLIENTS_PC2+PC3.png)

All four PCs successfully received their IPv4 configuration from the router.

---

## 8. Network Verification

After completing the configuration, several verification commands and connectivity tests were performed.

### 8.1 Router Interface Status

Command:

```bash
show ip interface brief
```

This command displays:

- Interface names.
- Assigned IP addresses.
- Administrative status.
- Operational protocol status.

The GigabitEthernet0/0 interface was verified as `up/up`.

### 8.2 DHCP Verification

Command:

```bash
show ip dhcp binding
```

The command displays the IPv4 addresses leased to DHCP clients.

Four DHCP bindings were successfully created, confirming that all client devices received their addresses automatically.

### 8.3 Server Connectivity Test

To verify communication between a client and the server, an ICMP test was performed.

Command executed on PC0:

```bash
ping 192.168.10.10
```

The test returned four successful replies.

Results:

```text
Packets: Sent = 4
Received = 4
Lost = 0 (0% loss)
```

This confirms successful IP connectivity between the client and the server.

### 8.4 Router Connectivity Test

Command:

```bash
ping 192.168.10.1
```

The test successfully verified communication between the client and the default gateway.

### 8.5 Client-to-Client Connectivity Test

Command:

```bash
ping 192.168.10.21
```

The test was performed to verify communication between client devices connected to the office LAN.

The successful replies confirmed that devices connected through different switches could communicate within the same subnet.

### Connectivity Test Screenshot

![Network Connectivity Tests](SCREENSHOTS/09-PING_TESTS.png)

---

## 9. Final Results

The laboratory was successfully completed.

### Verification Checklist

- [x] Network topology created.
- [x] Cisco 1941 router configured.
- [x] Two Cisco 2960 switches connected.
- [x] Four client devices connected.
- [x] Server connected to the network.
- [x] IPv4 address assigned to the router.
- [x] Router LAN interface enabled.
- [x] Unused router interface administratively disabled.
- [x] DHCP server configured on the router.
- [x] DHCP address exclusion configured.
- [x] DHCP pool created.
- [x] DNS server configured in the DHCP pool.
- [x] Static IPv4 address assigned to the server.
- [x] All four PCs received IPv4 addresses automatically.
- [x] Router interface status verified.
- [x] DHCP bindings verified.
- [x] Client-to-router connectivity tested.
- [x] Client-to-server connectivity tested.
- [x] Network connectivity verified.

---

## 10. Skills Acquired

During this laboratory, I practiced and developed the following skills:

- Cisco IOS CLI navigation and configuration.
- Router interface configuration.
- IPv4 addressing and subnetting fundamentals.
- DHCP server configuration on Cisco IOS.
- DHCP address exclusion and allocation.
- Static IPv4 configuration.
- Default gateway and DNS configuration.
- DHCP lease verification.
- Router interface status verification.
- ICMP connectivity testing.
- Basic LAN troubleshooting.
- Network topology design.
- Technical documentation using Markdown and GitHub.

---

## 11. Project Files

```text
LAB-02-SMALLBUSINESS_OFFICE_NETWORK/
│
├── README.md
│
├── LAB-02 - Small_Business_Office_Network.pkt
│
└── SCREENSHOTS/
    ├── TOPOLOGY.png
    ├── CONFIGURE_ROUTER.png
    ├── CONFIGURE_DHCP.png
    ├── DHCP_BINDINGS.png
    ├── DHCP_CLIENTS_PC0+PC1.png
    ├── DHCP_CLIENTS_PC2+PC3.png
    ├── DHCP_CLIENTS_SERVER.png
    ├── SERVER0_CONFIG_IP.png
    ├── ROUTER_INTERFACES.png
    └── FINAL_TOPOLOGY.png
```

The `.pkt` file contains the Cisco Packet Tracer laboratory and allows the network configuration to be inspected and tested.

---

**Author:** DarkSentinel  
**Repository:** [CCNA Labs and Notes](https://github.com/XdarksentinelX/ccna-labs-and-notes)

*This laboratory is part of my practical networking studies and preparation for the Cisco CCNA 200-301 certification.*
