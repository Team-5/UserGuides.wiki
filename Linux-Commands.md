#Linux Commands Guide
#####Login by entering your username and password which will not appear when typed

###Logout Command
`logout`

###Change Password
`passwd`

###Listing files
`ls`

`ls -la`

###Creating a directory (Ex. year1)
`mkdir year1`

###Changing directory
`cd year1`

#Help Commands

###Online manual
`man`

###Display manual descriptions
`whatis`

###Move files
`mv`

###Copy files
`cp`

###Delete files
`rm`

###Remove directories
`rmdir`

###Search for files (slow)
`find`

###Search for files (faster)
`locate`

###Display binary file location
`whereis`

###Display binary file location
`which`

###Display file type
`file `

###Display file size
`size`

###Display file statistics
`stat`

###Identify open files
`fuser`

###Update file timestamps
`touch`

###List open files
`lsof`

###Calculate checksum
`cksum`

###Calculate md5sum
`md5sum `

###Create a link
`ln`

###Display/edit command aliases
`alias`

###Compress files
`gzip`

###Uncompress files
`gunzip`

###Securely delete files
`shred`

###Display the head of a file
`head`

###Display the tail of a file
`tail`

###Display and redirect output
`tee`

###Sort input files/streams
`sort`

###Display matching results
`grep`

###Display directory tree
`tree`

###Display files one page at a time
`more`

###Display files one page at a time
`less`

###Count words/lines/letters
`wc`

###Display files
`cat`

###Display compressed files
`zcat`

###Show differences between files
`diff`

###Display printable characters
`strings`

###Text editing utility
`sed`

###Text processing utility
`awk`

###Convert DOS files to Unix
`dos2unix`

###Convert Unix files to DOS
`unix2dos`

#Editors

###Simple text editor
`nano`

###Advanced text editor
`vi`

###Ultimate text editor
`emacs`

#Other Utilities

###Clear terminal screen
`clear`

###Display the date
`date`

###Display a calendar
`cal`

###Monitor a command
`watch`

###Display environment variables
`env`

###Display command history
`history`

###Logout of the shell
`logout`

###Exit the shell
`exit`

#Users and Groups

###Switch user
`su`

###Run a program as another user
`sudo`

###Display user identity
`id`

###Display user limits
`ulimit`

###Display who is logged in
`who`

###Display what users are doing
`w`

###Display active user accounts
`users`

###Display last user logins
`last`

###Display all user’s last login
`lastlog`

###Send a message to all users
`wall`

###Display current user id
`whoami`

###Display information about a user
`finger`

###Change file/directory ownership
`chown`

###Change file/directory group
`chgrp`

###Change file/directory permissions
`chmod`

###Display or set umask settings
`umask`

###Set/change password
`passwd`

###Create user accounts
`useradd`

###Delete user accounts
`userdel`

###Modify user accounts
`usermod`

###Create group accounts
`groupadd`

###Delete group accounts
`groupdel`

###Modify group accounts
`groupmod`

#Process Control

###Display running processes
`ps`

###Search for running processes
`pgrep`

###Search for PID by name
`pidof`

###Displays process in tree view
`pstree`

###Terminate a process by PID
`kill`

###Terminal a process by name
`killall`

###Run a program with a modified priority
`nice`

###Adjust a program's priority
`renice`

###Run a program immune to hang-ups
`nohup`

###Run a program in the background
`&`

###Move a job to the background
`bg`

###Display running jobs
`jobs`

###Move a job to the foreground
`fg`

#Startup and Shutdown

###Shutdown the computer
`shutdown`

###Poweroff the computer
`poweroff`

###Halt the computer
`halt`

###Display the current runlevel
`runlevel`

###Change runlevel
`telinit`

###Stop and stop services
`service`

###Runlevel configuration editor
`sysv-rc-conf`
update-rc.d ## Debian runlevel editor
``

###Red Hat runlevel editor
`chkconfig`

###Gentoo runlevel editor
`rc-update`

###Gentoo service monitor
`rc-status`

#Networking Commands

###Display the system hostname
`hostname`

###Display the system domain
`domainname`

###Manage network interfaces
`ifconfig`

###Start network interfaces
`ifup `

###Stop network interfaces
`ifdown`

###Manage wireless interfaces
`iwconfig`

###Display wireless information
`iwlist`

###Display network card info
`ethtool`

###Display the ARP cache
`ethtool`

###Send ICMP echo requests
`ping`

###Trace network paths
`traceroute`

###Trace network paths
`tracepath`

###Query DNS servers
`nslookup`

###Query DNS servers
`dig`

###Query DNS servers
`host`

###Query the whois database
`whois`

###Linux DHCP client
`dhclient`

###Display network status
`netstat`

###Manage network routes
`route`

###Capture network packets
`tcpdump`

###Scan remote computers
`nmap`

###Monitor wireless connections
`wavemon`

###Display SMB servers/shares
`smbtree`

###Look up NetBIOS information
`nmblookup`

###Mount file systems
`mount`

###Show mounted file systems
`showmount`

###Unmount file systems
`umount`

###SSH client
`ssh`

###Telnet client
`telnet`

###FTP client
`ftp`

###Scriptable FTP client
`ncftp`

###Email client
`mail`

###Rsync client
`rsync`

#Hardware Commands

###List PCI devices
`lspci`

###List PCI devices
`pcidump`

###List USB devices
`lsusb`

###List hardware devices
`lshw`

###List PCMCIA devices
`lspcmcia`

###Display all system hardware
`lshal`

###Configure hard drives
`hdparm`

###Eject removable media
`eject`

#Scheduling

###Run processes when the CPU is free
`batch`

###Run processes at a specific time
`at`

###Display the at queue
`atq`

###Remove jobs from the at queue
`atrm`

###Display/edit cron jobs
`crontab`

#File System Commands

###Partition editor
`fdisk`

###Partition editor
`parted`

###Create file systems
`mkfs`

###Check file systems
`fsck`

###Create swap space
`mkswap`

###Activate swap space
`swapon`

###Deactivate swap space
`swapoff`

###Flush disk cache
`sync`

#Backup Commands

###Archive utility
`tar`

###File copy utility
`dd`

###Incremental backup utility
`dump`

###Restore dump backups
`restore`

###Tape device utility
`mt`

###Archive utility
`cpio`

#Monitoring Commands

###Performance monitor
`top`

###Performance monitor
`mpstat`

###Virtual memory monitor
`vmstat`

###I/O performance monitor
`iostat`

###NFS performance monitor
`nfsstat`

###Display memory usage
`free`

###Display disk usage
`df`

###Display disk usage
`du`

###Display system information
`uname`

###Display system uptime
`uptime`

###List kernel modules
`lsmod`

###Display module information
`modinfo`

###Display kernel messages
`dmesg`

###System trace debugger
`strace`

###Library trace debugger
`ltrace`

###IPC monitor
`ipcs`

###Configure kernel parameters
`sysctl`

#Printing Commands

###Print files
`lp`

###Display printer status
`lpstat`

###Display print queue
`lpq`

###Remove print jobs
`lprm`

###Cancel print jobs
`cancel`

###Enable a printer
`enable`

#Software Commands

###Debian package manager
`dpkg`

###Debian package utility
`apt-get`

###Red Hat package manager
`rpm`

###Red Hat package utility
`yum`

###Gentoo package utility
`emerge`

###BSD installation utility
`pkg_add`

###BSD uninstallation utility
`pkg_delete`

###Compile software from source
`make`