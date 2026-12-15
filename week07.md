## Day 1 week 7 Week 6 recap, then a method for any problem
Rules
1. Practise in a VM and take a snapshot first One command restores it; your laptop is never at
risk
2. Check every download's SHA-256 hash against the maker's list A changed file = a changed hash
3. sudo for one command at a time; read permissions as type, owner, group, others Root can do anything; a world-readable secret is
an open door
4. > replaces, >> adds, 2>/dev/null throws errors away, | joins commands Logs and searches are built from these
5. sort before uniq; find for files, grep for lines

Know the PC in front of you
\System Information

1. Windows System Information

a. OS Name: [Microsoft Windows 11 Pro]

b. Version: [10.0.26300 Build 26300]

c. Processor: [Intel(R)Core(TM)i5-8350U CPU @ 1.70GHz,1896 Mhz,4Core(s)8 Logical pro....]

d. Installed Physical Memory (RAM): [16.0 GB]

e. BIOS Mode: [UEFI]

f. First Disk Size: []

2. Ubuntu System Information

a. Operating System: [Copy the Operating System line from hostnamectl]

b. Total Memory: [Copy the total value from the Mem row in free -h]

c. Number of Processors: [Enter the result from nproc]

d. Uptime: [Enter how long the VM has been running]

e. Why does the VM show about 2 GB of memory when the laptop has more?

The virtual machine has been allocated about 2 GB of RAM in VirtualBox, so it uses that allocated amount rather than all the physical memory available on the laptop.


## Day 2 week 7 Task Manager and other quick tools
What is running, and what starts with Windows
Day 2 – Task Manager and Linux Processes

1. Windows Task Manager

(a) Top 3 processes by memory usage

1. [Process name] – [Memory]
2. [Process name] – [Memory]
3. [Process name] – [Memory]

(b) Performance – Memory

- In use: [Enter value]
- Total: [Enter value]

(c) Startup apps (Enabled)

Application| Startup impact
[App name]| [High/Medium/Low/Not measured]
[App name]| [High/Medium/Low/Not measured]

2. Resource Monitor

(d) Process at the top of Processes with Disk Activity:

[Enter process name]

3. Ubuntu Process Monitoring

(e) COMMAND name of the top process:

[Enter command name]

(f) Which Windows tool does this Linux command copy?

It copies the process-monitoring function of Windows Task Manager because both display running processes and their memory usage.