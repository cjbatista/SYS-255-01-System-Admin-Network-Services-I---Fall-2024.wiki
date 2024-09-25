Task:
Create a new user called Fred, and two new groups called Marketing and Management.
Add Bob and Fred to the Marketing group.
Add Alice to the Management group.
Create directories ~/marketing and ~/management.
Solve the following file access control issues:
Only the Marketing group should have access to a file ~/marketing/newproducts.txt.
Bob and Fred should be able to see newproducts.txt, but only Fred should be able to modify the file.
A file ~/management/bobreview.txt should only be accessible to Alice and the Management group.

# Add new user Fred
sudo useradd fred

# Create groups Marketing and Management
sudo groupadd marketing
sudo groupadd management

# Add Bob and Fred to the Marketing group
sudo usermod -aG marketing bob
sudo usermod -aG marketing fred

# Add Alice to the Management group
sudo usermod -aG management alice

# Create marketing and management directories
mkdir ~/marketing ~/management

# Set group ownership for directories
sudo chown :marketing ~/marketing
sudo chown :management ~/management

# Grant group read/write/execute permissions for directories
sudo chmod 770 ~/marketing
sudo chmod 770 ~/management

# Create newproducts.txt
sudo touch ~/marketing/newproducts.txt

# Set group ownership to 'marketing'
sudo chown :marketing ~/marketing/newproducts.txt

# Grant read-only permission to the group, and write permission only to Fred
sudo chmod 640 ~/marketing/newproducts.txt

# Assign Fred as the owner to allow modifications
sudo chown fred ~/marketing/newproducts.txt

# Create bobreview.txt
sudo touch ~/management/bobreview.txt

# Set ownership to Alice and group ownership to 'management'
sudo chown alice:management ~/management/bobreview.txt

# Grant read/write access to Alice, and read-only to the group
sudo chmod 640 ~/management/bobreview.txt

# Verify permissions for ~/marketing/newproducts.txt
ls -l ~/marketing/newproducts.txt
# Output should look like:
# -rw-r----- 1 fred marketing <size> <date> newproducts.txt

# Verify permissions for ~/management/bobreview.txt
ls -l ~/management/bobreview.txt
# Output should look like:
# -rw-r----- 1 alice management <size> <date> bobreview.txt

Final Output:
~/marketing/newproducts.txt:
Fred: Can read and modify.
Bob and Marketing group: Can only read.
~/management/bobreview.txt:
Alice: Can read and write.
Management group: Can only read.
