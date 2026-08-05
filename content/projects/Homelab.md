---
title: "Proxmox Home Lab & Networking Infrastructure"
date: 2026-07-24
draft: false
tags: ["Proxmox", "Networking", "HomeLab", "OPNsense"]
categories: ["Infrastructure"]
summary: "An overview of my self-hosted home lab environment built on Proxmox, featuring isolated VLANs, OPNsense routing, and containerized services."
---

As part of my continuous hands-on learning in IT, systems administration, and networking, I maintain a dedicated home lab infrastructure. Building and maintaining this environment allows me to experiment with enterprise-grade networking concepts, containerization, and automation in a production like setting.

---

![My Proxmox Server and Network Rack](/projects/ServerRack.jpeg)
HP EliteDesk, modem, eero AP, and PDU connected to an APC UPS for battery backup (not shown in picture)


## Hardware Architecture
* **Hypervisor Host:** HP EliteDesk (Intel Core i7-8700 vPro @ 3.2GHz, 32 GB RAM, 250GB SSD, 1TB HDD) running **Proxmox VE** as the primary Type-1 hypervisor.
* **Network Edge:** BOSGAME E5 11 Pro Mini PC (AMD Ryzen 5300U, 8GB DDR4, 256GB SSD, Dual 2.5 GbE LAN) running **OPNsense** for routing, firewall rules, and traffic segmentation.
* **Switching & Wireless:** Managed TP-Link switch with VLAN support paired with an eero Access Point.


---

## Software & Services Stack
The lab is designed with modularity and isolation in mind, leveraging virtual machines, Linux Containers (LXC), and Docker:

* **Containerization & Core Services:** Self-hosted productivity and media applications run inside isolated Docker containers, including **Vaultwarden** for password management and **Jellyfin** as the primary media server.
* **Network Routing & DNS:** **OPNsense** handles traffic routing alongside **Unbound** for DNS resolution. Local service naming are managed via **Nginx Proxy Manager** paired with **DuckDNS**.
![Custom OPNsense Router](/projects/OPNsenseRouter.jpeg)
![Custom OPNsense Router](/projects/CloseUpOPN.jpeg)
Close ups of custom OPNsense firewall/router

* **Secure Remote Access:** Built on **Tailscale** for zero-config mesh VPN access to the lab without needing to open inbound ports on the firewall. 
* **Dashboards & Management:** A centralized web portal (**Homepage**) acts as a single pane of glass for monitoring and launching all running services.
![8 Port Switch](/projects/TPLinkSwitch.jpeg)
Close up of my 8-Port Managed Switch and Patch Pannel
* **Network Segmentation (VLANs):** Traffic is split into distinct logical networks to separate IoT devices, guest traffic, management interfaces, and primary user devices for security best practices.
* **Experimental & AI Sandboxes:** Dedicated environments for spinning up test operating systems, running local LLMs using **Ollama**, and even hosting a local offline mirror of **Wikipedia**.
* **Automation:** Routine file organization and system maintenance tasks are automated using lightweight Python scripts.

---

![Full Setup](/projects/FullSetup.jpeg)

Full setup including my 3D printer and custom built 4-bay NAS running TrueNAS. Future posts will detail setting up the homelab and my experiences with 3D printing.


## Why This Matters
Maintaining a home lab bridges the gap between theoretical knowledge and real-world troubleshooting. From configuring firewall rules and debugging container bridge networks to managing storage pools, this environment serves as my playground for mastering infrastructure-as-code, virtualization, and modern IT workflows.