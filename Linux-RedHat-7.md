

#### RECORDAR
init=/sysroot/bin/sh 
nmcli -> ipv4.method manual
nmcli con reload
unbound -> access-control: ip/24 ALLOW
firewall-cmd --PERMANENT
firewall-cmd --RELOAD
SAMBA: nmb
SAMBA: shared dir mount opt: multiuser,sec=ntlmssp
SAMBA: hosts allow
getsebool -a
HTTPD:   require all granted

Registar con rhn.redhat.com el sistema con usuario alfonso.izco (subscription-manager register --auto-attach)
Installation Number:     fa**********3e3
Subscription Number:     3*****2
Install graphical
yum groupinstall 'Server with GUI'

#### TRUCOS
• after `semanage -a` ejecuta `restorecon -vvFR`
• sshd hay que ponerlo en /etc/hosts.allow
• El hostname se pone en /etc/sysconfig/network y en /etc/hosts
• Cuando tengas dudas de como configurar algo mira los comandos:
∘ system-config-* -> hay uno para cada cosa (lenguaje, red, teclado, etc)
• Para cosas de GRUB tienes comandos que empiezan por grub-
∘ grub-*
• Recuerda los modulos de kernel si algo falla en el kernel o es un error grave. (lsmod)
• instala kernel-doc, nmap y hwbrowser 
• hwbrowser para ver hardware (grafica)
• system-config-securitylevel -> para deshabilitar el SELinux?
• dhclient para renegociar la ip contra el servidor dhcp
• /etc/services -> tienes los puertos asociados a cada servicio.
• Si tienes errores al ejecutar algo deshabilita el SELinux con:
`setenforce 0`
• Forzar un telnet desde otra ip de tu maquina:
 ** telnet -b ip_local maquina_remota puerto
* Rebuild broken initrd Image: http://linoxide.com/linux-how-to/fixing-broken-initrd-image-linux/
* Fix corrupted grub (grub2): `sudo grub-install --root-directory=/mnt /dev/sdX` (you have mount /dev/sdX in /mnt)

AYUDA
=======================================================================================

    * man -> Ayuda principal del sistema (MANual). Está dividida en páginas temáticas, siendo las más importantes la 5, la 8 y la 1.
          o man man -> Ayuda sobre man.
          o man 5 -> ficheros de configuración (ej. man 5 inittab)
          o man 8 -> /sbin/ comandos de root (ej. man 8 fdisk)
          o man 1 -> /bin/ comandos que puede ejecutar cualquier usuario (ej. man 1 ls)
          o man 7 -> ayuda genérica (ej. man 7 wireless)
          o man 2 -> llamadas al sistema
          o man 3 -> funciones de lenguajes de programación
          o man 4 -> dispositivos (devices)
          o man 6 -> juegos
    * makewhatis -> genera una base de datos con la primera linea de todas las páginas del Manual, la linea en la que se describe cada comando. Esa base de datos luego es usada por los dos comandos siguientes.
          o whatis -> busca palabras completas en la base de datos (ej. whatis ls).
          o apropos -> busca cadenas en la base de datos (ej. apropos ls).
          o man -k "word" -> busca cadenas en la base de datos (ej. man -k ls).
    * mandb -> Actualiza la bbdd de man pages.
    * /usr/share/doc -> tienes documentacion de cada paquete con ejemplos de configuracion.


PAQUETES (YUM/RPM)
=======================================================================================
List new repo:
# yum repolist

YUM resuelve dependencias y amntiene su propia base de datos pero las operaciones con paquetes se las pasa a rpm (tira de rpm) **

YUM mantiene una bbdd con el nombre del paquete y un indice de cada paquete que lo usa. Asi, si intentas desinstalar paquete1 mira si otros lo usan y mira si debe hacerlo. Si se elimina un paquete2 que usa el paquete1 mira las dependencias. Si ve que el paquete2 es el unico que usa el paquete1 entonces elimina los dos, si no elimina el paquete2 y quita el id del registro de la bbdd del paquete1 

yum install pkg-version --force (para obligarle a instalar una version anterior a la ultima)

yum install pkg
yum search pkg
youm list '*irefo*' -> buscar en todos los pkgs por cadenas
yum list installed -> lista todos los instalados
yum list [estado] [pkg] -> buscas un paquete dentro de un estado de lista (como installed,etc)
yum localinstall /local/path/pkg.rpm
yum grouplist -> lista los metapkgs. QUe son agrupaciones de paquetes por temas
yum groupinstall  grouppkg ^
yum update pkg
yum remove pkg
yum info pkg
yum repolist -> te da lista de los repositorios configurados (con all todos)
yum list extras -> lista los canales a los que esta subscrito.
yum whatprovides ejecutable (te dice el pkg al que pertenece)
yum clean dbcache|all -> limpia la cache del repositorio
yum clean all && yum makecache -> para arreglar errores de yum
yum deplist pkg -> Muestra todas las dependencias del paquete.
rpm -q --requires -> Lo mismo que el anterior
rpm -q --whatrequires pkg -> lo mismo que el anterior
rpm --nodeps -e pkg -> Eliminar un paquete sin eliminar las dependencias
/var/lib/rpm     donde esta la bbdd de rpm

