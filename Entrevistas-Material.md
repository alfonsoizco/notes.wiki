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


# Redes

## Conceptos de redes relacionados con entrevistas de trabajo.

#### Modelo OSI
**Modelo abstracto:**
1. **Physical layer:** media, type signal (light, electrical) and binary transmission
2. **Data link layer:** functions and procedures to transfer datas and fix errors on physical layer (en la misma red)
3. **Network layer:** Envio de tramas de datos entre equipos de diferentes redes (routing)
4. **Transport layer:** provides transparent transfer of data between end users, providing reliable data transfer services to the upper layers. (TCP, UDP)
5. **Session layer: **controls the dialogues (connections) between computers. It establishes, manages and terminates the connections between the local and remote application. RPC
6. **Presentation layer:** This layer provides independence from data representation (e.g., encryption) by translating between application and network formats. The presentation layer transforms data into the form that the application accepts.
7. **Application layer:** The application layer is the OSI layer closest to the end user, which means that both the OSI application layer and the user interact directly with the software application. This layer interacts with software applications that implement a communicating component. (HTML. SMTP, etc)

**Modelo IP:**
1. **Link layer** (commonly Ethernet) contains communication technologies for a local network. (MAC)
2. **Internet layer** (IP) connects local networks, thus establishing internetworking. (vlan)
3. **Transport layer **(TCP) handles host-to-host communication. (routing) tcpdump
4. **Application layer** (for example HTTP) contains all protocols for specific data communications services on a process-to-process level (for example how a web browser communicates with a web server).
commands: netstat, host, ifconfig, ehtool, mii-diag, traceroute, ping, telnet

### traceroute: utilice ICMP protocol en windows y UDP en linux.
Envía paquetes con TTL de 1 (hoplimit) Ese falla en primer router, reenvia con ttl 2 y pasa al segundo y este falla. Asi progresivamente va llegando cada vez mas lejos en los saltos de la ruta. Asi hace la lista de routers.

### TCP PROTOCOL: HTTP, FTP, SMTP
**TCP protocol operations may be divided into three phases:**
**1. connection establishment: (handshake)**
To establish a connection, TCP uses a three-way handshake. Before a client attempts to connect with a server, the server must first bind to a port to open it up for connections: this is called a passive open. Once the passive open is established, a client may initiate an active open. To establish a connection, the three-way (or 3-step) handshake occurs:
**SYN: **The active open is performed by the client sending a SYN to the server. The client sets the segment's sequence number to a random value A.
**SYN-ACK:** In response, the server replies with a SYN-ACK. The acknowledgment number is set to one more than the received sequence number (A + 1), and the sequence number that the server chooses for the packet is another random number, B.
**ACK: **Finally, the client sends an ACK back to the server. The sequence number is set to the received acknowledgement value i.e. A + 1, and the acknowledgement number is set to one more than the received sequence number i.e. B + 1.

At this point, both the client and server have received an acknowledgment of the connection.
**2. data transfer:**
**3. connection termination:**
The connection termination phase uses, at most, a four-way handshake, with each side of the connection terminating independently. When an endpoint wishes to stop its half of the connection, it transmits a FIN packet, which the other end acknowledges with an ACK. Therefore, a typical tear-down requires a pair of FIN and ACK segments from each TCP endpoint. After both FIN/ACK exchanges are concluded, the terminating side waits for a timeout before finally closing the connection, during which time the local port is unavailable for new connections; this prevents confusion due to delayed packets being delivered during subsequent connections.

### UDP - NO HANDSHAKE: NTP, NFS, SNMP

**NTP: Network Time Protocol**
port: 123 (UDP)
NTP provides Coordinated Universal Time (UTC) including scheduled leap second adjustments. No information about time zones or daylight saving time is transmitted; this information is outside its scope and must be obtained separately.

**SNTP: **
A less complex implementation of NTP, using the same protocol but without requiring the storage of state over extended periods of time, is known as the Simple Network Time Protocol (SNTP). It is used in some embedded devices and in applications where high accuracy timing is not required

