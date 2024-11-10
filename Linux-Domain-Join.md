Objective: Join Linux server to Active Directory domain for centralized user management.

Steps Taken:
System Time Synchronization:
Before proceeding with the domain join, I verified that the Linux server's time was synchronized with the Active Directory domain controllers to prevent any time-related issues. I installed and started ntpd to synchronize the time:

bash
Copy code
sudo yum install ntp
sudo systemctl start ntpd
sudo systemctl enable ntpd
Installed Required Packages:
I installed the necessary packages (realmd, samba, oddjob, sssd, etc.) required for joining the Linux system to the Windows Active Directory domain:

bash
Copy code
sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
Domain Discovery:
I discovered the Active Directory domain using realm to ensure that the system could communicate with the domain:

bash
Copy code
sudo realm discover yourdomain.local
Joined the Domain:
I joined the Linux system to the Active Directory domain using the realm join command. I provided the necessary domain administrator credentials for authentication:

bash
Copy code
sudo realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
Confirmed Domain Join:
I listed the realms to confirm that the system had successfully joined the domain:

bash
Copy code
sudo realm list
Created Home Directories for AD Users:
I ensured that the home directories for Active Directory users are automatically created upon first login by starting and enabling the oddjobd service:

bash
Copy code
sudo systemctl start oddjobd
sudo systemctl enable oddjobd
Login Test:
I logged out of the system and logged back in using an Active Directory user account to ensure that the domain join was successful.

Results:
The Linux server web01 was successfully joined to the Active Directory domain yourdomain.local. Active Directory users are now able to log in to the Linux system using their domain credentials. The system is now integrated with centralized user management through Active Directory.

