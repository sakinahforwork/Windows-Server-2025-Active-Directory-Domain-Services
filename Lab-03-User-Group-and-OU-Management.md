# Lab 03: User, Group, and OU Management

## Introduction

Active Directory Users and Computers (ADUC) is a Microsoft Management Console (MMC) snap-in used by system administrators to manage objects within an Active Directory Domain Services (AD DS) environment.

These objects include:
- User accounts
- Security groups
- Computer accounts
- Contacts
- Organizational Units (OUs)

ADUC provides a graphical interface for managing domain resources, allowing administrators to create, organize, modify, and manage user accounts and permissions.

In this lab, I practised creating and managing domain user accounts, organizing users into Organizational Units, and assigning users to security groups. These are fundamental tasks performed by IT Support personnel and system administrators in an organization.

---

## 1. Project Overview

This project focuses on managing users, groups, and Organizational Units (OUs) in a Windows Server Active Directory environment.

The objective is to simulate a basic organizational structure in which employees are organized into different departments. Each department has its own Organizational Unit and security groups to simplify account administration and access management.

Using Active Directory Users and Computers (ADUC), I configured a basic directory structure, created user accounts, established security groups, and assigned users to the appropriate groups.

This lab demonstrates how centralized user management works in a Windows Server domain environment.

### Scenario

A small company wants to organize its employee accounts within Active Directory.

The company has three departments:

- IT Department
- Human Resources Department (HR)
- Finance Department

As the system administrator, I am responsible for creating the necessary Organizational Units, user accounts, and security groups to represent the company's structure.

---

## 2. Project Objectives

The main objectives of this lab are:

1. Understand the purpose and functionality of Active Directory Users and Computers (ADUC).
2. Create and manage Organizational Units (OUs).
3. Create domain user accounts for different departments.
4. Configure user account properties.
5. Create security groups for department-based user management.
6. Assign users to their respective security groups.
7. Understand the relationship between users, groups, and Organizational Units.
8. Verify that objects are correctly created and organized within Active Directory.
9. Practice basic Active Directory administration tasks commonly performed in IT Support and system administration roles.

---

## 3. Lab Environment

The following environment was used to perform this lab.

| Component | Configuration |
|---|---|
| Server OS | Windows Server 2025 |
| Directory Service | Active Directory Domain Services (AD DS) |
| Management Tool | Active Directory Users and Computers (ADUC) |
| Virtualization | Microsoft Hyper-V |
| Domain Name | homelab.local |
| Network | 192.168.10.10 |

### Prerequisites

Before starting this lab, the following requirements should be fulfilled:

- Windows Server 2025 installed.
- Active Directory Domain Services (AD DS) role installed.
- Server successfully promoted to a Domain Controller.
- Active Directory domain created and functioning.
- Administrator account with sufficient privileges.
- Active Directory Users and Computers management console available.

### Tools Used

- Server Manager
- Active Directory Users and Computers (ADUC)
- Windows Server 2025
- Windows PowerShell (optional, for verification)

---

## 4. User, Group and OUs

### 4.1 Understanding Organizational Units (OUs)

An Organizational Unit (OU) is a container within Active Directory used to organize directory objects such as users, computers, and groups.

OUs help administrators structure Active Directory according to an organization's departments, locations, or administrative requirements.

They also allow administrators to:
- Organize domain objects logically.
- Delegate administrative permissions.
- Apply Group Policy Objects (GPOs).
- Simplify user and computer management.

### OU Structure

For this lab, I created three Organizational Units representing different company departments.

**Active Directory Structure:**

```text
Company.local
│
├── IT
│   ├── Users
│   └── Groups
│
├── HR
│   ├── Users
│   └── Groups
│
└── Finance
    ├── Users
    └── Groups
```

This structure separates users and groups based on their respective departments.

### Steps to Create Organizational Units

1. Open Server Manager.
2. Navigate to Tools.
3. Select Active Directory Users and Computers.
4. or Search "Active Directory User and Computer".
5. Expand the domain name.
6. Right-click the domain.
7. Select New > Organizational Unit.
8. Enter the OU name (IT, HR, or Finance).
9. Click OK.
10. Repeat the process for the remaining departments.
11. Create child OUs named Users and Groups under each department OU.

**Verification:**

Confirm that all Organizational Units appear correctly under the domain in ADUC.

