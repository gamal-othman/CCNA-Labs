# CCNA Lab 01 – Basic LAN with VLSM

**Level:** CCNA

**Category:** LAN Configuration

**Software:** Cisco Packet Tracer 8.x

**Status:** ✅ Completed

---

# 📖 Overview

This lab demonstrates how to build and configure a basic Local Area Network (LAN) using Cisco Packet Tracer. The network is divided into two departments using Variable Length Subnet Masking (VLSM) to efficiently allocate IP addresses.

---

# 🎯 Objectives

- Design a basic LAN topology.
- Configure router interfaces.
- Configure switch connectivity.
- Apply VLSM subnetting.
- Assign IPv4 addresses.
- Verify network connectivity.
- Practice Cisco IOS CLI commands.

---

# 🗺️ Network Topology

![Topology](screenshots/topology.png)

---

# 🌐 IP Addressing Plan

| Department | Network | Prefix | Default Gateway |
|------------|---------|---------|-----------------|
| IT Department | 192.168.10.0 | /26 | 192.168.10.1 |
| HR Department | 192.168.10.64 | /27 | 192.168.10.65 |

---

# 🖥️ Devices Used

| Device | Quantity |
|---------|----------|
| Cisco 2911 Router | 1 |
| Cisco Catalyst 2960 Switch | 1 |
| PCs | 6 |

---

# ⚙️ Technologies Used

- IPv4 Addressing
- VLSM
- Cisco IOS CLI
- Basic LAN Configuration

---

# 🛠️ Configuration Tasks

- Configure router hostname.
- Configure router interfaces.
- Configure switch connectivity.
- Assign IP addresses.
- Configure default gateways.
- Save device configurations.

---

# 🧪 Verification

## Ping Test

Successful communication between devices.

![Ping Test](screenshots/ping-test.png)

---

## Interface Status

Router interfaces are operational.

![Show IP Interface Brief](screenshots/show-ip-interface-brief.png)

---

## Routing Table

Routing table verification.

![Show IP Route](screenshots/show-ip-route.png)

---

## ARP Table

ARP table verification.

![Show ARP](screenshots/show-arp.png)

---

# 📚 Cisco IOS Commands Used

```bash
enable
configure terminal

hostname R1

interface GigabitEthernet0/0
ip address
no shutdown

show ip interface brief
show ip route
show arp

copy running-config startup-config
```

---

# ✅ Skills Practiced

- IPv4 Addressing
- VLSM Subnetting
- Router Configuration
- Switch Configuration
- Cisco IOS CLI
- Network Verification
- Basic LAN Troubleshooting

---

# 📁 Project Structure

```text
01-Basic-LAN/
│
├── Basic-LAN.pkt
├── README.md
└── screenshots/
    ├── topology.png
    ├── ping-test.png
    ├── show-ip-interface-brief.png
    ├── show-ip-route.png
    └── show-arp.png
```

---

# 👨‍💻 Author

**Gamal Othman**

⭐ This project is part of my **CCNA Hands-on Labs** series built using Cisco Packet Tracer.