**ntpd: **
The Network Time Protocol daemon (ntpd) is an operating system daemon program that maintains the system time in synchronization with time servers using the Network Time Protocol (NTP).
ntpd -q -> manually force the time to synchronize.
ntpdate -> client ntp

**DNS**
port: 53 (TCP) Zone transfers
port: 53 (UDP) Queries

**PXE**
The Preboot eXecution Environment (PXE, also known as Pre-Execution Environment; sometimes pronounced "pixie") is an environment to boot computers using a network interface independently of data storage devices (like hard disks) or installed operating systems.

The firmware on the client tries to locate a PXE redirection service on the network (Proxy DHCP) in order to receive information about available PXE boot servers. After parsing the answer, the firmware will ask an appropriate boot server for the file path of a network bootstrap program (NBP), download it into the computer's random-access memory (RAM) using TFTP, possibly verify it, and finally execute it. If only one NBP is used among all PXE clients it could be specified using BOOTP without any need of a proxy DHCP, but a TFTP boot server is still required.

The PXE protocol is approximately a combination of DHCP and TFTP.

### VLAN
**VID = Vlan identifier **
The VID limits the number of VLANs on a given Ethernet network to 4,096.

**ARP Protocol:** 
Address Resolution Protocol (ARP) is a telecommunications protocol used for resolution of network layer addresses into link layer addresses. It is also the name of the program for manipulating these addresses in most operating systems.

It is communicated within the boundaries of a single network, never routed across internetwork nodes. This property places ARP into the Link Layer of the Internet Protocol Suite, while in the Open Systems Interconnect (OSI) model, it is often described as residing between Layers 2 and 3, being encapsulated by Layer 2 protocols. However, ARP was not developed in the OSI framework.

**LAN (rangos de ips asignables)**
10.0.0.0 – 10.255.255.255        10.0.0.0/8
172.16.0.0 – 172.31.255.255      172.16.0.0/12
192.168.0.0 – 192.168.255.255 192.168.0.0/16

### SOCKET
An Internet socket is characterized by a unique combination of the following:
 1. Local socket address: Local IP address and port number
 2. Remote socket address: Only for established TCP sockets. As discussed in the client-server section below, this is necessary since a TCP server may serve several clients concurrently. The server creates one socket for each client, and these sockets share the same local socket address.
 3. Protocol: A transport protocol (e.g., TCP, UDP, raw IP, or others). TCP port 53 and UDP port 53 are consequently different, distinct sockets.

A server may create several concurrently established TCP sockets with the same local port number and local IP address, each mapped to its own server-child process, serving its own client process. They are treated as different sockets by the operating system, since the remote socket address (the client IP address and/or port number) are different; i.e. since they have different socket pair tuples (see below).

Communicating local and remote sockets are called socket pairs. Each socket pair is described by a unique 4-tuple consisting of source and destination IP addresses and port numbers, i.e. of local and remote socket addresses.[3][4] As seen in the discussion above, in the TCP case, each unique socket pair 4-tuple is assigned a socket number, while in the UDP case, each unique local socket address is assigned a socket number.

### NAT
network address translation (NAT) is the process of modifying IP address information in IP packet headers while in transit across a traffic routing device.

### SNAT 

### BGP
Protocolo que opera a nivel 4 (transport layer). anuncia rangos de ips para las que conoce a donde enviar el tráfico. A su vez cache rutas para otros rangos que le anuncian otros routers BGP

transito: tu anuncias todas las rutas bgp que conoces a otro operador. Su tráfico puede pasar a través de tu red.
peering: tu anuncias a otro operador solo las rutas que eres dueño. Su Tráfico puede pasar a través de tu red.

### IPSec
Internet Protocol Security (IPsec) is a protocol suite for securing Internet Protocol (IP) communications by authenticating and encrypting each IP packet of a communication session. IPsec also includes protocols for establishing mutual authentication between agents at the beginning of the session and negotiation of cryptographic keys to be used during the session.
IPsec is an end-to-end security scheme operating in the Internet Layer of the Internet Protocol Suite. It can be used in protecting data flows between a pair of hosts (host-to-host), between a pair of security gateways (network-to-network), or between a security gateway and a host (network-to-host).

