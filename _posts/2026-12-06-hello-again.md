---
layout: post
title: Well I had an accident
categories: [linux, server]
---

## Hello again!

It has been a long time since I posted anything, and there is a good reason for that.
I Injured my right hand severely, with make a post about that later.

I never got to finish writing up my server series.

---

I lost all the little details, so let's do a list:

1. **Main Server Specs:**
   - **OS & Storage:** Fedora Server on a 1TB NVMe (wanted to try out the Fedora ecosystem)
   - **CPU:** AMD Ryzen 7900X (old chip from my gaming PC)
   - **RAM:** 32GB 6000MHz CL32
   - **Case & Drives:** Jonsbo NAS case with 3x 4TB HDDs
2. **Second Server Specs:**
   - **System:** Lenovo ThinkCentre M720q with an i5
   - **Networking:** Added a PCIe 2.5Gb Ethernet port

---

**So what am I using them for???**  
Nothing that interesting.

**On the main server, I am hosting:**

- **[Immich](https://immich.app/):** Container to host all my photos (running with Podman)
- **[BentoPDF](https://www.bentopdf.com/):** Container for my wife and me to edit PDFs locally — it has a ton of options, worth checking out
- **Samba share:** For my wife's work
- **NFS share:** For my personal backups
- **VMs:** Red Hat, AlmaLinux, and Ubuntu Server

**On the secondary server, I am hosting:**

- **[WireGuard](https://www.wireguard.com/) VM:** VPN for accessing my network remotely
- **[Pi-hole](https://pi-hole.net/) Container:** For blocking all those nasty ads
- **Valheim:** Dedicated game server
- **[NUT Server](https://networkupstools.org/):** (Network UPS Tools) to configure my UPS so if power goes down, it will automatically shut down both servers when the battery reaches 20%
- **[NPM](https://nginxproxymanager.com/) Container:** For reverse proxy and SSL on my home network
