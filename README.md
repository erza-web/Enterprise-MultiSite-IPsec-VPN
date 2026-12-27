Enterprise Multi-Site Network Infrastructure & Cybersecurity Architecture


Overview

This project implements a complete, secure, and redundant multi-site enterprise network connecting a main Campus (CORE) to a remote Branch office (BRANCH) over a simulated WAN/Internet backbone in Cisco Packet Tracer. It integrates Layer 2/Layer 3 high availability, dynamic routing, network services, firewalling via Access Control Lists (ACLs), and encrypted Site-to-Site IPsec VPN tunneling.

Architecture & Technical Implementation


A. Core Infrastructure & High Availability

• VLAN Segmentation & Trunking: Segmented Campus traffic across access switches (SWA1, SWA2) using 802.1Q access and trunk ports:
	• VLAN 2 – Human Resources (RH)
	• VLAN 3 – Marketing (MKT)
	• VLAN 4 – Sales (SALE)
	• VLAN 5 – Information Technology (IT)
• Spanning Tree Load Balancing & EtherChannel: Configured STP root bridge load balancing across distribution multilayer switches (FEDE1, FEDE2, Cisco 3560-24PS) and aggregated redundant uplinks using LACP, PAgP, and static port-channels (Po1–Po4).
• Inter-VLAN Routing & Single-Area OSPF: Enabled Layer 3 routing with Switched Virtual Interfaces (SVIs) and configured single-area OSPF across the distribution switches and core router (CORE).

B. Network Services & Gateway Redundancy

• Centralized DHCP: Configured FEDE1 as the DHCP server dynamically assigning IP addressing across all Campus VLANs.
• First Hop Redundancy (HSRP Load Balancing): Deployed HSRP between FEDE1 and FEDE2 with load balancing across VLANs to eliminate single points of failure.
• Static NAT: Configured Static NAT mapping the internal INTRANET server (192.168.8.254) to the public IP address 1.1.10.100.

C. Network Security & Access Control Policies (ACLs)

• Management Plane Protection (Standard ACL): Restricted administrative access (SSH/Telnet/VTY) on intermediate network devices exclusively to the IT department (VLAN 5).
• Internal Segmentation (Extended ACL): Blocked unauthorized traffic from the HR network (VLAN 2) toward the internal INTRANET server.
• Outbound Application Filtering (Extended ACL): Blocked HTTP, HTTPS, and FTP traffic originating from the Marketing network (VLAN 3) toward the Internet.

D. Advanced Cryptographic Security

• Site-to-Site IPsec VPN: Established an encrypted IPsec VPN tunnel between the Campus gateway (CORE, Cisco 2911) and the remote office router (BRANCH, Cisco 2911) across public transit links (199.1.1.0/29 and 200.1.1.0/30) to ensure confidentiality and integrity for inter-site traffic (LAN1 172.16.1.0/24 and LAN2 172.16.2.0/24).

Tools & Technologies

• Platform: Cisco Packet Tracer (Cisco 2911 Routers, Cisco 3560-24PS Multilayer Switches, Cisco 2960-24TT Access Switches)
• Security & Networking Protocols: IPsec VPN, Standard & Extended ACLs, Static NAT, HSRP, Single-Area OSPF, 802.1Q VLANs, STP Load Balancing, EtherChannel (LACP/PAgP), DHCP.