### Spanning Tree
(Spanning Tree Protocol) (SmmTPr o STP) es un protocolo de red de nivel 2 (nivel de enlace de datos). Hay 2 versiones del STP: la original (DEC STP) y la estandarizada por el IEEE (IEEE 802.1D), que no son compatibles entre sí. En la actualidad, se recomienda utilizar la versión estandarizada por el IEEE.

Su función es la de gestionar la presencia de bucles en topologías de red debido a la existencia de enlaces redundantes (necesarios en muchos casos para garantizar la disponibilidad de las conexiones). El protocolo permite a los dispositivos de interconexión activar o desactivar automáticamente los enlaces de conexión, de forma que se garantice que la topología está libre de bucles. STP es transparente a las estaciones de usuario.

Cuando existen bucles en la topología de red, los dispositivos de interconexión de nivel de enlace de datos reenvían indefinidamente las tramas Broadcast y multicast creando un bucle infinito que consume tanto ancho de banda en la red como CPU de los dispositivos de enrutamiento. Esto provoca que la red degrade en muy poco tiempo pudiéndose quedar inutilizable. Al no existir un campo TTL (Time To Live, Tiempo de Vida) en las tramas de capa 2 se quedan atrapadas indefinidamente hasta que un administrador de sistemas rompe el bucle.

### SSL

https://docs.oracle.com/cd/E19424-01/820-4811/gbfkr/index.html

### HTTPS
# Sistema de Ficheros UNIX/Linux

### sector: 
In computer disk storage, a sector is a subdivision of a track on a magnetic disk or optical disc. Each sector stores a fixed amount of user data. Traditional formatting of these storage media provides space for 512 bytes or 2048 bytes of user-accessible data per sector. Newer hard drives use 4096 byte (4 KB or 4K) Advanced Format sectors.

### inodes: 
meta-informacion de un fichero, directorio o cualquier otro elemento del fs. Permisos, tamaño,etc y el puntero a la posición del contenido del fichero en los bloques del disco pero no el nombre del fichero. Para cambiarlo tienes que hacer mkfs.ext3 (reformatearlo)
commands: df -i para ver los inodos, stat, ls
**Inodes information:**
* Inode number
* Mode information to discern file type and also for the stat C function
* Number of links to the file
* UID of the owner
* Group ID (GID) of the owner
* Size of the file
* Actual number of blocks that the file uses
* Time last modified
* Time last accessed

Los directorios son tablas de nombres fichero - inode number. Directories are simply special kinds of files whose data blocks are tables of name-to-inode mappings.

UNIX/Linux no almacena la fecha de creación de ficheros. 

El inode number de un fichero lo puedes hacer para borrar un fichero con un nombre incorrecto que no te deja tocar el fs.

### Hard Link: 
nombre fichero apunta al mismo inode. Varios nombres con el mismo fichero. No puede haber hard links a directorios.

### Sim Link: 
Es un enlace real (path) al otro fichero.
1. You cannot create a hardlink for a directory.
2. If you remove the original file of a hardlink, the link will still show you the content of the file.
3. A symlink can link to a directory.
4. A symlink, like a Windows shortcut, becomes useless when you remove the original file.

### Block: 
Es particionar el espacio del disco en bloques de que Xbytes. El tamaño de bloques se hace a nivel FS y determina el numero de ficheros que puedes crear. contra mas grande sea el bloque menos ficheros puedes crear. es malo hacer bloques grandes con ficheros pequeños.

### SATA: 
(es ub bus adapter, como sas) SATA or Serial ATA stands for Serial Advanced Technology Attachment and is the next generation computer bus interface from the parallel interface ATA. 7200 rpm; half-duplex
SAS: SAS, or Serial Attached SCSI, is a faster and historically more expensive interface. 5 veces mejor. 15000 rpm; full-duplex

