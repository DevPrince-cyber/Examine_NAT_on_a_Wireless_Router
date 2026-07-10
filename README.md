Packet Tracer: Examine NAT on a Wireless Router
This project is a guided laboratory exercise designed to explore the mechanics of Network Address Translation (NAT) within a home/small office wireless router environment using Cisco Packet Tracer.

##Objectives
By completing this lab, you will be able to:

Configure and verify NAT settings on a wireless router.

Manage DHCP services to assign IP addresses to multiple networked devices.

Observe traffic flow and packet header modification as data traverses the network.

Understand the distinction between private and public IP addressing in the context of NAT.

##Lab Overview
Part 1: External Network Configuration
Connect a PC to the wireless router.

Acquire an IP address via DHCP.

#Access the router's web-based management interface.

Key Task: Identify the IP address assigned by the ISP and determine if it is a public or private address.

#Part 2: Internal Network Configuration
Examine the Local Area Network (LAN) settings.

#Analyze the DHCP server scope (IP address range).

#Key Task: Distinguish between the address spaces used for internal local traffic versus external internet traffic.

#Part 3: Multi-Device Connectivity
Expand the network by connecting three additional PCs.

##Verify DHCP assignment for each device.

Key Task: Use the ipconfig /all command to verify that all devices receive private IP addresses and understand why NAT is necessary for these devices to communicate with the outside world.

#Part 4: NAT Translation Simulation
Switch to Simulation Mode in Packet Tracer.

Configure Complex PDUs (Protocol Data Units) using HTTP/TCP protocols.

Observe traffic flow between the PCs and the destination server (ciscolearn.nat.com).

#Part 5: Packet Analysis
Capture packets during transmission.

Key Task: Inspect the Inbound/Outbound PDU details to compare the Source (SRC) and Destination (DST) IP addresses, witnessing the transformation performed by the NAT process.

#Requirements
Software: Cisco Packet Tracer (Latest version recommended).

Files: Lab topology (.pkt file).

Knowledge: Basic understanding of IPv4 addressing, DHCP, and the OSI model (specifically Layer 3 and Layer 4).

##Notes for Success
Fast Forwarding: If link lights remain orange, use the Fast Forward Time button in Packet Tracer to expedite STP convergence.

#NAT Logic: Remember that private IP addresses (RFC 1918) are non-routable on the public internet. The wireless router performs NAT to map multiple private internal addresses to a single public address provided by the ISP.

#Simulation Mode: When the event buffer is full, click "View Previous Events" to continue analyzing traffic flows.

##Learning Outcomes
After this exercise, you should have a clear understanding of:

How a home router acts as a gateway between private local networks and the public internet.

How NAT enables address conservation by allowing multiple devices to share a single public IP.

How to use simulation tools to troubleshoot and visualize protocol behavior.



