## Day 1 week 6 Week 5 recap, then disk space and processes
Rules
1. Practise in a VM and take a snapshot first One command restores it; your laptop is never at
risk
2. Check every download's SHA-256 hash against the maker's list A changed file = a changed hash
3. sudo for one command at a time; read permissions as type, owner, group, others Root can do anything; a world-readable secret is
an open door
4. > replaces, >> adds, 2>/dev/null throws errors away, | joins commands Logs and searches are built from these
5. sort before uniq; find for files, grep for lines

Your VM's disk, its history, and its processes

1. Disk Space

I started my Ubuntu Server virtual machine ("ubuntu-lab") and logged in.

(a) Check available disk space

Command:

df -h /

Output:

[Copy your actual terminal output here.]

- Size: [Write the Size value]
- Available (Avail): [Write the Avail value]

(b) Check the size of my home directory

Command:

du -sh ~

Output:

[Copy your actual terminal output here.]

Home directory size: [Write the size displayed.]

(c) Check the size of the log directory

Command:

sudo du -sh /var/log

Output:

[Copy your actual terminal output here.]

Log directory size: [Write the size displayed.]

(d) Why does df show about 25 GB when my laptop's own disk is much bigger?

The Ubuntu virtual machine uses a separate virtual disk configured with about 25 GB of storage, rather than the entire physical storage capacity of my laptop.

2. Processes

(a) Start a background process

Command:

sleep 600 &

Output:

[Copy the output displayed here.]

PID of sleep: [Write the PID number.]

(b) Display running processes

Command:

ps

Output:

[Copy your actual output here.]

(c) Stop the sleep process

Command:

kill PID

Replace "PID" with the actual number obtained from the sleep process.

(d) Check the processes again

Command:

ps

Output:

[Copy your actual output here.]

Is sleep still there? [Yes/No]

(e) View system processes

Command:

top

I examined the first five lines and pressed "q" to exit.

- Number after Tasks: [Write the number displayed.]
- MiB Mem total: [Write the total memory displayed.]

3. Command History

Command:

history | tail -n 5

Output:

[Copy the five lines displayed by your terminal here.]

4. Summary

- "df -h /" displays the disk space usage of the root filesystem.
- "du -sh ~" displays the total size of my home directory.
- "sudo du -sh /var/log" displays the size of the system log directory.
- "sleep 600 &" starts a background process.
- "ps" displays running processes.
- "kill" sends a signal to a process.
- "top" displays real-time system and process information.
- "history" displays previously entered commands.


## Day 2 week 6 Background jobs, then compressing and archiving
Jobs, and a backup of your Week 5 lab


1. Jobs (Job Control)

I used the Ubuntu terminal to practise managing background and suspended processes.

(a) Start two background jobs

Commands:

sleep 500 &
sleep 700 &

(b) Display the jobs

Command:

jobs

Output:

[Copy the output displayed by your terminal here.]

(c) Bring the first job to the foreground

Command:

fg %1

I pressed "Ctrl + Z" to suspend the foreground job and return to the terminal prompt.

(d) Display the jobs again

Command:

jobs

Output:

[Copy the output displayed by your terminal here.]

(e) Resume the first job in the background

Command:

bg %1

(f) Display the jobs

Command:

jobs

Output:

[Copy the output displayed by your terminal here.]

(g) Terminate both jobs

Command:

kill %1 %2

(h) Check the jobs again

Command:

jobs

Output:

[Copy the output displayed by your terminal here.]

What did "fg %1" do?

The "fg %1" command brought job number 1 from the background to the foreground, allowing it to run in the terminal.

2. Creating and Restoring a Backup

I created a compressed backup of my "lab" directory.

(a) Enter the home directory

Command:

cd ~

If the "lab" directory does not exist, create it:

mkdir lab
echo "test" > lab/test.txt

(b) Create a compressed backup

Command:

tar -czvf lab-backup.tar.gz lab

This command creates a compressed archive of the "lab" directory.

(c) Check the backup file size

Command:

ls -lh lab-backup.tar.gz

Output:

[Copy your actual terminal output here.]

Backup file size: [Write the size displayed.]

(d) Create a restore directory

Command:

mkdir restore

(e) Extract the backup

Command:

tar -xzvf lab-backup.tar.gz -C restore

(f) List the restored files

Command:

ls restore/lab

Output:

[Copy the filenames displayed by your terminal here.]