.
<img width="959" height="487" alt="3 Create-OUs" src="https://github.com/user-attachments/assets/77963e9c-f38f-470c-95ef-9a3a3a1bdb05" />

<img width="959" height="485" alt="4 Create-SubOus" src="https://github.com/user-attachments/assets/23acb369-9bdc-488d-9cbf-dd7394884305" />

<img width="959" height="488" alt="5 Done-create-OUS" src="https://github.com/user-attachments/assets/c26afef9-16d5-48ad-8d6c-78065fb99baf" />
---

### 4.2 Understanding User Accounts

A user account is an identity created within Active Directory that allows an individual to authenticate and access domain resources.

In an organization, each employee should have an individual domain user account.

User accounts allow administrators to:
- Authenticate employees.
- Manage account credentials.
- Enable or disable accounts.
- Reset passwords.
- Control account access.
- Assign users to security groups.

### User Account Configuration

For this lab, I created sample employee accounts for each department.

| Department | Full Name | Username |
|---|---|---|
| IT | Sofea Smith | sofeasmith |
| IT | Effy Tan | effytan |
| HR | Yusuf Lee | yusuflee |
| HR | Emily Burn | emilyburn |
| Finance | Maria Lim | marialim |
| Finance | Daniel Zhan | danielzhan |

*These are fictional accounts created for lab purposes.*

### Steps to Create User Accounts

1. Open Active Directory Users and Computers.
2. Navigate to the appropriate department's Users OU.
3. Right-click the Users OU.
4. Select New > User.
5. Enter the employee's first name and last name.
6. Enter the username (User logon name).
7. Click Next.
8. Set an initial password.
9. Configure the appropriate password options.
10. Click Next and Finish.

Repeat these steps to create the remaining employee accounts.


<img width="959" height="488" alt="7 Fill-in-user-info" src="https://github.com/user-attachments/assets/8e1f03ea-959e-4090-9b1b-3552dd48fbf7" />
<img width="959" height="490" alt="8 Create-user-password" src="https://github.com/user-attachments/assets/fecc982c-8f2a-4f6b-8658-c6245765c733" />
<img width="959" height="490" alt="9 Confirm-User" src="https://github.com/user-attachments/assets/d699e55e-8e82-47b0-a655-57017a51cf22" />
<img width="959" height="497" alt="10 List-Of-Users" src="https://github.com/user-attachments/assets/33f1dc3e-9089-4758-8557-f3af39681362" />



### User Account Properties

After creating the accounts, administrators can right-click a user and select Properties to manage account information.

Some important properties include:

| Tab | Purpose |
|---|---|
| General | Manage basic user information |
| Address | Configure address details |
| Account | Manage username, account expiration, and logon restrictions |
| Profile | Configure user profile paths and logon scripts |
| Member Of | View and manage group memberships |
| Organization | Configure job title, department, and manager |
| Account Security | Manage password and account-related settings |


<img width="959" height="490" alt="11 User-Properties" src="https://github.com/user-attachments/assets/14852ce8-f3d7-406d-9ae2-11f1548a634d" />

<img width="951" height="491" alt="17 user-properties" src="https://github.com/user-attachments/assets/8003d26c-b666-4a57-a282-4956803d2e51" />




### Add an IT User to the Domain Admins Group

1. Right-click the IT user account *(Sofea Smith)* and select **Properties**.
2. Navigate to the **Member Of** tab.
3. Review the list of groups the user currently belongs to. In this example, *Sofea Smith* is currently a member of **Domain Users**. Click **Add** to add another group.
4. In the **Enter the object names to select** field, type `Domain Admins`, then click **Check Names** to verify that the group exists and is recognised by the domain. Once validated, click **OK**.
5. Click **Apply**, then **OK** to save the changes.

```
**Notes : Adding a user to the Domain Admins group grants extensive administrative privileges across the domain, including the ability to manage domain controllers, users, computers, and other domain resources.

For security best practices, only assign Domain Admin privileges when absolutely necessary. Use the principle of least privilege when managing user permissions.
```

<img width="309" height="407" alt="13 Wants-to-give-sofea-a-permission-to-become-admins" src="https://github.com/user-attachments/assets/e3249a07-6218-4f21-b095-e9a5a750aa53" />

<img width="958" height="496" alt="14 Add-as-domain-admin" src="https://github.com/user-attachments/assets/09dc2b02-e3df-4cb7-a180-957450804aae" />

