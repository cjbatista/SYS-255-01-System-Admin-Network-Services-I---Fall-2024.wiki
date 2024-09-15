This lab walks you through configuring a RockyOS virtual machine to serve as a DHCP server in a network. The focus is on configuring network settings, adding privileged users, testing connectivity, and managing the system remotely.

To set a static IP address on CentOS:
Edit Network Config File:
Open /etc/sysconfig/network-scripts/ifcfg-eth0 in a text editor.
Set BOOTPROTO=none, and specify IPADDR, NETMASK, and GATEWAY.
Restart Network:
Run sudo systemctl restart network or sudo service network restart.
Verify:
Use ip addr show eth0 to check the new IP address.

Deliverables:
Ping Test:

Provide screenshots of successful pings to google.com, ad01, and fw01.
DNS Test:

Provide a screenshot of a successful ping to dhcp01 from wks01 without using the fully qualified domain name.
SSH Session:

Provide a screenshot showing a successful SSH session to dhcp01 as your named user.
Command History:

Provide the first 10 commands in your .bash_history file.
Bash History Security:

Pro: Useful for auditing and troubleshooting.
Con: Can expose sensitive information if commands contain passwords.
Command to Clear History: history -c (to clear the current session) and rm ~/.bash_history (to remove the file permanently).

