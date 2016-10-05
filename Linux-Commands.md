# Linux Commands Guide
`Login by entering your username and password which will not appear when type`
## Logout Command
`Logout`
## Change Password
`passwd`
## List of all your files
`ls`
## Long List of all your files
`ls -la`
## Creating a directory For example named year1
`mkdir year1`
## Changing directory
`cd year1`
## Help Commands
##Online manual
`man`
##Displays manual descriptions
`whatis`
##Move files
`mv`
##Copy files
`cp`
##Delete files
`rm`
##Create directories
`mkdir`
##Remove directories
`rmdir`
##Search for files (slow)
`find`
##Search for files (faster)
`locate`
## Display binary file location
`whereis`
## Display binary file location
`which`
## Display file type
`file `
## Display file size
`size`
## Display file statistics
`stat`
## Identify open files
`fuser`
## Update file timestamps
`touch`
## List open files
`lsof`
## Calculate checksum
`cksum`
 ## Calculate md5sum
`md5sum `
  ## Create a link
`ln`
  ## Display/edit command aliases
`alias`
  ## Compress files
`gzip`
  ## Uncompress files
`gunzip`
  ## Securely delete files
`shred`
  ## Display the head of a file
`head`
  ## Display the tail of a file
`tail`
  ## Display and redirect output
`tee`
  ## Sort input files/streams
`sort`
  ## Display matching results
`grep`
  ## Display directory tree
`tree`
  ## Display files one page at a time
`more`
  ## Display files one page at a time
`less`
  ## Count words/lines/letters
`wc`
  ## Display files
`cat`
  ## Display compressed files
`zcat`
  ## Show differences between files
`diff`
  ## Display printable characters
`strings`
  ## Text editing utility
`sed`
 ## Text processing utility
`awk`
  ## Convert DOS files to Unix
`dos2unix`
  ## Convert Unix files to DOS
`unix2dos`
## Editors
 ## Simple text editor
`nano`
 ## Advanced text editor
`vi`
 ## Ultimate text editor
`emacs`
# Other Utilities
 ## Clear terminal screen
`clear`
 ## Display the date
`date`
 ## Display a calendar
`cal`
 ## Monitor a command
`watch`
 ## Display environment variables
`env`
 ## Display command history
`history`
 ## Logout of the shell
`logout`
 ## Exit the shell
`exit`
# Users and Groups
 ## Switch user
`su`
 ## Run a program as another user
`sudo`
 ## Display user identity
`id`
 ## Display user limits
`ulimit`
 ## Display who is logged in
`who`
 ## Display what users are doing
`w`
 ## Display active user accounts
`users`
## Display last user logins
`last`
 ## Display all user’s last login
`lastlog`
 ## Send a message to all users
`wall`
 ## Display current user id
`whoami`
 ## Display information about a user
`finger`
 ## Change file/directory ownership
`chown`
 ## Change file/directory group
`chgrp`
 ## Change file/directory permissions
`chmod`
 ## Display or set umask settings
`umask`
 ## Set/change password
`passwd`
 ## Create user accounts
`useradd`
 ## Delete user accounts
`userdel`
 ## Modify user accounts
