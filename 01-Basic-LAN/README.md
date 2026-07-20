# CCNA Lab 01 - Basic LAN with VLSM

## Project Overview

This project demonstrates how to build and configure a basic LAN using Cisco Packet Tracer. The network is divided into two departments using VLSM.

## Network Topology

- IT Department: 192.168.10.0/26   50 host 
- HR Department: 192.168.10.64/27  25 host

## Devices Used

- Cisco 2911 Router
- Cisco Catalyst 2960 Switch
- 6 PCs 

## IP Addressing

| Department |      Network     |    Gateway    |
|------------|     ---------    |   ---------   |
| IT         | 192.168.10.0/26  | 192.168.10.1  |
| HR         | 192.168.10.64/27 | 192.168.10.65 |

## Verification

- Ping between devices
- Router interfaces verified
- Routing table verified
- ARP table verified

## Screenshots

The `screenshots` folder contains:

- topology.png
- ping-test.png
- show-ip-interface-brief.png
- show-ip-route.png
- show-arp.png

## Skills Learned

- VLSM Subnetting
- IPv4 Addressing
- Router Configuration
- Switch Configuration
- Basic LAN Troubleshooting

## Author

**Gamal Othman**