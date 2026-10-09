# Lab 1: Proxmox Installation & Configuration Guide

**Authors:** Group 1
**Date:** October 9, 2026

## Introduction

This document explains how to set up our virtual infrastructure using pfSense and Proxmox VE. The goal is to configure a firewall and a hypervisor to host virtual machines (VMs) with internet access, in an isolated network.

## 1. Jump Server Access

Because we are Group 1 (groups 1 to 5), we connect to our management environment using a jump server.

- **Action:** Connect via Remote Desktop Protocol (RDP) to `193.190.65.82:33891`.
- **Credentials:** Username `stu01` / Password `Test1234!`.
- **Security Step:** Change the default password immediately after the first login.

## 2. pfSense Firewall Setup

The firewall routes traffic between our isolated VM network and the outside world.

### 2.1 Preparation & Installation

- **Start VM:** Access `https://hyp-01.lab.ephec-ti.be` from any computer and start the VM named `fwns0101`.
- **Identify Interfaces:** In the Proxmox Hardware tab, note the MAC addresses of the three network interfaces (connected to stuWan, stuMgm, and stuVmNet).
- **Install pfSense:** Go to the Console tab and follow the Netgate installer.
- **WAN Configuration:** During installation, select the interface matching the stuWan MAC address.
  - IP Address: `172.31.90.1/24` (Static)
  - Gateway: `172.31.90.254`
  - DNS: `172.31.90.254`
- Do not configure the LAN interface during this step.

### 2.2 Post-Installation (CLI)

After reboot, use the CLI menu to assign the remaining interfaces:

- **LAN (Management):** Assign the interface connected to stuMgm. Set its IP to `172.31.80.201/24`.
- **OPT1 (VM Network):** Assign the interface connected to stuVmNet.
- **Important:** Do not enable DHCP on any interface yet.

### 2.3 Web Interface Configuration (GUI)

Connect to the pfSense GUI from the jump server at `https://172.31.80.201` (default credentials: `admin` / `pfsense`).

- **Rename Interfaces:** For better understanding, rename LAN to MGM and OPT1 to VMNet.
- **Create VLAN:** To isolate our traffic from other groups, we need a VLAN.
  - Go to Interfaces > Assignments > VLANs.
  - Create a VLAN with tag `10` (Group ID 1 + 0) on the parent interface VMNet.
- **Assign VLAN:** In Interfaces > Assignments, add the new VLAN as a new interface (OPT2).
- **Configure OPT2 (Gateway):**
  - Enable the interface.
  - Set the IP address to `10.1.0.254/24`. This IP is the gateway for our future VMs.
- **Firewall Rules:** Go to Firewall > Rules > OPT2 and add an "allow any/any" rule. Without this, VMs won't be able to reach the internet.
- **DHCP Server:** Go to Services > DHCP Server > OPT2 and enable it. Set a range (e.g., `10.1.0.100` to `10.1.0.200`).

## 3. Proxmox Hypervisor Installation

Proxmox will host our virtual machines.

### 3.1 Installation Process

1. **Start VM:** Start `hyps0101` on `https://hyp-01.lab.ephec-ti.be`.
2. **MAC Check:** Note the MAC address of the interface connected to stuMgm.
3. **Install:** Choose the graphical installation and select the 8GB disk.
4. **Network Settings:** Select the interface matching the stuMgm MAC address.
   - FQDN: `hyps0101.lab.ephec-ti.be`
   - IP Address: `172.31.80.1/24`
   - Gateway & DNS: `172.31.80.254`
5. Ignore the low disk space warning.

### 3.2 Configuration via Web GUI

Access Proxmox at `https://172.31.80.1:8006` from the jump server.

**1. Network Bridge (Virtual Switch):**

- Go to Network and create a Linux Bridge named `vmnets`.
- Link it to the physical port connected to stuVmNet.
- Enable VLAN aware.
- Do not assign an IP address. This bridge acts as a switch for VMs to communicate through stuVmNet.

**2. Storage Setup:**

- Go to Disks > ZFS.
- Create a ZFS pool named `ZFS` in RAID 1 (Mirror) using the two remaining disks (not the 8GB one). This provides data redundancy if one disk fails.

**3. Download ISO:** Under the local storage, go to ISO Images and download a Debian "netinst" image via URL.

## 4. Validation and Testing

### 4.1 Network Validation

Before creating a VM, verify the VLAN configuration:

- In Proxmox Network, create a Linux VLAN named `vmnets.10`.
- Give it the IP `10.1.0.253/24`. Apply configuration.
- Open the Proxmox Shell and type: `ping 10.1.0.254`.
- **Success:** If the ping works, the Proxmox host can reach the pfSense gateway.
- **Security Step:** Delete the IP address from `vmnets.10` immediately to avoid exposing the management interface.

### 4.2 VM Deployment

Create a VM using the downloaded Debian ISO.

- **Disk:** 8GB, VirtIO Block on the ZFS storage.
- **Network:** Select the `vmnets` bridge, set the VLAN tag to `10`, and disable the firewall.
- Start and install the VM. It should automatically receive an IP address (e.g., `10.1.0.100`) and have internet access.