Configurar Repositorio YUM
/etc/yum.repos.d/*.repo
[repo-name]
name=cualquier descripcion
baseurl=http://servidor.com/path/to/repo (Si quieres desde carpeta file:///mnt)
enable=1 (0 para que no este habilidado)
gpgcheck=0 (para que chequee la clave pgp que tienes que bajar de la web del repositorio)
# gpgkey=file://path/to/repo/pgp/key

yum-config-manager: Lista todos los repos con sus configuraciones.

RPM para las operaciones sobre un unico paquete.
local ddbb en /var/lib/rpm (BDB)

rpm -V audita un pkg. Te dice si le falta algun fichero. Solucion: reinstalar
te da un listado de ficheros y que ha cambiado
s.m.5..l.g.t
s ->tamaño
m -> permisos
5 -> md5 (contenido)
d -> device
l -> link simbolico
u -> owner
g -> group
t -> time

rpm -Va -> te lista todo lo que ha cambiado en todos los paquetes.
rpm -Va --last -> te saca los mismo pero ordenados de nuevos a viejos
rpm -i [install] pkg -> instala paquete
rpm -F [upgrade] pkg -> actualiza un pkg que este instalado. Si no esta no hace nada
rpm -U [update] pkg -> actualiza un pkg y si no esta instalado lo instala.
rpm -e [erase] pkg -> desinstala pkg
rpm -qa [query all] -> lsita todos los pkgs intalados (se puede poner un pkg y te da la version instalada)
rpm -qa --last -> te muestra todos los instalados pero por orden de antiguedad
rpm -ql [query list] pkg > lista de ficheros de ese pkg
rpm -q pkg -> busca pkg y version
rpm -qf [query file] filename -> pkg que posee el fichero.
rpm --checksig pkg.rpm -> te muestra la clave pgp con que esta firmado
rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release -> te bajas la clave publica y la aplicas
rpm -qf [query file] filename     pkg que posee el fichero.

### RHEL5 ###
Red Hat Network Client (RHN)
rhn_register -> registra tu sistema en rhn y crea la configuracion para 
### RHEL5 ###

Subscription manager.
If you have a valid license you can register your machine in RHSM (Red Hat Subscription Management)
subscription-manager register --auto-attach

To unsubscribe it:
subscription-manager register --remove-all
subscription-manager unregister

Para resolver errores por dependencias hacer lo siguiente:
# yum clean all
# yum makecache

Si hay problemas con ssl puedes limpiar las caches y forzar que se resincronize con rhn:
# yum clean all
# rhn-profile-sync

Dentro de cada repositorio tienes channels. Cada canal es un grupo de sw disponible dentro de eso repo. Puedes 
subscribir el equipo a los canales que quieras dentro del repo con el rhn portal.

Para ver los canales subscritos:
rhn-channel -l

Si tienes un paquete dentro de 2 repositorios y deshabilitas el repositorio que contiene el paquete instalado
puedes pasar el paquete que ha quedado huerfano al otro repositorio con:
yum reinstall pkg
ó 
esperar al siguiente update del paquete.

Si la bbdd de rpm esta corrupta puedes eliminarla localmente y reconstruirla asi:
rm -f /var/lib/rpm/__db*
rpm --rebuilddb

yum clean all
yum update 

Sacar una lista de los ficheros de un packete antes de instalarlo:
repoquery -l pkg

LIMPIAR LA CACHE DE YUM (COMPLETAMENTE)
=======================================================================================
# rm -fr /var/cache/yum/*
# yum clean all
# yum repolist
# yum check-update
# yum update

CREATE A LOCAL YUM REPO
=======================================================================================
mkdir -p /var/local && cd /var/local

Copy pkgs from cd to dir:
cp /mnt/Packages/pkg-name* /var/local
yum install createrepo

createrepo -v /var/local

vi /etc/yum.repos.d/local.repo
[local]
name=local repo
baseurl=file:///var/local/
enable=1
gpgcheck=0

yum clean all

CONFIGURE NETWORK YUM REPOSITORY
=======================================================================================
yum install vsftpd
mkdir /var/ftp/pub/rhel7

Copy in this dir all installation DVD.

firewall-cmd --permanent --add-service=ftp
firewall-cmd --reload
systemctl start vsftpd
systemctl enable vsftpd

Browse: ftp://192.168.0.100/pub/rhel7

In remote server:
vi /etc/yum.repos.d/local.repo
[local]
name=local repo
baseurl= ftp://192.168.0.100/pub/rhel7
enable=1
gpgcheck=0

yum clean all

ARRANQUE DEL SISTEMA
=======================================================================================
1. BIOS
2. MBR -> grub2
3. kernel
4. systemd (replace init)
4.1. /etc/rc.d/rc.sysinit
4.2. /etc/rc.d/rc*.d/*
4.3. /etc/rc.d/.rc.local

MBR (Grub2) Solo puede ser primaria y no puede ser raid (excepto 1 y lvm)
512 Bytes
446B -> enlaces a /boot/grub2/ y /boot/grub2/grub.cfg
64B -> tabla de particiones (las 4 primarias)

/boot/grub2/grub.cfg -> configuracion de grub2

title        Ubuntu 8.04.1, kernel 2.6.24-18-generic (recovery mode)
root        (hd0,0)
linux16    /vmlinuz-3.10.0-123.8.1.el.x86_64 root=/dev/mapper/vg00-root ro single
initrd16    /initrd.img-3.10.0-123.8.1.el.x86_64.img

En la configuración viene donde encontrar el kernel para arrancar

initrd (de grub.cfg) vuelca a memoria una imagen de arranque minima (/boot/initrd.img-{version}) con los modulos minimos que necesita el kernel para poder cargarse (cosas como modulo de fs para poder acceder al disco, etc). El kernel monta la imagen en read-only como temporal root file system. Cuando el kernel se puede cargar de disco toma el control del arranque y ya carga todo lo demas. Desmonta la imagen de /boot y monta / en read-write.

Managing GRUB
=======================================================================================
/sbin/grub2-install /dev/hda1 -> para reinstalar el bootloader grub o ejecutando grub Recrea solo el programa de grub. Es decir /boot/grub/. **
grub-md5-crypt te genera una clave md5 para poner en:
password --md5 (dentro de grub.conf o en cualqueir otra cosa que requiera una clave md5)

/etc/default/grub -> tiene parametros que usa grub. Mira si el /boot/grub/grub.cnf parece estar bien.
/etc/grub.d/ -> scripts que se usan para generar el grub.

Regenerar grub.cfg- Necesita acceso a los ficheros antes. Monta /etc
grub2-mkconfig -o /boot/grub2/grub.cfg 

chkconfig    -> Para manejar el nivel de init en que arrancan los servicios (tipo update-rc.d)  **
chkconfig [service] --list     -> te dice en que nivel arranca

KERNEL
=======================================================================================
Targets are the old init level. Change kernel to start in modo mono-user
linux16 /vmlinuz-3.10.... systemd.unit=emergency.target

Kernel modules utilities
ldd ejecutable        -> lista los modulos que usa ese ejecutable
lsmod             -> lista modulos cargados en memoria  ** /proc/modules
modprobe -v module    -> carga modulos en meoria y aquellos de los que dependa
modprobe -r module     -> quita de memoria ese modulo (solo te deja si en ese momento no se esta usando)
moduleinfo module    -> info del modulo
depmod -v          -> Escanea el hardware en busca de nuevo hardware y si lo encuentra carga en memoria el module de kernel que necesita (cuando conectas un hardidsk por ejemplo)

/etc/modprobe.conf -> configuracion de modulos. Como alias para los modulos **
                      Puedes hacer que ejecute scripts shell en vez de un modulo cuando este se intente cargar (vale tambien para descargar) 

initrd
Kernel en el arranque necesita algunos modulos pero no puede cargarlos porque necesita modulos para acceder a ellos (como ext3). Para ellos esta el initrd (grub.conf) path a un fichero img que contiene todos los modulos necesarios en binario. Este fichero se carga en memoria para el arranque del kernel

mkinitrd ->con esto reconstruyes los modulos que pone en memoria el arranque (util si falla el kernel por falta de algun modulo) 
mkinitrd /boot/initrd-2.6.*.img 2.6.* (version del kernel)              <- reconstruye el fichero.
mkinitrd --with=module /boot/initrd-2.6.*.img 2.6.* (version del kernel) <- reconstruye el fichero y le añade ese modulo
drakut -v

Lo normal es que uses esto en con un sistema con el initrd corrupto. Luego arrancaras con el cd linux rescue. Eso te montara algunas particiones como /boot del sistema de ficheros de tu maquina en /mnt/sysadmin/. necesitas el comando mkinitrd accesible. Si no esta en la imagen del cd tienes que montar /dev/sda2 en /mnt/sysadmin/root/. Para poder ejecutar el comando necesitas ejecutarlo en chroot:
chroot /mnt/sysadmin/root/ mkinitrd  /boot/initrd-2.6.*.img

hwbrowser -> es como lshw pero grafico
/proc/sys/ -> puedes tunear el kernel con esos ficheros ó usar
/etc/sysctl.conf (sy lo cambias despues ejecuta sysctl -p)
sysctl -w param=x -> para configurar un parametro
sysctl -a -> te muestra los paremetros de configuracion

UDEV
=======================================================================================
es un demonio que controla los devices contectados al sistema y crea el enlace a el en /dev. SI se desconecta lo quita.

hal-device -> para ver todos los devices conectados. tambien puedes usar:
lspci
lsusb
o usar /proc

SYSTEMD
=======================================================================================
Sustituye a init. Runlevels:
Organiza los runlevels en Targets. Dentro de cada target estan los Units(programas que corren en ese nivel o target) Utiliza Cgroups (Control Groups) para controlar los recursos asignados a las Units.

target                    init runlevel
halt, poweroff, runlevel0, shutdown        0
rescue, runlevel1                1, s, single
multi-user, runleve2l3|4            3 (multi-user)
graphical, runlevel5            5
reboot, runlevel6                6
delfault                    3 or 5
emergency                N/A    Emergency shell. Root fs mounted in read-only

Administrative tasks with systemd
==================================
List services failed on start:
systemctl --failed
systemctl --failed --type=service

Path where are files that define services.
/usr/lib/systemd/system/

Custom service files.
/etc/systemd/system/

List sockets
systemctl list-units --type=socket --all

Service dependencies tree
systemctl list-dependencies crond.service

Enable / Disable service (chkconfig)
systemctl disable  crond.service

Clear systemctl 
systemctl reset-failed

Show all possible targets:
systemctl list-units --type=target --all

Show the current default target level (runlevel)
systemctl get-default

Change the default level:
systemctl set-default multi-user.target

Switch from current runlevel to runlevel 3
systemctl isolate multi-user.target

journalctl -> tool to see logs (journald is a daemon that process the logs)

NETWORK
=======================================================================================
nm -> network manager

nmcli -> new command to create and modify interface config.tab tab show options.
nmcli dev status -> status of interfaces
nmcli con show -> netstat -puntal
ip addr show eth0 -> show config of interfaces (ifconfig)

Create config in interface static-eth0 (/etc/sysconfig/network-scripts/ifcfg-static-eth0) with static files.
nmcli con add con-name static-eth0 type ethernet ifname static-eth0  ip4 10.0.2.5/24 gw4 10.0.2.1
nmcli con modify static-eth0 ipv4.method manual (method: manual|auto|dhcp)
nmcli con down static-eth0 ; nmcli con up static-eth0

nmcli con modify static-eth0 ipv4.dns 10.0.2.4
nmcli con modify static-eth0 +ipv4.dns 8.8.8.8 -> add another dns entry.
nmcli con reload -> read the config
nmcli con up static-eth0 -> para aplicar la configuracion
nmcli dev dis eth0 -> deactivate interface

ip route -> show routes
ip -6 route -> show routes ipv6
ping6 hostname

hostnamectl set-hostname demo.example.com -> change permanently the hostname.

NETWORK TEAMING
========================================
You pass the team parameters into a json. {“runner”: {“name”:”loadbalancer”}} 
It can be: loadbalancer, roundrobin,activebackup

nmcli con add type team con-name team0 ifname team0 autoconnect yes config ‘{“runner”: {“name”:”loadbalancer”}}’ 
nmcli connection modify team0 ipv4.addresses “10.1.2.3/24 10.1.2.1” ipv4.method manual

And now you add the interfaces to the team:
nmcli connection add type team-slave ifname eno1 con-name team0-eno1 master team0

teamdctl team0 state -> check team status.

BRIDGES 
========================================
Works in layer2. Allow you to pass traffic between interfaces and keep mac address table. (like a switch)

Create the bridge and assign ip.
nmcli connection add type bridge con-name br0 ifname br0 
nmcli connection modify br0 ipv4.addresses “10.1.2.3/24” ipv4.method manual
 
Attach interfaces to the bridge:
nmcli  connection add type bridge-slave con-name br0-eno1 ifname eno1 master br0
nmcli  connection add type bridge-slave con-name br0-eno2 ifname eno2 master br0

brctl show br0 -> show status of bridge.

PASSWORD AGING
=======================================================================================
User1 must change passwd between 7 days and 28 max with a warning of 5 days and account expires in December 31 201.
chage -m 7 -M 28 -W 5 -E 2015-12-31 user1
chage -l user1 -> verify passwd aging

SYSTEM LOGGING
=======================================================================================
/etc/sysconfig/syslog
journalctl

CRON **
=======================================================================================
La salida por defecto de los scrips de cron van al correo (si no lo defines va a root)

*/15         -> cada 15 intervalos (si empieza en 0 es 0, 15, 30, 45... si empieza en 1 es 1,16,31,46)
9-13,16-18     -> de 9 a 13 cada hora y de 16 a 18 cada hora
jun-sep/3,dec    -> cada 3 meses empezando en jun y diciembre. enero, abril,  julio, diciembre

