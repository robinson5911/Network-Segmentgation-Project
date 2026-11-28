# Enterprise Network Design & High Availability 

## Project Overview Designed and implemented a redundant Layer 2/Layer 3 network using Cisco Packet Tracer. The project ensures high availability through Spanning Tree Protocol (STP) and provides secure inter-departmental routing. 

## Technologies Implemented 
* VLANs: Isolated Sales (VLAN 10) and HR (VLAN 20) for security.
* Inter-VLAN Routing: Deployed Router-on-a-Stick (802.1Q encapsulation) for cross-department communication.
* Spanning Tree Protocol (STP): Configured SW1 as the Root Bridge to eliminate Layer 2 loops and prevent broadcast storms. 
*  High Availability: Created a redundant link between access switches; tested cable failure to verify automatic STP failover. 

## Proof of Work 
* Verified cross-VLAN communication (PC1 to PC3) via ICMP.
* Confirmed STP blocked the redundant port using show spanning-tree.
* Failover Test: Disconnected the primary link; network traffic automatically rerouted with zero manual intervention.
