# ping-connectivity-lab
A beginner-friendly Cisco Packet Tracer lab demonstrating how to test network connectivity using ICMP ping commands, verify IPv4 configurations, examine ARP activity, and troubleshoot common LAN connectivity issues.
# Cisco Ping Connectivity Lab – Packet Tracer

## Project Overview

This project demonstrates basic network connectivity testing using Cisco Packet Tracer.

Four PCs were connected to a Cisco 2960 switch and configured with static IPv4 addresses within the same subnet.

The primary objective was to use the ICMP ping command to verify communication between network devices, interpret connectivity results, and troubleshoot common network configuration issues.

The lab also introduced ARP table inspection and Cisco Packet Tracer Simulation Mode to observe how network packets travel between devices.

## Objectives

- Build a basic LAN using Cisco Packet Tracer.
- Configure static IPv4 addresses.
- Test connectivity using the ping command.
- Understand ICMP Echo Requests and Echo Replies.
- Interpret successful and unsuccessful ping responses.
- Examine ARP tables and MAC address learning.
- Identify common network connectivity problems.
- Observe packet movement using Simulation Mode.

## Network Topology

The network consists of:

- 4 PCs
- 1 Cisco 2960 switch
- 4 Copper Straight-Through Ethernet cables

All four PCs are connected to a single switch and belong to the same IPv4 subnet.

## Network Diagram

Insert a screenshot of the completed network topology here.

![Network Topology](screenshots/network-topology.png)

## IP Addressing Scheme

| Device | IPv4 Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.20.10 | 255.255.255.0 |
| PC1 | 192.168.20.11 | 255.255.255.0 |
| PC2 | 192.168.20.12 | 255.255.255.0 |
| PC3 | 192.168.20.13 | 255.255.255.0 |

**Network Address:** 192.168.20.0/24

**Default Gateway:** Not configured

**DNS Server:** Not configured

All devices were assigned unique static IPv4 addresses within the same subnet. A default gateway was not required because communication occurred within the local network.

## Equipment and Tools

- Cisco Packet Tracer
- Cisco 2960 Switch
- Four PCs
- Copper Straight-Through Ethernet cables

## Step-by-Step Implementation

### Step 1: Create the Network Topology

1. Open Cisco Packet Tracer.
2. Add four PCs to the workspace.
3. Add one Cisco 2960 switch.
4. Arrange the devices to create a basic LAN.

### Step 2: Connect the Devices

Connect each PC to the switch using Copper Straight-Through Ethernet cables.

| Device | PC Interface | Switch Interface |
|---|---|---|
| PC0 | FastEthernet0 | FastEthernet0/1 |
| PC1 | FastEthernet0 | FastEthernet0/2 |
| PC2 | FastEthernet0 | FastEthernet0/3 |
| PC3 | FastEthernet0 | FastEthernet0/4 |

Allow the switch to initialize and verify that the connections become operational.

### Step 3: Configure Static IPv4 Addresses

Each PC was manually configured through the Desktop tab and IP Configuration interface.

The following addresses were assigned:

- PC0: 192.168.20.10
- PC1: 192.168.20.11
- PC2: 192.168.20.12
- PC3: 192.168.20.13

Each device was configured with the subnet mask:

`255.255.255.0`

### Step 4: Verify IP Configurations

The Command Prompt was used to verify the IP address and subnet mask assigned to each PC.

Command used:

```bash
ipconfig
```

### Step 5: Test Network Connectivity Using Ping

The ping command was used to test communication between the PCs.

Examples:

```bash
ping 192.168.20.11
```

```bash
ping 192.168.20.12
```

```bash
ping 192.168.20.13
```

Successful ping responses confirmed that the devices could communicate over the LAN.

### Step 6: Examine the ARP Table

The following command was used to inspect learned IP-to-MAC address mappings:

```bash
arp -a
```

This demonstrated how devices use Address Resolution Protocol (ARP) to discover the MAC addresses associated with IPv4 addresses on the local network.

### Step 7: Explore Simulation Mode

Cisco Packet Tracer Simulation Mode was used to observe network packet movement.

The simulation focused on:

- ARP Requests
- ARP Replies
- ICMP Echo Requests
- ICMP Echo Replies

This provided a visual representation of how devices discover one another and exchange connectivity-testing packets.

### Step 8: Perform Troubleshooting Exercises

Several troubleshooting scenarios were introduced to observe how configuration and physical connection problems affect network communication.

Exercises included:

- Changing an IP address.
- Configuring an incorrect subnet mask.
- Disconnecting an Ethernet cable.
- Assigning duplicate IP addresses.

The ping command, IP configuration information, and ARP table were used to investigate connectivity problems.

## Commands Used

| Command | Purpose |
|---|---|
| `ipconfig` | Displays IP configuration information |
| `ipconfig /all` | Displays detailed network information |
| `ping` | Tests network connectivity |
| `arp -a` | Displays learned IP-to-MAC address mappings |
| `tracert` | Traces the route to a destination |
| `nslookup` | Investigates DNS resolution |

## Key Concepts Learned

- Local Area Networks (LANs)
- IPv4 addressing
- Static IP configuration
- Subnet masks
- Internet Control Message Protocol (ICMP)
- Echo Requests and Echo Replies
- Address Resolution Protocol (ARP)
- MAC addresses
- Network connectivity testing
- Packet simulation
- Network troubleshooting

## Lessons Learned

This lab provided practical experience testing network connectivity using the ICMP ping command.

It reinforced the relationship between IP addressing, subnet masks, and successful communication between devices.

I also gained a better understanding of how ARP helps devices discover MAC addresses and how ICMP packets are exchanged during connectivity testing.

Using Simulation Mode provided additional insight into how network devices communicate behind the scenes.

The troubleshooting exercises demonstrated how incorrect configurations and physical connectivity problems can interrupt network communication.

## Project Files

- `ping-connectivity.pkt` – Cisco Packet Tracer network simulation.
- `screenshots/` – Screenshots documenting the network topology, configurations, connectivity tests, and packet simulation.

## Future Improvements

Future networking labs will introduce more advanced networking concepts, including:

- Router configuration.
- Multiple subnets.
- DHCP configuration.
- VLANs.
- Inter-VLAN routing.
- Network security.
- Advanced connectivity troubleshooting.

---

**Lab Status:** Completed

**Software:** Cisco Packet Tracer

**Primary Focus:** ICMP Ping and Network Connectivity Testing
