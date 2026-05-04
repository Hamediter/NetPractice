*This project has been created as part of the 42 curriculum by [Hamediter].*

# 🌐 NetPractice - Networking Fundamentals

<p align="center">
  <img src="https://img.shields.io/badge/Score-100%2F100-success?style=for-the-badge&logo=42" alt="Score">
  <img src="https://img.shields.io/badge/Topic-Networking-blue?style=for-the-badge" alt="Networking">
</p>

## 📝 Description
**NetPractice** is a 42 project focused on the practical application of networking concepts. Unlike other projects, it consists of a series of complex network configuration puzzles that must be solved in a simulated environment.

*Note: This repository contains the documentation of the concepts mastered, as the project was a live exercise.*

### Key Skills Demonstrated
- **IP Addressing:** Configuring IPv4 addresses and understanding public vs. private ranges.
- **Subnetting:** Mastering CIDR notation (e.g., `/24`, `/28`) and calculating subnet masks.
- **Routing:** Setting up default gateways and ensuring connectivity between different subnets.
- **Troubleshooting:** Identifying IP conflicts and routing loops.

---

## 🏗️ Concepts Explored

### 1. IPv4 & Subnet Masks
Understanding how a 32-bit address is divided into a **Network ID** and a **Host ID**. I learned how to calculate the number of available hosts for any given mask.

### 2. The Routing Process
I practiced how packets travel from one interface to another through a router, and how a **Routing Table** determines the next hop.

### 3. TCP/UDP Protocols
Differentiating between reliable (TCP) and fast (UDP) transmissions and how they operate within a network stack.

---

## 🛠️ Why this matters
Mastering these concepts is crucial for any developer working on:
- **Backend Development:** Understanding how servers communicate.
- **DevOps/SRE:** Managing infrastructure and cloud environments (AWS/GCP/Azure).
- **Security:** Understanding how firewalls and access lists (ACLs) function.

---

## 📚 Resources
- [Cisco Networking Academy](https://www.netacad.com/)
- [Subnet Mask Cheat Sheet](https://www.pantz.org/software/tcpip/subnetmask.html)

### AI Usage
AI was used to:
- **Clarify mask calculations:** Helping to visualize the binary conversion of masks like `255.255.255.240`.
- **Documentation:** Summarizing the networking concepts for this README.
