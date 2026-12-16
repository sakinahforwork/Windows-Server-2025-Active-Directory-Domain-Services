# Homelab Setup: Internal Networking, NAT & DHCP Configuration

This repository documents the setup and configuration of an isolated virtual network for a Windows Server Active Directory homelab, including host-based NAT routing and DHCP server deployment on a Domain Controller.

## Architecture Overview

* Hypervisor: Hyper-V (Windows Host)
* Network Switch: Internal Virtual Switch (LabSwitch)
* Gateway / NAT: Host Virtual Adapter (vEthernet (LabSwitch))
* Domain Controller & DHCP Server: Windows Server

## Phase 1: Host Network & NAT Configuration

To isolate the lab environment while still allowing VMs to access the internet for updates, an Internal Virtual Switch and a NAT network were configured on the host machine via PowerShell (as Administrator).

1. Create the Internal Virtual Switch

Created an internal virtual switch named LabSwitch to enable communication between the virtual machines and the host OS without exposing the lab directly to the physical router.


<img width="959" height="157" alt="1 Create-Internal-Switch-for-Homelab" src="https://github.com/user-attachments/assets/e280843d-41f1-4322-b50d-5f0de0b251a1" />


2. Assign the Gateway IP to the Host Virtual Adapter

<img width="914" height="374" alt="2 Give the host&#39;s virtual adapter the gateway IP" src="https://github.com/user-attachments/assets/4a04f7f8-1e27-4987-80ab-88ec813c8b0a" />



3. Configure NAT for Internet Access

Create a NAT rule so VMs on the internal subnet can reach the internet through the host's physical network connection.

<img width="959" height="272" alt="3  Create the NAT so the lab can reach the internet through the host" src="https://github.com/user-attachments/assets/701b1095-b56c-4871-9348-71b43708f666" />


Set the network adapter for all VM's (Windows Server 2025 , Windows 11 Client)
<img width="959" height="539" alt="4  Set the network adapter for every vms to labinternal" src="https://github.com/user-attachments/assets/67cf313b-0a48-4707-adb4-fe62263980b9" />


## Phase 2: Domain Controller & DHCP Configuration


1. Domain Controller Static IP Setup

* IP Address: 192.168.10.10
* Subnet Mask: 255.255.255.0
* Default Gateway: 192.168.10.1
* Preferred DNS: 127.0.0.1 


2. Configure the DHCP Scope

Created a new IPv4 scope to automatically lease IP addresses to client VMs:
* Scope Name: homelabScope1
* Start IP Address: 192.168.10.100
* End IP Address: 192.168.10.200
* Subnet Mask: 255.255.255.0
* Router (Default Gateway): 192.168.10.1
* DNS Server: 192.168.10.10
* Authorized the DHCP server

<img width="959" height="539" alt="7 Setup-DHCP-Scope-New-Scope" src="https://github.com/user-attachments/assets/0a49031b-291a-4ccc-a9e1-67c9d93fdf9f" />
<img width="959" height="539" alt="9 Give-the-scope-a-name" src="https://github.com/user-attachments/assets/1d744a7a-a477-4c38-b20c-7a5d621c1579" />
<img width="959" height="539" alt="10 GIVE-THE-DHCP-RANGE" src="https://github.com/user-attachments/assets/9f5c0563-29bd-407e-a29a-9ec6e735c383" />
<img width="959" height="539" alt="14 default-gateway" src="https://github.com/user-attachments/assets/6ec5aaab-5809-4ff2-8cdb-ca73c00587de" />
<img width="959" height="539" alt="16 RESOLVE" src="https://github.com/user-attachments/assets/94a9d831-527b-40ff-b919-76c1b7b40a54" />
<img width="959" height="522" alt="20 HAS-SETUP-THE-SCOPE" src="https://github.com/user-attachments/assets/d1b8740f-35c6-43e5-bda4-13d9eb76b464" />
<img width="959" height="539" alt="21 aUTHORIZEDHCP-SERVER" src="https://github.com/user-attachments/assets/1fccd90e-cbb5-47f1-b8f2-fd345b041992" />


## Phase 3. Verification & Testing

Verification & Testing: Client-Side DHCP Lease

To verify that the DHCP server on the Domain Controller is properly leasing IP addresses and network settings to client machines, the following commands were run in PowerShell on a client VM:
1. Release Current IP (ipconfig /release)
	* What it does: Clears the client's existing IP address and forces it to give up its current network configuration.
  *  Result: The adapter is left without an IPv4 address or Default Gateway.
2. Check Unassigned State (ipconfig)
	* What it does: Displays the current network status while disconnected from DHCP.
  * Result: Windows automatically assigns a temporary link-local (APIPA) address (169.254.244.147) because no DHCP lease is active yet.
3. Request New IP from DHCP (ipconfig /renew)
	* What it does: Broadcasts a request across the internal network asking the DHCP server for a new IP address lease.
	* Result: The client successfully connects to the DHCP server and receives the configured scope settings:
		* Connection-specific DNS Suffix: homelab.local
		* IPv4 Address: 192.168.10.100
		* Subnet Mask: 255.255.255.0
		* Default Gateway: 192.168.10.1 (with 8.8.8.8 also listed)

<img width="503" height="280" alt="25 ip-renew" src="https://github.com/user-attachments/assets/9dff4c29-04e1-4b02-8c14-7a4b83a64887" />