Editar el crontab de un usuario concreto:
crontab -u username -e
o logarte como ese usuario y ejecutar crontab

CRON ATD CONTROL ACCESS
=======================================================================================
/etc/at.allow
/etc/at.deny
/etc/cron.allow
/etc/cron.deny

*.allow exist but not *.deny -> only users in allow can access. The rest deny.
*.allow exist but empty -> no users allow to access.
*.deny exist but not allow -> all users except listed in deny are allowed.
*.deny exist empty but not *.allow -> all users permitted.

FILESYSTEM MANAGEMENT
=======================================================================================

$lsblk -> te da infor de las particiones:
NAME                                          MAJ:MIN RM   SIZE RO TYPE  MOUNTPOINT
sda                                             8:0    0 238,5G  0 disk  
├─sda1                                          8:1    0   500M  0 part  /boot
└─sda2                                          8:2    0   238G  0 part  
  └─luks-44397540-4e4f-4547-90df-bdecc69c80b3 253:0    0   238G  0 crypt 
    ├─fedora_alfonso--latitude--e6230-swap    253:1    0   7,7G  0 lvm   [SWAP]
    ├─fedora_alfonso--latitude--e6230-root    253:2    0    50G  0 lvm   /
    └─fedora_alfonso--latitude--e6230-home    253:3    0 180,3G  0 lvm   /home


parted -> es el nuevo fdisk. maneja particiones GPT
parted /dev/vda
print -> see partition table
mklabel -> etiquetar el disco

Crear particion numer 1 tipo primaria de 1GB
mkpart primary 1 1g

partprobe when you are done. 

Ex.:
parted /dev/vda mklabel msdos
parted /dev/vda print | grep msdos
parted /dev/vda mkpart primary ext3 1 201m
mke2fs -t ext3 /dev/vda1
 
parted /dev/vda print -> para ver la tabla de particiones desde fuera de parted.

Crear la segunda particion primaria que va del mega 202 al 703 (consecutiva de la primera particion que llega hasta 200)
parted /dev/vda mkpart 202m 703
 
gdisk -> es lo mismo que fdisk pero soporta GPT. Usalo en vez de parted.

mkfs.* para formatear la particion que creemos /dev/sda* **
tune2fs  ** -> para modificar los parametros de un fs creado. (como numero de chequeos, etc)
Para aplicar los cambios (kernel relea la tabla de particiones) sin tener que rebotar usa:
partprobe

lsblk -> lista info de todas las particiones y fs
blkid /dev/vda1 -> muestra UUID del disco y tipo de formato.

Para determinar las carac de un volumen creado:
tune2fs -l /dev/partname

File System LABELS
e2label special_dev_file fslabel

 NFS Client and CIFS (samba)
=======================================================================================
yum install nfs-utils

mount options LABEL=fslabel mount_point

Umounting FS
No se puede desmontar una particion si alguien la esta usando. Como ver quien y matar su proceso:
fuser -v /mount_point/
mount -o remount,rw -> remonta la particion y aplica los cambios

yum install samba-client cifs-utils
smbclient //10.0.2.4/dir -U user1

AutoFS
=======================================================================================
yum install autofs
systemctl enable autofs
/etc/sysconfig/autofs -> default config

/etc/auto.master
para un directorio dice que otro fichero usar
/misc /etc/auto.misc
/etc/auto.misc -> tiene las opciones de montaje de nfs

/guests /etc/auto.guests
/etc/auto.guest -> tiene las opciones de montaje de nfs
+--------------------------------------------------------------------------+
*    -rw,soft,¿intr?    server:/home/guests/&
+--------------------------------------------------------------------------+

Para automontar el home dir de los usuarios:
/etc/auto.master
/home    /etc/auto.home

