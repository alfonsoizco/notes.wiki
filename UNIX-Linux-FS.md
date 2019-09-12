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
