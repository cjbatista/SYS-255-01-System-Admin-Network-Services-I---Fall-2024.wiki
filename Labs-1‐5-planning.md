**In Lab 01, you are setting up a small enterprise network using VMware vSphere. The main tasks involve:**

PfSense Firewall Setup:

Power on the firewall VM (fw01) and configure network interfaces.
Ensure the WAN (em0) and LAN (em1) adapters are correctly assigned.
Set the WAN IP address based on your assigned course network (avoiding DHCP for WAN).
Set the LAN IP address (10.0.5.2) as the gateway for your local network.
Disable unnecessary configurations like VLANs, IPv6, and LAN DHCP server.
Windows 10 Workstation Configuration:

Adjust the network settings of wks01 so it is on your LAN segment.
Rename the computer to wks01-yourfirstname and create a new local administrator account.
Ensure the network configuration is completed, and all passwords are remembered.
Firewall GUI Configuration:

From your Windows machine, access the firewall's GUI via the LAN IP.
Update settings like hostname, domain, DNS servers (Primary: 8.8.8.8, Secondary: 1.1.1.1), and remove blocks on private networks from WAN.
Optionally, set the root password.
Once everything is set up, your Windows 10 workstation should be able to connect to the internet through the configured firewall.

**In Lab 02, you are setting up Active Directory Domain Services (AD DS) and DNS on a Windows Server 2019 virtual machine (ad01) for the 10.0.5.0/24 network. Here’s a summary of the steps involved:**

Prerequisites:

Ensure that the Windows 10 workstation (wks01) can ping champlain.edu through the firewall (fw01) at 10.0.5.2.
Server Configuration:

Start the ad01 VM and configure its network adapter to the specified settings.
Set the IP address to 10.0.5.5, subnet mask to 255.255.255.0, gateway to 10.0.5.2, and DNS to 10.0.5.2.
Name the computer ad01-yourname and set the time zone to UTC-5:00.
Installing the AD DS Role:

Open Server Manager and add the Active Directory Domain Services (AD DS) role.
Choose to promote the server to a domain controller, creating a new forest named yourname.local.
Set a Directory Services Restore Mode (DSRM) password and acknowledge any DNS errors related to the .local domain.
DNS Configuration:

After rebooting, configure the DNS server to point to itself (127.0.0.1) and fw01 for external queries.
Create a forward lookup zone for yourname.local and add an A record for fw01.
Create a reverse lookup zone for the 10.0.5.0/24 network and set up PTR records for ad01 and fw01.
Creating Domain Users:

In Active Directory Users and Computers, create a domain administrator account with a unique suffix (first.lastname-adm) and add it to the Domain Admins group.
Create a non-privileged user account (first.lastname) without Domain Admins access.
Preparing wks01 to Join the Domain:

Set the DNS on wks01 to 10.0.5.5 (the ad01 server).
Test connectivity and DNS resolution for fw01.
Rename wks01 to wks01-yourname and join it to the yourname.local domain using the newly created administrator credentials.
Once these steps are completed, your systems should be effectively integrated into the Active Directory environment, allowing for easier management and name resolution across the network.


**In Lab 03, you will configure a RockyOS system called dhcp01 for a heterogeneous network environment. Here’s a summary of the tasks involved:**

1. Network Configuration for dhcp01:
Set Up Network: Access the dhcp01 virtual machine and ensure it uses your internal LAN segment.
Network Settings:
IP Address: 10.0.5.3/24
Gateway: 10.0.5.2
DNS: 10.0.5.5
Search Domain: yourname.local
Hostname: dhcp01-yourname
Backup: Create a snapshot before making changes.
2. Adding a Privileged User:
Create a user who is a member of the "wheel" group, which grants administrative privileges on RockyOS.
3. Networking Test:
Log in as the named user (not root) and ping the following:
google.com
ad01
fw01
Deliverable 1: Provide a screenshot showing successful pings to all three.
4. DNS Configuration:
Add A and PTR records for dhcp01 in the DNS settings on ad01.
Deliverable 2: From wks01, provide a screenshot showing a successful ping to dhcp01 using just its hostname.
5. Remote Access from ad01:
Use SSH to manage the RockyOS system remotely.
Deliverable 3: Provide a screenshot showing a successful SSH session as your named Linux user from wks01.
6. Basic Navigation and Commands:
Directory Commands:
Use pwd to show the present working directory.
Navigate to /home and list contents using ls.
Use cd .. to navigate to the parent directory.
Use ls -l for a long listing of files.
View the manual page for directory hierarchy with man hier.
Use the tilde shortcut ~ to return to the home directory.
Directory Creation: Create and navigate to a directory called sys255 in your home directory.
7. Installing Software and Privileges:
Attempt to install the "tree" package as the named user (this should fail).
Use sudo to elevate privileges and install the package.
Check user groups with the groups command.
Use sudo -i for an extended root session and execute whoami to check your current user.
8. Command History:
View your command history with history.
Deliverable 4: Provide the first 10 commands from your history.
9. Hidden Files:
List files using ls and then ls -la to see hidden files.
View .bash_history to check the command history file.
10. Security Implications:
Deliverable 5:
Discuss one pro and one con of the security implications of the .bash_history file.
Identify the command used to clear bash history.
11. Final Reminder:
Deliverable 6: Follow up with any final specifications or requirements as indicated for remaining labs.
By completing these tasks, you will configure RockyOS effectively within your enterprise environment while also learning about user management, remote access, and basic Linux commands.


