# CCNA Lab 02 - Static Routing with VLSM

> **Level:** CCNA  
> **Category:** Routing  
> **Software:** Cisco Packet Tracer 8.x  
> **Status:** ✅ Completed

---

# 📖 Overview

This lab demonstrates the implementation of **Static Routing** between two remote LANs connected through two Cisco 2911 routers.

The network uses **Variable Length Subnet Masking (VLSM)** to efficiently allocate IP addresses based on the required number of hosts.

---

# 🎯 Objectives

- Design an IP addressing scheme using VLSM.
- Configure router interfaces.
- Configure static routes.
- Verify end-to-end connectivity.
- Practice Cisco IOS CLI commands.

---

# 🗺️ Network Topology

![Topology](screenshots/topology.png)

---

# 🧩 Network Addressing

|      Segment      |   Network Address    | Prefix | Default Gateway |
|-------p-----------|----------------------|--------|-----------------|
|  Head Office LAN  |     192.168.20.0     |   /28  |   192.168.20.1  |
| Branch Office LAN |     192.168.20.16    |   /29  |   192.168.20.17 |
|      WAN Link     |     192.168.20.24    |   /30  |        N/A      |

---

# 🖥️ Devices Used

|       Device      | Quantity |
|-------------------|----------|
| Cisco 2911 Router |     2    |
| Cisco 2960 Switch |     2    |
|        PCs        |     5    |

---

# ⚙️ Router Configuration

## Router R1

```bash
hostname R1

interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.240
 no shutdown

interface GigabitEthernet0/0
 ip address 192.168.20.25 255.255.255.252
 no shutdown

ip route 192.168.20.16 255.255.255.248 192.168.20.26
```

---

## Router R2

```bash
hostname R2

interface GigabitEthernet0/1
 ip address 192.168.20.17 255.255.255.248
 no shutdown

interface GigabitEthernet0/0
 ip address 192.168.20.26 255.255.255.252
 no shutdown

ip route 192.168.20.0 255.255.255.240 192.168.20.25
```

---

# 🔍 Verification

## Interface Status

### Router R1

![R1 Interface Brief](screenshots/r1-show-ip-interface-brief.png)

### Router R2

![R2 Interface Brief](screenshots/r2-show-ip-interface-brief.png)

---

## Routing Tables

### Router R1

![R1 Routing Table](screenshots/r1-show-ip-route.png)

### Router R2

![R2 Routing Table](screenshots/r2-show-ip-route.png)

---

## Connectivity Test

Successful communication between hosts located in different LANs.

![Ping Test](screenshots/ping-test.png)

---

# 📚 Verification Commands

|          Command        |        Description        |
|-------------------------|---------------------------|
| show ip interface brief | Verify interface status   |
| show ip route           | Display routing table     |
| ping                    | Test network connectivity |

---

# 📝 Learning Notes

- Implemented VLSM to optimize IP address allocation.
- Configured static routes for inter-network communication.
- Verified routing tables using `show ip route`.
- Tested connectivity between different LANs.
- Practiced basic Cisco IOS configuration commands.

---

# 🎯 Skills Practiced

- IPv4 Addressing
- VLSM
- Static Routing
- Cisco IOS CLI
- Troubleshooting
- Network Verification

---

# 📁 Project Structure

```text
02-Static-Routing-VLSM/
│
├── 02-Static-Routing-VLSM.pkt
├── README.md
└── screenshots/
    ├── topology.png
    ├── r1-show-ip-interface-brief.png
    ├── r2-show-ip-interface-brief.png
    ├── r1-show-ip-route.png
    ├── r2-show-ip-route.png
    └── ping-test.png
```

---

# 🚀 Key Takeaways

- Static routes are manually configured by the network administrator.
- The next-hop address must point to the neighboring router.
- VLSM allows efficient utilization of IPv4 address space.
- Routing tables should always be verified after configuration.

---

# 👨‍💻 Author

**Gamal Othman**

---

⭐ This project is part of my **CCNA Hands-on Labs** series built using Cisco Packet Tracer.