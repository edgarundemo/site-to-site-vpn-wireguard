# 🔒 Site-to-Site VPN Infrastructure with WireGuard & Linux Gateways

![WireGuard](https://img.shields.io/badge/WireGuard-00599C?style=for-the-badge&logo=WireGuard&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=VirtualBox&logoColor=white)

## 📌 Description
This project demonstrates the design, deployment, and validation of a secure **Site-to-Site Virtual Private Network (VPN)** interconnecting two isolated virtual networks using **WireGuard** as the cryptographic tunnel protocol and **Kali Linux** instances configured as edge network gateways/routers.

The architecture ensures transparent, end-to-end encrypted communication between geographically separated branch networks without requiring individual host-level VPN clients.

---

## 📐 Network Topology & Architecture

```text
       [ Site A LAN ]                                            [ Site B LAN ]
     (192.168.10.0/24)                                        (192.168.20.0/24)
             │                                                        │
             ▼                                                        ▼
  +--------------------+                                    +--------------------+
  |  Gateway Site A    | <====== Encrypted WireGuard =====> |  Gateway Site B    |
  |   (Kali Linux)     |          UDP Tunnel (51820)       |   (Kali Linux)     |
  |  WAN: 192.168.1.151|                                    |  WAN: 192.168.1.150|
  |  VPN: 10.0.0.1/24  |                                    |  VPN: 10.0.0.2/24  |
  +--------------------+                                    +--------------------+