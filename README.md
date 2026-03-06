# Raspberry Pi 3: Network-Wide DNS Sinkhole and NAS

A project focused on repurposing a legacy Raspberry Pi 3 Model B to serve as a network-wide ad blocker (Pi-hole) and a lightweight Network Attached Storage (NAS) server.

## Motivation
The goal of this project was to improve digital privacy and network performance by:
* Reducing exposure to invasive advertisements and trackers.
* Decreasing bandwidth consumption by blocking ads at the DNS level.
* Creating a low-power, centralized local storage solution for personal files.

## Strategic Pivot: Targeted Protection
Initially, the project aimed to configure the Mercusys Halo 7500 mesh system at the router level. However, I pivoted to a device-specific configuration for the following reasons:
* **Stability:** Avoided a single point of failure where a Pi-hole outage would disconnect the entire household.
* **Granular Control:** Allowed for aggressive blocklist testing on personal devices without disrupting other users.
* **Router Limitations:** Bypassed the simplified DHCP/DNS settings of the proprietary mesh interface.

## Implementation Roadmap

### 1. Headless OS Installation
* **OS:** Raspberry Pi OS Lite (64-bit).
* **Setup:** Utilized the Raspberry Pi Imager advanced settings to pre-configure Wi-Fi and enable SSH. This enabled a completely headless setup, bypassing the need for a physical keyboard or monitor during the initial boot.

### 2. Pi-hole Deployment
* **Installation:** Executed via the automated Pi-hole install script.
* **Configuration:** Assigned a static IP to the Pi to ensure DNS resolution remained consistent across the network.

### 3. NAS Configuration
* **Service:** Configured Samba (SMB) for cross-platform file sharing.
* **Storage:** Mounted external media to `/mnt/nasdrive` with automated mounting via `/etc/fstab`.

## Troubleshooting and Technical Hurdles

### Input Hardware Barriers
During the initial boot, a Bluetooth keyboard was used. Since the Bluetooth stack requires an active OS to pair, the system was unreachable. This was resolved by switching to a headless deployment strategy using SSH from the start.

### Keyboard Layout and Authentication
Authentication failures occurred during early SSH sessions. The issue was traced to the terminal defaulting to a UK keyboard layout, which mismatched specific symbols in the password. The layout was corrected via the `passwd` utility, and administrative tasks were performed using `sudo` to ensure proper file permissions.

## Learning Points

### Networking and DNS
* **DNS Sinkholing:** Understanding how returning a null IP (0.0.0.0) for ad domains prevents content from reaching the client.
* **Static vs. Dynamic IPs:** The critical importance of static addressing for network infrastructure services.

### System Administration
* **Headless Management:** Gained proficiency in managing remote Linux systems via SSH.
* **Resource Constraints:** Learned to manage services on a Pi 3, recognizing the hardware bottlenecks of the shared USB 2.0 and Ethernet bus.

## File Structure and Backups
* `smb.conf`: Backup of the Samba configuration for the NAS shares.
* `setup_log.txt`: Detailed commands used during the installation process.

![IMG_6384](https://github.com/user-attachments/assets/3a0170a9-52bb-42e3-b515-59235ac4e0a1)
<img width="1245" height="1028" alt="Screenshot 2026-03-06 at 4 55 14 PM" src="https://github.com/user-attachments/assets/72f62188-8321-49c1-a86b-6f725438beb1" />
