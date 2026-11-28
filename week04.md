 Week 4: How a computer starts, and your first Linux commands
 ## Day 1:Week 3 recap, then how a computer starts
# Week 4 Notes

## Day 1

### Five Week 3 Rules I Remember
1. File extensions: Never trust a file's extension alone; check its actual file signature.
2. File signatures: Use Format-Hex to inspect a file's first bytes and identify its real file type.
3. SHA-256: A file's SHA-256 hash helps identify its exact contents; even a small change produces a different hash.
4. VirusTotal: Search using a file's hash, and remember that no existing report does not mean the file is safe.
5. File safety: Don't open suspicious files or upload private files just to check them.

(c) When Windows last started: Friday, November 27, 2026, 10:50:10 AM.

(d) Up time: 0:20:46:21 (20 days, 20 hours, 46 minutes, 21 seconds).

(b) RAM in total: 16.0 GB DDR4 (15.9 GB usable).



## Day 2
What Linux is: kernel, shell, terminal, distribution
Linux commands on your own laptop, with Git Bash


(a) whoami printed: Qwamez.

(b) pwd printed: /c/User/Administrator.

(c) The Windows-style folder path is: C:\Users\Administrator.

(d) ls displayed the files and folders in my current directory.

(e) echo "Akwaaba" displayed: Akwaaba.

### Same folder, two ways

(a) The first pwd printed: /c/Windows.

(b) The second pwd printed: /c/User/Administrator.

(c) The tilde (~) represents my home directory.

(d) Changing to /C/WINDOWS: Yes, it worked.

On a real Linux computer, folder names are case-sensitive, so /C/WINDOWS and /c/Windows may not refer to the same folder.



(d) Changing to /C/WINDOWS: No.

On a real Linux computer, folder names are case-sensitive, so /C/WINDOWS and /c/Windows are not the same folder.



Commands, options and arguments; pwd and ls
## Day 3
1. cd ~ takes  you to your home directory
2. ls -a displays all files, including hidden files

Linux File Listing and Permissions

1. Displaying hidden files

Command: "ls -a"

Outcome: The command displayed all files and folders, including hidden files and directories beginning with a dot ("."), such as ".bash_history", ".gitconfig" and ".vscode".

2. Listing files in long format

Command: "ls -l"

Outcome: The command displayed files and folders with detailed information, including permissions, ownership, file size and modification date.

3. Displaying hidden files in long format

Command: "ls -la"

Outcome: The command displayed both hidden and normal files with detailed information.

4. Understanding file types and permissions

- "d" – Directory (folder).
- "-" – Regular file.
- "l" – Symbolic link (shortcut to another file or folder).
- "r" – Read permission.
- "w" – Write permission.
- "x" – Execute permission.

Conclusion

I learned how to identify hidden files, list files in long format and understand basic Linux file permissions and file types.




## Day 4 – Linux Directory Navigation and Management

1. Building a folder tree

Created a folder named "linuxlab" containing:

- "shop/"
- "shop/prices.txt"
- "shop/receipts/"
- "shop/receipts/monday.txt"

Command used: "mkdir -p", "touch" and "ls".

Outcome: Successfully created the folders and files.

2. Moving around directories

(a) "cd shop/receipts" followed by "pwd"

Expected output: "/c/Users/Administrator/linuxlab/shop/receipts"

(b) "cd .." followed by "pwd"

Output: "/c/User/Administrator/linuxlab/shop"

(c) "cd ../.." followed by "pwd"

Expected output: "/c/User/Administrator/linuxlab"

(d) "cd -" followed by "pwd"

Output: "/c/User/Administrator/linuxlab/shop"

3. Using rmdir

Commands:

- "mkdir empty"
- "rmdir empty"
- "rmdir shop"

Error message:

"rmdir: failed to remove 'shop': Directory not empty"

Explanation: The "rmdir" command refused to remove the shop directory because it contains files and subdirectories. It only removes empty directories.

cd ../..
pwd
/c/Users/Administrator/linuxlab.


## Day 5: A small log file: copy, rename, delete, read the ends
Day 5 – Linux Log Files and File Management

1. Creating a log file

Created "access.log" using "echo", ">" and ">>".

The file contained six entries:

08:01 login ama OK
08:05 login kofi FAILED
08:06 login kofi FAILED
08:07 login kofi FAILED
08:09 login kofi OK
08:30 logout ama

2. Reading the log file

(a) Command: "head -n 2 access.log"

Output:

08:01 login ama OK
08:05 login kofi FAILED

(b) Command: "tail -n 1 access.log"

Output:

08:30 logout ama

(c) Log interpretation:

Kofi failed to log in three consecutive times before successfully logging in at 08:09. This could mean he entered an incorrect password several times before entering the correct one.

3. Copying, renaming and deleting files

First command: "cp access.log backup.log"

First "ls" output:

access.log  backup.log  shop/

Second command: "mv backup.log old.log"

Second "ls" output:

access.log  old.log  shop/

Third command: "rm -i old.log"

Confirmed deletion by typing "y".

Final "ls" output:

access.log  shop/

Conclusion

I learned how to create and read log files, identify failed login attempts, copy files, rename files and delete files using Linux commands.


## Day 6: SSH, the Bandit game, and review
Day 6 – Linux Cheat Sheet

Command  | Full name|   What it does|   One example
"whoami" | Who am I | Displays the current username. | "whoami"
"pwd"    | Print Working Directory| Displays the current directory.| "pwd"
"ls"     | List| Lists files and folders.| "ls -a"
"cd"     | Change Directory  | Moves from one directory to another.| "cd ~/linuxlab"
"mkdir"  | Make Directory      | Creates a new directory.| "mkdir practice"
"touch"  | Touch    | Creates an empty file.| "touch notes.txt"
"rmdir"  | Remove Directory  | Removes an empty directory.| "rmdir empty"
"rm"     | Remove      | Deletes files.| "rm notes.txt"
"mv"     | Move     | Moves or renames files and directories.| "mv old.txt new.txt"
"cp"     | Copy     | Copies files or directories.| "cp notes.txt backup.txt"
"head"   | Head     | Displays the beginning of a file.| "head -n 2 access.log"
"tail"   | Tail     | Displays the end of a file.| "tail -n 1 access.log"

OverTheWire Bandit, levels 0 to 4, then your week report
- (a) Use -- before a filename that starts with a hyphen (-).
- (b) Use quotation marks around filenames containing spaces.
- (c) Use ls -a to display hidden files.

- (a) A file whose name starts with a hyphen (-) can be opened by using -- before the filename.
- (b) A file whose name contains spaces can be opened by enclosing the filename in quotation marks.
- (c) Hidden files can be displayed using the ls -a command.
-


- Level 0 → 1: Learning how to locate and read a file to obtain information.
- Level 1 → 2: Learning how to handle filenames that start with a hyphen (-).
- Level 2 → 3: Learning how to work with filenames containing spaces.
- Level 3 → 4: Learning how to identify and access hidden files.
-
