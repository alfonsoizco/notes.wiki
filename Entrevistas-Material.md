# UNIX/Linux

PREGUNTAS

1. What is the default Window system / Windows manager used in Linux?
X.org

2. What command is used to list the contents of directory?
ls 
ls -l

3. What command is used to list the top 10 files / directories size wise?
for X in $(du -s * | sort -nr | cut -f 2); do du -hs $X ; done

4. What command is used to display a list of currently running processes?
ps
top
pstree
pgrep
/proc file system

5. What is a login shell?
A program get executed when a user logs into UNIX box. E.g. bash, sh, ksh, csh

6. What is UID?
User identification number which is assigned to each UNIX / Linux user; it may or may not be unique (unique number is recommended to avoid security related issues). UID and user relationship defined in /etc/passswd file.

7. What GID? 
Group ID

8. What is EUID? 
Effective UID is the one used for permission checks.  This UID is used to evaluate privileges of the process to perform a particular action.

9. What SUID? 
Set UID bit. When file/program is accessed this is done with owner file, not current user.

10. What is RUID?
Real UID. This is the UID of the user/process that created THIS process. It can be changed only if the running process has EUID=0. 

What is the idea behind this?

Normal programs, like "ls", "cat", "echo" will be run by a normal user, under that users UID. Special programs that allow user to have controlled access to protected data, can have Set-UID bit to allow the program to be run under privileged UID.

An example of such program is "passwd". If you list it in full, you will see that it has Set-UID bit and the owner is "root". When a normal user, say "ananta", runs "passwd", passwd starts with:

Real-UID = ananta
Effective-UID = ananta
Saved-UID = root

The the program calls a system call "seteuid( 0 )" and since SUID=0, the call will succede and the UIDs will be:

Real-UID = ananta
Effective-UID = root
Saved-UID = root

After that, "passwd" process will be able to access /etc/passwd and change password for user "ananta". Note that user "ananta" cannot write to /etc/passwd on it's own. Note one other thing, setting a Set-UID on a executable file is not enough to make it run as privileged process. The program itself must make a system call.

That is the idea.

11. Explain Unix User security concept
Permissions - chmod and chown
User groups - group management - user management
Read su, sudo man page

12. What PID?
Process identification number; use ps command to see PID. It is a number used by Unix kernels and Windows operating systems to identify a process.

13. Explain process ID zero and process ID 1?
All the idle task has process ID zero, and never exists.
The init process, with process ID 1, which does nothing but wait around for its child processes to die. Usually started for /etc/inittab

14. Explain wheel group usage along with an example?
man su

15. What command is used to check a file system for errors?
fsck
fsck.ext3
fsck.nfs
fsck.ext2
fsck.vfat
fsck.reiserfs
fsck.msdos

16. Is Linux / UNIX file system case sensitive? Give one example
Yes, test.txt and TEST.txt are two different files

17. What file contains the list of drives that are mounted at boot?
/etc/fstab - Linux / Other UNIX version
/etc/vfstab - Solaris UNIX

18. Explain the usage of the fourth field in /etc/fstab?
It is formatted as a comma separated list of options.
<device> <mountpoint> <filesystemtype><options> <dump> <fsckorder>


19. What is /etc/inittab file? In what file is the default run level defined?
System V init examines the '/etc/inittab' file for an 'initdefault' entry, which tells init whether there is a default runlevel. init is the program on Unix that spawns all other processes. It runs as a daemon and typically has PID 1.
man init
cat /etc/inittab

20. Common runlevel values on RHEL
    0. Halt
    1. Single user mode
    6. Reboot
    3. Default text
    5. Default GUI

21. To check the current runlevel:
who -r
runlevel

22. What command is used to get help about command? What command is used to read manual page for a given command?
info command-name
man command-name
command-name -h
command-name --help

23. What command form or symbol used to redirect output to a file?
Use the > symbol
command-name > output.txt
Use the < symbol to read input from a file

24. What is ssh? Specify ssh command syntax to execute command over a TCP/IP network?
SSH is Application layer protocol which allows data to be exchanged over a secure channel between two computers.
Sshh - Wikipedia, the free encyclopedia

ssh user@remote.box command-name

25. Explain steps for password less login? How do you set-up SSH with DSA / RSA public key authentication? 
ssh-keygen -t dsa

26. Explain BSD-style init?
Read rc man page. There are no runlevels; the 'rc' file determines how init is to be run.
Runlevel - Wikipedia, the free encyclopedia

