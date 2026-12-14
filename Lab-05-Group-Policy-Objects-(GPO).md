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

<img width="959" height="486" alt="1 Open-GPMC-using-Run" src="https://github.com/user-attachments/assets/7725917e-b6e4-47d4-8ada-29a51a5e5f2f" />


---

### 2. Inspect Domain Structure & Baseline Status
Once inside the **Group Policy Management** console, expand the forest (`homelab.local`) and domain tree to verify:
* **Baseline Domain Controller:** `DC01.homelab.local` is active and handling SYSVOL/DFSR replication.
* **Default Policies:** `Default Domain Policy` and `Default Domain Controllers Policy` are active.
* **Departmental OUs:** Custom Organizational Units (`Finance`, `HR`, `IT`) are properly structured to allow granular policy targeting.

<img width="959" height="485" alt="2 GPMC-is-open" src="https://github.com/user-attachments/assets/114e486a-ee77-4a39-ba4a-ecaa0e0d8e92" />


---

### 3. Create Custom Group Policy Objects (GPOs)
Best practice is to create GPOs inside the central **Group Policy Objects** container before linking them to specific departmental OUs:
1. Expand `Forest: homelab.local` > `Domains` > `homelab.local`.
2. Right-click on the **Group Policy Objects** container and select **New**.
3. Enter a descriptive name for the policy (`Control Panel Restriction` and `Password Policy`) and leave **Source Starter GPO** as `(none)`.
4. Click **OK** to create the unlinked GPOs.

<img width="959" height="491" alt="4 Create-NEW-GPO" src="https://github.com/user-attachments/assets/021d363a-68bc-427e-979a-cc6f98294097" />

<img width="959" height="463" alt="11 Create-Control-Panel-Restriction-GPO" src="https://github.com/user-attachments/assets/747d1d2c-3998-41ce-825c-a0692c080261" />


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

<img width="513" height="419" alt="13 Enable-OK" src="https://github.com/user-attachments/assets/0d4651ea-ddb6-4af1-a3ec-d086a8f89329" />

<img width="959" height="491" alt="14 Review-the-new-gpo-list" src="https://github.com/user-attachments/assets/d6e6d3e6-79a5-4981-9de7-e6fae6bba805" />

---

### 5. Link GPOs to Target Organizational Units (HR)
GPOs only take effect once linked to an Active Directory container matching their configuration scope (*Computer* vs. *User*):
1. Expand the **HR** Organizational Unit (`homelab.local` > `HR`).
2. Right-click the **Computers** sub-OU, select **Link an Existing GPO...**, and choose **Password Policy** (Computer Configuration scope).
3. Right-click the **Users** sub-OU, select **Link an Existing GPO...**, and choose **Control Panel Restriction** (User Configuration scope).

<img width="959" height="484" alt="15 Policy-has-applied-to-HR-Users-and-Computers-OUS" src="https://github.com/user-attachments/assets/1916e08d-45c3-4223-bbab-c25608db126b" />


---

### 6. Force Group Policy Update on Client Workstation
Log in to the domain-joined Windows 11 workstation (`Win11-Client01`) using a test user account inside the `HR > Users` OU (`emilyburn`), open **Command Prompt**, and run:
```cmd
gpupdate /force
```
Confirm that both **Computer Policy** and **User Policy** updates complete without errors.

<img width="440" height="380" alt="16 Run-GPUPDATE-TO-APPLY-IMMEDIATELY" src="https://github.com/user-attachments/assets/cd24bdf6-6dfc-4231-bbb7-315e703aaaa1" />


---

### 7. Verify OU-Scoped Policy Enforcement (Side-by-Side Comparison)
To validate that the GPO applies **only** to the targeted `HR` Organizational Unit without impacting other departments, both client machines were tested simultaneously:

| Workstation | Department (OU) | Domain User | GPO Linked | Control Panel Access Result |
| :--- | :--- | :--- | :--- | :--- |
| **`Win11-Client01`** | `HR` (`HR > Users`) | **Emily Burn** (`emilyburn`) | `Control Panel Restriction` | **Blocked** — Displays *"Restrictions: This operation has been cancelled due to restrictions in effect on this computer."* |
| **`Win11-Client02`** | `Finance` (`Finance > Users`) | **Maria Lim** | *None (Unrestricted)* | **Allowed** — Control Panel opens normally with full access. |

<img width="959" height="539" alt="17 final" src="https://github.com/user-attachments/assets/60d67d9d-4c36-401c-aafc-aff2a549b1b2" />


---

## ✅ Lab Summary & Key Takeaways
* [x] Built a structured Active Directory OU hierarchy (`Finance`, `HR`, `IT`) with dedicated sub-OUs (`Computers`, `Groups`, `Users`).
* [x] Created and configured a User-scoped GPO (`Control Panel Restriction`) and Computer-scoped GPO (`Password Policy`).
* [x] Demonstrated granular OU targeting by restricting system settings for **HR** (`Emily Burn`) while preserving default access for **Finance** (`Maria Lim`).
