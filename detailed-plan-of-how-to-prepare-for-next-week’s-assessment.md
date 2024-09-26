Here's a detailed plan to prepare and set up your virtual machine (VM) up to Lab 5 after it gets wiped clean:

Preparation Phase
Backup Important Data:

Ensure you back up any configurations, scripts, or important files from previous labs that you may need later.
Export any configurations from services (like DHCP, AD-DS) if applicable.
Documentation:

Create a document detailing the configurations and settings you've used in previous labs for reference during the re-setup.
Gather Required Resources:

Make sure you have access to installation ISOs for Rocky Linux and any other software (like PuTTY) that you'll need.
Have any necessary credentials or passwords ready for accounts you'll be setting up.
Resetting Up the VM
Reinstall the Operating System:

Start the VM and boot from the Rocky Linux ISO.
Follow the installation prompts to install Rocky Linux 8.6, ensuring to configure the network settings correctly.
Initial Configurations:

After installation, set the hostname to dhcp01-yourname.
Configure the network settings:
IP Address: 10.0.5.3/24
Gateway: 10.0.5.2
DNS: 10.0.5.5
Search Domain: yourname.local
Update System:

Run sudo dnf update to ensure all packages are up to date.
Add a Privileged User:

Create a new user and add them to the “wheel” group for administrative privileges.
Lab 1: Virtual Firewall and Windows 10 Configuration
Install PfSense:

Set up a PfSense VM and configure it as a virtual firewall.
Document all configurations for future reference.
Configure Windows 10 Workstation:

Set up the Windows 10 VM in the network, ensuring it can communicate through the PfSense firewall.
Lab 2: Active Directory Domain Services (AD DS) and DNS
Install Windows Server 2019:

Set up a Windows Server VM.
Install Active Directory and DNS roles.
Configure AD DS:

Create the domain yourname.local.
Set up necessary organizational units (OUs) for users and computers.
Set Up DNS Records:

Configure necessary A and PTR records as needed.
Lab 3: Linux Configuration
SSH into dhcp01:

Connect to your Rocky Linux VM using SSH from the Windows machine.
Configure DHCP:

Install the DHCP server using sudo dnf install dhcp.
Configure the dhcpd.conf file with appropriate settings.
Start DHCP Services:

Use systemctl start dhcpd to start the service.
Enable the service to start at boot with systemctl enable dhcpd.
Firewall Configuration:

Use firewall-cmd to open the necessary DHCP ports.
Lab 4: DHCP
Configure WKS01 for Dynamic IP:

Change the network settings on WKS01 to use DHCP instead of static IP.
Test DHCP Functionality:

Verify that WKS01 receives an IP address from the DHCP server and can connect to the network.
Lab 5: AD-DS and Group Policy
Create Organizational Units (OUs):

In Active Directory, create the SYS255 OU with child OUs for Accounts, Computers, and Groups.
Create Users and Groups:

Create user accounts for Alice, Bob, and Charlie in the Accounts OU.
Create a global security group called custom-desktop with Alice and Bob as members.
Set Up Group Policies:

Create a Group Policy Object (GPO) for user settings in the SYS255 OU.
Configure the GPO to remove the Recycle Bin icon from users' desktops.
Final Steps
Testing:

Test all configurations to ensure everything is functioning as expected.
Documentation:

Document the setup process, configurations, and any troubleshooting steps taken during the re-setup.
Backup Configurations Again:

After everything is set up, make a backup of all configurations for future reference.
