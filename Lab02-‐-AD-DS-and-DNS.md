# Lab 02: Active Directory Domain Services (AD DS) and DNS

## Overview
In this lab, we configure a Windows Server 2019 to provide **Active Directory Domain Services (AD DS)** and **DNS** for the network (10.0.5.0/24). 

---

## Steps

### 1. Setup the Server
- IP Address: `10.0.5.5`
- Subnet Mask: `255.255.255.0`
- Gateway: `10.0.5.2`
- DNS: `10.0.5.2`
- Hostname: `ad01-yourname`
  
### 2. Install AD DS Role
- Open **Server Manager**, go to **Add Roles and Features**.
- Select **Active Directory Domain Services** and complete the installation.
- Promote the server to Domain Controller for a new forest (`yourname.local`).

### 3. DNS Configuration
- After installation, DNS should point to `127.0.0.1`.
- Create an **A record** in DNS for `fw01.yourname.local` to resolve to `10.0.5.2`.

### 4. Reverse DNS
- Add a **Reverse Lookup Zone** for the network `10.0.5.0/24`.
- Add PTR records for `fw01` and `ad01`.

### 5. Create Domain Users
- Create a Domain Admin user: `first.lastname-adm`.
- Create a regular user: `first.lastname`.

### 6. Join WKS01 to Domain
- Set WKS01 DNS to `10.0.5.5`.
- Join WKS01 to the domain (`yourname.local`).

## Deliverables

1. **AD Users and Computers Screenshot**: Show WKS01 added to the domain.
2. **User Accounts Screenshot**: Show the two created domain users (`first.lastname-adm` and `first.lastname`).
3. **Command Results Screenshot**: Run these commands on WKS01 and show the output:
    - `nslookup 10.0.5.2`
    - `nslookup fw01-yourname`
    - `nslookup yourname.local`
    - `whoami`
    - `hostname`