<img width="308" height="407" alt="15 Successfully-add-to-admin-domains" src="https://github.com/user-attachments/assets/1bea6c73-e75c-4a9d-8cd8-8a0e3cb326a0" />



**Verification:**

Check that:
- All user accounts have been created.
- Usernames are correct.
- Accounts are stored in the appropriate departmental OU.
- User properties contain the correct information.


<img width="959" height="487" alt="16 Both-IT-admins-Has-Given-Permission" src="https://github.com/user-attachments/assets/3e922bcc-b2e6-45ba-9b9b-a1b6c433b92d" />






---

### 4.3 Understanding Security Groups

Security groups are used to organize user accounts and manage access to shared resources within Active Directory.

Instead of assigning permissions individually to every employee, administrators can assign permissions to a security group and add the appropriate users to that group.

This simplifies permission management, especially in organizations with many employees.

### Types of Active Directory Groups

Active Directory supports two main group types:

**1. Security Groups**

Security groups are used to assign permissions to resources such as:
- Shared folders
- Files
- Printers
- Network resources

**2. Distribution Groups**

Distribution groups are primarily used for email distribution and cannot be used to assign permissions to resources.

### Group Scope

Active Directory provides three main security group scopes:

| Group Scope | Description |
|---|---|
| Domain Local | Used to assign permissions to resources within its own domain. |
| Global | Commonly used to organize users from the same domain or similar departments. |
| Universal | Can contain users and groups from multiple domains within a forest. |

For this lab, I used Global Security Groups to organize employees by department.

### Security Groups Configuration

I created the following groups:

| Department | Security Group | Group Scope | Group Type |
|---|---|---|---|
| IT | IT_Users | Global | Security |
| HR | HR_Users | Global | Security |
| Finance | Finance_Users | Global | Security |

### Steps to Create Security Groups

1. Open Active Directory Users and Computers.
2. Navigate to the appropriate department's Groups OU.
3. Right-click the Groups OU.
4. Select New > Group.
5. Enter the group name.
6. Select Global under Group Scope.
7. Select Security under Group Type.
8. Click OK.
9. Repeat the process for the remaining departments.

### Adding Users to Security Groups

After creating the security groups, I assigned the employee accounts to their respective departmental groups.

Example:

| Security Group | Assigned Members |
|---|---|
| IT_Users | sofeasmith, effytan |
| HR_Users | yusuflee, emilyburn |
| Finance_Users | marialim, danialzhan |

### Steps to Add Users to Groups

1. Open Active Directory Users and Computers.
2. Navigate to the appropriate department's Groups OU.
3. Double-click the security group.
4. Select the Members tab.
5. Click Add.
6. Enter the username of the employee.
7. Click Check Names.
8. Click OK.
9. Verify that the user appears in the Members list.

**Verification:**

Confirm that:
- All three security groups exist.
- Each group has the correct scope and type.
- Users are assigned to their respective departmental groups.
- No user has been accidentally assigned to the wrong department group.

---

<img width="959" height="487" alt="19 Create-Group-Security-2" src="https://github.com/user-attachments/assets/4d310105-2b8a-4571-90a8-3a84a427d584" />

<img width="959" height="488" alt="20 Add-user-to-the-group" src="https://github.com/user-attachments/assets/7df2ee30-2dfc-4b86-be6b-96b282f91053" />

<img width="959" height="494" alt="21 Add-users-tothe-group" src="https://github.com/user-attachments/assets/e2726ebc-535c-4b27-a159-20670675644e" />


### 4.4 Understanding the Relationship Between Users, Groups and OUs

Users, groups, and Organizational Units serve different purposes within Active Directory.

| Component | Main Purpose |
|---|---|
| Users | Represent individual employees and provide authentication identities. |
| Groups | Organize users and simplify permission assignment. |
| OUs | Organize directory objects and support administrative delegation and Group Policy application. |

For example:

- Sofea Smith has an individual domain user account and a domain admin.
- Her account is stored inside the IT department's Users OU.
- She is a member of the IT_Users security group.
- The IT_Users group can be granted access to authorized IT department resources.

**Important:** An OU is not a security group. Placing a user inside an OU does not automatically grant the user permissions to access resources. Permissions are generally assigned through security groups or directly to security principals.

---


### 4.5 Verification Using Windows PowerShell (Optional)

