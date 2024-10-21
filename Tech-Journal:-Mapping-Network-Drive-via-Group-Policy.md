Objective
To create a Group Policy Object (GPO) that maps the S:\ drive to the \\FS01\Sales share for all users in the Sales-Users group.

Prerequisites
Access to Active Directory (AD02).
User accounts: Bob and Alice in the Sales-Users group.
FS01 server configured with the Sales share.
Steps
1. Open Group Policy Management
Log in to AD02 using your -adm credentials.
Open the Group Policy Management console:
Press Win + R, type gpmc.msc, and hit Enter.
2. Create a New Group Policy Object (GPO)
In the Group Policy Management window, navigate to your domain.
Right-click the Organizational Unit (OU) where the Sales-Users group is located.
Select Create a GPO in this domain, and Link it here....
Name the GPO “Map S Drive to Sales Share” and click OK.
3. Edit the GPO
Right-click the new GPO and select Edit.
In the Group Policy Management Editor, navigate to:
rust
Copy code
User Configuration -> Preferences -> Windows Settings -> Drive Maps
4. Configure the Mapped Drive
Right-click on Drive Maps and select New -> Mapped Drive.
In the New Drive Properties window, configure the following:
Location: \\FS01\Sales
Drive Letter: S:
Reconnect: Check this box.
User Configuration: Set to Update.
5. Enable Item-Level Targeting
Go to the Common tab in the New Drive Properties window.
Check the box for Item-level targeting.
Click on Targeting... to define conditions.
Click New Item -> Security Group.
Enter the name of the Sales-Users group.
6. Close the GPO Editor
Close the Group Policy Management Editor.
Ensure the GPO is linked to the correct OU.
7. Apply the Group Policy
On WSK02, open a command prompt:
Press Win + R, type cmd, and hit Enter.
Run the command to force the policy update:
bash
Copy code
gpupdate /force
8. Verify Mapped Drive
Open File Explorer on WSK02.
Check if the S: drive is mapped to \\FS01\Sales.
9. Check Group Policy Results
In the command prompt on WSK02, run:
bash
Copy code
gpresult /h C:\Path\To\Your\Folder\gpresult.html
Open the gpresult.html file in a web browser.
Review the output to ensure the correct GPO is applied.
