Welcome to the SYS-255-01-System-Admin-Network-Services-I---Fall-2024 wiki!

* Lab 01 - Virtual Firewall and Windows 10 Configuration
> First step in building a small enterprise network
> Working in vSphere on fw01 pfsense and wks01 windows VM. 
Working with LAN and WAN, we added to fw01 and configured information and IP addresses. We configured the LAN and WAN by looking at both MAC addresses and identifying which one was which. After that, we set the interface IP address. 
> Next, we set up the hostname on our wks01 VM and a new local administrator account.
[specific instructions](https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit?usp=sharing)
> Once logged into the admin account, set up the LAN ipv4 connection with fw01 by going into the control panel and ethernet ipv4 properties. 
> Go into the browser, enter the LAN ipv4, and log into pfsense. 

Specific questions I had: 
The lab mentioned IPv4 properties. I was stunned at first by how to access and configure them, but after some time, I realized that you can access IPv4 directly with the control panel and ethernet properties.
This lab also mentioned DHCP a couple of times. Dynamic Host Configuration Protocol is a system that automatically assigns IP addresses to devices on a network, like your phone after you ask to join the network. 
This lab also mentioned the Upstream gateway. An upstream gateway is like the main exit or entrance point for your network to reach the Internet. It manages all the incoming and outgoing traffic, ensuring data gets where it needs to go. 
