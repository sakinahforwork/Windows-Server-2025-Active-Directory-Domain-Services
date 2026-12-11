# Lab 02: Promoting a Domain Controller & AD DS Setup

## 📌 Project Overview
This lab documents the end-to-end provisioning, role installation, and Domain Controller promotion of a virtualized **Windows Server 2025 Standard Evaluation** machine (`DC01`). The objective is to establish core enterprise network infrastructure by deploying **Active Directory Domain Services (AD DS)**, **Domain Name System (DNS)**, and **DHCP Server** for a new **`homelab.local`** forest.

---

## 🖥️ Lab Environment Specifications
Verified via **Server Manager > Local Server** prior to role deployment:

| Parameter | Configuration |
| :--- | :--- |
| **Hypervisor** | Microsoft Hyper-V (`MISSAKINAH`) |
| **Hostname** | `DC01` |
| **Operating System** | Microsoft Windows Server 2025 Standard Evaluation |
| **Processor** | AMD Ryzen 5 PRO 4650U with Radeon Graphics |
| **Allocated Memory (RAM)** | 2.32 GB |
| **Static IPv4 Address** | `192.168.10.10` |
| **Initial Workgroup / Final Domain** | `WORKGROUP` → `homelab.local` (`HOMELAB`) |
| **Time Zone** | `(UTC+08:00) Kuala Lumpur, Singapore` |

---

## 🛠️ Phase 1: Role & Feature Installation

### 1. Pre-Installation Baseline Check
Before adding server roles, verified the local server configuration in **Server Manager > Local Server**:
* Confirmed a static IPv4 address (`192.168.10.10`) is assigned to the Ethernet adapter.
* Verified that recent Windows Updates were installed and Remote Management is enabled.
* Launched the **Add Roles and Features Wizard** via **Manage > Add Roles and Features**.

> *(Insert Screenshot: Server Manager Local Server Dashboard & Manage Menu)*

---

### 2. Wizard Initialization & Destination Selection
1. **Before You Begin:** Verified prerequisite checks (strong Administrator password, static IP configured, current security updates applied) and clicked **Next**.
2. **Select Installation Type:** Selected **Role-based or feature-based installation** to configure a single server environment.
3. **Select Destination Server:** Selected `DC01` (`192.168.10.10`) from the Server Pool.

---

### 3. Selecting Server Roles & Required Management Features
On the **Select server roles** screen, selected the following core infrastructure roles along with their required Remote Server Administration Tools (RSAT):

1. **Active Directory Domain Services (AD DS):**
   * **Group Policy Management**
   * **RSAT > Role Administration Tools > AD DS and AD LDS Tools** (AD DS Snap-Ins and Command-Line Tools, Active Directory Administrative Center, and Active Directory module for Windows PowerShell).
2. **DHCP Server:**
   * **RSAT > Role Administration Tools > DHCP Server Tools**.

> *(Insert Screenshot: Selecting AD DS and DHCP Server Roles with Required Features)*

---

### 4. Feature Verification & Installation Confirmation
* **Select Features:** Confirmed **Group Policy Management** was automatically selected alongside default `.NET Framework 4.8 Features`.
* **Role Briefings:** Reviewed service prerequisites—noting that AD DS requires a DNS server (deployed during promotion) and DHCP requires static IPv4 addressing and pre-planned IP scopes.
* **Confirm Installation Selections:** Reviewed the full deployment manifest on `DC01` and clicked **Install**.

> *(Insert Screenshot: Confirm Installation Selections)*

---

## 🏗️ Phase 2: Promoting `DC01` to a Domain Controller

### 5. Deployment & Domain Controller Options
Once role installation completed, clicked **Promote this server to a domain controller** to launch the **Active Directory Domain Services Configuration Wizard**:

1. **Deployment Configuration:** Selected **Add a new forest** and set the root domain name to **`homelab.local`**.
2. **Domain Controller Options:**
   * **Forest Functional Level:** `Windows Server 2025`
   * **Domain Functional Level:** `Windows Server 2025`
   * **Capabilities:** Retained default selections for **Domain Name System (DNS) server** and **Global Catalog (GC)** (leaving RODC unchecked).
   * Configured a complex **Directory Services Restore Mode (DSRM)** password for offline recovery.
3. **DNS Options:** Left **Create DNS delegation** unchecked (standard when deploying the first authoritative DNS zone in an isolated lab forest).
4. **Additional Options:** Verified the auto-generated NetBIOS domain name as **`HOMELAB`**.
5. **Paths:** Retained the default Active Directory storage directories:
   * **Database folder:** `C:\WINDOWS\NTDS`
   * **Log files folder:** `C:\WINDOWS\NTDS`
   * **SYSVOL folder:** `C:\WINDOWS\SYSVOL`

> *(Insert Screenshot: Deployment Configuration & Domain Controller Options)*

---

### 6. Prerequisites Check & Forest Promotion
1. **Review Options:** Confirmed all forest parameters (`homelab.local`, NetBIOS `HOMELAB`, Server 2025 functional levels, DNS & Global Catalog enabled).
2. **Prerequisites Check:** Validated that all prerequisite checks passed successfully (acknowledging the expected non-blocking DNS delegation informational warning) and clicked **Install**.
3. **Reboot & Domain Login:** Upon completion, `DC01` automatically restarted to apply Active Directory services. Confirmed successful promotion at the login prompt showing **`Sign in to: HOMELAB`** using the domain `Administrator` account.

> *(Insert Screenshot: Prerequisites Check Passed & HOMELAB Domain Login)*

---

## ✅ Phase 3: Post-Promotion Verification

After signing into the **`HOMELAB`** domain, opened **Server Manager > Dashboard** to verify service health:
* **Active Roles (`Roles: 4`):** **AD DS**, **DHCP**, **DNS**, and **File and Storage Services** all report online with healthy manageability status.
* **Pending Post-Deployment Task:** The notification flag in the top toolbar highlights the remaining **DHCP post-install configuration** required to authorize `DC01` in Active Directory.

> *(Insert Screenshot: Server Manager Dashboard confirming AD DS, DHCP, and DNS roles active)*

---

## 🚀 Future Roadmap / Next Steps
* Complete the **DHCP post-install wizard** to authorize `DC01` in `homelab.local` and configure an IPv4 scope for client leases.
* Structure Organizational Units (OUs), create domain user accounts, and apply baseline Group Policy Objects (GPOs) via **Active Directory Users and Computers** and **Group Policy Management**.
* Join a Windows 11 client VM to `homelab.local` to validate DNS resolution, DHCP lease assignment, and domain authentication.
