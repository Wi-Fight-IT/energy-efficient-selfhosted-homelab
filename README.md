# 🚀 Energy-Efficient Selfhosted Homelab
### Escaping the SaaS trap: Building an independent home server on refurbished hardware.

![TINY PC](https://github.com/user-attachments/assets/6d4535e5-5970-443a-badf-65833d69cf9a)

## 🎯 Project Target
A quick overview of what this repository and setup are all about:

* ☁️ **Cloud Independence:** Ditching paid SaaS subscriptions for a 100% self-hosted ecosystem.
* 🌱 **Eco-Friendly & Budget-Smart:** Repurposing a refurbished Lenovo Tiny PC and recycled laptop drives.
* 🔐 **Zero-Trust Security:** Secure, worldwide remote access without exposing home network ports.
* 💾 **Data Integrity:** Combining smart storage pooling with a bulletproof, multi-tier backup strategy.

---
## 1. Introduction & Motivation 🎯

In an era where data sovereignty is becoming increasingly important, the objective was set to create an independent cloud infrastructure. The primary focus was on replacing paid subscription models (SaaS) with a self-hosted solution.

**The core objectives of the project:**

* **Data Sovereignty:** Full control over personal data without dependence on Big Tech providers.
* **Cost Efficiency:** Utilization of refurbished enterprise hardware and consumer components.
* **Energy Efficiency:** Building a "silent & low power" system for 24/7 operation.
* **Scalability:** Leveraging container technology (Docker) for future applications and custom software development.

---
## 2. Hardware Infrastructure 🖥️

The core of the setup is a **Lenovo ThinkCentre M700 Tiny**. This specific class of device was chosen because it offers high performance with minimal power consumption and a tiny physical footprint.

**Bill of Materials (BOM):**

| Component | Specification | Role in System | Cost (approx.) |
| :--- | :--- | :--- | :--- |
| **Server** | Lenovo M700 Tiny (i3-6100T, 8GB RAM) – **Refurbished** | Host System | € 60.00 |
| **System Drive** | M.2 SATA SSD (250 GB) | OS (OpenMediaVault) & Config | € 25.00 |
| **Cache/App Drive** | Internal 2.5" SSD (250 GB) | Docker Containers & Databases | Already owned |
| **Storage Array** | 2x 1 TB HDD & 2x 500 GB HDD (recycled from old laptops) | Mass Storage (Data & Parity) | Already owned |
| **Backup Drive** | 1x 4 TB HDD (WD Electronics, external) – **Refurbished** | Drive for System & Data Backups | € 60.00 |
| **Connectivity** | Anker USpeed 7-Port Hub (12V/3A) – **Refurbished** | HDD Connection with Power Supply | € 23.00 |
| **Adapters** | Various USB-to-SATA Adapters | Interface HDD <> Server | € 9.00 |

---
## 3. Installation & Operating System ⚙️

The operating system of choice was **OpenMediaVault (OMV)**, a specialized Debian-based Linux distribution tailored for NAS applications.

**Deployment Process:**

* **Preparation:** Created a multi-boot USB drive using **Ventoy**. This allowed for flexible testing of various ISOs without the need to constantly re-flash the USB stick.
* **Installation:** OMV was installed directly onto the M.2 SSD. To avoid any confusion or data loss during disk partitioning, all other drives were physically disconnected during the installation process.
* **Network Configuration:** Initial setup was handled via DHCP. Access to the Web GUI was done via HTTP (automatic browser redirects to HTTPS had to be manually bypassed at first).

---
## 4. Troubleshooting: Resolving Hardware Conflicts 🔧

**The Problem:**
After connecting the external hard drives via the USB hub, some drives (specifically a 1 TB HDD) were not recognized by the system or sporadically disappeared (`No such device`). Other drives worked flawlessly on the exact same port.

**Diagnosis & Analysis:**
An analysis of the kernel logs (`dmesg`) revealed critical errors within the USB subsystem:

> `uas_eh_abort_handler reset SuperSpeed USB device`

The root cause was the chipset of the external USB enclosure being used. The controller was attempting to use the UAS protocol (USB Attached SCSI) to achieve higher transfer rates. However, the Linux kernel and/or the USB controller of the Tiny PC could not communicate stably with this specific chipset in UAS mode, leading to timeouts and resets.

**Solution (Kernel Quirks):**
Instead of replacing the hardware, a software-level workaround was implemented. The kernel was instructed via a "quirk" (exception) to disable the UAS protocol for this specific USB controller and fall back to the more stable `usb-storage` protocol.

1. Identification of the Vendor and Product ID using `lsusb`.
2. Creation of a configuration file for `modprobe` to make the setting persistent:

```bash
echo "options usb-storage quirks=152d:0583:u" > /etc/modprobe.d/fix-usb.conf
update-initramfs -u
```

**Result:** After a reboot, all hard drives were permanently and stably recognized and mounted.

---
## 5. Storage Architecture & Filesystems 💾

To combine data integrity with high performance, the storage was divided into two distinct zones (tiers):

### A. Application Level (Performance Tier)
The internal 2.5" SSD was formatted as **EXT4**.
* **Reason:** EXT4 provides maximum stability for the Docker overlay filesystem and relational databases (MariaDB), which have high I/O demands.
* **Structure:** Divided into `appdata` (persistent app data) and `docker_compose` (YAML files).

### B. Data Storage (Mass Storage Tier)
For the HDDs, a combination of **SnapRAID** and **MergerFS** was chosen. This setup is highly efficient for home servers, as it allows for mixing hard drives of different sizes and enables disk spin-downs (saving power).
* **SnapRAID (Parity):** A 1 TB hard drive acts as the parity drive, protecting the entire array against the failure of any single data disk.
* **MergerFS (Pooling):** The remaining data drives (1 TB + 2x 500 GB) were combined into a single logical drive. To the applications, this seamlessly appears as one continuous 2 TB hard drive.

---
## 6. Network Security & Remote Access 🔐

A server is only useful if it can be accessed. Since opening ports on a home router (port forwarding) poses a significant security risk, a **Zero-Trust** approach was chosen.

* **VPN via Tailscale (Subnet Router):** Tailscale (based on the WireGuard® protocol) was implemented as a Docker container and configured as a Subnet Router. The system operates securely behind the NAT firewall. All data traffic is end-to-end encrypted (E2E). As a pure coordination server, Tailscale itself only processes metadata, never the actual payloads. Combined with 2FA at the identity provider, this offers enterprise-grade security for the home network.
* **Reverse Proxy & SSL:** For local services that strictly require HTTPS (such as Vaultwarden), the **Nginx Proxy Manager (NPM)** is utilized. It manages internal routing and provisions local SSL certificates.

---
## 7. Container Architecture & App Ecosystem 🐳

To keep the system modular, maintainable, and portable, all applications are run as Docker containers. Management is handled via the OMV Compose plugin.

### Strategic Storage Allocation (Example: Nextcloud)
The separation of application data and user data is essential. The `docker-compose.yml` connects both storage tiers:

* The fast SSD hosts the app files (`/appdata/nextcloud_app`) and the database (`/appdata/nextcloud_db`).
* The large HDD pool stores the actual user uploads (`/nextcloud_data`).

### The Productive Service Ecosystem
The M700 Tiny has proven to be a true workhorse. Currently hosted services include:

* **Homepage:** My central start page and management dashboard for all services.
* **Nextcloud:** Private alternative to Google Drive / Dropbox.
* **Vaultwarden:** Bitwarden-compatible server for self-sovereign password management.
* **Nginx Proxy Manager:** Reverse proxy for managing local SSL certificates (e.g., for Vaultwarden).
* **Tailscale:** Zero-Trust VPN (Subnet Router) for secure, worldwide remote access without port forwarding on the home router.
* **AdGuard Home:** Network-wide ad and tracking blocker (DNS sinkhole).
* **Home Assistant:** The command center for smart home automation.
* **Jellyfin:** Personal, private media server for local streaming.
* **Invidious:** Private and ad-free YouTube frontend.
* **Mealie:** My self-hosted, digital recipe book.
* **PairDrop:** Open-source alternative to AirDrop for local file sharing.
* **OliveTin:** Web interface for one-click system and disk backups via an `rsync` script.
* **Ollama (WebGUI):** Local AI hosting (LLM running with 14B parameters). The compute load is offloaded to the desktop PC but seamlessly integrated into the server infrastructure.

---
## 8. Central Management & Monitoring 🎛️

The Docker-based dashboard **Homepage** (by benphelps) serves as the central start page for the entire home lab. It provides:

* **Single Pane of Glass:** Direct access to all hosted services, including the Ollama WebGUI.
* **Real-Time Metrics:** A direct API connection to the server visualizes CPU load, RAM usage, and the storage capacities of the SSDs and the MergerFS pool at a glance.

---
## 9. Backup Strategy & Automation 🛡️

An array (or SnapRAID) is **not** a backup. Therefore, a dedicated, multi-tier backup architecture was implemented on a separate, external 4 TB HDD to comprehensively protect both the base system and the user data:

* **System Backup (OMV Plugin):** To secure the host system at the lowest level, the official `openmediavault-backup` plugin is used. Every Sunday, it automatically creates a complete image of the OS drive. Should the M.2 SSD ever fail, the operating system can be fully restored in no time (bare-metal recovery).
* **Automated File Backups (`rsync`):** Complementing the system image, a custom `bash` script based on the proven `rsync` tool automatically backs up the Docker configurations (`appdata`) and the actual user data to the external drive every Wednesday and Sunday night.
* **On-Demand Backups via OliveTin:** Before making critical system changes, a "rollback" point must be created. Instead of logging in via SSH, **OliveTin** was integrated into the dashboard. A single click on the **"System Backup"** or **"Hard Drive Backup"** button securely triggers the respective scripts at the root level. This ensures an up-to-date snapshot of both the system and the data is always just one click away.

---
## 10. Conclusion and future ideas 🎯

This project proves that data sovereignty and a professional cloud infrastructure require neither expensive hardware nor monthly subscription fees. A used **Lenovo M700 Tiny** (approx. €60) was transformed into a powerful, energy-efficient home server.

**Key Learnings:**
* **Troubleshooting:** Hardware conflicts (USB/UAS) can be elegantly resolved at the software level through proper log analysis and kernel quirks.
* **Storage Management:** The combination of **EXT4** (app performance) and **MergerFS + SnapRAID** (flexibility & security) offers the best of both worlds.
* **Network Architecture:** A **Zero-Trust** approach using **Tailscale** as a subnet router guarantees secure, worldwide remote access without dangerous port forwarding.

The system runs flawlessly and, thanks to the Docker architecture and a 1 TB backup buffer, offers plenty of scalability for future projects. Escaping the "Big Tech" subscription trap has been successfully accomplished. 🚀
