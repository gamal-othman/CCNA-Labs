# CCNA Lab 03 – Dynamic Routing with RIPv2

**Level:** CCNA

**Category:** Dynamic Routing

**Software:** Cisco Packet Tracer 8.x

**Status:** ✅ Completed

---

# 📖 Overview

This lab demonstrates the implementation of **Dynamic Routing using RIPv2** between three Cisco routers connected through multiple LANs and WAN links.

The network uses **Variable Length Subnet Masking (VLSM)** to efficiently allocate IP addresses while enabling automatic route exchange through the RIP version 2 routing protocol.

---

# 🎯 Objectives

- Design a network using VLSM.
- Configure three Cisco routers.
- Configure router interfaces.
- Implement Dynamic Routing using RIPv2.
- Disable automatic route summarization.
- Configure Passive Interface for LAN interfaces.
- Verify end-to-end connectivity.
- Practice Cisco IOS CLI commands.

---

# 🗺️ Network Topology

![Topology](screenshots/topology.png)

---

# 🌐 IP Addressing Plan

| Network | Subnet | Prefix | Default Gateway |
|----------|---------|---------|-----------------|
| LAN1 | 192.168.30.0 | /26 | 192.168.30.1 |
| LAN2 | 192.168.30.64 | /27 | 192.168.30.65 |
| LAN3 | 192.168.30.96 | /28 | 192.168.30.97 |
| WAN1 (R1 ↔ R2) | 192.168.30.112 | /30 | N/A |
| WAN2 (R1 ↔ R3) | 192.168.30.116 | /30 | N/A |
| WAN3 (R2 ↔ R3) | 192.168.30.120 | /30 | N/A |

---

# 🖥️ Devices Used

| Device | Quantity |
|---------|----------|
| Cisco 2911 Router | 3 |
| Cisco 2960 Switch | 3 |
| PCs | 7 |

---

# ⚙️ Technologies Used

- IPv4 Addressing
- VLSM
- Dynamic Routing
- RIPv2
- Passive Interface
- Cisco IOS CLI

---

# 🛠️ Configuration Tasks

- Configure hostnames.
- Configure router interfaces.
- Assign IP addresses.
- Configure default gateways on PCs.
- Enable RIPv2.
- Disable Auto Summarization.
- Configure Passive Interfaces.
- Save router configurations.

---

# 🧪 Verification

## Ping Test

Successful communication between all LANs.

![Ping Test](screenshots/ping-test.png)

---

## Routing Table

RIPv2 successfully learned remote networks.

![Routing Table](screenshots/show-ip-route.png)

---

## RIP Configuration

RIPv2 configuration verification.

![RIP Protocol](screenshots/show-ip-protocols.png)

---

## Interface Status

All configured interfaces are operational.

![Interface Brief](screenshots/show-ip-interface-brief.png)

---

# 📚 Cisco IOS Commands Used

```bash
enable
configure terminal

interface GigabitEthernet
ip address
no shutdown

router rip
version 2
no auto-summary
network 192.168.30.0
passive-interface GigabitEthernet0/0

show ip interface brief
show ip route
show ip protocols

copy running-config startup-config
```

---

# ✅ Skills Practiced

- IPv4 Addressing
- VLSM
- Dynamic Routing
- RIPv2 Configuration
- Passive Interface
- Route Advertisement
- Routing Table Verification
- End-to-End Connectivity Testing
- Cisco IOS CLI

---

# 📁 Project Structure

```
03-Dynamic-Routing-RIPv2/
│
├── 03-Dynamic-Routing-RIPv2.pkt
├── README.md
└── screenshots/
    ├── topology.png
    ├── ping-test.png
    ├── show-ip-route.png
    ├── show-ip-protocols.png
    └── show-ip-interface-brief.png
```

---

# 👨‍💻 Author

**Gamal Othman**

⭐ This project is part of my **CCNA Hands-on Labs** series built using Cisco Packet Tracer.