27. Explain Sys-V style init?
Read init man page
Runlevel - Wikipedia, the free encyclopedia

28. Explain Unix philosophy
Unix philosophy description by The Linux Information Project (LINFO)

29. What is POSIX? Name 2 POSIX-oriented operating systems?
Portable Operating System Interface is the collective name of a family of related standards specified by the IEEE to define the application programming interface (API). HP-UX, Solaris, AIX etc

Linux and BSD not certified as POSIX but conform to standard.

30. Explain Raw device and command s to configure Raw device
Block device file that allows accessing a storage device such as a hard drive directly. For example /dev/hda. Use commands
mknod - te permite crear el fichero de acceso a un device. Para ello necesitas el numero menor y mayor:
mknod /dev/ttyS0 c 4 64
fdisk
mkfs
mkfs.ext3

31. Explain File descriptor:
In computer programming, a file descriptor (FD) is an abstract indicator for accessing a file. 
In Unix-like systems, file descriptors can refer to files, directories, block or character devices (also called "special files"), sockets, FIFOs (also called named pipes), or unnamed pipes.
There are 3 standard POSIX file descriptors which presumably every process (save perhaps a daemon) should expect to have:
stdin
stdout
stderr

34. Explain Unix domain socket
Unix Sockets
MySQL and many programs uses domain socket to make client / server communication. Usually fast as compare to TCP/IP

35. Explain UNIX software pipeline concept completar
See shell or bash man page 

cat /etc/passwd | grep username
mount | grep cdrom

36. Explain XYZ Unix daemons
Where XYZ can be any one of the following:

init
httpd
dhcpd
lpd
nfsd
ntpd
syslogd
ypbind
ftpd
telnetd
sshd
named

37. Explain udev in Kernel 2.6? completar + example
udev - Wikipedia, the free encyclopedia

38. Explain Process management and related commands

39. Explain Memory management and related commands

40. What is Open Group standards?

41. Specify special usage for each one of the following file
/dev/null - Send unwanted output
/dev/random - Random number generation
/dev/zero - Cache or Destroy data on a partition - dd if=/dev/zero of=/dev/sda98

42. Explain Linux Exec Shield completar + example                

43. What is SELinux?

44. Write a command to find all of the files which have been accessed within the last 10 days.

45. What is LILO?

46. What is Grub?

47. Explain the difference between LILO and Grub

48. What is NFS?

49. What is NAMED?

50. What is MySQLD?

51. What is mysql?

52. What is CVS?

53. Why You Shouldn't Use the root Login for everyday work?

54. Describe the default partition scheme in Redhat Linux?

55. Describe all default mount point?

56. What is boot block?

57. What is logical block? completar

58. Describe the process for adding a new hard disk to UNIX box?

59. Describe the process for adding a new hard disk to Linux box?

60. Describe the process for adding a new hard disk to Linux LVM to grow /home?

61. Explain one major difference between a regular file system and a journaling file system?

62. Define JFS completar

63. Define UFS completar

64. How do you lock and unlock user account / password? completar

65. Describe RPM and command to install / remove / update Linux system?

66. Explain difference between rpm and up2date command.

67. Explain difference between rpm and apt-get command.

68. Explain difference between rpm and yum command.

69. Describe usage for pkgadd, pkginfo and pkgchk command

70. How do you find files on UNIX or Linux system?

71. Explain /etc/rc3.d

72. Explain ntsysv or chkconfig command

73. How do you get pid of process if kill PID is not working for you?

74. What is the purpose of the command?
grep
sed
awk
ifconfig
netstat
df
du
prtvtoc completar solaris
fdisk -l
umaks completar
getfacl
setfacl
sudo
fsck
probe-scsi
vmstat

75. Explain LVM                         

76. What is a superblock ? completar + example

77. What is a parity bit? completar + example

78. What is an inode?

79. Explain top command ?

80. How to disable the root login in SSH ?

81. use of sysctl command ?

82. LVM how to ?

83. Different RAID levels ?                         

84. What are the services required for nfs, apache(http) and NIS?

85. What is the best way to check the status of any service?

86. What do you mean by parity in RAID and which RAID is useful now a days?

87. Explain Linux Boot process especially kernel and initrd.

89. Why we do have two commands useradd and adduser when their functionality is same?

90. Can we have two apache servers having diff versions? 

100. HDFS: Hadoop Distribute File System                