Besides using the graphical ADUC interface, administrators can use PowerShell to inspect Active Directory objects.

The Active Directory PowerShell module provides commands for managing and querying domain objects.

**Check user accounts:**

```powershell
Get-ADUser -Filter * -SearchBase "OU=Users,OU=IT,DC=company,DC=local"
```

**Check security groups:**

```powershell
Get-ADGroup -Filter * -SearchBase "OU=Groups,OU=IT,DC=company,DC=local"
```


<img width="959" height="485" alt="23 Get-filter" src="https://github.com/user-attachments/assets/a7c4da8b-0ab9-4ac5-87c4-6b42764f92f4" />




**Check group members:**

```powershell
Get-ADGroupMember -Identity "IT_Users"
```


<img width="959" height="489" alt="22 GetUser-ADGroupMember-ITuser" src="https://github.com/user-attachments/assets/5d410862-d357-44fc-8e34-6c7152b0556a" />




**Check a specific user's group membership:**

```powershell
Get-ADPrincipalGroupMembership -Identity "jsmith" |
Select-Object Name
```

<img width="959" height="490" alt="24 GettAD" src="https://github.com/user-attachments/assets/25f86413-22ad-4135-9b5c-a1c50fce2519" />




## 5. Troubleshooting and Verification

During Active Directory administration, several common issues may occur.

| Issue | Possible Cause | Troubleshooting |
|---|---|---|
| Cannot find a user account | Incorrect OU or search location | Check the domain and OU structure. |
| User cannot log in | Incorrect credentials or disabled account | Verify account status and reset the password if necessary. |
| Cannot add a user to a group | Incorrect username or insufficient privileges | Use Check Names and verify administrative permissions. |
| Group membership not updated on a client | Existing logon session or cached security token | Sign out and sign in again to refresh the user's security token. |
| Cannot open ADUC | Missing management tools or AD connectivity issue | Verify RSAT/AD DS tools and domain connectivity. |
| PowerShell cannot find AD commands | Active Directory module unavailable | Install or import the Active Directory PowerShell module. |

### Final Verification Checklist

- [ ] Three departmental Organizational Units created.
- [ ] Users and Groups child OUs created.
- [ ] Six sample user accounts created.
- [ ] Three departmental security groups created.
- [ ] All groups configured as Global Security Groups.
- [ ] Users assigned to their respective groups.
- [ ] User account properties verified.
- [ ] Group memberships verified using ADUC or PowerShell.

---

## 6. Skills Practised

Through this lab, I gained practical experience in the following areas:

### Active Directory Administration
- Understanding Active Directory Domain Services (AD DS).
- Navigating Active Directory Users and Computers.
- Managing domain objects through ADUC.
- Understanding the purpose of centralized directory management.

### User Account Management
- Creating domain user accounts.
- Configuring user account properties.
- Managing usernames and initial passwords.
- Understanding user account status and authentication.

### Organizational Unit Management
- Creating and organizing Organizational Units.
- Structuring Active Directory according to company departments.
- Understanding the purpose of OUs in administrative management.
- Understanding how OUs support Group Policy application and delegation.

### Group Management
- Creating Global Security Groups.
- Understanding Security Groups and Distribution Groups.
- Understanding group scopes.
- Assigning users to appropriate security groups.
- Understanding group-based permission management.

### PowerShell Fundamentals
- Using Get-ADUser to retrieve user accounts.
- Using Get-ADGroup to retrieve security groups.
- Using Get-ADGroupMember to inspect group membership.
- Using PowerShell to verify Active Directory configurations.

### IT Support and System Administration
- Performing basic user account administration.
- Understanding employee onboarding account setup.
- Understanding departmental account organization.
- Troubleshooting common Active Directory management issues.
- Applying centralized account management concepts in a simulated company environment.

---

## Conclusion

This lab provided practical experience in managing users, security groups, and Organizational Units within a Windows Server Active Directory environment.

I learned how to create and organize employee accounts according to departmental structures, assign users to security groups, and verify configurations using both Active Directory Users and Computers and PowerShell.

These tasks represent fundamental responsibilities in IT Support and System Administration, particularly in organizations that use Windows Server and Active Directory for centralized identity and access management.

This project also provides a foundation for more advanced Active Directory administration, including Group Policy Management (GPO), domain user authentication, shared folder permissions, and user account troubleshooting.

---

