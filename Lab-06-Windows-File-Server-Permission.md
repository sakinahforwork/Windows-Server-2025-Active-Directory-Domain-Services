# Lab 06: Windows File Server and Permissions Management

## 1. Project Overview

This homelab project focuses on configuring a Windows File Server to provide centralized file storage and controlled access to shared resources within a business network.

In a typical business environment, employees need to access shared documents, spreadsheets, reports, and other company resources. Instead of storing files individually on each computer, organizations can use a centralized file server to manage and distribute files across the network.

In this lab, I configured a Windows Server as a file server, created shared folders, and implemented access permissions to control which users or groups could access specific resources.

The main focus of this project is understanding how file sharing and permission management work in a Windows Server environment.

## 2. Project Objectives

The objectives of this homelab are:

- Understand the fundamentals of Windows File Server administration.
- Configure shared folders on Windows Server.
- Create and organize folder structures for different departments.
- Configure NTFS permissions to control file and folder access.
- Configure Share Permissions for network access.
- Understand the differences between NTFS and Share Permissions.
- Apply the principle of least privilege.
- Test file access using different domain user accounts.
- Troubleshoot common file-sharing and permission issues.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Server OS | Windows Server 2025 |
| Client OS | Windows 11 |
| Server Role | File Server |
| Domain Environment | Active Directory Domain Services |
| Virtualization | Hyper-V |
| Network | Private Virtual Network |
| Client Access | Domain User Accounts |

**Prerequisites:**

- Windows Server has been installed and configured.
- Active Directory Domain Services is available.
- Client machine has successfully joined the domain.
- Domain user accounts and security groups have been created.
- Server and client machines can communicate over the network.

## 4. Project Implementation

### 4.1 Installing and Configuring the File Server Role

The first step is to prepare Windows Server to function as a centralized file server.

The File Server role is part of the File and Storage Services feature in Windows Server.

Steps:

1. Open Server Manager.
2. Navigate to `Manage` > `Add Roles and Features`.
3. Select Role-based or feature-based installation.
4. Select the target server.
5. Expand `File and Storage Services`.
6. Expand `File and iSCSI Services`.
7. Select `File Server`.
8. Complete the installation wizard.

After installation, the server is ready to host shared folders and provide file-sharing services.

### 4.2 Creating Shared Folder Structures

Next, I created a centralized folder structure to represent a typical business environment.

Example folder structure:

```text
D:\CompanyFolder
│
├── HR
│   └── HR-DOCUMENTS
│
├── IT
│   └── IT_DOCUMENTS
│
├── FINANCE
│   └── Finance_DOCUMENTS
│
└── PUBLIC
    └── Shared_Documents
```

Each department has its own dedicated folder to organize business documents and separate departmental resources.

The purpose of this structure is to simplify file management and make it easier to apply access permissions based on departmental responsibilities.


<img width="591" height="494" alt="1 Create-company-folder" src="https://github.com/user-attachments/assets/8ef3876e-033e-4a32-9603-5f83f6b3ed2b" />

<img width="589" height="494" alt="2 Create-sub-folders" src="https://github.com/user-attachments/assets/1d9c2301-5f00-41cb-b23b-8e111805382c" />



### 4.3 Configuring Share Permissions

Share Permissions determine which users or groups can access a shared folder over the network.

To configure Share Permissions:

1. Right-click the HR folder.
2. Select `Properties`.
3. Navigate to the `Sharing` tab.
4. Select `Advanced Sharing`.
5. Enable `Share this folder`.
6. Configure the share name.
7. Select `Permissions`.
8. Add the appropriate domain users or security groups.
9. Assign the required permissions.

Windows provides three basic Share Permission levels:

| Permission | Description |
|---|---|
| Read | Allows users to view and open files and folders. |
| Change | Allows users to read, create, modify, and delete files and folders. |
| Full Control | Allows users to change permissions and take ownership, in addition to other access rights. |

Share Permissions apply when users access shared folders through the network.


<img width="589" height="494" alt="6 Security-Tab-Edit" src="https://github.com/user-attachments/assets/8919fe23-bb49-47f2-8f2b-3111ba3bae78" />

<img width="590" height="496" alt="7 Give-permission-to-HR-Users-Security-Group" src="https://github.com/user-attachments/assets/64842e86-b1f8-45e5-a484-68b3113e7d66" />




### 4.4 Configuring NTFS Permissions

NTFS Permissions determine what users can do with files and folders stored on an NTFS-formatted volume.

Unlike Share Permissions, NTFS Permissions apply to both local and network access.

To configure NTFS Permissions:

1. Right-click the target folder.
2. Select `Properties`.
3. Navigate to the `Security` tab.
4. Select `Edit`.
5. Add the appropriate domain users or security groups.
6. Assign the required permissions.
7. Apply the changes.

Common NTFS permission levels include:

| Permission | Description |
|---|---|
| Read | Allows users to view files and folder contents. |
| Write | Allows users to create files and folders and make changes. |
| Modify | Allows users to read, write, modify, and delete files and folders. |
| Full Control | Provides complete access, including changing permissions and taking ownership. |


<img width="590" height="493" alt="8 Allow-modify-for-NTFS-permission" src="https://github.com/user-attachments/assets/4966d394-70d9-4d24-be61-8355c5e7860c" />


### REMOVE ACCESS TO USERS FROM OTHER DEPARTMENTS

<img width="593" height="498" alt="9 Remove-access-to-users-from-other-departments" src="https://github.com/user-attachments/assets/1f01b81b-6c4b-4aa0-bd65-892db5a89e83" />

