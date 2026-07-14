# 100+ Linux Commands you must know | CEH Hacking 
If you know more useful commands, pls comment.
More Hacking Tips ► https://bloggeroffer.blogspot.com/ or Hacking Videos ► https://youtube.com/@giapca
## CPU Information:

`cat /proc/cpuinfo` : Displays information about the CPU, including its model, speed, cache, and flags.<br>
`grep MHz /proc/cpuinfo` : Shows the CPU's clock speed.<br>
`nproc` : Shows the number of processors (cores) available.

## Operation System
`lsb_release -a` : This will display information about the operating system, including the distribution name, release codename, and version.<br>
`uname -r` : to see the kernel version. While this won't tell you the exact distribution, it can give you a clue. Some distributions have specific kernel modifications or versions.<br>

**Advanced:**<br>
`(cat /proc/version || uname -a ) 2>/dev/null` : Obtain the kernel version information, handling potential file access issues gracefully and suppressing unnecessary error messages<br>
`(env || set) 2>/dev/null` : Passwords or API keys in the environment variables<br>

### Ways to determine if your system is 32-bit or 64-bit:<br>
1. `uname -m`<br>
* If the output is "x86_64", "amd64", or "aarch64", your system is 64-bit.<br>
* If the output is "i386" or "i686", your system is 32-bit.<br>

2. `getconf LONG_BIT`<br>
* If the output is "64", your system is 64-bit.<br>
* If the output is "32", your system is 32-bit.<br>

## System Management:
`apt-get update && apt-get upgrade` : Updates package lists and installs available updates.<br>
(Must `sudo su` before)<br>
`reboot` : Restarts the system.<br>
`shutdown -h now` : Shuts down the system immediately.<br>

## Networking:
`ifconfig` : Displays network interface configuration.<br>
`ip addr show` : Shows network interface addresses and routes.<br>
`netstat -lntp` : Lists listening TCP/UDP ports.<br>
`iptables -L` : Shows the current firewall rules.<br>

## File System and Disk Operations:
`df -h` : Shows filesystem disk space usage.<br>
`du -sh [directory]` : Displays the disk space usage of a directory.<br>
`fdisk -l` : Lists disk partitions.<br>
`mount /dev/sdb1 /mnt` : Mounts a filesystem to a directory.<br>

## User, Password Security:
`passwd [username]` : Changes the password for a user.<br>
`chage -l username` : Shows password aging information for a user.<br>
`cat /etc/sysctl.conf` : Shows the system parameters.<br>
`cat /etc/hosts` : Shows the hosts file.<br>
`ufw status` : Shows the status of the Uncomplicated Firewall.<br>

## File and Directory Permissions:
`chmod -R 700 /home/user` : Sets the permissions for a directory and its contents to read, write, and execute only for the owner.<br>
`chmod 777 file.bin` : Allow everyone R, W, E file.bin<br>
`chown -R root:root /home/user` : Changes the owner and group of a directory and its contents.<br>
`find / -perm -0002 -print` : Finds files that are writable by the world.<br>
`find / -perm -0004 -print` : Finds files that are readable by the world.<br>

## Privilege Escalation:
`sudo -l` : Lists the commands a user can execute with superuser privileges.<br>
`sudo -k` : Invalidates the current sudo session.<br>
`sudoedit /etc/passwd` : Edits a file with superuser privileges.<br>

## How long your Linux system has been running
1. `uptime` : <br>
This command provides a concise overview of the system's uptime, including the current time, number of days since the last reboot, and average load.<br>
2. `w `:<br>
This command shows a more detailed view of system activity, including logged-in users, their idle time, and the system load. The uptime information is typically displayed at the top of the output.<br>

## Display Disk usage in gigabytes (GB)<br>
`df -h` : This will output the disk usage information in a human-readable format, including the total size in gigabytes<br>

## List open ports on a Linux system, you can use the following commands:<br>
1. `netstat -lntp` :<br>
This command lists all TCP and UDP ports that are currently listening for connections. The -l option specifies that you want to list only listening sockets, -n displays numerical addresses instead of hostnames, and -p shows the process ID and name associated with each port.<br>
2. `ss -lntp` :<br>
This command is similar to netstat, but it provides more detailed information about sockets. The -l option specifies that you want to list only listening sockets, -n displays numerical addresses instead of hostnames, and -p shows the process ID and name associated with each port.<br>
3. `lsof -i -P` :<br>
This command lists open files, including network sockets. The -i option specifies that you want to list only network sockets, and the -P option shows the process ID and name associated with each socket.<br>

## Ways to list all enabled users in Linux:<br>
1. `users`
This will list the currently logged-in users. However, it won't show all enabled users, only the active ones.<br>
2. `cat /etc/passwd | cut -d: -f1 | grep -v "^#"`<br>
This command pipes the output of cat /etc/passwd (which lists all users) through cut to extract the first field (username), and then through grep to filter out lines starting with # (comments). This will list all enabled users, including those that are not currently logged in.<br>
3. `awk -F: ' != 0 {print }' /etc/passwd`<br>
This command uses awk to parse the /etc/passwd file, using : as the field separator. It then prints the first field (username) for any line where the third field (user ID) is not 0 (which indicates a disabled user).<br>

## Miscellaneous:
`crontab -e` : Edits the crontab for the current user.<br>
`rsync [options] source destination `: Synchronizes files and directories.<br>
`sed 's/old_text/new_text/g' file.txt `: Substitutes text in a file.<br>
`awk '{print }' file.txt` : Extracts the first field from each line of a file.<br>

## Find (Search)
`find / -name "*.txt" -exec grep "keyword" {} ; `: Searches for files and executes a command on them.<br>
If you wanna search Files/Folders that you don't have admin privileges, append "2>/dev/null" at the end of the command.<br>
`find /etc -iname "*.conf" 2>/dev/null` : Find only .conf files.<br>
`grep -r "keyword" [directory] `: Recursively searches for a keyword in files.<br>
`grep -n -R -i "qwerty123" /usr/share/wordlists/ 2>/dev/null` : Search for a string (qwerty123) in a file and display the line number.

# Linux LOG for SOC
Should `Sudo su:` before<br>
`/var/log/syslog`: View Linux System Logs (System Events)<br>
`cat /var/log/syslog | grep CRON`: Filtering CRONjob Logs<br>
`grep -R -E "auth|login|session" /var/log`: Search for potential logins across all logs (/var/log)<br>
`cat /var/log/auth.log | grep -E '(passwd|useradd|usermod|userdel)\['`: See password change, user deletion, and then privileged user creation<br>

# Stabilise the shell (optional but recommended)
`python3 -c 'import pty; pty.spawn("/bin/bash")'`<br>
Press Ctrl+Z<br>
`stty raw -echo; fg`<br>
`export TERM=xterm`