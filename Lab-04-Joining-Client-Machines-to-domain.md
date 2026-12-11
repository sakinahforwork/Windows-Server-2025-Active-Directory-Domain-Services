# Lab 04: Joining Client Machines to the Domain

## 1. Project Overview

This lab demonstrates how to join a Windows client machine to an existing Active Directory Domain using Windows Server.

In a domain environment, computers can be centrally managed through Active Directory Domain Services (AD DS). Instead of managing each client computer individually, IT administrators can join client machines to a domain, allowing users to authenticate using domain accounts and enabling centralized administration of computer resources.

In this project, a Windows 11 client machine is configured to communicate with the Domain Controller and subsequently joined to the existing Active Directory domain.

## 2. Project Objectives

The objectives of this lab are to:

- Understand how domain environments work in Windows Server.
- Configure the client machine to communicate with the Domain Controller.
- Configure the client's preferred DNS server.
- Join a Windows 11 client machine to an existing Active Directory domain.
- Authenticate using domain administrator credentials.
- Verify that the client machine has successfully joined the domain.
- Understand the relationship between DNS, Active Directory, and domain authentication.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Server Operating System | Windows Server 2025 |
| Client Operating System | Windows 11 |
| Server Role | Active Directory Domain Services (AD DS) |
| Network Configuration | Static IP on Domain Controller |
| DNS Server | 192.168.10.10 |
| Domain | homelab.local |
| Virtualization | Hyper-V|

**Prerequisites:**

Before proceeding, ensure that:

- Windows Server 2025 has been installed and configured.
- Active Directory Domain Services (AD DS) has been installed.
- An Active Directory domain has already been created.
- The Windows 11 client is connected to the same accessible network as the Domain Controller.
- The client machine can communicate with the Domain Controller.
- The client has been configured to use the Domain Controller as its preferred DNS server.

## 4. Joining the Client Machine to the Domain

### Step 1: Configure the Client's DNS Settings

Before joining the domain, configure the Windows 11 client to use the Domain Controller as its preferred DNS server.

Active Directory relies heavily on DNS to locate domain controllers and other domain services.

1. Open **Control Panel**.
2. Navigate to **Network and Internet** > **Network and Sharing Center**.
3. Click **Change adapter settings**.
4. Right-click the active network adapter and select **Properties**.
5. Select **Internet Protocol Version 4 (TCP/IPv4)**.
6. Click **Properties**.
7. Configure the Preferred DNS Server using the Domain Controller's IP address.
8. Click **OK** to save the configuration.

<img width="683" height="422" alt="1 Set-DNS" src="https://github.com/user-attachments/assets/d33be94b-229c-45d8-b451-8a1b38b7093a" />



### Step 2: Verify Network Connectivity

After configuring DNS, verify that the client machine can communicate with the Domain Controller.

Open Command Prompt and execute:

```cmd
ipconfig /all
```

<img width="959" height="537" alt="3 Ping-and-check-ipconfig" src="https://github.com/user-attachments/assets/2518c261-ebc2-42b7-87b8-49e217f91296" />



Check the following information:

- IPv4 Address: 192.168.10.100 .
- Subnet Mask: 255.255.255.0 .
- Default Gateway: 192.168.10.1 .
- DNS Servers: 192.168.10.10 .

Next, test connectivity to the Domain Controller:

```cmd
ping 192.168.10.10
```

To verify domain name resolution, execute:

```cmd
nslookup homelab.local
```

<img width="956" height="490" alt="4 nslookup-time-out" src="https://github.com/user-attachments/assets/14b5ce7d-f8c0-45bf-8ee0-830bb8ffa606" />



Ensure that the client can resolve the domain name correctly.

### Step 3: Open System Properties

1. Right-click the **Start** button.
2. Select **System**.
3. Navigate to **Domain or workgroup** (The blue link).
4. Under the Computer Name tab, click **Change**.

Alternatively, use the following command:

```cmd
sysdm.cpl
```

This opens the System Properties window directly.

### Step 4: Change the Computer's Domain Membership

In the Computer Name/Domain Changes window:

1. Locate the **Member of** section.
2. Select **Domain**.
3. Enter the Active Directory domain name.

For example:

```text
homelab.local
```

4. Click **OK** to proceed.