/etc/auto.home (usa wildcard &.) 
*    -nfs4,rw     10.0.2.4:/home/&

systemctl start autofs

SWAP FS
=======================================================================================
mkswap [paticion|file]
swapon [paticion|file]

Make them permanent adding it to /etc/fstab

LVM
========================================
Juntas varios discos o particiones (Phisical Volumes) en unico disco logico (Volume Group) y sobre este creas particiones logicas (Logical Volumes)
Tener encuenta los "extents" -> son la unidad minima indivisble que no se puede modificar una vez creado el PV. Te limita el tamaño soportado:
VG puede tener un maximo de 2 a la 16 del tamaño de extent
extend    Max Size VGroup
4MB        256GB
8
16
32
64        8193GB

pvcreate /dev/sda3        -> crea el physical volume (esto lo haces con cada particion o disco real que quieras unir a un lv despues)
vgcreate -s 16M (tamaño extends) vg0 /dev/sda3 /dev/sda*    -> assigna el pv a un grupo.
lvcreate -L 256M (tamaño particion logica) -n data vg0

redimensionar en caliente solo se puede hacer con ext2 y ext3

Extender/Reducir del VG:
vgextend VolGroupName /dev/hdaX (iniciada con pvcreate)
vgreduce VolGroupName /dev/hdaX

Extender/Reducir del LV:
lvextend -L +xxxxM /dev/VolGroupName/LogVolName --resizefs (el +xxxxM son megas que añades al espacio existente)
lvreduce -L -xxxxM  /dev/VolGroupName/LogVolName --resizefs (el -xxxxM son megas que quitas al espacio existente)

Con --resizefs extiende/reduce el sistema de ficheros al tamaöo nuevo del volumen.

Extender/Reducir del FS del LV:
despues tienes que redimensionar el fs de esa particion logica
resize2fs /dev/VolGroupName/LogVolName xxxxM (nuevo tamaño total)
resize2fs -p /dev/VolGroupName/LogVolName xxxxM (nuevo tamaño total) <- reducir

Si es xfs usa: xfs_growfs /db/disk1

particones reconmedadas:
/boot p ext3 256MB
swap p
/        p LVM *GB
     e RAID 
         e RAID

USER ADMINISTRATION **
=======================================================================================
system-config-users -> gestor grafico para gestionar usuarios y grupos. Recomendado usar.(te permite gestionar el password aging)

SUID SGID
=======================================================================================
El usuario que accede o ejecuta el fichero lo hace heredando los permisos del dueño del fichero|directorio (suid) o del grupo (sgid)
chmod u+s filename
chmod g+s filename

cuando creas un fichero en un dir hereda tu mascara, no la del dir.

crear un directorio compartido por usuarios:  **
el guid lo puedes usar para crear un directorio compartido por un grupo de usuarios.
 ls -l | grep test
drwxr-xr-x  2 alfonso alfonso      4096 2008-11-12 00:24 test
 chmod g+s test
 ls -l | grep test
drwxr-sr-x  2 alfonso alfonso      4096 2008-11-12 00:24 test

Cualquier fichero que se cree en ese dir pertenecera al grupo del directorio. 
Si varios usuarios pertenecen a un grupo estos pueden crear ficheros en un /dir (que pertence al grupo proup) pero pertenceran a user:user. Luego usuarios del mismo grupo pueden entrar en ese dir cuyo grupo es group pero lo que creen ahi solo lo pueden ver ellos indiv. Para que todos puedan ver los ficheros de los demas pones el sguid y entonces lo ficheros que crean pertencen al mismo grupo del dir. (al que esos usuarios tambien pertenecen)

SHARED DIRECTORY WITH SETGID
=================================
Create a shared directory between users. Use setgid to make all files in the folder inherit the
group. Add the users to that group. So they can write and read in that directory.

create group:
groupadd -g 9999 sdatagrp

Add users to this group:
usermod -G sdatagrp user100
usermod -G sdatagrp user200

Create dir:
mkdir /sdata

Change group of folder:
chmod root:sdatagrp /sdata

Setgid to folder:
chmod g+s /sdatagr

STICKY BIT
=======================================================================================
Lo usuarios que tienen permiso de escritura en un dir pueden borrar todo lo que hay dentro aunque ellos no sean los dueños.
Si se pone sticky bit en un dir solo el dueño del fichero puede borrar su fichero, aunque el grupo tenga permisos de escritura.

chmod o+t test
drwxrwsr-t  2 alfonso alfonso      4096 2008-11-12 00:35 test

El dueño del directorio si puede borrar cualquier fichero... pero los miembros de ese grupo no salvo el dueño.

ACL  **
=======================================================================================
Las acls son complementarias a los permisos del sistema. 
Si una acl no dice nada sobre un usuario sobre un fichero lo que dicta los permisos son los del sistema normal (ls -l)

El sistema de ficheros tiene que soportar las acls
tune2fs -l /dev/sda1 -> para ver lo que soporta el fs de esa particion
tune2fs -l /dev/sda* -> para ver las opciones con que esta montado

Se aplica sobre las particiones y es una opcion del montaje '-o= acl' (permanente en /etc/fstab)
mount -o remount,acl /home

le permite al dueño de un fichero dar permisos a cualquier usuario/s sobre un fichero/directorio.

getfacl file|dir                 ->ver acl
setfacl -m+ u:user:rwx file|dir     -> poner a ese usuario permisos de todo sobre ese file o dir
setfacl -m g:group:rwx file|dir     -> poner a ese grupo permisos de todo sobre ese file o dir
setfacl -m d:u:user:rw dir         -> poner a ese usuario permisos por defecto en ese dir. Todo lo que se cree dentro del dir hereda esa acl
setfacl -x u:user file|dir         -> elimina los permisos de ese usuario sobre ese file o dir
setfacl -m u:user:--- file|dir          -> le quita cualquier permiso sobre ese fichero o dir
setfacl -b file            -> elimina todas las acls en el fichero 
setfacl -k dir            -> elimina todas las acls en el dir 
lsattr -> lista atributos especiales de ficheros
chattr -> pone atributos especiales a ficheros

See file or dir attributes.
lsattr file

Attribute
a -> file can only be appended.
A -> Do not update access time.
c -> Compressed
D -> Changes in the dir are written synchronously to the disk.
e -> Fiel uses extents for mapping the blocks on disk.
i -> File can not be changed, renamed or deleted.
s -> changes in file are written sync to disk.

chattr +a file1 -> add append to file
chattr -a file1 -> remove append to file

SHELL: REDIRECT OUTPUT COMMAND MESSAGES TO FILE
=======================================================================================
command 2> /dev/null -> redirect the error messages to /dev/null
command &> file.out  -> redirect standard output and error to a file 

set -o vi -> set editor to vi.

NETWORK
=======================================================================================
Si usas el system-config-network te creara varios ficheros de configuracion para cada interfaz y es un follon cambiarlo. mejor no usarlo y hacerlo a mano

/etc/sysconfig/network-scripts/ <- aqui esta toda la configuracion de red (un fichero para cada interfaz)
ifcfg-eth0
ifcfg-lo

Estos ficheros tienen los parametros  **
DEVICE=eth*
IPADDR=
NETMASK=
GATEWAY=
ONBOOT=yes
Type=Ethernet
-- optativos pero interesantes --
BOOTPROTO=dhcp -> ponerlo para dhcp
HWADDR=   -> usarla cuando tengas mas de un interfaz
MACADDR= -> incompatible con hwaddr. se usa para una mac falsa.
ETHTOOL_OPTS="autoneg off speed 100 duplex full" -> comando de ethtool 
IPV6INIT=no
DNS1=
DNS2=

