# Rendimiento

### Herramienta para chequear rendimiento - Bonnie++

Bonnie++ permite testear el redimiento del sistema de ficheros respecto a:
* La velocidad de lectura y escritura.
* El numero de busquedas que se pueden ejecutar por segundo.
* El numero de operaciones ejecutadas por segundo en ficheros de metainformacion.

```
# ./bonnie++ -u root
Using uid:0, gid:0.
Writing with putc()...done
Writing intelligently...done
Rewriting...done
Reading with getc()...done
Reading intelligently...done
start 'em...done...done...done...
Create files in sequential order...done.
Stat files in sequential order...done.
Delete files in sequential order...done.
Create files in random order...done.
Stat files in random order...done.
Delete files in random order...done.
Version 1.03d       ------Sequential Output------ --Sequential Input- --Random-
                    -Per Chr- --Block-- -Rewrite- -Per Chr- --Block-- --Seeks—
Machine        Size K/sec %CP K/sec %CP K/sec %CP K/sec %CP K/sec %CP  /sec %CP
localhost      300M  6000  40  5913   9  4213  10 10407  86 20664  20  1078  13
                    ------Sequential Create------ --------Random Create--------
                    -Create-- --Read--- -Delete-- -Create-- --Read--- -Delete—
              files  /sec %CP  /sec %CP  /sec %CP  /sec %CP  /sec %CP  /sec %CP
                 16    10  93 +++++ +++    74  63    17  90 +++++ +++    27  58
 localhost,300M,6000,40,5913,9,4213,10,10407,86,20664,20,1078.1,13,16,10,93,+++++,+++,74,63,17,90,+++++,+++,27,58
```

# Comandos

Ver el tamaño del disco:

```
# fdisk -l | grep Disk
Disk /dev/sda: 146.1 GB, 146163105792 bytes
```

**Ver estadísticas de inodos del sistema de ficheros:**

```
# df -hi
Filesystem            Inodes   IUsed   IFree IUse% Mounted on
/dev/sda3               493K     78K    415K   16% /
varrun                  201K      40    201K    1% /var/run
varlock                 201K       8    201K    1% /var/lock
udev                    201K    2,8K    198K    2% /dev
devshm                  201K       1    201K    1% /dev/shm
/dev/sda1               122K      38    122K    1% /boot
/dev/mapper/vg0-log     640K     445    640K    1% /var/log
172.25.0.162:/vol/banesto_web/
                        676K     35K    641K    6% /var/www
blahvm7.priv:/var/log/apache2/
                        1,9M    1,1K    1,9M    1% /mnt/weblogs
```

### Crear un FS tuneado para uso intensivo - EXT3

Este es un proceso para crear una partición en ext3 tuneada para un uso intensivo de operaciones de lectura/escritura
en ficheros pequeños:

mkfs.ext3 ya trae unos modos predefinidos de configuración. La opcion -T y el tipo predefinido. (mas info `man mkfs.ext3`)
En este caso elegimos la opcion 'small' que crea un fs con **bloques de 1024Bytes**.

```
$ mkfs.ext3 -T small /dev/sdc1
mke2fs 1.40.8 (13-Mar-2008)
Filesystem label=
OS type: Linux
Block size=1024 (log=0)
Fragment size=1024 (log=0)
1048576 inodes, 4192932 blocks
209646 blocks (5.00%) reserved for the super user
First data block=1
Maximum filesystem blocks=71303168
512 block groups
8192 blocks per group, 8192 fragments per group
2048 inodes per group
Superblock backups stored on blocks: 
        8193, 24577, 40961, 57345, 73729, 204801, 221185, 401409, 663553, 
        1024001, 1990657, 2809857

Writing inode tables: done                            
Creating journal (32768 blocks): done
Writing superblocks and filesystem accounting information: done

This filesystem will be automatically checked every 28 mounts or
180 days, whichever comes first.  Use tune2fs -c or -i to override.
```

Después preparamos el punto de montaje:
`$ mkdir /mnt/webcounter`

Y añadimos la entrada en `/etc/fstab `para montarlo.
```
# fs tuned for web counters
/dev/sdc1       /mnt/webcounter ext3    noatime,nodiratime,async,commit=2,data=journal,reservation 0 0
```

Aqui lo importante son las opciones demontaje. Son optimas para uso intensivo del fs
* **noatime,nodiratime** - no guarda informacion de journaling sobre el atime (esto impacta mucho en la velocidad de acceso a disco)
* **async** - Escritura a disco asíncrona. 
* **commit=2** - Escritura a journalling cada 2 segundos.
* data=journal,reservation - El sistema se reserva previamente unos bloques para escribir en journaling. Gana tiempo en escritura.

Montamos y damos permisos:
```
$ mount /mnt/webcounter
$ chown -R www-data:www-data /mnt/webcounter 
```

### Montar una particion que reside en memoria (RAM)

Anade a /etc/mtab:

`none            /var/spool/httpd/cache      tmpfs   defaults,size=1G        0 0`

Esto es muy útil si quieres configurar apache con una cache en disco pero que en realidad reside en la memoria.

### RAID por software - MD

El software que se usa es mdadm. Se usa para crear modificar, monitorizar y chequear el estado de los raid creados.
Te permite correrlo como demonio y que monitorice el raid. Si pasa algo se puede configurar para que ejecute algun
programa.

Ver informacion acerca del raid1 de la particion /dev/md0):

`mdadm --misc --query /dev/md0`

Chequear el estado del raid:
* --test        -t   : exit status 0 if ok, 1 if degrade, 2 if dead, 4 if missing

`mdadm --misc --test /dev/md0`

Mas información sobre como va el sw:
http://www.linuxmanpages.com/man8/mdadm.8.php

# Conceptos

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

### SISTEMAS DE FICHEROS MAYORES DE 2TB. FDISK - GPT

fdisk no permite crear particiones mayores de 2TB. Para hacerlo hay que usar una tipo de particion table llamada GPT. GPT tiene que estar incluido en el kernel.

1. Si esta incluido en el kernel entonces usas el comando parted para formatear el disco:

`parted /dev/sdx`

2. Crear una tabla de particiones GPT disklabel:

`mklabel gpt`

3. Crear particiones de 3TB:

`mkpart primary 0 3001G`

4. Salir y salvar cambios:

`quit`

5. Usa mkfs para formatear el FS de la particion:

`mkfs.ext3 /dev/sdx1`

### LVM: LOGICAL VOLUMES

Listar todos los phisical volumens y ver a que vg pertenecen:

`pvscan`

Si montas por iscsi o nfs un volumen que tiene configurados LVMs no los reconocera (aunque pvscan si los vea)

Physical Volume (PV) no será reconocido hasta que lo añadas a un Volume Group (VG).

`vgextend recordings /dev/sdg1`

LVM no es un sistema de fs de clusterización, pero tiene opciones para hacerlo clusterizable.

