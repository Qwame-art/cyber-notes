## Day 1 Week 5  Your own Linux: Ubuntu Server in a virtual machine
(week 4 recap) , then what a virtual machine is
1. File extensions: Never trust a file's extension alone; check its actual file signature.
2. File signatures: Use Format-Hex to inspect a file's first bytes and identify its real file type.
3. SHA-256: A file's SHA-256 hash helps identify its exact contents; even a small change produces a different hash.
4. VirusTotal: Search using a file's hash, and remember that no existing report does not mean the file is safe.
5. File safety: Don't open suspicious files or upload private files just to check them.


Install VirtualBox, download Ubuntu Server, check its hash
Laptop Readiness and Virtual Machine Setup

1. Check laptop readiness

(a) Virtualization: Enabled.

(b) Total RAM: 16 GB DDR4.

(c) C: drive free space: 116 GB free of 309 GB.

Outcome: My laptop meets the minimum requirements for installing and running a virtual machine.

2. Install VirtualBox

- Downloaded VirtualBox from the official website: https://www.virtualbox.org/wiki/Downloads
- Installed Oracle VirtualBox using the default installation settings.
- Accepted the network interface installation prompt.
- Completed the installation successfully.
- Opened VirtualBox to confirm that it was installed.

VirtualBox version: [Enter your installed version from Help → About VirtualBox.]

3. Download Ubuntu Server

- Downloaded Ubuntu Server from: https://ubuntu.com/download/server
- Saved the ISO file in the Downloads folder.
- Confirmed that the downloaded file was the Ubuntu Server ISO, not Ubuntu Desktop.

ISO filename: "ubuntu-26.04.1-live-server-amd64.iso"

4. Check Ubuntu ISO file integrity

Command used in PowerShell:

"Get-FileHash .\ubuntu-26.04.1-live-server-amd64.iso"

First 8 hash symbols: [Enter first 8 symbols.]

Last 6 hash symbols: [Enter last 6 symbols.]

Comparison with Ubuntu's official SHA256SUMS: [Match / No match]

Outcome: Verified the Ubuntu Server download using its SHA256 hash.



## Day 2 Create the VM and install Ubuntu Server
Creating a Virtual Machine and Installing Ubuntu Server

1. Create a Virtual Machine

I used Oracle VirtualBox to create a new virtual machine for installing Ubuntu Server.

Steps followed:

1. Opened Oracle VirtualBox.
2. Clicked on New to create a virtual machine.
3. Entered "ubuntu-lab" as the virtual machine name.
4. Selected the Ubuntu Server ISO file from the Downloads folder.
5. Selected the following operating system settings:
   - Type: Linux
   - Subtype: Ubuntu
   - Version: Ubuntu (64-bit)
6. Unticked Install OS Using Unattended Installation because I wanted to install Ubuntu manually.
7. Set the Base Memory to 2048 MB (2 GB).
8. Set the number of Processors to 2.
9. Set the virtual hard disk size to 25 GB.
10. Left Pre-allocate Full Size unticked.
11. Reviewed the settings and clicked Finish.

2. Virtual Machine Configuration

The virtual machine was configured with the following specifications:

Setting| Configuration
VM Name| ubuntu-lab
Operating System| Ubuntu (64-bit)
Memory (RAM)| 2048 MB (2 GB)
Processors| 2
Disk Size| 25 GB
Pre-allocate Full Size| Disabled
VM Folder| [Enter the folder location shown by VirtualBox]

Outcome: Successfully created the Ubuntu Server virtual machine in VirtualBox.

3. Installing Ubuntu Server

After creating the virtual machine, I started the Ubuntu Server installation.

Steps followed:

1. Selected "ubuntu-lab" in VirtualBox.
2. Clicked Start to boot the virtual machine.
3. Waited for the Ubuntu installer to load.
4. Selected the installation language.
5. Followed the installer instructions and reviewed the keyboard configuration.
6. Continued through the network configuration screen.
7. Recorded the network address displayed under the "enp0s3" network interface.
8. Continued with the storage configuration.
9. Reviewed the installation summary and proceeded with the installation.
10. Entered my first name as the user name and used "ubuntu-lab" as the server name.
11. Created a private password for my Ubuntu account.
12. Selected Install OpenSSH server on the SSH configuration screen.
13. Selected Skip for now on the Ubuntu Pro screen.
14. Left the featured snaps selection empty.
15. Waited for the Ubuntu Server installation to complete.
16. Selected Reboot Now when the installation finished.

4. Installation Results

(a) Network address displayed under "enp0s3":

[Enter the DHCPv4 address displayed during installation.]

(b) Installation time:

[Enter the number of minutes taken from "Installing system" to "Reboot Now".]