Los alias son iguales solo que con nombre ifcfg-eth0:0

Las copias de seguridad de los interfaces quitalas de este dir porque el /etc/init.d/network lee y ejecuta todo lo que encuentre aqui.

/etc/sysconfig/network -> tiene parametros generales, networking=yes y el hostname, nisdomain y gateway (gateway mejor en la interfaz)

Cambiar el nombre temporalmente:
hostname newname

Cambiar el nombre de modo permanente:
hostnamectl set-hostname newname

ip replace ifconfig and netstat
ip addr: ifconfig

ip route 

Las rutas estaticas se añaden asi:
create a file called route-<int>X in the /etc/sysconfig/network-scripts/ directory

where <int> is the interface number and X is the interface number. 
As you would expect, these are specified in seperate file for each of the available interface.

    Example:

    /etc/sysconfig/network-scripts/route-eth0
    /etc/sysconfig/network-scripts/route-eth1

Every entry or a route has three entities as follows:

    GATEWAY<N>=xxx.xxx.xxx.xxx
    NETMASK<N>=yyy.yyy.yyy.yyy
    ADDRESS<N>=zzz.zzz.zzz.zzz

As the names implies, they are the gateway IP, Netmask and the IP/Network Address

Note the <N> next to each of the three entities. This number defines the route entry number and should be the same on all the entities.

DHCP
=======================================================================================
Configurar el servidor.
El servidor dhcp anuncia por red a la broadcast que es servidor dhcp, luego los clientes no necesitan saber cual es, ya lo averiguan solos por protocolo.
Cunfigurar el servidor:
/usr/share/doc
dhclient -> renegociar la ip con el servidor.

comandos utiles
• nc            ->(netcat) para abrir puertos de tu maquina y que escuchen
• iptraf        -> muy util. un netstat en tiempo real del trafico ip.
• lsof -i tcp -> netstat
• getent
• showmount -e server1  -> ver que exporta el servidor server1 **
• netstat -putanl -> te muestra que servicios tienes escuchando **
• nmap -sP 192.168.0.* -> ver que maquinas hay en tu red **
• smbclient -L -> montar algo por samba
Desactivar ipv6:  **
en /etc/sysconfig/network añadimos (o modificamos) la siguiente línea:
NETWORKING_IPV6=no

SSHD
=======================================================================================
yum install openssh-server
systemctl enable sshd
/etc/hosts.allow -> sshd:10.0.2.
firewall-cmd --permanent --add-service ssh
ssh-keygen
Para logarte en otra maquina por ssh sin tener que poner la passwd tienes que copiar la clave publica generada por ssh-keygen y copiarla en la maquina de destino en ~/.ssh/authoritied_keys

ssh-copy-id -i user@10.0.2.5 -> va a generar el pair sshkeys, se va a logar en la maquina y copiar el sshkey.pub en la maquina de destino. Asi no tienes que copiarlo tu manualmente (La pera!) 

AUTHENTICATION CONFIGURATION LDAP
=======================================================================================
system-config-authentication or authconfig-gtk-> esta gui te permite configurar la autentificacion con diferentes sistemas y modifica el sistema pam para que tire de el.

TCP_WRAPPERS (ssh, ftp, telnet)
=====================================
yum install tcp_wrappers

Se configura con dos ficheros
/etc/hosts.allow
/etc/hosts.deny

Primero mira el allow y luego el deny. SI se cumple alguna regla la aplica y sale. SI no esta en ninguno de los dos lo permite y ya esta.
syntax de los ficheros:
ALL:ALL -> in allow permite todo, in deny bloquea todo.
<service>:<user>@<source> ?
<service> -> el service es el nombre del ejecutable.
sshd:192.168.0.1
vsftpd,sshd:user1@10.0.2.0/24
in.telnetd@192.168.0.4    192.168.0. -> especifico en que ip local veo esa conexion a ese servicio y desde
                                que rango viene la conexion
ssd:ALL EXCEPT .cracker.org EXCEPT trusted.creaker.org -> el punto delante del dominio.

Lo logico es negar todo y poner lo que quieras aceptar en hosts.allow
hosts.deny
ALL : ALL

FIREWALLD
=======================================================================================
Add a permanent rule to for allow FTP traffic. It writes rules  iptables:
firewall-config -> interfaz grafica
*TabTab*

firewall-cmd --permanent --add-service ftp
firewall-cmd --reload
--remove-service
firewall-cmd --add-port 1000-1010/udp
firewall-cmd --list-ports
firewall-cmd state
systemctl status firewalld
firewall-cmd --list-all 

firewall-cmd --add-service ftp --timeout 45 -> apply the rule for 45 sec

At the moment a new rule is in another zone that zone get activate. 

rich rules: man firewalld.richlanguage (examples)

Masquerade: NAT without ports. El traffic from the private network to internet it is translate to the public ip. Zone external (zone with the interface with public ip)
firewall-cmd --permanent --zone=external --add-masquerade

Port Forwarding: NAT with ports.
firewall-cmd --permanent --zone=external --add-forward-port=port=443:proto=tcp:toport=5443:toaddr=10.0.2.10

firewall-config -> herramienta grafica para adminstrar firewalld

SELINUX
=======================================================================================
Subject -> the user or process which tries to access and do something. system_u, unconfined_u
Object -> The file, socket, device, etc that is accessed. system_r, object_r, unconfined_r
Access -> is the action performed by subject on object.
Policy -> The ruleset applied.
Context -> It is a tag assigned to every object and subject which contains user, role, type and other tags where it stores sensitive info.
Labeling -> map between files and their files context.
SELinux User -> it is a selinux user. These users belong to Roles (where restrictions are defined). Linux users are identified with selinux users (so they inherit the selinux roles)
Role -> defines which subject can access to whcih domains or types. Selinux users are authorized by roles and roles are authorized by domains and types. Each subject has a role. user_r, sysadm_r, etc
Type and Domain -> Group of objects. Type for files and Domains for processes. user_home_dir_t, usr_t (/usr). Domain examples: init_t (process init), firewalld_t, unconfined_t for process not defined in selinux.
Type Enforcement -> Limit the subjects access to domains and types. References the contexts (tags) of subjects and objects.
Level -> It is a pair of sensitivity:category values that defines the level of security in the context. Ex.: s0:c1023 (security level 0 in all categories) 

semanage packages ->  policycoreutils setools 

getenforce -> show if is running and the level. (setenforce Permissive to disable it)

id -Z -> give selinux config for your user.
seinfo -u -> info of selinux users
semanage login -l -> te muestra los usuarios de linux y su mapeo a usuarios de selinux y su level.
semanage port -l -> show policy for ports.
ps -eZ -> show selinux values for a process.
ll -Z -> for files

BOOLEANS
Booleans are switches uses by selinux to know when to permit an action.
semanage boolean -l -> ver los boolean. (or getsebool -a)
Poner un boolean temporalmente:
setsebool abrt_anon_write on

Poner permanentemente:
setsebool -P abrt_anon_write on

Quitar
setsebool abrt_anon_write off

Para confirmar:
getsebool -a | grep abrt_anon_write 

sealert -> graphical troubleshooting.

/etc/selinux/config -> donde puedes deshabilitar selinux

sestatus -> muestra info de selinux

Asignar un usuario de linux a un usuario de selinux:
semanage login -a -s user_u user3

Cambiar el context de un fichero:
ll -Z /root/file1 -> ver su actual contexto.

Cambiar context del fichero a user_u y tipo public_content_t
chcon -vu user_u -t public_content_t /root/file1

ll -Z /root/file1 -> verificar.