### Tabla de particiones: 
La tabla de particiones está alojada en el Master Boot Record a partir del byte 446 y ocupa 64 bytes, conteniendo 4 registros de 16 bytes, los cuales definen las particiones primarias. En ellos se almacena toda la información básica sobre la partición: si es arrancable, si no lo es, el formato, el tamaño y el sector de inicio.

### Arranque OS:
**1. BIOS:** Carga del dispositivo que tenga configurado (boot order/ hard hisk) el primer sector (512 bytes). Ahí reside el MBR (Master Boot Record)
**2. MBR: **Aqui reside el GRUB. El grub busca por la partición marcada como Bootable. una version ejecutable de una mini-imagen de un kernel (load modules para el hw)
**3. GRUB: **Una vez que grub es cargado en memoria y ejecutado este lee grub.conf para saber que OS arrancar. Entonces arranca del sistema operativo con  los parámetros de arranque.
**4. /sbin/init:  **Cuando el Kernel de linux se carga este lanza init. Este arranca los programas especificados en los runlevels (/etc/rc.d/rcX.d)
/etc/inittab -> opciones de arranque (nivel por defecto, etc)
   0     /etc/rc.d/rc0.d     Halt
   1     /etc/rc.d/rc1.d     Single-user mode
   2     /etc/rc.d/rc2.d     Not used (user-definable)
   3     /etc/rc.d/rc3.d     Full multi-user mode (no GUI interface)
   4     /etc/rc.d/rc4.d     Not used (user-definable)
   5     /etc/rc.d/rc5.d     Full multiuser mode (with GUI interface)
   6     /etc/rc.d/rc6.d     Reboot

### MOUNT (options)
* **async: **All I/O to the filesystem should be done asynchronously. (See also the sync option.)
* **atime: **Do not use noatime feature, then the inode access time is controlled by kernel defaults.
* noatime: Do not update inode access times on this filesystem (e.g, for faster access on the news spool to speed up news servers).
* **noauto: **Can only be mounted explicitly (i.e., the -a option will not cause the filesystem to be mounted).
* **defaults:** Use default options: rw, suid, dev, exec, auto, nouser, and async.
* **diratime:** Update directory inode access times on this filesystem. This is the default.
* **nodiratime: **Do not update directory inode access times on this filesystem.
* **dirsync:** All directory updates within the filesystem should be done synchronously. This affects the following **system calls:** creat, link, unlink, symlink, mkdir, rmdir, mknod and rename.
* **exec: **Permit execution of binaries.
* **noexec:** Do not allow direct execution of any binaries on the mounted filesystem.
* **group: **Allow an ordinary (i.e., non-root) user to mount the filesystem if one of his groups matches the group of the device.
* **mand: **Allow mandatory locks on this filesystem. See fcntl(2).
* **nomand:** Do not allow mandatory locks on this filesystem.
* **relatime:** Update inode access times relative to modify or change time. Access time is only updated if the previous access time was earlier than the current modify or change time.
* **norelatime:** Do not use relatime feature. See also the strictatime mount option.
* **suid: **Allow set-user-identifier or set-group-identifier bits to take effect.
* **nosuid:** Do not allow set-user-identifier or set-group-identifier bits to take effect.
* **owner:** Allow an ordinary (i.e., non-root) user to mount the filesystem if he is the owner of the device.
* **remount:** Attempt to remount an already-mounted filesystem. This is commonly used to change the mount flags for a filesystem, especially to make a readonly filesystem writeable. It does not change device or mount point.
* **rw:** Mount the filesystem read-write.
* **sync: **All I/O to the filesystem should be done synchronously. In case of media with limited number of write cycles (e.g. some flash drives) "sync" may cause life-cycle shortening.
* **user:** Allow an ordinary user to mount the filesystem. The name of the mounting user is written to mtab so that he can unmount the filesystem again.
* **nouser:** Forbid an ordinary (i.e., non-root) user to mount the filesystem. This is the default.
* **users:** Allow every user to mount and unmount the filesystem. This option implies the options noexec, nosuid, and nodev (unless overridden by subsequent options, as in the option line users,exec,dev,suid).

