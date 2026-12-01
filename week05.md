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
