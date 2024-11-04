Introduction
The objective of this lab was to install and configure a Windows DHCP Server to manage IP address allocation within a network. This document serves as a comprehensive guide to the configuration process and the issues encountered along the way.

Prerequisites
A Windows Server operating system with administrative privileges.
PowerShell access to manage DHCP services.
Familiarity with networking concepts, including IP address allocation and subnetting.
Installation Steps
Open PowerShell as Administrator: To ensure all commands have the necessary permissions.
Install the DHCP Server Role: Execute the following commands:
powershell
Copy code
Get-WindowsFeature -Name DHCP
Install-WindowsFeature -Name DHCP -IncludeManagementTools
Configuration Steps
Add a DHCP Scope: After verifying the installation, I attempted to add a DHCP scope using the command:
powershell
Copy code
Add-DhcpServerv4Scope -Name "ScopeName" -StartRange 10.0.5.150 -EndRange 10.0.5.200 -SubnetMask 255.255.255.0
Challenges and Solutions
Challenge 1: Existing DHCP Scope Conflict
Problem: While trying to add a new DHCP scope, I received errors indicating that there was an existing DHCP scope which prevented the addition of the new one.

Solution:

I first listed the existing DHCP scopes using:
powershell
Copy code
Get-DhcpServerv4Scope
Identified the conflicting scope and removed it using:
powershell
Copy code
Remove-DhcpServerv4Scope -ScopeId 10.0.5.0 -Confirm:$false
Challenge 2: Command Parameter Errors
Problem: Encountered several errors related to incorrect parameters while attempting to add a scope.

Solution:

Verified the correct parameters for the Add-DhcpServerv4Scope cmdlet and corrected typos.
Ensured I was using the proper cmdlet syntax and confirmed I had administrative access to run these commands.
Challenge 3: Command Not Found
Problem: During my attempts to add the DHCP scope, I received errors stating that specific parameters did not exist.

Solution:

Investigated the DHCP server feature installation to ensure all management tools were included. After confirming the installation, I successfully executed the commands.
Conclusion
Successfully configuring the Windows DHCP Server involved overcoming several challenges, primarily related to existing configurations and command syntax errors. This process reinforced my understanding of DHCP management and provided valuable hands-on experience.