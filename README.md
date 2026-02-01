<div align="center">

# 🚀 Full Disk Wipe & Fresh Ubuntu 22.04 LTS Installation  
### 🌍 Enterprise-Grade Multi-Desktop Deployment Guide

![Ubuntu](https://img.shields.io/badge/OS-Ubuntu%2022.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Linux](https://img.shields.io/badge/Platform-Linux-black?style=for-the-badge&logo=linux)
![Status](https://img.shields.io/badge/Deployment-Production%20Ready-success?style=for-the-badge)
![Type](https://img.shields.io/badge/Install-Full%20Disk%20Wipe-critical?style=for-the-badge)

</div>

---

## 🧠 What Is This?

This repository documents a **clean, secure, and repeatable process** to  
**completely wipe existing operating systems** and deploy a **fresh Ubuntu 22.04 LTS** installation  
across **multiple desktop systems** in a **corporate / enterprise environment**.

> ⚠️ **WARNING**  
> This process **permanently deletes all data** on the target machines.  
> Backup confirmation is **mandatory** before execution.

---

## 🎯 Use Cases

✅ Corporate IT Infrastructure  
✅ Fresh Dev / DevOps Lab Setup  
✅ Training Centers & Institutions  
✅ Secure System Re-Provisioning  
✅ Clean Linux Desktop Rollouts  

---

## 🧩 PHASE 1: Download Ubuntu

🔗 **Official Source**  
👉 https://ubuntu.com/download/desktop  

📦 **Download Details**
- OS: **Ubuntu 22.04 LTS (Recommended)**
- File: `ubuntu-22.04.x-desktop-amd64.iso`
- Size: ~4 GB
- Architecture: 64-bit

💡 **Why LTS?**  
✔ 5 Years Support  
✔ Stable & Secure  
✔ Corporate-Approved  

---

## 🧩 PHASE 2: Create Bootable USB

### 🛠 Requirements

| Item | Specification |
|-----|--------------|
| USB Drive | 8 GB or higher |
| Tool | Rufus / Balena Etcher |
| OS | Windows / Linux / macOS |

---

### ⭐ Option A: Rufus (Windows – Recommended)

🔗 https://rufus.ie  

**Configuration**

| Setting | Value |
|------|------|
| Device | USB Drive |
| Boot Selection | Ubuntu ISO |
| Partition Scheme | GPT (UEFI) |
| | MBR (Legacy BIOS) |
| File System | FAT32 |

▶ Click **START**  
▶ Select **ISO Image Mode**  
⏳ Wait for **READY**

---

## 🧩 PHASE 3: Boot From USB

🔁 Repeat on **each system**

1️⃣ Insert USB  
2️⃣ Power ON system  
3️⃣ Press boot key  
`F12 / F10 / ESC / DEL`  
4️⃣ Select USB device  
5️⃣ Choose **Install Ubuntu**

✅ If installer screen appears → USB boot successful

---

## 🔥 PHASE 4: Wipe Disk & Install Ubuntu

> 🚨 **POINT OF NO RETURN**

### Installation Settings

✔ Language → Continue  
✔ Keyboard → Continue  
✔ Installation Type → **Normal Installation**  
✔ Enable **Download updates while installing**  

🔥 **Select:** `Erase disk and install Ubuntu`

Ubuntu will:
- Remove Windows / old OS
- Delete all partitions
- Install Ubuntu from scratch

⏱ Time Required: **10–15 minutes**

---

## 🧩 PHASE 5: First Boot Setup

👤 Create User  
🖥 Set Computer Name  
🌍 Select Timezone  
🔐 Configure Password  

🔄 Restart system  
💿 Remove USB when prompted  

🎉 **Ubuntu boots clean & fresh**

---

## 🔁 Multi-System Deployment

✔ Same USB works for all machines  
✔ Repeat **Phase 3 → Phase 5**  
✔ Consistent OS across desktops  

---

## 🛠 Post-Installation Checklist

✔ RAM Size  
✔ Disk Type (HDD / SSD / NVMe)  
✔ CPU Model  
✔ Network Connectivity  
✔ System Updates  

---

## 🏁 Conclusion

This deployment ensures:

🟢 Clean & Secure OS  
🟢 Zero Legacy Data  
🟢 Corporate-Ready Linux Desktops  
🟢 Standardized Infrastructure  

> 📈 Ready for automation using **Ansible**, **Shell scripts**, or **Golden Images**

---

<div align="center">

### ⭐ If this helped you, give the repo a star ⭐  
**Built with ❤️ for Linux & DevOps**

</div>