(c) Installation status:

[Write whether Ubuntu Server installed successfully.]

5. Security and Password Management

I stored my Ubuntu username and password in my private "bandit.txt" file outside my "cyber-notes" repository.

I did not include my password in my GitHub notes to protect my login credentials.

Conclusion

I learned how to create and configure a virtual machine using Oracle VirtualBox and install Ubuntu Server manually. I also learned about virtual memory allocation, processors, virtual disk storage, network configuration and SSH installation.







## Day 3 First login: users, root, sudo, apt and permission
Log in, update, look around, then snapshot and SSH
First Login, Linux Administration, File Permissions and SSH

1. First Login to Ubuntu Server

After completing the Ubuntu Server installation, I restarted the virtual machine.

Steps followed:

1. Waited for the installation process to finish.
2. Selected Reboot Now.
3. Pressed Enter when prompted to remove the installation medium.
4. Waited for the Ubuntu Server login screen.
5. Entered my Ubuntu username.
6. Pressed Enter.
7. Entered my password and pressed Enter to log in.

Outcome: Successfully logged into the Ubuntu Server virtual machine.

2. Identifying the Ubuntu System

After logging in, I executed the following commands:

Command 1:
"whoami"

Purpose: Displays the username of the currently logged-in user.

Output: [Enter the username displayed.]

Command 2:
"hostname"

Purpose: Displays the hostname of the computer.

Output: [Enter the hostname displayed.]

Command 3:
"cat /etc/os-release"

Purpose: Displays information about the installed operating system.

PRETTY_NAME line: [Copy the PRETTY_NAME line displayed.]

Command 4:
"ip a"

Purpose: Displays network interfaces and their IP addresses.

IP address under enp0s3: [Enter the inet address displayed.]

Network address comparison:

Is the Day 3 IP address the same as the Day 2 network address?

Answer: Yes

3. Updating and Installing Software

I used the Advanced Package Tool (APT) to update and install software packages.

Commands used:

1. "sudo apt update"

Purpose: Updates the package lists from the software repositories.

2. "sudo apt upgrade"

Purpose: Upgrades installed software packages to their latest available versions.

3. "sudo apt install tree"

Purpose: Installs the tree utility, which displays directories and files in a tree-like structure.

4. "tree /etc/apt"

Purpose: Displays the directory structure and files inside "/etc/apt".

5. "ls /root"

Purpose: Attempts to list the contents of the root user's home directory.

6. "sudo ls -a /root"

Purpose: Lists all files, including hidden files, in the root user's home directory with administrator privileges.

Results:

(a) Number displayed after Upgrading:

[Enter the number shown in the apt upgrade summary.]

(b) Error produced by "ls /root":

[Copy the exact error message.]

(c) Explanation:

The "ls /root" command failed because my normal user account did not have permission to access the root user's home directory. The "sudo ls -a /root" command worked because sudo allowed me to execute the command with administrator privileges.

4. Understanding Linux File Permissions

I used the following command:

"ls -l /etc/passwd /etc/shadow"

Purpose: Displays the permissions, owners, groups and other details of the two files.

Output:

1. [Copy the complete first line for /etc/passwd.]
2. [Copy the complete second line for /etc/shadow.]

Permission analysis:

File 1: "/etc/passwd"

- Owner: [Enter owner.]
- Group: [Enter group.]
- Everyone else: [Read/Nothing.]

File 2: "/etc/shadow"

- Owner: [Enter owner.]
- Group: [Enter group.]
- Everyone else: [Read/Nothing.]

Access restriction test:

Command used:

"cat /etc/shadow"

Error message: [Copy the exact error message.]

Explanation:

It is good that I received a permission-denied error because "/etc/shadow" contains sensitive password authentication information. Restricting access helps protect user account security.

5. Creating a Virtual Machine Snapshot

Before configuring SSH, I shut down the Ubuntu Server virtual machine.

Command used inside Ubuntu:

"sudo poweroff"

After the VM powered off, I opened PowerShell and executed:

cd "C:\Program Files\Oracle\VirtualBox"
.\VBoxManage snapshot ubuntu-lab take fresh-install

Purpose: Created a snapshot named "fresh-install" to save the current state of the virtual machine.

6. Configuring SSH Access

I configured port forwarding in VirtualBox using PowerShell.

Command used:

.\VBoxManage modifyvm ubuntu-lab --natpf1 "ssh,tcp,127.0.0.1,2222,,22"

Purpose: Configured port forwarding to allow SSH connections from Windows to the Ubuntu Server virtual machine.

The configuration uses:

- Host address: "127.0.0.1"
- Host port: "2222"
- Guest port: "22"
- Protocol: TCP