<img width="593" height="494" alt="10 Advance-security-settings" src="https://github.com/user-attachments/assets/9cfa1a81-bfd2-43d8-8cb2-606d06af2476" />


<img width="590" height="495" alt="11 Select-and-remove-authorized-group" src="https://github.com/user-attachments/assets/0793eaf6-61c5-45fa-8f26-c57c8b28ede4" />


### REVIEW THE LIST AND SAVE THE CHANGES

<img width="589" height="494" alt="12 Click-apply-to-save-the-changes" src="https://github.com/user-attachments/assets/bc588e68-5fa2-4208-8097-20a3c1090827" />


### CONFIGURE SHARE PERMISSION

<img width="589" height="494" alt="13 Configure-shared-permission" src="https://github.com/user-attachments/assets/0ee4f0dd-ce72-4405-b536-87ef183a45de" />


<img width="591" height="494" alt="14 Apply-shared" src="https://github.com/user-attachments/assets/097e4ff5-869a-4f50-85a6-04e74fd89ae0" />


### 4.5 Understanding NTFS vs Share Permissions

One important concept in Windows File Server administration is understanding how NTFS Permissions and Share Permissions work together.

When users access a shared folder over the network, Windows evaluates both permission sets.

The effective access is generally the most restrictive combination of the two.

For example:

| Share Permission | NTFS Permission | Effective Access |
|---|---|---|
| Read | Modify | Read |
| Change | Modify | Modify |
| Full Control | Read | Read |
| Change | Read | Read |

**Important:** NTFS permissions also apply to local access, while Share Permissions apply only to network access through the share.

### 4.6 Testing File Access Using Domain Accounts

After configuring the permissions, I tested access using different domain user accounts from the Windows 11 client machine.

The purpose of this step is to verify that users can only access the resources permitted by their assigned security groups and permissions.

Testing procedure:

1. Log in to the Windows 11 client using a domain user account.
2. Open File Explorer.
3. Enter the file server's UNC path.

Example:

```text
\\DC01\CompanyFolder
```

4. Attempt to access the shared folder.
5. Test whether the user can view, create, modify, or delete files.
6. Repeat the process using different domain accounts.
7. Verify that unauthorized users receive an access-denied message.

<img width="590" height="494" alt="15 Test-from-windows-client-hr" src="https://github.com/user-attachments/assets/678067aa-2441-48f7-b608-fb97577d1405" />


<img width="589" height="494" alt="16 HR-folder" src="https://github.com/user-attachments/assets/8276f9b8-bd64-4cc3-831b-0dfd71d094cd" />

### HR USERS CANNOT ACCESS FINANCE FOLDER

<img width="590" height="496" alt="17 HR-Users-Cannot-Access-Finance-Folder" src="https://github.com/user-attachments/assets/2ddf8f27-8a3a-4814-952b-cd416602f19a" />



### 4.7 Troubleshooting File Sharing and Permission Issues

During file server administration, users may encounter different access-related problems.

Some common scenarios include:

| Problem | Possible Cause | Troubleshooting |
|---|---|---|
| Access Denied | Insufficient NTFS or Share Permissions | Review both permission settings. |
| Network Path Not Found | Network connectivity or incorrect share path | Check connectivity and UNC path. |
| User Cannot Access Shared Folder | Incorrect group membership | Verify the user's security group membership. |
| User Can Read but Cannot Modify Files | Read-only effective access | Review NTFS and Share Permissions. |
| Permission Changes Not Reflected | Existing user session or outdated group membership | Sign out and sign in again, then retest. |

A systematic troubleshooting approach helps identify whether the issue is related to network connectivity, sharing configuration, user authentication, or access permissions.

## 5. Skills Practiced

Through this homelab, I practiced the following technical skills:

- Windows Server 2025 administration.
- Windows File Server configuration.
- File and folder sharing.
- NTFS Permission management.
- Share Permission management.
- Active Directory user and group management.
- Access control and authorization.
- UNC path navigation.
- Network file-sharing troubleshooting.
- Applying the Principle of Least Privilege.
- Testing and verifying user access.

## 6. Key Takeaways

This project helped me understand how centralized file storage works in a business environment and how IT Support personnel manage access to shared company resources.

I learned that configuring a shared folder involves more than simply enabling network sharing. Proper permission management is essential to ensure that employees can access the resources they need without exposing confidential departmental information.

I also gained practical experience distinguishing NTFS Permissions from Share Permissions and understanding how both affect a user's effective access.

These skills are relevant to entry-level IT Support, Help Desk, and Junior System Administrator responsibilities.

## 7. Conclusion

This homelab demonstrates my practical understanding of Windows File Server administration and permission management.

By configuring shared folders, managing access permissions, and testing different domain user accounts, I gained hands-on experience with common file-sharing tasks performed in an IT Support environment.

This project also reinforces the importance of access control, centralized file management, and systematic troubleshooting in maintaining a secure and organized business network.

---

## Screenshots / Lab Evidence

Add screenshots below to demonstrate the implementation of this project.

Suggested screenshots:

1. File Server role installation in Server Manager.
2. Created departmental folder structure.
3. Advanced Sharing configuration.
4. Share Permissions configuration.
5. NTFS Security Permissions configuration.
6. Active Directory security groups and users.
7. Successful access to a shared folder.
8. Access Denied result when using an unauthorized account.
9. Successful file creation or modification by an authorized user.