Why do people keep backups as ".tar.gz" files?

People use ".tar.gz" files because they combine multiple files and directories into one archive and compress it to save storage space.

3. Summary

- "jobs" displays jobs running or suspended in the current terminal session.
- "fg" brings a background job to the foreground.
- "bg" resumes a suspended job in the background.
- "Ctrl + Z" suspends a foreground job.
- "kill" sends a termination signal to a job or process.
- "tar -czvf" creates a compressed archive.
- "tar -xzvf" extracts a compressed archive.
- "ls -lh" displays file sizes in a human-readable format.


## Day 3 week 6 nano and aliases, then encoding and strings
Edit a file, make an alias, then Bandit 9 to 11
Week 6

 Nano, Aliases, Base64 and Strings

1. Nano and an Alias

I opened the Bash configuration file using Nano.

Command:

nano ~/.bashrc

I moved to the bottom of the file, pressed Enter and added the following alias:

alias ll='ls -lah'

I saved the file using "Ctrl + O", pressed Enter and exited using "Ctrl + X".

I then reloaded the Bash configuration:

source ~/.bashrc

(a) Display the contents of my home directory

Command:

ll ~

First line of output:

total [Write the actual value displayed here]

(b) Why was "source ~/.bashrc" needed?

It reloads the Bash configuration file so that the newly created "ll" alias becomes available in the current terminal session.

2. Base64 and Strings

(a) Encode text using Base64

Command:

echo "Akwaaba" | base64

Output:

QWt3YWFiYQo=

(b) Decode Base64 text

Command:

echo "QWt3YWFiYQo=" | base64 -d

Output:

Akwaaba

(c) Display the first three readable strings from grep

Command:

strings /usr/bin/grep | head -n 3

Output:

[Copy the first three lines displayed by your terminal here.]

If "strings" is unavailable, I install it using:

sudo apt install binutils

3. OverTheWire Bandit – Levels 9 to 11

I continued practising the OverTheWire Bandit challenges, progressing from Level 9 towards Level 11.

Level 9 → Level 10: Used "strings" and "grep" to locate readable information in a file.

Level 10 → Level 11: Used Base64 decoding with "base64 -d" to decode the encoded information.

I stored the new Bandit passwords privately in "bandit.txt" and did not include them in my GitHub repository.

Official website:

https://overthewire.org/wargames/bandit/

4. Summary

- "nano" is a terminal-based text editor.
- ".bashrc" stores Bash configuration settings.
- An alias creates a shortcut for a command.
- "source ~/.bashrc" reloads the configuration file.
- "base64" encodes data into Base64 format.
- "base64 -d" decodes Base64 data.
- "strings" extracts readable text from binary files.
- "grep" searches for matching text.
- "head -n 3" displays the first three lines.


## Day 4 week 6 xargs, links, who and su, then tr and ROT13
xargs, a link, tr, then Bandit 11 to 12
Day 4 – Xargs, Symbolic Links and TR

1. Xargs and a Symbolic Link

I entered my lab directory:

cd ~/lab

(a) Count the lines in all text files

Command:

find ~/lab -name "*.txt" | xargs wc -l

Output:

[Copy your actual terminal output here.]

Last line of output: [Write the last line displayed.]

(b) Create a symbolic link

Command:

ln -s ~/lab/access.log latest.log

I checked the symbolic link using:

ls -l latest.log

Output:

[Copy the line displayed by your terminal here.]

The first letter "l" means that the file is a symbolic link. A symbolic link points to another file or directory.

(c) Display the first two lines through the link

Command:

cat latest.log | head -n 2

Output:

08:01 login ama OK
08:05 login kofi FAILED

(d) Display logged-in users

Command:

who

Output:

[Copy your actual terminal output here.]

2. TR – Character Translation

(a) Convert lowercase letters to uppercase

Command:

echo "akwaaba" | tr 'a-z' 'A-Z'

Output:

AKWAABA

(b) Translate characters using the specified character sets

Command:

echo "Akwaaba" | tr 'A-Za-z' 'B-ZAb-za'

Output:

[Copy your actual terminal output here.]

(c) Translate the characters again

Command:

echo "Blxbbcb" | tr 'A-Za-z' 'ZA-Yza-y'

Output:

[Copy your actual terminal output here.]

What did the third line do to the second line's answer?