After configuring port forwarding, I started the Ubuntu Server virtual machine and waited for the login screen.

7. Connecting to Ubuntu Server Through SSH

I opened PowerShell and used the SSH command:

ssh myusername@127.0.0.1 -p 2222

I replaced "myusername" with my actual Ubuntu username.

I accepted the server fingerprint when prompted and entered my Ubuntu password.

Results:

(a) SSH login prompt:

[Enter the prompt displayed after successful login, e.g. myusername@ubuntu-lab:~$]

(b) Parts of the SSH command:

- User: My Ubuntu username.
- Host: "127.0.0.1"
- Port: "2222"

(c) Meaning of 127.0.0.1:

127.0.0.1 is the localhost address, which refers to the same computer from which the connection is made. In this exercise, it allows Windows to connect to the Ubuntu virtual machine through the configured port forwarding.

Command used to leave the SSH session:

"exit"

8. Conclusion

I learned how to log into Ubuntu Server, identify the operating system, check network information, update and install software, understand Linux file permissions, create virtual machine snapshots and establish an SSH connection from Windows to Ubuntu Server.



## Day 4 Redirecting, cat, less, wc and pipes
A bigger log, counted and piped
 Creating a Lab, Pipes and Redirection

1. Make "~/lab" and Create a Log

I created a directory called "lab" in my home directory and entered it.

Commands used:

mkdir ~/lab
cd ~/lab

I created a log file called "access.log" using the following commands:

echo "08:01 login ama OK" > access.log
echo "08:05 login kofi FAILED" >> access.log
echo "08:06 login kofi FAILED" >> access.log
echo "08:07 login kofi FAILED" >> access.log
echo "08:09 login kofi OK" >> access.log
echo "08:15 login esi FAILED" >> access.log
echo "08:20 login yaw OK" >> access.log
echo "08:30 logout ama" >> access.log

I checked the number of lines in the file:

wc -l access.log

Expected output:

8 access.log

Explanation: The ">" operator creates or overwrites a file, while ">>" appends new content to an existing file. The "wc -l" command counts the number of lines in a file.

2. Pipes

A pipe ("|") passes the output of one command as input to another command.

(a) Count the lines in access.log

Command:

cat access.log | wc -l

Output:

8

(b) Display the fourth line of access.log

Command:

head -n 4 access.log | tail -n 1

Output:

08:07 login kofi FAILED

(c) Count the entries in /etc

Command:

ls /etc | wc -l

Output:

[Write the number displayed by your terminal here.]

(d) Using the less command

Command:

less access.log

I pressed Space to move down to the next page and "q" to quit and return to the terminal.

(e) Why does (a) print only 8?

The pipe sends the contents of the file to "wc -l" as standard input, so it prints only the line count without the filename.

3. Where Errors Go – Redirection

I used the following commands to practise error redirection:

(a) Display an error

Command:

ls /nothing

Expected output:

ls: cannot access '/nothing': No such file or directory

(b) Redirect output to a file

Command:

ls /nothing > out.txt

Did the error still show on the screen? Yes.

(c) Display the contents of out.txt

Command:

cat out.txt

Output:

nothing

(d) Redirect the error message to errors.txt

Command:

ls /nothing 2> errors.txt
cat errors.txt

Expected output:

ls: cannot access '/nothing': No such file or directory

(e) Hide the error message

Command:

ls /nothing 2>/dev/null

Output:

Nothing is displayed on the screen.

4. Summary

- A pipe ("|") passes the output of one command to another command.
- ">" redirects standard output to a file.
- ">>" appends standard output to a file.
- "2>" redirects error messages to a file.
- "/dev/null" discards redirected output.
- "less" allows users to view a file page by page.
- Space moves down, while "q" exits the "less" viewer.



## Day 5  sort, uniq, wildcards, diff and file
Count names, use wildcards, compare two logs, unmask a file
1. Sort and Uniq

I created a file called "names.txt" in the "lab" directory.

Commands used:

echo "kofi" > names.txt
echo "ama" >> names.txt
echo "kofi" >> names.txt
echo "esi" >> names.txt
echo "kofi" >> names.txt
echo "ama" >> names.txt
echo "yaw" >> names.txt

(a) Sort the names alphabetically

Command:

sort names.txt

Output:

ama
ama
esi
kofi
kofi
kofi
yaw

(b) Display consecutive duplicate lines only once

Command:

uniq names.txt

Output:

kofi
ama
kofi
esi
kofi
ama
yaw

(c) Sort and remove duplicates

Command:

sort names.txt | uniq

Output:

ama
esi
kofi
yaw

(d) Count the occurrences of each name

Command:

sort names.txt | uniq -c

Output:

      2 ama
      1 esi
      3 kofi
      1 yaw

