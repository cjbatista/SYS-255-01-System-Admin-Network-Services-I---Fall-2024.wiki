Deliverable 3: Ping Sweeper Script
Script: ping_sweeper.sh

Description
This script pings a range of IP addresses from 192.168.4.1 to 192.168.4.10 and only displays the responses from hosts that are reachable.

Syntax
bash
Copy code
#!/bin/bash
for i in {1..10}; do
    ping -c 1 192.168.4.$i > /dev/null
    if [ $? -eq 0 ]; then
        echo "192.168.4.$i is reachable"
    else
        echo "192.168.4.$i is not reachable"
    fi
done
Run Instructions
Make the script executable:
bash
Copy code
chmod +x ping_sweeper.sh
Run the script:
bash
Copy code
./ping_sweeper.sh
Example Output
csharp
Copy code
192.168.4.1 is not reachable
192.168.4.2 is reachable
192.168.4.3 is not reachable
...
Deliverable 4: DNS Lookup Script
Script: nslu.sh

Description
This script performs an nslookup for each IP address in the range 192.168.4.1 to 192.168.4.10 and filters to show just the DNS names (if available).

Syntax
bash
Copy code
#!/bin/bash
for i in {1..10}; do
    nslookup 192.168.4.$i | grep 'name'
done
Run Instructions
Make the script executable:
bash
Copy code
chmod +x nslu.sh
Run the script:
bash
Copy code
./nslu.sh
Example Output
lua
Copy code
name fw02-rubeus.rubeus.local.
name web01-rubeus.rubeus.local.
name ad02-rubeus.rubeus.local.
...
Deliverable 5: Modified Script for Input Parameters
Script: ping_sweeper_custom.sh

Description
This is a modified version of the Ping Sweeper script that accepts a network prefix as an input parameter, allowing for a dynamic IP range.

Syntax
bash
Copy code
#!/bin/bash
prefix=$1
for i in {1..10}; do
    ping -c 1 $prefix.$i > /dev/null
    if [ $? -eq 0 ]; then
        echo "$prefix.$i is reachable"
    else
        echo "$prefix.$i is not reachable"
    fi
done
Run Instructions
Make the script executable:
bash
Copy code
chmod +x ping_sweeper_custom.sh
Run the script with a network prefix:
bash
Copy code
./ping_sweeper_custom.sh 10.0.5
Example Output
csharp
Copy code
10.0.5.1 is not reachable
10.0.5.2 is reachable
10.0.5.3 is not reachable
...
Deliverable 6: Nmap Script with User Input
Script: nmap_custom_scan.sh

Description
This script prompts the user for nmap parameters, then runs nmap with the specified options on the 10.0.5.0/24 network.

Syntax
bash
Copy code
#!/bin/bash

# Prompt user for nmap parameters
echo "Enter nmap scan parameters (e.g., -sP, -sT, -A):"
read scan_params

# Run nmap with user input and target network
echo "Running nmap scan with parameters: $scan_params on 10.0.5.0/24"
nmap $scan_params 10.0.5.0/24
Run Instructions
Install nmap if not installed:
bash
Copy code
sudo yum install nmap -y
Make the script executable:
bash
Copy code
chmod +x nmap_custom_scan.sh
Run the script and provide nmap parameters when prompted:
bash
Copy code
./nmap_custom_scan.sh
Example Output
csharp
Copy code
Enter nmap scan parameters (e.g., -sP, -sT, -A):
-sP
Running nmap scan with parameters: -sP on 10.0.5.0/24
Starting Nmap 7.91 ( https://nmap.org ) at 2024-11-10 13:45 UTC
Nmap scan report for 10.0.5.1
Host is up (0.0012s latency).
Nmap scan report for 10.0.5.2
Host is up (0.00098s latency).
...