`usermod`
groupadd ## Create group accounts
``
groupdel ## Delete group accounts
``
groupmod ## Modify group accounts
``
Process Control
ps ## Display running processes
``
pgrep ## Search for running processes
``
pidof ## Search for PID by name
``
pstree ## Displays process in tree view
``
kill ## Terminate a process by PID
``
killall ## Terminal a process by name
``
nice ## Run a program with a modified priority
``
renice ## Adjust a program's priority
``
nohup ## Run a program immune to hang-ups
``
& ## Run a program in the background
``
bg ## Move a job to the background
``
jobs ## Display running jobs
``
fg ## Move a job to the foreground
``
# Startup and Shutdown
shutdown ## Shutdown the computer
``
poweroff ##Poweroff the computer
``
halt ## Halt the computer
``
runlevel ## Display the current runlevel
``
telinit ## Change runlevel
``
service ## Stop and stop services
``
sysv-rc-conf ## Runlevel configuration editor
``
update-rc.d ## Debian runlevel editor
``
chkconfig ## Red Hat runlevel editor
``
rc-update ## Gentoo runlevel editor
``
rc-status ## Gentoo service monitor
``
# Networking Commands
hostname ## Display the system hostname
``
domainname ## Display the system domain
``
ifconfig ## Manage network interfaces
``
ifup ## Start network interfaces
``
ifdown ## Stop network interfaces
``
iwconfig ## Manage wireless interfaces
``
iwlist ## Display wireless information
``
ethtool ## Display network card info
``
arp ## Display the ARP cache
``
ping ## Send ICMP echo requests
``
traceroute ## Trace network paths
``
tracepath ## Trace network paths
``
nslookup ## Query DNS servers
``
dig ## Query DNS servers
``
host ## Query DNS servers
``
whois ## Query the whois database
``
dhclient ## Linux DHCP client
``
netstat ## Display network status
``
route ## Manage network routes
``
tcpdump ## Capture network packets
``
nmap ## Scan remote computers
``
wavemon ## Monitor wireless connections
``
smbtree ## Display SMB servers/shares
``
nmblookup ## Look up NetBIOS information
``
mount ## Mount file systems
``
showmount ## Show mounted file systems
``
umount ## Unmount file systems
``
ssh ## SSH client
``
telnet ## Telnet client
``
ftp ## FTP client
``
ncftp ## Scriptable FTP client
``
mail ## Email client
``
rsync ## Rsync client
``
# Hardware Commands
lspci ## List PCI devices
``
pcidump ## List PCI devices
``
lsusb ## List USB devices
``
lshw ## List hardware devices
``
lspcmcia ## List PCMCIA devices
``
lshal ## Display all system hardware
``
hdparm ## Configure hard drives
``
eject ## Eject removable media

# Scheduling
batch ## Run processes when the CPU is free
``
at ## Run processes at a specific time
``
atq ## Display the at queue
``
atrm ## Remove jobs from the at queue
``
crontab ## Display/edit cron jobs
``
# File System Commands
fdisk ## Partition editor
``
parted ## Partition editor
``
mkfs ## Create file systems
``
fsck ## Check file systems
``
mkswap ## Create swap space
``
swapon ## Activate swap space
``
swapoff ## Deactivate swap space
``
sync ## Flush disk cache
``
# Backup Commands
tar ## Archive utility
``
dd ## File copy utility
``
dump ## Incremental backup utility
``
restore ## Restore dump backups
``
mt ## Tape device utility
``
cpio ##  Archive utility
``
# Monitoring Commands
top  ## Performance monitor
``
mpstat  ## Performance monitor
``
vmstat  ## Virtual memory monitor
``
iostat  ## I/O performance monitor
``
nfsstat  ## NFS performance monitor
``
free  ## Display memory usage
``
df  ## Display disk usage
``
du  ## Display disk usage
``
uname  ## Display system information
``
uptime  ## Display system uptime
``
lsmod  ## List kernel modules
``
modinfo  ## Display module information
``
dmesg  ## Display kernel messages
``
strace  ## System trace debugger
``
ltrace ## Library trace debugger
``
ipcs  ## IPC monitor
``
sysctl ##  Configure kernel parameters
``
# Printing Commands
lp  ## Print files
``
lpstat  ## Display printer status
``
lpq ## Display print queue
``
lprm ## Remove print jobs
``
cancel ## Cancel print jobs
``
enable ## Enable a printer
``
# Software Commands
dpkg ## Debian package manager
``
apt-get ## Debian package utility
``
rpm ## Red Hat package manager
``
yum ## Red Hat package utility
``
emerge ## Gentoo package utility
``
pkg_add ## BSD installation utility
``
pkg_delete ## BSD uninstallation utility
``
make ## Compile software from source
``