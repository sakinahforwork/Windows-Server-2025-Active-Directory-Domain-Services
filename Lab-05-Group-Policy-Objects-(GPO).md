# Active Directory Group Policy Object (GPO) Management Homelab

A hands-on IT infrastructure lab demonstrating the setup, structure, configuration, OU-level linking, and multi-client verification of Group Policy Objects (GPOs) in a **Windows Server 2025** Active Directory environment.

---

## 🖥️ Lab Environment Specifications
* **Host Virtualization:** Hyper-V (`MISSAKINAH`)
* **Domain Controller:** `Server-DC01` (`DC01.homelab.local`) — Windows Server 2025 Standard Evaluation (Build 26100)
* **Client Workstations:**
  * `Win11-Client01` — Windows 11 Enterprise Evaluation (Logged in as **Emily Burn**, `HR` Department)
  * `Win11-Client02` — Windows 11 Enterprise Evaluation (Logged in as **Maria Lim**, `Finance` Department)
* **Active Directory Forest / Domain:** `homelab.local`
* **Organizational Units (OUs):**
  * `Finance` (Sub-OUs: *Computers, Groups, Users*)
  * `HR` (Sub-OUs: *Computers, Groups, Users*)
  * `IT`

---

## 📋 Step-by-Step Walkthrough

### 1. Launch Group Policy Management Console (GPMC)
To begin managing policies across the domain, open the Run dialog (`Win + R`) on the Domain Controller and execute the management console command:
```text
gpmc.msc
```
![Open GPMC via Run](path/to/screenshot1.png)

---

### 2. Inspect Domain Structure & Baseline Status
Once inside the **Group Policy Management** console, expand the forest (`homelab.local`) and domain tree to verify:
* **Baseline Domain Controller:** `DC01.homelab.local` is active and handling SYSVOL/DFSR replication.
* **Default Policies:** `Default Domain Policy` and `Default Domain Controllers Policy` are active.
* **Departmental OUs:** Custom Organizational Units (`Finance`, `HR`, `IT`) are properly structured to allow granular policy targeting.

![GPMC Domain Overview](path/to/screenshot2.png)

---

### 3. Create Custom Group Policy Objects (GPOs)
Best practice is to create GPOs inside the central **Group Policy Objects** container before linking them to specific departmental OUs:
1. Expand `Forest: homelab.local` > `Domains` > `homelab.local`.
2. Right-click on the **Group Policy Objects** container and select **New**.
3. Enter a descriptive name for the policy (`Control Panel Restriction` and `Password Policy`) and leave **Source Starter GPO** as `(none)`.
4. Click **OK** to create the unlinked GPOs.

![Create New GPO](path/to/screenshot3.png)
![Name Control Panel Restriction GPO](path/to/screenshot4.png)
![Custom GPOs Created in Container](path/to/screenshot7.png)

---

### 4. Configure the Control Panel Restriction Policy
Right-click the **Control Panel Restriction** GPO and select **Edit...** to open the **Group Policy Management Editor**, then navigate to the target setting:
```text
User Configuration > Policies > Administrative Templates > Control Panel
```
1. Locate and double-click **Prohibit access to Control Panel and PC settings** in the right-hand pane.
2. Select **Enabled** to block `Control.exe` and `SystemSettings.exe` from running for targeted users.
3. Click **Apply** and **OK** to save the policy rule.

> **Security Impact:** Enabling this setting removes Control Panel and Windows Settings access from the Start menu, File Explorer, and search results, preventing standard users from modifying system configurations.

![Navigate to Control Panel Policy](path/to/screenshot5.png)
![Enable Prohibit Access to Control Panel](path/to/screenshot6.png)

---

### 5. Link GPOs to Target Organizational Units (HR)
GPOs only take effect once linked to an Active Directory container matching their configuration scope (*Computer* vs. *User*):
1. Expand the **HR** Organizational Unit (`homelab.local` > `HR`).
2. Right-click the **Computers** sub-OU, select **Link an Existing GPO...**, and choose **Password Policy** (Computer Configuration scope).
3. Right-click the **Users** sub-OU, select **Link an Existing GPO...**, and choose **Control Panel Restriction** (User Configuration scope).

![GPOs Linked to HR Sub-OUs](path/to/screenshot8.png)

---

### 6. Force Group Policy Update on Client Workstation
Log in to the domain-joined Windows 11 workstation (`Win11-Client01`) using a test user account inside the `HR > Users` OU (`emilyburn`), open **Command Prompt**, and run:
```cmd
gpupdate /force
```
Confirm that both **Computer Policy** and **User Policy** updates complete without errors.

![Client Policy Refresh on Win11-Client01](path/to/screenshot9.png)

---

### 7. Verify OU-Scoped Policy Enforcement (Side-by-Side Comparison)
To validate that the GPO applies **only** to the targeted `HR` Organizational Unit without impacting other departments, both client machines were tested simultaneously:

| Workstation | Department (OU) | Domain User | GPO Linked | Control Panel Access Result |
| :--- | :--- | :--- | :--- | :--- |
| **`Win11-Client01`** | `HR` (`HR > Users`) | **Emily Burn** (`emilyburn`) | `Control Panel Restriction` | **Blocked** — Displays *"Restrictions: This operation has been cancelled due to restrictions in effect on this computer."* |
| **`Win11-Client02`** | `Finance` (`Finance > Users`) | **Maria Lim** | *None (Unrestricted)* | **Allowed** — Control Panel opens normally with full access. |

![Side-by-Side Comparison HR vs Finance](path/to/screenshot10.png)

---

## ✅ Lab Summary & Key Takeaways
* [x] Built a structured Active Directory OU hierarchy (`Finance`, `HR`, `IT`) with dedicated sub-OUs (`Computers`, `Groups`, `Users`).
* [x] Created and configured a User-scoped GPO (`Control Panel Restriction`) and Computer-scoped GPO (`Password Policy`).
* [x] Demonstrated granular OU targeting by restricting system settings for **HR** (`Emily Burn`) while preserving default access for **Finance** (`Maria Lim`).
