# 🏫 Campus Network Project

This project is a **Campus Network Design & Configuration** for a university or college environment, aimed at providing efficient, secure, and scalable networking for students, staff, and administration.

---

## 📌 Project Overview
The project covers the design, simulation, and configuration of a complete campus network using **Cisco Packet Tracer** (or real hardware). It includes:
- Core network backbone
- Distribution and access layers
- VLAN segmentation for different departments
- Inter-VLAN routing
- Internet connectivity with firewall security

---

## 🛠 Tools & Technologies
- **Cisco Packet Tracer** for network simulation
- **Cisco Routers & Switches** (Layer 2 & Layer 3)
- **Ethernet & Fiber Optic** cabling
- **Static & Dynamic Routing Protocols** (RIP, OSPF, EIGRP)
- **ACLs (Access Control Lists)** for security

---

## 📐 Network Design
The network is divided into multiple VLANs:
- VLAN 10: Administration
- VLAN 20: Teachers
- VLAN 30: Students
- VLAN 40: Library
- VLAN 50: Server Room

**Routing Protocol:** OSPF (Open Shortest Path First) for dynamic routing between VLANs.

---

## ⚙️ Configuration Steps
1. **Create VLANs** on the core and distribution switches.
2. **Assign IP addresses** to VLAN interfaces.
3. **Configure trunk links** between switches.
4. **Set up OSPF** for inter-VLAN communication.
5. **Apply ACLs** to restrict access where necessary.
6. **Test connectivity** between all devices.

---

## 📂 File Structure

---

## 📊 Network Topology
![Campus Network Topology](diagrams/topology.png)

---

## 📜 License
This project is open-source under the MIT License. Feel free to use and modify for educational purposes.

---

## ✍️ Author
- **Name:** Your Name
- **GitHub:** [your-username](https://github.com/your-username)
