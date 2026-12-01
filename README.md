# Small Office Network Design

## Project Overview
Designed and implemented a small office network using Cisco Packet Tracer.

## Technologies Used
- Cisco Packet Tracer
- Cisco IOS CLI
- VLAN
- 802.1Q Trunking
- Router-on-a-Stick
- IPv4 Static Addressing

## Network Architecture

Three departments were configured:

| Department | VLAN ID | Network |
|---|---|---|
| HR | 10 | 192.168.10.0/24 |
| Finance | 20 | 192.168.20.0/24 |
| IT | 30 | 192.168.30.0/24 |

## Implementation
- Created and configured three VLANs.
- Assigned switch access ports.
- Configured an 802.1Q trunk.
- Configured Router-on-a-Stick.
- Assigned static IP addresses to six PCs.
- Tested intra-VLAN and inter-VLAN connectivity.

## Testing
Verified communication between different departmental networks using ICMP ping tests.

## Project Files
- `Small_Office_Network_Design.pkt` – Packet Tracer simulation.
- `Screenshots/` – Configuration and testing evidence.
