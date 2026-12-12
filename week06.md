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