<img width="959" height="497" alt="5 Change-pc-name-and-domain" src="https://github.com/user-attachments/assets/13db7312-b819-4cb8-814c-0e0f677e5d85" />


<img width="959" height="494" alt="6 Change-pc-name-and-domain2" src="https://github.com/user-attachments/assets/249b6a76-e613-403f-924b-cdc62bdb400d" />


### Step 5: Authenticate Using Domain Credentials

Windows will prompt for credentials authorized to join computers to the domain.

Enter the appropriate domain administrator credentials.

```text
Username: HOMELAB\Administrator
Password: ********
```

Click **OK**.

If the credentials are valid and the client can communicate with the Domain Controller, Windows should display a welcome message confirming that the computer has successfully joined the domain.


<img width="959" height="488" alt="7 Succesfully added" src="https://github.com/user-attachments/assets/ac78bc59-3599-4f76-9ffc-7ccd25fc1c51" />


Click **OK** and restart the client machine when prompted.


### Step 6: Verify Domain Membership

After restarting the client machine, verify that it has successfully joined the domain.

**Method 1: Using System Properties**

1. Open System Properties.
2. Navigate to the Computer Name tab.
3. Check the Domain field.

It should display the Active Directory domain name instead of the previous workgroup name.

**Method 2: Using Command Prompt**

Open Command Prompt and execute:

```cmd
systeminfo
```

Locate the following information:

```text
Domain: homelab.local
```

Alternatively, execute:

```cmd
whoami
```

After signing in with a domain account, the output should display the domain and username.

<img width="639" height="503" alt="9 login-the-user" src="https://github.com/user-attachments/assets/abb7a464-15d6-41d1-8218-079328f39abc" />

<img width="636" height="500" alt="10 confir," src="https://github.com/user-attachments/assets/9228e7bc-7142-4779-a3d0-6f5ae13dac3d" />


**Method 3: Verify from Windows Server**

On the Domain Controller:

1. Open **Server Manager**.
2. Navigate to **Tools**.
3. Select **Active Directory Users and Computers**.
4. Expand the domain.
5. Navigate to the **Computers** container.
6. Locate the newly joined client computer.

The client machine should appear in the Computers container.


<img width="959" height="485" alt="8 verify-pc-in-server" src="https://github.com/user-attachments/assets/25e3e374-19b0-4bfb-bff0-07ba15144f0d" />


## 5. Troubleshooting and Common Issues

| Issue | Possible Cause | Recommended Solution |
|---|---|---|
| Domain cannot be found | Incorrect DNS configuration | Configure the client's DNS to point to the Domain Controller. |
| Network path not found | Client cannot communicate with the Domain Controller | Check network connectivity, firewall settings, and IP configuration. |
| Access denied | Incorrect credentials or insufficient permissions | Verify the domain account and its permissions. |
| DNS name resolution failure | DNS configuration or DNS service issue | Check DNS settings and ensure the DNS service is running. |
| Domain join fails | Incorrect domain name or network configuration | Verify the domain name and client network settings. |

**Important Note:**

A successful ping test alone does not guarantee that a client can join an Active Directory domain. DNS resolution and access to the required Active Directory services must also be working correctly.

## 6. Skills Practiced

Throughout this lab, I practised the following technical skills:

- **Active Directory Administration:** Understanding how client computers become members of an Active Directory domain.
- **DNS Configuration:** Configuring client DNS settings to use the Domain Controller.
- **Windows 11 Administration:** Navigating System Properties and configuring domain membership.
- **Network Troubleshooting:** Using `ipconfig`, `ping`, and `nslookup` to investigate network connectivity and DNS resolution.
- **Domain Authentication:** Understanding how domain credentials are used during the domain-joining process.
- **Windows Server Management:** Using Active Directory Users and Computers to verify domain-joined computers.

## 7. Conclusion

In this lab, I successfully configured a Windows 11 client machine to communicate with a Windows Server 2025 Domain Controller and joined it to an existing Active Directory domain.

This exercise provided practical experience in configuring DNS, verifying network connectivity, authenticating with domain credentials, and managing domain-joined computers.

Joining client machines to an Active Directory domain is an essential task in enterprise IT environments. It enables centralized user authentication, computer management, security policy enforcement, and resource administration.


---

**Lab Status:** Completed  
**Environment:** Windows Server 2025 + Windows 11  
**Category:** IT Support / Windows Server / Active Directory