Hacer el cambio permanente:
semanage fcontext -a -s user_u -t public_content_t /root/file1

Restaurar el context original del directorio /root
restorecon -vF /root

semanage (TabTab)
semanage port -l -> list all ports and their context type

Alerts of selinux:
/var/log/audit/audit.log and /var/log/messages
sealert para obtener recomendaciones.

seinfo -t -> lista todos los tipos que hay en selinux . Lo mismo que semanage fcontext -l
/etc/selinux/config 

FTP
=======================================================================================
yum install vsftpd
systemctl enable  vsftpd
firewall-cmd --permanent --add-service ftp
/etc/hosts.allow -> vsftpd:10.0.2.

/etc/vsftpd/vsftpd.conf

FTP ANONIMO
El directorio de acceso anonimo es creado en la instalacion
/var/ftp/

anonymous_enable=YES -> permitir acceso de lectura a usuarios anonimos a /var/ftp (con los permisos por defecto vale->o:r)
local_enable=YES            -> permitir acceso de los usuarios locals por ftp a sus dirs (selinux te bloquea el chroot)
anon_upload_enable=YES    |
chown_uploads=YES             | Para habilitar ftp anonimo pasivo de subida. 
chown_username=daemon  | Crear el dir /var/ftp/incoming  (poner permisos root:ftp 730)
anon_umask=077                 | Con esto cuando suba un fichero sera de daemon:ftp 600. El no podra leer lo que sube
ftpd_banner or banner_file    | Añadir en /etc/hosts.allow : vsftpd: 192.168.0.
chcon -t public_content_rw_t incoming -> para selinux te permita escribir en el dir. (system-config-selinux)

FTP USUARIOS
los usuarios del sistema pueden acceder via ftp con su nombre y contraseña a sus directorios (que sean dueños)
Se puede negar el acceso a una cuenta poniendolo en el fichero:
/etc/vsftpd/ftpusers

Se puede controlar el acceso tambien añadiendo las cuentas al fichero
/etc/vsftpd/user_list (solo si userlist_enable=YES). 
Si esta puesto userlist_deny=YES usara la lista para negar el acceso. Si es YES para dar acceso. 

NTP SERVER (udp 123)
=======================================================================================
Sync with local watch and service time as server.
yum install ntpdate ntp
/etc/ntp.conf
    uncomment restrict and add the ip. -> optional
                Comment all servers and add:
                server 127.127.1.0
systemctl enable ntpd
systemctl start ntpd
firewall-cmd --permanent --add-service ntp
firewall-cmd --reload
ntpq -p -> ver el servicio ntp

NTP client
Todo lo mismo pero en configurarcion anades:
broadcast 10.2.0.255 

NFS
=======================================================================================
Port: 2049 TCP
Daemons: 
nfsd      -> Responds to client requests on port 2049. Manage file locking.
rpcbind -> Run in client and server.  Facilitate communication for RPC services. (tcp wrappers)
rpc.rquotad -> client and server.  manage quotas for users.
rpc.idmapd -> client and server. maps uids and gids based on /etc/idmap.conf 
 
yum install nfs-utils   rpcbind
systemctl enable rpcbind nfs-server

SELinux:
setsebool -P nfs_export_all_ro=1 nfs_export_all_rw=1
getsebool -a | grep nfs

Firewall:
firewall-cmd --permanent --add-service nfs 
firewall-cmd reload

mkdir /common /nfsrhcsa

/etc/exports (no space between host and options)
/common    10.0.2.5(rw,no_root_squash)
/nfsrhcsa    10.0.2.5(sync)
exportfs -avr

Verify in: /var/lib/nfs/etab or exportfs -v
rpcinfo -p                                            -> informacion de los servicios rpc que corres (con sus puertos)

Todo lo que se exporte los permisos de los dirs importan (se conservan los permisos y los dueños y grupos)

Opciones por defecto = ro,sync,root_squash -> root mapeado a nfsnobody
+--------------------------------------------------------------------------+
/var/ftp/pub    *.example.com(ro,sync) -> sin espacios entre dominio y opciones
/data        192.168.10.0/255.255.255.0(sync)
+--------------------------------------------------------------------------+

CLIENT
===============================
yum install nfs-utils
systemctl enable rpcbind
systemctl start rpcbind

mount -t nfs -o rw,async 192.168.254.4:/home/testnfs /home/testnfs

/etc/fstab
+--------------------------------------------------------------------------+
server1:/var/ftp/pub    /mnt/pub    nfs    defaults    0 0
+--------------------------------------------------------------------------+
Opiciones : soft, intr, rsize=8192 and wsize=8192

/etc/init.d/netfs     -> monta cualquier fs de red en el arranque.
showmount -e server -> ver lo que exporta un servidor

nfsstat -> show info in server and client of status.

SECURE NFS: KERBEROS
=========================================
server side:
yum install ?nfs-secure-server? sssd* openldap krb5* authconfig-gtk 
systemctl enable nfs-secure-server
systemctl start nfs-secure-server 
systemctl restart nfs-server

You need to configure auth with ldap for user and kerberos for auth.


Download the keytab (kerberos key)
move it in /etc/krb5.keytab

Enable NFS V4.2:
/etc/sysconfig/nfs
    RPCNFSDARGS=”-V 4.2”
systemctl start nfs-secure-server
systemctl start nfs-server

exportfs with security:
/dir    desktop0(rw,sec=krb5p) -> user must be loged in with kerberos and datas are encrypted in transfer.

client side:
yum install nfs-utils sssd* openldap krb5* authconfig-gtk 
systemctl start nfs-secure
systemctl enable nfs-secure

Need auth with ldap and kerberos: authconfig-gtk and sssd. (image)
get the kerberos key
move it in /etc/krb5.keytab

mount with option:
mount -o sec=krb5p,v4.2 server4:/securedexport /mnt/securedexport

/etc/fstab
server4:/securenfs      /mnt/secureshare        nfs     defaults,v4.2,sec=krb5p 0 0

SAMBA 
=======================================================================================
Port: 445 TCP
yum install samba samba-client 
systemctl enable smb 
systemctl enable nmb

policycoreutils-python -> semanage

mkdir /smbrhcsa

SELinux
setsebool -P samba_export_all_ro=1 samba_export_all_rw=1 samba_share_nfs=1
samba_share_nfs -> we are going to export by samba a folder exported by nfs also.
getsebool -a | grep samba

Add selinux file types for /common (shared by samba and nfs) and /smbrhcsa
(the selinux instructions are in the config file smb.conf or man samba)
semanage fcontext -at public_content_rw_t “/common(/.*)?”
semanage fcontext -at samba_share_t “/smbrhca(/.*)?”
restorecon /common /smbrhca
ll -Zd /common /smbrhcsa

Firewall
firewall-cmd --permanent --add-service samba
firewall-cmd --reload

Config 
cp smb.conf smb.conf.old
[global]
    workgroup    = EXAMPLE
    server string    = samba server sharing folders
    hosts allow    = 127. 10.0.2. .example.com
    interfaces    = lo eth0 10.0.2.
    passdb backend    = smbpasswd
    security        = user
    log file        = /var/log/samba/%m.log
    max log size    = 5000
[common]
    comment    = /common directory
    hosts deny    = 192.168.2.0/24
    browseable    = yes
    path        = /common
    public        = yes
    valid users    = user10
    write list        = user10
    writeable    = yes
[smbrhcsa]
    comment    = /smbrhcsa directory
    browseable    = yes
    path        = /smbrhcsa
    public        = yes
    valid users    = user1
    write list        = user1
    writeable    = yes

testparm -> check syntax

