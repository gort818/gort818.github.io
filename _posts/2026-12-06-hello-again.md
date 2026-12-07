---
layout: post
title: Hello again!
categories: [linux, server, self-hosting, homelab]
---

## Hello again!

It has been a long time since I posted anything, and there is a good reason for that which I will write about in my next post.

I never got to finish writing up my server series.

---

I lost all the little details, so let's do a list:

1. Main Server Specs:
   - Fedora Server on a 1TB NVMe (wanted to try out the Fedora ecosystem)
   - AMD Ryzen 7900X (old chip from my gaming PC)
   - 32GB of RAM 6000MHz CL32
   - Jonsbo NAS case with 3x 4TB HDDs
2. Second Server Specs:
   - Lenovo ThinkCentre M720q with an i5
   - Added a PCIe 2.5Gb Ethernet port

---

So what am I using them for???  
Nothing that interesting.

On the main server, I am hosting:

- An [Immich](https://immich.app/) container to host all my photos (running with Podman)
- A [BentoPDF](https://www.bentopdf.com/) container for my wife and me to edit PDFs locally — it has a ton of options, worth checking out
- A Samba share for my wife's work
- An NFS share for my personal backups
- Red Hat VM
- AlmaLinux VM
- Ubuntu Server VM

On the secondary server, I am hosting:

- [WireGuard VM](https://www.wireguard.com/) VPN for accessing my network remotely
- [Pi-hole Container](https://pi-hole.net/) for blocking all those nasty ads
- A Valheim game server
- [NUT server](https://networkupstools.org/) (Network UPS Tools) to configure my UPS so if power goes down, it will automatically shut down both servers when the battery reaches 20%
- [NPM container](https://nginxproxymanager.com/) for reverse proxy and SSL on my home network

That is all for now, see you next time!
