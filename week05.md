## Day 1 Week 4 recap, then what a virtual machine is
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