Create linux user10 with passwd
useradd user10
passwd user10
Add this user to samba user database (/var/lib/samba/private/smbpasswd)
smbpasswd -a user10 (add passwd, the same than linux)

systemctl start smb

Check shares available for user10
smbclient -L //localhost -U user10

CLIENT
===============================
yum install samba-client cifs-utils

Create user10 same uid and passwd that samba server.
smbclient -L //10.0.2.4/common -U user10

Login like user in common remote folder to test access.
smbclient  //10.0.2.4/common -U user10

To mount in local dir add it in fstab:
mkdir /smbrhcemnt

vi /etc/samba/smbrhcecred
username=test10
password=test

chmod 400 /etc/samba/smbrhcecred

In fstab
//10.0.2.4/common /smbrhcemnt cifs rw,credentials=/etc/samba/smbrhcecred 0 0

If it is a shared folder (segid) you have to mount it with option multiuser,sec=ntlmssp -> man mount.cifs

Todo lo que se exporte los permisos de los dirs importan (se conservan los permisos y los dueños y grupos)

SMB SHARED FILES
Server
Export same configuration in server. Except you export a shared folder with user common group and GSUID.
You configure export of the dir to allow only write to that group.
write list = @groupname -> only users of that group can write.
public = yes -> if you want to be readable for others that are not from group.

add users to smbpassword -a

Client
Client. Users must exist in the client.
//serverX/export   /mnt   cifs   -o credentials=credentials.txt,sec=ntlmssp,multiuser

each user can access to the /mnt mounted with their credentials with this command:
su -
cifscreds add serverX


CONFIGURACION

Para forzar a que todo lo que se ponga en el dir remote pertenezca a un grupo usa setgid en el servidor de destino y anade a samba dir config. En el servidor cliente los usuarios deben ser iguales al servidor smb y pertencer al mismo grupo.
force group = +groupname
valid users = @groupname
write list = @groupname

/etc/samba/smb.conf
 [global]  : global settings
 [homes]   : para dar acceso a los usuarios a su home dir
 [printers]: impresoras y servicios 

Configurar un usuario
Añades un usuario de samba en el que mapeas un nombre y contraseña de windows a un usuario de tu sistema (/etc/samba/smbusers) o bien creas en samba un usuario que existe en el sistema.
smbpasswd -a joe -> joe tiene que existir en /etc/password
smbpasswd joe    -> para cambiar la passwd
tdbdump                  -> para ver la bbdd de usuarios de smb

Crear usuarios de samba en el servidor samba
• Creas un grupo en el servidor (legal, guid 30000)
• Añades a ese grupo usuarios que no son del sistema luego les pones 'nologin' (test, lame) y sin password (fuerzas a que autentifiquen con samba)
• Añadir los usuarios a samba: smbpasswd

Configurar File&Directory Sharing
[joe-home]
    comment = Joe's home directory
    path = /home/joe
    public = no       -> puede ser leido por 'guest'
    writeable = yes   -> todo el mundo puede leer y escribir
    printables = no   -> yes si es una impresora
Otras opciones
   write list = @devel -> pones  "writeable = no" y con esto todo el mundo puede leer pero solo el grupo devel puede escribir
   group = todos los que se conecten tendran ese grupo como primario

Un grupo de usuarios de windows pertenecen al depto 'legal' y quieren guardar sus ficheros en una carpeta compartida.
• Creas el dir /home/depts/legal. 
∘ mkdir /home/depts/legal
• Da permisos en el dir para que los usuarios del grupo legal puedan leer escribir. Usa SGID para que todo lo que se cree en ese dir pertenzca el grupo legal y usa sticky para que solo pueda borrar ficheros el dueño de ese fichero.  
∘ chgrp legal /home/depts/legal
∘ chmod g+rws /home/depts/legal
∘ chmod o+t /home/depts/legal
•  Verifica que los usuarios pertenecen al grupo legal del sistema.
• Añade configuración del fs legal para compartir al servidor samba (acceso escritura al grupo legal y que todo tenga mascara 660):
    [legal]
        comment = legal files
        path = /home/depts/legal
        write list = @legal
        create mask = 0660
• Configurar SELinux para que te permita que se monten los shares de /home por samba (man samba_selinux):
∘ setsebool -P samba_enable_home_dirs on

ISCSI
=======================================================================================
 yum install targetctl
systemctl start target
systemctl enable target

firewall-cmd --permanent --add-port=3260/tcp

How to export a bloc device:
targetcli
/> ls
1 define backstorage/block create block1 /dev/db1
targetcli /backstorages/block create block1 /dev/db1

2 define scsi object: iqn:YYYY-MM.com.example:server4
targetcli /iscsi create iqn.2014-06.com.example:server4

3. into the iscsi object (diskname/tpg1) add acls to define the name has to be added for client to mount the disk.
targetcli iscsi/iqn.2014-06.com.example:server4/tpg1/acls create iqn.2014-06.com.example:desktop4
 
4. Into the iscsi object create the LUN that links with the disk in backstorage/block
targetcli iscsi/iqn.2014-06.com.example:server4/tpg1/luns create /backstorage/block/server4:disk1

5. Into the same iscsi object define the portal (ip where disk is presented)
targetcli iscsi/iqn.2014-06.com.example:server4/tpg1/portals create 10.0.2.14

targetcli saveconfig

CLIENT CONFIG
yum install iscsi-initiator-utils

/etc/iscsi/initiatorname.iscsi <- add the entry of acl from the server. You get the value with command:
iscsiadm --mode discoverydb --type sendtargets --portal 172.25.4.11 --discover

man iscsiadm -> check the examples at the botton for discover and login.

iscsiadm --mode discoverydb --type sendtargets --portal 172.25.4.11 --discover
iscsiadm --mode node --targetname iqn.2014-06.com.example:server4 --portal 172.25.4.11:3260 --login

mkfs.xfs /dev/sda
mount /dev/sda /mnt/iscsi
tail -n1 /etc/mtab  >> /etc/fstab
add _netdev in mount options in /etc/fstab 

BIND
=======================================================================================
CACHING SERVER
yum install bind bind-utils
Change file named.conf:
options {
    listen-on        port 53 {any;};
    allow-query        { any; };
    recursion        yes;
    dnssec-enable        no;
    dnssec-validation    no;
}

named-checkconf
systemctl start named
systemctl enable named
firewall-cmd --permanent --add-service dns
firewall-cmd --reload

Client tools: bind-utils
/etc/resolv.conf
host -v -t A example.com

UNBOUND CACHE SERVER
=============================
yum install unbound bind-utils
systemctl enable unbound
firewall-cmd --permanent --add-service dns
firewall-cmd --reload

vi /etc/unbound/unbound.conf
    interface: 0.0.0.0 -> listen to all.
    access-control: 10.0.2.0/24 allow -> allow recursive queries from this network.
    forward-zone: -> it will query all to this ip and cache it.
        name: “.”
        forward-addr: 10.0.2.254
    domain-insecure: example.com -> do not do DNSSEC validation for that domain.
unbound-checkconf -> check config.

POSTFIX
=======================================================================================
yum install postfix
systemctl enable postfix 
systemctl start postfix

postconf -> list all configuration parameters enabled.
postfconf relayhost -> it will tell you that value from your config.
postconf -e “relayhost =10.0.2.15” -> add the config parameter to the end of file main.cf

Para probar el envio y recepcion (tambien telnet o mutt)
mail -sv 'subject test' arse@test.es

/etc/postfix/main.cf

