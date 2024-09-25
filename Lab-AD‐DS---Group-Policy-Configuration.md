Objective:
Create an Organizational Unit (OU) structure and enforce a Group Policy Object (GPO) to apply settings to specific groups and computers within the domain.
Steps:
Create OU Structure:

Create SYS255 OU.
Add child OUs: Accounts, Computers, and Groups.
Create Users & Groups:

Create users: Alice, Bob, and Charlie in SYS255\Accounts.
Move WKS01 to SYS255\Computers.
Create a custom-desktop group in SYS255\Groups, add Alice and Bob as members (exclude Charlie).
Configure GPO:

Create a new GPO: sys255-desktop in the SYS255 OU.
Apply the GPO only to members of custom-desktop group by:
Adding custom-desktop to the Security Filter.
Removing Authenticated Users from the Security Filter.
Adding Domain Computers (with limited permissions).
Remove Recycle Bin Icon:

In User Configuration, enable Remove Recycle Bin Icon from Desktop under Administrative Templates.
Notes:
The GPO applies user-level settings (e.g., removing Recycle Bin) based on group membership.
The setup ensures policies are enforced only on specific users and computers within the domain.