**In Lab 04, you'll be installing and configuring a DHCP service on Rocky Linux 8.6, using dhcp01.yourname.local. This lab demonstrates how DHCP operates and its importance in network environments. Here’s a summary of the tasks involved:**

Objectives:
Install and configure the Linux DHCP service on your designated server.
Prerequisites:
Complete Lab 3, ensuring the environment is functioning properly.
SSH from AD01 to dhcp01.
Steps:
Accessing the Server:

Disable IE Enhanced Security Configuration on the Windows Server to facilitate the download of PuTTY.
Install PuTTY for SSH access to the Rocky Linux server or use PowerShell SSH.
Installing DHCP Services:

Update the package manager using yum.
Install the DHCP service.
Configuring DHCP Services:

Switch to the system user using sudo -i.
Open the DHCP configuration file using the vi or nano text editor.
Input the configuration settings, ensuring to change the domain name to yourname.local.
Save changes and exit the text editor.
Starting DHCP Services:

Use systemctl start dhcpd to start the DHCP service.
Check the status of the service to confirm it’s running correctly and check for any errors.
Enabling DHCP to Start on Boot:

Ensure that the DHCP service is enabled to start automatically on system boot to prevent it from failing after a reboot.
Configuring the Firewall:

Use firewalld to configure the firewall, ensuring the DHCP service is allowed through.
Add the DHCP service with the --permanent flag to make the change persistent across reboots.
Reload the firewall to apply the changes and verify that the DHCP service has been added.
Exit Elevated State:

Type exit to leave the elevated user state and then exit PuTTY.
Windows 10 DHCP Client Configuration:

Reconfigure the networking on WKS01 to utilize dynamic addressing instead of static IP addresses.
Conclusion:
By completing this lab, you'll gain practical experience in configuring a DHCP server, managing firewall settings, and understanding the importance of DHCP in network administration.

**In the Lab on AD-DS / Group Policy, you will create an Organizational Unit (OU) within Active Directory, configure Group Policy settings, and apply these settings to the groups and computers in the newly created OU. Here’s a concise summary of the tasks involved:**

Objectives:
Create an OU in your domain.
Develop a Group Policy to enforce various settings.
Apply these settings to the groups and computers in the OU.
Prerequisites:
Complete Lab 4 and ensure everything is functioning correctly.
Steps:
OU Structure Creation:

Open Active Directory Users and Computers.
Create an OU named "SYS255" with child OUs for Accounts, Computers, and Groups. This distinguishes your objects from the default ones.
Create Users and Groups:

In the SYS255\Accounts OU, create user accounts for Alice, Bob, and Charlie.
Drag WKS01 from yourname.local\Computers to the SYS255\Computers OU.
In the SYS255\Groups OU, create a global security group called custom-desktop and add Alice and Bob as members.
Group Policy - User:

In the Group Policy Management window, select the SYS255 OU and create a new Group Policy Object (GPO) named sys255-desktop. Right-click it and select Edit.
Security Filtering:
Add the custom-desktop group to the Security Filter.
Remove Authenticated Users from the Security Filter.
Add Domain Computers to the Security Filter.
In the Delegation tab, set Advanced permissions, uncheck Apply Group Policy, and select Deny.
Policy Configuration:

Within the Group Policy Editor, navigate to User Configuration settings.
Find the Remove Recycle Bin icon setting and enable it to remove the Recycle Bin from the desktop.
Click Apply, then OK, and close the Group Policy Editor.
Conclusion:
This lab helps you understand how to create an organizational structure in Active Directory, set up group policies to manage user settings, and apply those policies effectively to enhance security and user experience in your network environment.


