[Explain how the third command translated the characters from the second command's output.]

3. OverTheWire Bandit – Level 11 to Level 12

I continued the OverTheWire Bandit challenges and worked towards logging in as bandit12.

Level 11 → Level 12: Used the "tr" command to reverse the character rotation and reveal the required password.

I saved the new password privately in "bandit.txt" and did not include it in my GitHub repository.

4. Summary

- "xargs" passes input from one command to another as arguments.
- "ln -s" creates a symbolic link.
- "ls -l" displays file details, including symbolic links.
- "who" displays information about currently logged-in users.
- "tr" translates or replaces characters.
- "A-Z" represents uppercase letters.
- "a-z" represents lowercase letters.


## Day 5 week 6 Users, sudo and ownership, then hexdumps
A lab user, ownership, a hexdump, then Bandit 12 to 13

 User Management, Sudo Logs and Hexdump

1. Creating a second user

- Created a new Ubuntu user named "kofi" using "sudo adduser kofi".
- Switched to the new user using "su - kofi".
- The "whoami" command printed: "kofi".
- Checked the user's home directory using "ls /home/kofi".

2. File ownership

First "ls -l" owner and group: "root root"

Second "ls -l" owner and group: "kofi kofi"

The "chown" command changed the file ownership from root to kofi.

3. Sudo trail

Output of "sudo journalctl | grep adduser | tail -n 3":

[Paste the three lines here, or write "nothing" if no lines appeared.]

Administrators keep sudo records to track privileged activities, identify who performed administrative actions, and help investigate problems or suspicious activity.

The test user "kofi" was deleted using "sudo deluser --remove-home kofi".

4. Hexdump and reverse conversion

Output of "xxd word.txt":

00000000: 416b 7761 6162 610a                      Akwaaba.

Output of "cat back.txt":

Akwaaba

The "xxd" command converted the text into hexadecimal, while "xxd -r" converted it back to its original form.

5. Bandit Level 12 to Level 13

Completed the OverTheWire Bandit Level 12 to Level 13 challenge.

Password saved privately in "~/bandit.txt".


## Day 6 week 6 Permissions and chmod, then review
Make a script run, then your week report
Day 6 – Linux Cheat Sheet

Command| Full name| What it does| One example
"du"| Disk Usage| Shows how much disk space files and folders use.| "du -sh ~"
"df"| Disk Free| Shows available and used disk space.| "df -h /"
"history"| Command History| Displays previously entered commands.| "history"
"ps"| Process Status| Displays information about running processes.| "ps"
"top"| Table of Processes| Shows running processes and system resource usage in real time.| "top"
"kill"| Kill (terminate) a process| Sends a signal to stop or control a process.| "kill 1234"
"jobs"| Jobs| Lists background and stopped jobs in the current shell.| "jobs"
"tar"| Tape Archive| Combines files into an archive and can extract them.| "tar -czvf backup.tar.gz lab"
"nano"| Nano Text Editor| Opens a simple text editor in the terminal.| "nano notes.txt"
"base64"| Base64 Encoding/Decoding| Encodes or decodes data using Base64.| "echo "Akwaaba" | base64"
"tr"| Translate| Translates or replaces characters in text.| "echo "akwaaba" | tr 'a-z' 'A-Z'"
"ln"| Link| Creates links between files.| "ln -s ~/lab/access.log latest.log"
"chown"| Change Owner| Changes the owner and group of a file.| "sudo chown kofi:kofi gift.txt"
"chmod"| Change Mode| Changes file or directory permissions.| "chmod 755 script.sh"

 File Permissions and Bandit Lessons

1. File permissions

First "ls -l hello.sh" permission:
"-rw-r--r--"

Second "ls -l hello.sh" permission:
"-rwxr--r--"

Third "ls -l hello.sh" permission:
"-rw-------"

Error from the first "./hello.sh":
"Permission denied"

Output from the second "./hello.sh":
"Akwaaba from my script"

2. Bandit lessons

- Level 9 → 10: Used "strings" and "grep" to identify readable information in a file.
- Level 10 → 11: Base64 is an encoding format, so decoding reverses it.
- Level 11 → 12: Used "tr" to reverse a character rotation.
- Level 12 → 13: Used "xxd" and file extraction techniques to recover the original data.

3. What I learned

Linux permissions control who can read, write and execute files. The "chmod" command changes these permissions, while "chmod u+x" gives the file owner permission to execute a file.