# Windows Server 2025 – Initial Setup and Configuration

## 1. Project Overview

This project documents the initial setup and configuration of **Microsoft Windows Server 2025** in a homelab environment.

The objective of this project is to practice fundamental Windows Server administration tasks that are commonly performed by IT Support Technicians and Junior System Administrators in an enterprise environment.

The configuration covers the initial server settings, including server hostname, date and time, static IP address, and operating system updates.

This project provides hands-on experience with Windows Server administration and establishes a foundation for more advanced server management tasks.

## 2. Project Objectives

The main objectives of this project are:

- Familiarise myself with the Windows Server 2025 environment.
- Understand the Server Manager interface.
- Configure an appropriate server hostname.
- Configure the correct date, time, and time zone.
- Assign a static IPv4 address to the server.
- Install the latest available Windows updates.
- Verify that the initial server configuration is completed successfully.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2025 |
| Edition | [Standard] |
| Installation Type | Desktop Experience |
| Environment | Hyper-V (Virtual Machine) |
| Server Role | Domain Controller Server |
| Network Configuration | Static IPv4 |
| Management Tool | Server Manager |

*Note: Update the specifications above according to your actual lab environment.*

## 4. Initial Server Configuration

### Step 1 – Access Server Manager

After successfully installing Windows Server 2025 and logging in with the administrator account, I opened **Server Manager**.

Server Manager is the centralised management console used to configure and manage Windows Server environments.

It provides access to server information, configuration settings, administrative tools, and installed server roles.

**Procedure:**

1. Log in to Windows Server 2025 using the Administrator account.
2. Open Server Manager.
3. Navigate to the Local Server section.
4. Review the current server properties.

**Screenshot:**

![Server Manager Dashboard](screenshots/01-server-manager-dashboard.png)

### Step 2 – Change Server Hostname

The default computer name generated during Windows Server installation was changed to a more meaningful hostname.

A proper hostname makes it easier to identify and manage servers, particularly when working with multiple machines in a network environment.

**Procedure:**

1. Open Server Manager.
2. Navigate to Local Server.
3. Under Properties, click the existing Computer Name.
4. In the System Properties window, click Change.
5. Enter the new computer name.
6. Click OK to apply the changes.
7. Restart the server to complete the hostname change.

**New Hostname:** `DC01`

**Screenshot:**

![Change Server Hostname](screenshots/02-server-hostname.png)

### Step 3 – Configure Date, Time and Time Zone

Correct date and time configuration is important for server administration.

Incorrect time settings can cause authentication issues, event log inconsistencies, and problems with communication between network devices.

For this lab, I configured the server's date, time, and time zone according to the intended lab environment.

**Procedure:**

1. Open Settings.
2. Navigate to Time & Language.
3. Select Date & Time.
4. Verify the current date and time.
5. Configure the appropriate time zone.
6. Adjust the date and time if necessary.
7. Verify that the settings are correct.

**Time Zone:** `(UTC+08:00) Kuala Lumpur, Singapore`

**Screenshot:**

![Date and Time Configuration](screenshots/03-date-time-configuration.png)

### Step 4 – Configure Static IP Address

A static IP address was configured to provide the server with a consistent network identity.

Unlike a dynamically assigned IP address through DHCP, a static IP address remains unchanged unless manually modified.

This is particularly important when configuring servers that provide network services such as Active Directory Domain Services (AD DS), DNS, and file sharing.

**Procedure:**

1. Open Server Manager.
2. Navigate to Local Server.
3. Under Properties, click the Ethernet network connection.
4. Right-click the active network adapter and select Properties.
5. Select Internet Protocol Version 4 (TCP/IPv4).
6. Click Properties.
7. Select Use the following IP address.
8. Enter the appropriate network configuration:
   - IP address
   - Subnet mask
   - Default gateway
   - Preferred DNS server
9. Click OK to save the configuration.

**Network Configuration:**

| Parameter | Configuration |
|---|---|
| IP Address | `192.168.10.10` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.10.1` |
| Preferred DNS | `127.0.0.1` |

I choose 127.0.0.1 for my preferred DNS because it is the standard IPv4 loopback address (often called localhost) that points right back to the computer which is the server.

**Verification:**

Open Command Prompt and execute:

```cmd
ipconfig /all
```

Verify that:
- The correct IPv4 address is assigned.
- The subnet mask is correct.
- The default gateway is correct.
- DHCP is disabled for the manually configured adapter.
- The DNS server configuration is correct.

**Screenshot:**

![Static IP Configuration](screenshots/04-static-ip-configuration.png)

### Step 5 – Install Windows Updates

After completing the initial server configuration, I checked for and installed available Windows updates.

Keeping the operating system updated is an important system administration practice because updates provide security patches, bug fixes, and reliability improvements.

**Procedure:**

1. Open Settings.
2. Navigate to Windows Update.
3. Click Check for updates.
4. Allow Windows to search for available updates.
5. Download and install the available updates.
6. Restart the server if required.
7. Check Windows Update again to verify the update status.

**Screenshot:**

![Windows Update](screenshots/05-windows-update.png)

## 5. Final Configuration Verification

After completing the initial setup, I reviewed the server configuration to ensure that the changes had been applied successfully.

The following commands were used for basic verification.

**Verify hostname:**

```cmd
hostname
```

**Verify IP configuration:**

```cmd
ipconfig /all
```

**Verify system information:**

```cmd
systeminfo
```

**Verify network connectivity:**

```cmd
ping YOUR_DEFAULT_GATEWAY
```

These commands help confirm the server's identity, network configuration, operating system information, and basic network connectivity.

**Screenshot:**

![Final Server Configuration](screenshots/06-final-server-configuration.png)

## 6. Skills Practised

Through this project, I gained practical experience in the following areas:

- Windows Server 2025 administration.
- Server Manager navigation and management.
- Computer hostname configuration.
- Date, time, and time zone configuration.
- IPv4 network configuration.
- Static IP address assignment.
- Basic network troubleshooting and verification.
- Windows operating system updates.
- Command-line administration using Command Prompt.

## 7. Conclusion

This project provided hands-on experience with the initial configuration of Windows Server 2025.

I learned how to configure essential server settings, establish a static network identity, manage operating system updates, and verify the server's configuration using built-in Windows administration tools.

These fundamental skills provide a foundation for further learning in Windows Server administration, networking, and IT infrastructure management.

## 8. References

- [Microsoft Learn – Server Manager](https://learn.microsoft.com/en-us/windows-server/administration/server-manager/server-manager)
- [Microsoft Learn – Manage the Local Server](https://learn.microsoft.com/en-us/windows-server/administration/server-manager/manage-the-local-server-and-the-server-manager-console)
- [Microsoft Learn – Core Network Components](https://learn.microsoft.com/en-us/windows-server/networking/core-network-guide/core-network-guide)