### LS
`ls -t `sorts the file by modification time
`ls -i` inode number of a file

The who part can be:
* u  (user)
* g  (group)
* o  (other)
* a  (all)
*    (whatever is allowed by umask (subset of all))

The operator can be  = or - or +
* = (set bits to bitlist)
* - (subtract bitlist from current bit
* + (add bitllist to current bits)

The bitlist can be one of the following letters:
* r (read permission)
* w (write permission)
* x (execute permision)
* X (conditional execute permision)
* u (current permissions for user)
* g (current permissions for group)
* o (current permissions for others)
* s (set uid or set gid)
* t (sticky bit)

### UMASK
When files are created the program that creates can specify the initial permission setting. You can override that with umask. The umask is a set of prohibiting bits. There is a umask command that allows you to view and change the umask. For example, "umask 022" prohibits group write and other write on newly created files.

### DISK PERFORMANCE
Estadísticas rendimiento sistema (cpu, mem y disk) en tiempo real
```
vmstat 1
hdparm -tT /dev/hda
```

### PARITY BITS
A parity bit is a bit that is added to ensure that the number of bits with the value one in a set of bits is even or odd. Parity bits are used as the simplest form of error detecting code.

```
7 BITS        EVEN        ODD
0000000 (0)     00000000 (0)     10000000 (1)
1010001 (3)     11010001 (4)     01010001 (3)
1101001 (4)     01101001 (4)     11101001 (5)
```

There are two variants of parity bits: **even parity** bit and **odd parity** bit. When using **even parity**, the parity bit is set to 1 if the number of ones in a given set of bits (not including the parity bit) is odd, making the number of ones in the entire set of bits (including the parity bit) even.

Parity data is used by some RAID levels to achieve redundancy. If a drive in the array fails, remaining data on the other drives can be combined with the parity data (using the Boolean XOR function) to reconstruct the missing data.

### EXT3
* Extended attribute blocks and large inodes (EXT3_FEATURE_COMPAT_EXT_ATTR)
* Online filesystem resize reservations (EXT3_FEATURE_COMPAT_RESIZE_INODE)
* Hash-indexed directories (EXT3_FEATURE_COMPAT_DIR_INDEX)
* Journal file/device present (EXT3_FEATURE_COMPAT_HAS_JOURNAL) (note: this feature *must* be set for ext3 to mount the filesystem)
* File type in directory entries (EXT3_FEATURE_INCOMPAT_FILETYPE)
* Journal recovery required (EXT3_FEATURE_INCOMPAT_RECOVER)
* Reduced block group backups (EXT3_FEATURE_INCOMPAT_META_BG)
* Reduced superblock backups (EXT3_FEATURE_RO_COMPAT_SPARSE_SUPER)
* Files larger than 2GiB in size (EXT3_FEATURE_RO_COMPAT_LARGE_FILE)

### EXT4
Extended attribute blocks and large inodes (EXT3_FEATURE_COMPAT_EXT_ATTR)
* Online filesystem resize reservations (EXT3_FEATURE_COMPAT_RESIZE_INODE)
* Hash-indexed directories (EXT3_FEATURE_COMPAT_DIR_INDEX)
* Journal file/device present (EXT3_FEATURE_COMPAT_HAS_JOURNAL) (not required for ext4 to mount the filesystem)
* File type in directory entries (EXT3_FEATURE_INCOMPAT_FILETYPE)
* Journal recovery required (EXT3_FEATURE_INCOMPAT_RECOVER)
* Files allocated with extent format (EXT4_FEATURE_INCOMPAT_EXTENTS)
* Support for more than 2^32 filesystem blocks (EXT4_FEATURE_INCOMPAT_64BIT)
* Flexible block group metadata location (EXT4_FEATURE_INCOMPAT_FLEX_BG)
* Reduced block group backups (EXT3_FEATURE_INCOMPAT_META_BG)
* Reduced superblock backups (EXT3_FEATURE_RO_COMPAT_SPARSE_SUPER)
* Files larger than 2GiB in size (EXT3_FEATURE_RO_COMPAT_LARGE_FILE)
* Group descriptor checksums and sparse inode table (EXT4_FEATURE_RO_COMPAT_GDT_CSUM)
* Over 32000 subdirectories (EXT4_FEATURE_RO_COMPAT_DIR_NLINK)
* Nanosecond timestamps and creation time (EXT4_FEATURE_RO_COMPAT_EXTRA_ISIZE)
* Files larger than 2TiB in size (EXT4_FEATURE_RO_COMPAT_HUGE_FILE)

### Superblock
Each file system is different and they have type like ext2, ext3 etc. Further each file system has size like 5 GB, 10 GB and status such as mount status. In short each file system has a superblock, which contains information about file system such as:
* File system type
* Size
* Status
* Information about other metadata structures
If this information lost, you are in trouble (data loss) so Linux maintains multiple redundant copies of the superblock in every file system. This is very important in many emergency situation, for example you can use backup copies to restore damaged primary super block. Following command displays primary and backup superblock location on /dev/sda3:

`# dumpe2fs /dev/hda3 | grep -i superblock`

Output:
```
Primary superblock at 0, Group descriptors at 1-1
Backup superblock at 32768, Group descriptors at 32769-32769
Backup superblock at 98304, Group descriptors at 98305-98305
Backup superblock at 163840, Group descriptors at 163841-163841
Backup superblock at 229376, Group descriptors at 229377-229377
Backup superblock at 294912, Group descriptors at 294913-294913
```

RAID
RAID0
RAID1
RAID10
RAID5
RAID6

### DOOR
The doors subsystem is implemented as a user-space library with some kernel support, and relies heavily on threads. It is designed for low overhead, and the Solaris implementation uses some assembler code for maximum efficiency.
Doors are created by server processes (which must use threads) and called by client processes. (It is possible for one process to both create and call a door.) When creating a door, the server must specify a server procedure, which will be called by the doors library on behalf of clients. Unlike most Remote procedure call systems, each door has only one server procedure. A server can "attach" a door to a file, enabling clients to connect to that door simply by opening that file. The `ls -l` command will then show the file with a **'type' **of **"D"** (not to be confused with "d" for a directory) — for example:
`Drw--r--r-- 1 jmorrison dev 876 May 16 9:42 myfile`

As well as representing a procedure, or a group of procedures, a door can represent a stateful data object, making it possible to pass references to such objects between processes. Such a door would typically take a tagged union as input data with each tag value denoting a different method.
The doors system also provides a way for clients and servers to get information about each other. For example, a server can check the client's user credentials or process ID to decide whether the client is allowed to do something.
The doors library normally creates and manages a pool of threads in the server process to handle calls, but it is possible to override this behaviour. The doors system does not provide any form of synchronization, but servers can use the normal thread-level synchronization primitives. Doors can be used to synchronize access to shared memory segments, allowing single-copy data transfer.[3]

### DEVICE FILE
In Unix-like operating systems, a device file or special file is an interface for a device driver that appears in a file system as if it were an ordinary file. There are also special files in MS-DOS and Microsoft Windows. They allow software to interact with a device driver using standard input/output system calls, which simplifies many tasks and unifies user-space I/O mechanisms.

As with other special file types, the computer system accesses device nodes using standard system calls and treats them like regular computer files. Two standard types of device files exist, differentiated by the type of hardware with which they interface and the way the operating system processes input and output operations: character devices and block devices:

**Character devices**
Character special files or character devices relate to devices through which the system transmits data one character at a time by. (mouse, keyboard, etc)

**Block devices**
Block special files or block devices correspond with devices that move data in the form of blocks by, for example, fread. These device nodes interface the devices, such as hard disks, CD-ROM drives, flash drives and other addressable regions of memory.
