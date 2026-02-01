# Full Disk Wipe & Fresh Ubuntu 22.04 LTS Installation  
### Multi-Desktop Deployment Guide (Corporate Standard)

## Overview

This document provides a **clean, structured, and repeatable procedure** to completely wipe existing operating systems (Windows or any other OS) and deploy a **fresh installation of Ubuntu 22.04 LTS** on multiple desktop computers.

This process is designed for:
- Corporate IT environments
- Clean infrastructure setup
- Standardized Linux desktop deployment
- Training labs and fresh system provisioning

> ⚠️ **Warning:**  
> This procedure permanently deletes all data on the target machines.  
> Ensure backups are completed before proceeding.

---

## Target Scope

- Number of desktops: **3**
- Operating System: **Ubuntu 22.04 LTS**
- Installation Type: **Fresh install (Full disk wipe)**
- Deployment Method: **Bootable USB**

---

## Phase 1: Download Ubuntu ISO

### Steps

1. Open a web browser on any working computer.
2. Visit:  
   👉 https://ubuntu.com/download/desktop
3. Download **Ubuntu 22.04 LTS (Recommended)**

### File Details

- File name: `ubuntu-22.04.x-desktop-amd64.iso`
- Size: ~4 GB
- Architecture: 64-bit

### Why LTS?

- Long-Term Support (5 years)
- Stable and production-ready
- Ideal for corporate and daily use

---

## Phase 2: Create Bootable USB

### Requirements

- USB Drive: **8 GB or larger**
- Tool:
  - **Rufus** (Windows – Recommended)
  - **Balena Etcher** (Cross-platform)

---

### Option A: Using Rufus (Windows)

1. Download Rufus from:  
   👉 https://rufus.ie
2. Insert the USB drive.
3. Launch Rufus and configure:

   | Setting              | Value                          |
   |----------------------|--------------------------------|
   | Device               | Your USB Drive                 |
   | Boot Selection       | Ubuntu ISO                     |
   | Partition Scheme     | GPT (UEFI systems)             |
   |                      | MBR (Legacy BIOS systems)      |
   | File System          | FAT32                          |

4. Click **START**
5. Select **Write in ISO Image mode**
6. Wait until status shows **READY**

---

## Phase 3: Boot From USB

Repeat the following steps on **each desktop computer**.

1. Insert the Ubuntu bootable USB.
2. Power ON the system.
3. Immediately press the **Boot Menu key**:
   - Common keys: `F12`, `F10`, `Esc`, `Del`
4. Select the USB device from the boot menu.
5. When Ubuntu menu appears, select **Install Ubuntu**

✅ If the “Try Ubuntu / Install Ubuntu” screen appears, USB boot is successful.

---

## Phase 4: Disk Wipe & Ubuntu Installation (Critical Step)

> 🔥 **This step permanently deletes all existing data and OS.**

### Installation Steps

1. Select **Language** → Continue
2. Select **Keyboard Layout** → Continue
3. **Updates & Software**:
   - Select **Normal installation**
   - Enable ✅ *Download updates while installing Ubuntu*
4. **Installation Type**:
   - Select **Erase disk and install Ubuntu**
5. Click **Install Now**
6. Confirm disk changes → Continue

### What Happens Internally

- Existing OS (Windows/Linux) is removed
- All disk partitions are deleted
- Fresh Ubuntu 22.04 LTS is installed

⏳ Estimated time: **10–15 minutes**

---

## Phase 5: First Boot Configuration

1. Select **Timezone / Location**
2. Create a user account:
   - Full Name
   - Computer Name
   - Username
   - Password
3. Choose login preference:
   - Automatic login **OR**
   - Require password
4. Complete installation
5. Click **Restart**
6. Remove USB drive when prompted

🎉 System boots into a clean Ubuntu desktop.

---

## Multi-System Deployment Notes

- The **same USB drive** can be reused for all 3 desktops.
- Repeat **Phase 3 → Phase 5** for each machine.

---

## Post-Installation Checklist (Recommended)

After completing installation on all systems, collect the following details for documentation and optimization:

- RAM size per system
- Disk size and type (HDD / SSD / NVMe)
- CPU model
- Network connectivity verification
- System updates status

---

## Conclusion

This guide ensures:
- Clean OS deployment
- Data security through full disk wipe
- Consistent Ubuntu environment across systems
- Corporate-ready Linux infrastructure

For automation, optimization, or post-install configuration (users, updates, hardening, DevOps tools), extend this setup using **Ansible or shell scripts**.

---

**Author:**  
Infrastructure & DevOps Team  
**OS Standard:** Ubuntu 22.04 LTS  
**Deployment Type:** Fresh Installation