(e) Display names that occur only once

Command:

sort names.txt | uniq -u

Output:

esi
yaw

(f) Why did (b) still print kofi three times?

The "uniq" command only removes consecutive duplicate lines, and the original file had other names between the occurrences of kofi.

2. Wildcards

I created four files using:

touch day1.txt day2.txt day3.txt notes.md

(a) Display all filenames ending in .txt

Command:

echo *.txt

Output:

access.log? 

Expected output in a fresh lab containing the files created in this exercise and the earlier "out.txt", "access2.log", etc. will depend on which files are present. Record the exact filenames displayed by your terminal.

(b) List files matching day?.txt

Command:

ls day?.txt

Output:

day1.txt  day2.txt  day3.txt

(c) Display numbers from 1 to 5

Command:

echo {1..5}

Output:

1 2 3 4 5

(d) Create three directories and list the contents

Command:

mkdir week{1..3}
ls

The three new directory names are:

week1
week2
week3

3. Diff and File

I created a copy of "access.log" and added one new login entry to the copy.

Commands used:

cp access.log access2.log
echo "08:45 login kofi FAILED" >> access2.log

(a) Compare the two files

Command:

diff access.log access2.log

Expected output:

8a9
> 08:45 login kofi FAILED

(b) What does 8a9 mean?

"8a9" means that a line was added to the second file after line 8 of the first file, making it line 9 in the second file.

(c) Identify the file type of access.log

Command:

file access.log

Expected output:

access.log: ASCII text

(d) Copy grep and identify its file type

Commands:

cp /usr/bin/grep photo.jpg
file photo.jpg

Expected output:

photo.jpg: ELF 64-bit LSB pie executable, ...

The ".jpg" extension did not fool the "file" command because it examines the actual contents and file signature rather than relying only on the filename extension.

4. Summary

- "sort" arranges lines alphabetically.
- "uniq" removes consecutive duplicate lines.
- "uniq -c" counts repeated lines.
- "uniq -u" displays lines that occur only once.
- "*" matches any number of characters.
- "?" matches one character.
- "{1..5}" generates a sequence of numbers.
- "diff" compares two files and identifies their differences.
- "file" identifies a file type by examining its contents.



## Day 6 find, grep, and review
find and grep in your lab, then Bandit levels 4 to 9, then your week report
 Find, Grep and OverTheWire Bandit

1. Find and Grep

(a) Find all log files

Command:

find ~/lab -name "*.log"

Expected matching files:

[Your lab path]/access.log
[Your lab path]/access2.log

(b) Find all directories

Command:

find ~/lab -type d

Expected directories:

[Your lab path]
[Your lab path]/week1
[Your lab path]/week2
[Your lab path]/week3

(c) Find files with a size of exactly 8 bytes

Command:

find ~/lab -size 8c

Expected output:

[Your lab path]/hello.txt

(d) Find lines containing FAILED

Command:

grep FAILED access.log

Expected output:

08:05 login kofi FAILED
08:06 login kofi FAILED
08:07 login kofi FAILED
08:15 login esi FAILED

(e) Count lines containing FAILED

Command:

grep -c FAILED access.log

Output:

4

(f) Find lines containing both kofi and OK

Command:

grep kofi access.log | grep OK

Output:

08:09 login kofi OK

(g) Find files owned by root and belonging to the shadow group

Command:

find /etc -user root -group shadow

First three lines of output:

[Copy the first three lines displayed by your terminal here.]

(h) Repeat the search while hiding error messages

Command:

find /etc -user root -group shadow 2>/dev/null

Output:

[Copy the output displayed by your terminal here.]

(i) What did 2>/dev/null remove from (g)?

It redirected error messages to "/dev/null", preventing them from appearing on the screen.

2. OverTheWire Bandit – Levels 4 to 9

I practised the OverTheWire Bandit challenges and worked towards logging in as bandit9.

Level 4 → Level 5: Used the "file" command to identify the human-readable file.

Level 5 → Level 6: Used "find" with file-size and executable-permission filters to locate the required file.

Level 6 → Level 7: Used "find" to search by file owner, group and size.

Level 7 → Level 8: Used "grep" to locate the required word in a file.

Level 8 → Level 9: Used "sort" and "uniq" to identify the line that appeared only once.

Security note: Bandit passwords were kept privately in "bandit.txt" and were not included in this repository.

3. Summary

- "find" searches for files and directories using specified conditions.
- "grep" searches for matching text inside files.
- "-name" searches by filename.
- "-type d" searches for directories.
- "-size" searches by file size.
- "-user" and "-group" filter by ownership.
- "-c" counts matching lines.
- "2>/dev/null" hides error messages.
- "sort | uniq" helps identify unique lines.