SEND-ONLY EMAIL
=====================================
postconf -e "relayhost=[smtp4.example.com]" -> it will forward all mail to that server.
postconf -e "inet_interfaces=loopback-only" -> only accept mail in looback
postconf -e "mynetworks=127.0.0.0/8 [::1]/128" -> Only mails from these networks are sent.
postconf -e "myorigin=desktop4.example.com” -> all mail will be send with use that domain.

Prohibit the postfix to deliver mail to local accounts.
postconf -e "mydestination=" 
postconf -e "local_transport=error: local delivery disabled"

# mail -s "4server null client" student@desktop4.example.com
null client test
.
EOT
[root@server4 ~]# mutt -f imaps://imap4.example.com

man 5 postconf -> explicacion de cada parametro

VERIFICAR SERVICIO
telnet a la maquina
le envias un correo a un usuario de ese servidor y dominio:
echo "test" | mail -s test user@domain-server


MARIADB
=======================================================================================
yum groupinstall mariadb mariadb-client
systemctl enable mariadb

firewall-cmd --permanent --add-service=mysql
firewall-cmd --reload
mysql_secure_installation

/etc/my.cnf
add: skip-networking=1 if you want to listen in localhost only.

CREATE USER ‘user’@’host’ IDENTIFIED BY ‘passwd’;
GRANT SELECT,INSERT ON database.* TO ‘user’@’host’;

mysqldump -u root -p [database | --all-databases] > /backup/database.dump 

APACHE
=======================================================================================
yum install httpd elinks
systemctl enable httpd
systemctl start httpd
firewall-cmd --permanent --add-service http
firewall-cmd --reload

elinks is a terminal browser
elinks http://localhost
 
CONFIGURACION BASICA
/etc/httpd/conf/httpd.conf
/etc/httpd/conf.d

If you want to put your contents in a path not standard.
semanage -a -t httpd_sys_content_t ‘/new/path(/.*)?’
restorecon -vvRF <- execute it when you put new folders. in the dir.

Examples of configuration:
/usr/share/doc/httpd-
yum install httpd-manual -> puedes ver via navegador http://localhost/manual toda la documentacion.

DocumentRoot /var/www/html
ServerName ip:80 -> important to solve issues on start. 

Configurar un host virtual:

Primero poner: 
NameVirtualHost 192.168.254.10:80

Este parametro es para todos los virtualhost. 

Luego creas el dir para el sitio web:
mkdir /var/www/virtual/www.example.com/html

Poner un index.html ahi
If you put path out of /srv you have to run 
restorecon -vvRF /srv 
Add to vhost
<Directory /srv/yoursite/www>
   require all granted
</Directory>


Poner la configuracion para ese virtual host:
<VirtualHost *:80>
  ServerName  www.example.com
  DocumentRoot /var/www/virtual/www.example.com/html
  ErrorLog    logs/www.example.com-error.log 
  CustomLog   logs/www.example.com-access.log combined
</VirtualHost>

httpd -t

<VirtualHost 192.168.0.100:80>
  ServerName  virt1.com
  DocumentRoot /virt
  ServerAlias www.servidor.com
  <Directory ¨/virt//private> <- absolute path
     AllowOverride AuthConfig
     AuthName "Restricted Area"
     AuthType Basic
     AuthUserFile /etc/httpd/conf /.htpasswd-www
     require user <username>
</VirtualHost>

Es decir, cada VirtualHost pones la ip del NameVirtualHost, y dentro de cada virtualhost especificas el servername (el dominio de ese sitio)

Configurar acceso limitado con .htaccess:
cat var/www/virtual/www.example.com/html/.htaccess
AuthName "Restricted Area"
AuthType Basic
AuthUserFile /etc/httpd/conf /.htpasswd-www
require user <username>

cd /etc/httpd/conf
htpasswd -mc .htpasswd-www username
chgrp apache .htpasswd-www
chmod 640 .htpasswd-www

HTTP SSL
yum install mod_ssl crypto-utils -> tool to generate self signed cert
genkey server4.example.com
It will put the pair key/crt in /etc/pki/tls/*

SSL config example and params:
/etc/httpd/conf.d/ssl.conf

<VirtualName *:443>
  ServerName server4.example.com
  SSLEngine On
  SSLCertificateFile /.../*.crt
  SSLCertificateKey /../*.key

RUN WEBAPP
Install the correct mod_[php|wsgi]
If it is a shell scrip you can put the script in /var/ww/cgi-bin
ScriptAlias /cgi-bin/ “/var/www/cgi-bin/” 

php
install mod_php

python -> yum install mod_wsgi
Add to the vhost
WSGIScripAlias /myapp/ /srv/myall/www/myapp.py

CREAR UNA RUTA ESTATICA
=======================================================================================

where <int> is the interface number and X is the interface number. 
As you would expect, these are specified in seperate file for each of the available interface.

    Example:

    /etc/sysconfig/network-scripts/route-eth0
    /etc/sysconfig/network-scripts/route-eth1

Every entry or a route has three entities as follows:

    GATEWAY<N>=xxx.xxx.xxx.xxx
    NETMASK<N>=yyy.yyy.yyy.yyy
    ADDRESS<N>=zzz.zzz.zzz.zzz

TROUBLESSHOOTING
=======================================================================================

mount -o remount,rw / -> remontar el raiz en modo rw
sealert -b                      -> ver alarmas de selinux
system-config-selinux
Si / no es accesible habra que hacer un rescate del sistema con un cd de rescate.
ldd executable -> te lista los modulos que usa el ejecutable
dhclient -> renegocia la ip
nmap -sp 192.168.254.* -> escanea la red entera
pkg util-linux -> el paquete donde estan los comandos basicos como el mount
leer pagina 411, 422, 423

NOTAS
=======================================================================================

system-recue-cd     -> live cd para rescate de sistemas linux
openfiler o freenas     -> live cd para hacer un nas (dhscp, ficheros etc)
helix             -> live cd que te hace una auditoria de seguridad del sistema
redhat IPA        -> un AD para linux redhat
Fedora FreeIPA        -> un AD para linux fedora
bonding            -> varias tarjetas con la misma ip
Enviar un mail con mutt:
mutt -s "Test mail" -a /tmp/file.tar.gz vivek@nixcraft.co.in < /tmp/mailmessage.txt

RHCSA
=======================================================================================

RESET ROOT PASSWD
=============================
Add to the kernel line: 
init=/sysroot/bin/sh 
Crtl+x
The system mount the root file system in /sysroot
chroot /sysroot
mount -o remount,rw /
passwd -> change root passwd
touch /.autorelabel -> says to selinux to relabel the / dir when system reboots.
exit
reboot
Server will reboot a second time.

Recuperar grub.cfg corrupto
=============================
Boot your rescue media.
Scan for volume groups:
# lvm vgscan -v
Activate all volume groups:
# lvm vgchange -a y
List logical volumes:
# lvm lvs –all
With this information, and the volumes activated, you should be able to mount the volumes:
mkdir -p /mnt/rhel7/boot
mount /dev/volumegroup/logicalvolume /mnt/rhel7/
mount /dev/vda1 /mnt/rhel7/boot
cd /mnt/rhel7
mount --bind /dev dev
mount --bind /sys sys
mount --bind /proc proc
mount --bind /run run
chroot /mnt/rhel7

grub2-mkconfig -o /boot/grub2/grub.cfg
    
Recuperar grub binarios corruptos
=============================    
grub2-install /dev/sda1

Recuperar initrd image file corrupto.
=============================
$ dracut -f -v


If you are in a kernel version different to the initrd you are building (including if you are in Rescue Mode) you must specify the full kernel version, including architecture:
$ dracut -f /boot/initramfs-2.6.32-220.7.1.el6.x86_64.img 2.6.32-220.7.1.el6.x86_64

Arreglar /etc/fstab

