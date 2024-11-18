Level 0 → Level 1
SSH Command:


ssh bandit0@bandit.labs.overthewire.org -p 2220
Password: bandit0

Instructions:

Use ls to list files.
Use cat to read the readme file.
Commands:

ls
cat readme
The output is the password for Level 1.

Level 1 → Level 2
SSH Command:


ssh bandit1@bandit.labs.overthewire.org -p 2220
Password: (from Level 0’s readme file).

Instructions:

The password is in a file named -.
Commands:
cat ./-

Level 2 → Level 3
SSH Command:

ssh bandit2@bandit.labs.overthewire.org -p 2220
Password: (from Level 1’s - file).

Instructions:

Password is in a file called spaces in this filename.
Commands:

cat "spaces in this filename"
Level 3 → Level 4
SSH Command:
ssh bandit3@bandit.labs.overthewire.org -p 2220
Password: (from Level 2’s file).

Instructions:

Password is hidden in a file located in the inhere directory.
Commands:


cd inhere
ls -a
cat ...Hiding-From-You

Level 4 → Level 5
SSH Command:
ssh bandit4@bandit.labs.overthewire.org -p 2220
Password: (from Level 3’s .hidden file).

Instructions:

Password is in a human-readable file in the inhere directory.
Commands:

code:
cd inhere
file ./*
cat ./-file07

Level 5 → Level 6
SSH Command:


ssh bandit5@bandit.labs.overthewire.org -p 2220
Password: (from Level 4’s readable file).

Instructions:

Password is in a file with size 1033 bytes in the inhere directory.
Commands:


cd inhere
find . -size 1033c
cat ./maybehere07/.file2

Level 6 → Level 7
SSH Command:

ssh bandit6@bandit.labs.overthewire.org -p 2220
Password: (from Level 5’s file).

Instructions:

Password is in a file somewhere on the server, owned by bandit7 and group bandit6.
Commands:


find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password

Level 7 → Level 8
SSH Command:


ssh bandit7@bandit.labs.overthewire.org -p 2220
Password: (from Level 6’s file).

Instructions:

Password is stored in a file called data.txt next to "millionth."
Commands:


grep millionth data.txt

Level 8 → Level 9
SSH Command:


ssh bandit8@bandit.labs.overthewire.org -p 2220
Password: (from Level 7’s file).

Instructions:
Password is in data.txt and is the only line with unique characters.

Commands:
sort data.txt | uniq -u

Level 9 → Level 10
SSH Command:


ssh bandit9@bandit.labs.overthewire.org -p 2220
Password: (from Level 8’s output).

Instructions:

Password is in data.txt and is a string of characters that appear only once.
Commands:


strings data.txt | grep -E '[a-zA-Z0-9]{32}'

Level 10 → Level 11
SSH Command:

ssh bandit10@bandit.labs.overthewire.org -p 2220
Password: (from Level 9’s output).

Instructions:
Password is in data.txt and is base64 encoded.

Commands:


cat data.txt | base64 -d

Level 11 → Level 12
SSH Command:


ssh bandit11@bandit.labs.overthewire.org -p 2220
Password: (from Level 10’s decoded string).

Instructions:

Password is in data.txt and is ROT13 encoded.
Commands:

cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'

Level 12 → Level 13
SSH Command:


ssh bandit12@bandit.labs.overthewire.org -p 2220
Password: (from Level 11’s decoded string).

Instructions:

Password is in a file with hex-encoded data.
Commands:

mkdir /tmp/lv12
cp data.txt /tmp/lv12
cd /tmp/lv12
file everything
mv daata daata.gz
gzip -d daata.gz
tar -xf data5.bin
tar -xf data6.bin.out
tar -xf data6.tar
cat data8

Bandit Level 13 → 14
Goal:
The password for the next level is stored in ~/sshkey.private. Use this SSH private key to log in to the next level.

Steps:
View the private key:

ls -l
ssh -p 2220 -i sshkey.private bandit14@localhost
cat /etc/bandit_pass/bandit14


Bandit Level 14 → 15

cat /etc/bandit_pass/bandit14
nc localhost 30000
8x...

Bandit Level 15 → 16
openssl s_client -connect localhost:30001


Bandit Level 16 → 17
kSkv...

nmap -p 31000-32000 localhost
openssl s_client -quiet -connect localhost:31790
[paste the current password]

mkdir /tmp/random_sshkey
cd /tmp/random_sshkey
ls
chmod 400 private.key
ssh -p 2220 -i private.key bandit17@localhost

Bandit Level 17 → 18

cat /etc/bandit_pass/bandit17
ls
diff passwords.old passwords.new

Bandit Level 18 → 19
ssh -p 2220 bandit18@bandit.lab.overthewire.org cat readme
enter pass:
Bandit Level 19 → 20
./bandit20-do cat /etc/bandit_pass/bandit20

Bandit Level 20 → 21

nc -v -l -p 12345
enter pass:

open new terminal
bandit20@bandit.lab.overthewire.org
./suconnect 12345
sends passward




