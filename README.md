# 🌐 Secure Enterprise Network Design

### 📘 Course Project: TCN6213-COMPUTER NETWORKS

[![Tool: Packet Tracer](https://img.shields.io/badge/Tool-Cisco_Packet_Tracer-1BA0D7?style=for-the-badge&logo=cisco)](https://www.netacad.com/)
[![Course: Semester 6](https://img.shields.io/badge/Course-Semester_6-blueviolet?style=for-the-badge)]()

## 📡 Project Overview
The **Secure Enterprise Network Design** is an extensive topology blueprint addressing the networking needs of a multi-branch corporate entity. Simulated entirely within Cisco Packet Tracer, the topology ensures fault-tolerant internal communications securely segmented into functional departments with strict access hierarchies.

## 🔒 Key Features
*   **Advanced Subnetting (VLSM):** Maximized IP allocation efficiency across multiple segmented remote branches.
*   **Traffic Segmentation (VLANs & Inter-VLAN Routing):** Complete isolation between distinct departmental data traffic (e.g., HR vs. IT vs. Sales).
*   **Dynamic Routing (OSPF):** Implementing robust, self-healing path selection between enterprise core routers.
*   **Stateful Security (ACLs & Firewalls):** Hardened perimeter security, mitigating unauthorized inbound remote access while permitting crucial business traffic.

## 🖥️ Tech Stack
*   **Network Simulator:** Cisco Packet Tracer
*   **Core Concepts:** IPv4/IPv6 Routing, Switches/Routers, Access Control Lists (ACL), OSPF, VLANs

## 📷 Topology Screenshots

![Network Layout](media/network_topology.png)
*Figure 1: Full-scale view of the corporate branch topology, illustrating routers, managed switches, and end devices.*

![Simulation Segment 1](media/network_sim1.png)
*Figure 2: In-depth view at a localized departmental subnet highlighting switch configurations.*

![Simulation Segment 2](media/network_sim2.png)
*Figure 3: Core routing configurations running dynamic protocols for high availability.*

## 📂 Project Structure
```text
Enterprise_Network_Design/
├── simulation/     # Cisco Packet Tracer files (.pkt / .pka)
├── configs/        # Text backups of terminal router & switch startup configs
├── docs/           # Addressing tables and security requirement manifests
└── assets/         # Topology renders and screenshots
```

## ⚙️ Installation & Setup
1. Ensure **Cisco Packet Tracer** (version 8.x or above) is installed on your local machine.
2. Clone the repository.

## 🔌 How to Run
1. Launch Cisco Packet Tracer.
2. Open the primary topology simulation file located in the `simulation/` directory.
3. Access the CLI of any router or switch to review protocols, or use the Simulation tools to monitor ICMP/TCP traffic flows across segments.
