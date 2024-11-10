Objective: Install Apache HTTP server and configure the firewall to allow HTTP (80/tcp) and HTTPS (443/tcp) traffic.

Steps Taken:
Installed Apache HTTP Server:
I installed the Apache HTTP server (httpd) on the Linux system:

bash
Copy code
sudo yum install -y httpd
Started Apache HTTP Server:
I started the Apache service and enabled it to start on boot:

bash
Copy code
sudo systemctl start httpd
sudo systemctl enable httpd
Configured Firewall to Allow HTTP and HTTPS Traffic:
I added HTTP (port 80) and HTTPS (port 443) services to the firewall permanently:

bash
Copy code
sudo firewall-cmd --zone=public --add-service=http --permanent
sudo firewall-cmd --zone=public --add-service=https --permanent
sudo firewall-cmd --reload
Verified Firewall Settings:
I verified that the firewall was configured correctly by listing all allowed services:

bash
Copy code
sudo firewall-cmd --list-all
Tested Apache Installation:
I accessed the default Apache web page by navigating to http://web01 in a browser to ensure that the Apache HTTP server was running correctly.

Created Custom index.html Page:
I created a custom index.html page with a welcome message and the server’s hostname:

bash
Copy code
echo "<h1>Welcome to web01</h1>" | sudo tee /var/www/html/index.html
Results:
The Apache HTTP server was successfully installed and configured on the web01 Linux system. The firewall was properly configured to allow HTTP and HTTPS traffic. A custom welcome page was created and displayed successfully when accessing the web server by its hostname.

