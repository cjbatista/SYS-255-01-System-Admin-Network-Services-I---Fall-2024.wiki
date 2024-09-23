Objective:
Install and configure DHCP services on Rocky Linux 8.6, simulate real-world network scenarios, and analyze network traffic using Wireshark.



Steps:
Install and Configure DHCP Services:

Use yum to install DHCP.
Edit /etc/dhcp/dhcpd.conf to set domain name as yourname.local.
Start DHCP service with systemctl start dhcpd and ensure it runs on boot.
Firewall Configuration:

Use firewall-cmd to allow DHCP traffic.
Remember to apply the --permanent flag and reload the firewall.
Windows 10 Client DHCP Configuration:

Configure WKS01 to use dynamic addressing.
Validate IP configuration with ipconfig /all.
Log Analysis:

Use sudo cat /var/log/messages | grep wks01-yourname to verify DHCP requests.
Wireshark Capture:

Capture the four DHCP messages (Discover, Offer, Request, Acknowledge) by filtering traffic to UDP port 67.
Analyze source/destination addresses and ports.
