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


>

<img width="956" height="485" alt="1 Select-Manage-Add-Roles-and-Features" src="https://github.com/user-attachments/assets/621dd0f2-d625-4b2f-9625-2c2ab3499bf1" />




---

### 2. Wizard Initialization & Destination Selection
1. **Before You Begin:** Verified prerequisite checks (strong Administrator password, static IP configured, current security updates applied) and clicked **Next**.
2. **Select Installation Type:** Selected **Role-based or feature-based installation** to configure a single server environment.
3. **Select Destination Server:** Selected `DC01` (`192.168.10.10`) from the Server Pool.

.

<img width="592" height="416" alt="2 Begin-console-page" src="https://github.com/user-attachments/assets/4416c8c7-3f41-4428-a6db-536e2136db40" />


.
<img width="592" height="413" alt="3 Installation-Type" src="https://github.com/user-attachments/assets/bc4cb3c5-5392-4e7a-8a1b-22b855511f56" />


>
>

<img width="592" height="413" alt="4 Server-selection" src="https://github.com/user-attachments/assets/f0bf291c-cc5b-4e68-9833-2a9ccc942d55" />

.

---

### 3. Selecting Server Roles & Required Management Features
On the **Select server roles** screen, selected the following core infrastructure roles along with their required Remote Server Administration Tools (RSAT):

1. **Active Directory Domain Services (AD DS):**
   * **Group Policy Management**
   * **RSAT > Role Administration Tools > AD DS and AD LDS Tools** (AD DS Snap-Ins and Command-Line Tools, Active Directory Administrative Center, and Active Directory module for Windows PowerShell).
2. **DHCP Server:**
   * **RSAT > Role Administration Tools > DHCP Server Tools**.

>

.
<img width="959" height="491" alt="5 Select-ADDS" src="https://github.com/user-attachments/assets/8f1b5f40-7785-4af2-8c80-6b1aeda8bd9c" />


.



<img width="959" height="486" alt="6 Select-DHCP" src="https://github.com/user-attachments/assets/4bff88bd-211a-48d8-bac8-9e94ddb8213d" />



.

<img width="590" height="416" alt="7 Select-group-policy" src="https://github.com/user-attachments/assets/0ad7d936-0add-42f6-b180-a89dd959f808" />


.

---

### 4. Feature Verification & Installation Confirmation
* **Select Features:** Confirmed **Group Policy Management** was automatically selected alongside default `.NET Framework 4.8 Features`.
* **Role Briefings:** Reviewed service prerequisites—noting that AD DS requires a DNS server (deployed during promotion) and DHCP requires static IPv4 addressing and pre-planned IP scopes.
* **Confirm Installation Selections:** Reviewed the full deployment manifest on `DC01` and clicked **Install**.

>
<img width="592" height="416" alt="8 ADDS" src="https://github.com/user-attachments/assets/f9823d54-c5f2-4152-95f7-107a7ece1e08" />



>
<img width="593" height="416" alt="9 dhcp" src="https://github.com/user-attachments/assets/f09b5f67-6ddf-4cd8-9ae5-6bb4c40fbcbc" />



>
<img width="592" height="414" alt="10 Confirmation" src="https://github.com/user-attachments/assets/31fc2be5-4c54-4288-8269-84909c41550c" />



>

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

> 

<img width="592" height="421" alt="11 Select-promote-server" src="https://github.com/user-attachments/assets/486ef4f2-e3c1-4863-a4e0-53c7718e2f24" />

<img width="574" height="416" alt="12 enter-root-domain-name" src="https://github.com/user-attachments/assets/1486718a-3609-4311-b00c-a3ec4f5f6f1c" />

<img width="576" height="414" alt="13 set-password" src="https://github.com/user-attachments/assets/67ed6cf5-9d41-4dbe-a31e-a0db6ec4b910" />

<img width="576" height="413" alt="14 dns-option" src="https://github.com/user-attachments/assets/b5b18516-0e61-4a68-979a-3c34bda0c95d" />

<img width="575" height="416" alt="15 Netbiosname" src="https://github.com/user-attachments/assets/4f01e040-2014-4b29-a33b-493b308d5c94" />

<img width="574" height="418" alt="16 Database" src="https://github.com/user-attachments/assets/033d2123-2990-4216-9295-787cd72220d1" />



---

### 6. Prerequisites Check & Forest Promotion
1. **Review Options:** Confirmed all forest parameters (`homelab.local`, NetBIOS `HOMELAB`, Server 2025 functional levels, DNS & Global Catalog enabled).
2. **Prerequisites Check:** Validated that all prerequisite checks passed successfully (acknowledging the expected non-blocking DNS delegation informational warning) and clicked **Install**.
3. **Reboot & Domain Login:** Upon completion, `DC01` automatically restarted to apply Active Directory services. Confirmed successful promotion at the login prompt showing **`Sign in to: HOMELAB`** using the domain `Administrator` account.



<img width="572" height="414" alt="17 Confirmation" src="https://github.com/user-attachments/assets/9add4a5f-0b13-4bb1-a4ef-2d10256e3905" />

<img width="577" height="415" alt="18 Prerequisite-check" src="https://github.com/user-attachments/assets/cb5b724d-4b21-4f9f-95fc-ae8064607e0d" />

<img width="596" height="445" alt="19 restart" src="https://github.com/user-attachments/assets/27eb43ec-a9d8-4646-8c7a-8a4f7edb34d6" />

---

## ✅ Phase 3: Post-Promotion Verification

After signing into the **`HOMELAB`** domain, opened **Server Manager > Dashboard** to verify service health:
* **Active Roles (`Roles: 4`):** **AD DS**, **DHCP**, **DNS**, and **File and Storage Services** all report online with healthy manageability status.
* **Pending Post-Deployment Task:** The notification flag in the top toolbar highlights the remaining **DHCP post-install configuration** required to authorize `DC01` in Active Directory.

<img width="680" height="416" alt="20 After-restart-log-in" src="https://github.com/user-attachments/assets/9052955d-c3d6-4b4a-bc4a-938f6f36f128" />


<img width="953" height="500" alt="21 Check-all-theservices-that-has-been-installed" src="https://github.com/user-attachments/assets/25d865b4-904c-4f56-80e4-bf659e5df10c" />


---


