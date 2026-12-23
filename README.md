# Cisco-Packet-Tracer
# VLAN and Dynamic Routing Network Configuration

## Project Overview

This project demonstrates the design and configuration of a computer network using **Cisco Packet Tracer**. It connects multiple computers, switches, routers, and a server using VLANs and dynamic routing.

The main objective is to improve network organization, enable communication between different VLANs, and establish communication between multiple networks using the RIP routing protocol.
![image alt](https://github.com/Sameera0242/Cisco-Packet-Tracer/blob/eb5d7483cfd0d8326baa82bf9ad94e798ede4135/Screenshot%202026-12-23%20122905.png)
## Network Topology

The network consists of:
- 4 PCs
- 3 Cisco 2960 switches
- 3 Cisco 2811 routers
- 1 Server

## Technologies Used

- Cisco Packet Tracer
- Virtual LAN (VLAN)
- VLAN Trunking
- Inter-VLAN Routing
- Router-on-a-Stick
- Dynamic Routing (RIP)
- IP Addressing
- Serial Communication

## Network Configuration

### 1. VLAN Configuration

Two VLANs are configured on the switches.

| VLAN ID | VLAN Name | Network Address |
|---|---|---|
| VLAN 10 | VL10 | 192.168.1.0/24 |
| VLAN 20 | VL20 | 192.168.2.0/24 |

VLANs separate devices into different logical networks and help organize network traffic.

### 2. Trunk Configuration

Trunk ports are configured between switches and the router-connected switch to carry traffic from multiple VLANs.

Configured trunk settings:
- Trunk mode enabled.
- Native VLAN: 1
- Allowed VLANs: 10 and 20.

### 3. Inter-VLAN Routing

Router-on-a-Stick configuration is used to enable communication between VLAN 10 and VLAN 20.

| Interface | IP Address |
|---|---|
| Fa0/1.10 | 192.168.1.1 |
| Fa0/1.20 | 192.168.2.1 |

The router uses IEEE 802.1Q encapsulation to identify VLAN traffic.

### 4. Dynamic Routing

The RIP (Routing Information Protocol) is configured to exchange routing information between the three routers.

The following networks are advertised:

- 192.168.1.0
- 192.168.2.0
- 192.168.3.0
- 192.168.4.0
- 192.168.5.0
- 192.168.6.0

RIP allows routers to dynamically learn routes to remote networks without manually configuring every route.

### 5. IP Addressing

| Network | IP Address Range |
|---|---|
| VLAN 10 | 192.168.1.0/24 |
| VLAN 20 | 192.168.2.0/24 |
| Router LAN | 192.168.3.0/24 |
| R1 – R2 Serial | 192.168.4.0/24 |
| R2 – R3 Serial | 192.168.5.0/24 |
| Server LAN | 192.168.6.0/24 |

## Main Features

- Multiple VLAN creation and configuration.
- Communication between different VLANs.
- Trunk links between switches.
- Inter-VLAN routing using Router-on-a-Stick.
- Dynamic routing using RIP.
- Communication between multiple routers.
- Server connectivity.
![image alt](https://github.com/Sameera0242/Cisco-Packet-Tracer/blob/53ce7f70aba5ab57dd132b0c3040d5dd6ba55c09/Command%20Prompt)
## Learning Outcomes

Through this project, I learned how to:

- Design a network topology using Cisco Packet Tracer.
- Create and configure VLANs.
- Configure access and trunk ports.
- Implement Inter-VLAN routing.
- Configure serial connections between routers.
- Implement dynamic routing using RIP.
- Understand IP addressing and subnetting.

## Software Used

**Cisco Packet Tracer**

## Project Files

- `PT 08.pkt` – Cisco Packet Tracer network topology.
- `PT 08.txt` – Router and switch configuration commands.
- `README.md` – Project documentation.

## Author

Created as a Computer Networking practical project.

