### Enterprise Network Infrastructure Project

# Overview
This project demonstrates the implementation of a scalable enterprise network using Cisco and a hierarchical design model.

The network was designed to provide:
Secure communication
VLAN segmentation
Dynamic routing
Wireless connectivity
Centralized services
Internet access and traffic control

Done this while studying for my CCNA exam
Inspirated by GuruTech

## Network Topology

# The topology consists of:
4 Routers
13 Switches
Multiple departmental VLANs
Wireless devices
Dedicated server room

# Departments included:
Department	VLAN	Network
Sales	VLAN 10	192.168.10.0/24
HR	VLAN 20	192.168.20.0/24
Finance	VLAN 30	192.168.30.0/24
Administration	VLAN 40	192.168.40.0/24
ICT	VLAN 50	192.168.50.0/24
Server Room	VLAN 60	192.168.60.0/24

# Features Implemented
1. Basic Device Configuration

Hostnames
Password encryption
SSH remote access
Interface addressing
Secure login configuration
SSH was configured on all routers and switches

2. VLANs and Trunking

VLANs were created to separate departments and improve network organization.
VLAN assignment
Access ports
Trunk ports between switches
Department segmentation

3. Switchport Security

Port security was implemented in the Finance department
MAC address limiting
Sticky MAC learning
Violation shutdown protection

4. Subnetting and IP Addressing

Efficient IP allocation
Easier troubleshooting
Better scalability

5. OSPF Dynamic Routing

OSPF was configured across routers and multilayer switches.
Features achieved:
Automatic routing updates
Faster convergence
Redundant path support

6. Server Room Configuration

Static IP addresses were assigned to server room devices including:
DHCP Server
DNS Server
Email Server
This ensured reliable access to centralized services.

7. DHCP Configuration

DHCP services were configured and provide:
IP addresses
Default gateways
DNS information

8. Inter-VLAN Routing

Inter-VLAN routing was configured on multilayer switches using SVIs.
DHCP helper addresses were also configured to forward DHCP requests between VLANs.

9. Wireless Network

Wireless connectivity was configured for laptops and tablets.
SSID configuration
Secure wireless access
Department connectivity

10. PAT and ACLs

PAT (Port Address Translation) was implemented to provide internet access for internal devices.
ACLs were configured to:
Filter traffic
Restrict unauthorized access
Improve network security

# All devices successfully communicated across the network.

Technologies Used:
VLANs
OSPF
DHCP
SSH
ACLs
NAT/PAT
Wireless Networking

This project successfully implemented a secure and scalable enterprise network infrastructure
The project provided me a hands-on experience with real-world networking concepts and designs.

Author

Ludovit Meton
GitHub: https://github.com/wetto5959
