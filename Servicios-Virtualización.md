### Añadir un disco virtual a una VM en caliente

Averigua el numero de bus del host:

`grep mpt /sys/class/scsi_host/host<>/proc_name`

Deberia devolver una linea como esta:

`/sys/class/scsi_host/host0/proc_name:mptspi`

donde host0 es valor importante.

Usa el siguiente comando para forzar un re escaneado del bus:


`echo "- - -" > /sys/class/scsi_host/host0/scan`

Los guiones representan, por orden, controller,channel,lun, por lo tanto "– - –" indica todos lo controles, todos los canales y todas las unidades logicas (luns / dispositivos de escritura y lectura) serán escaneados.

`fdisk -l`

`fdisk /dev/sdb`

Crea la partición 1 primaria tipo linux.

```
partprobe 
pvcreate /dev/sdb1
vgextend vg0 /dev/sdb1
lvextend -L +10G /dev/mapper/vg0-VarLog --resizefs
```

### Quitar un disco en caliente de una VM:

Si el disco es parte de LVM primero tienes que borrarlo de LVM.

`# umount  /dev/sdc1`

`umount: /dev/sdc1: not mounted`

`# blockdev --flushbufs /dev/sdc`

`# lsblk`

```
NAME                  MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sr0                    11:0    1 1024M  0 rom 
sda                     8:0    0   30G  0 disk
|-sda1                  8:1    0  512M  0 part /boot
`-sda2                  8:2    0 29.5G  0 part
  |-vg0-Root (dm-0)   253:0    0    5G  0 lvm  /
  |-vg0-Swap (dm-1)   253:1    0    2G  0 lvm  [SWAP]
  |-vg0-Local (dm-2)  253:2    0    2G  0 lvm  /local
  |-vg0-Var (dm-3)    253:3    0    2G  0 lvm  /var
  |-vg0-VarLog (dm-4) 253:4    0    2G  0 lvm  /var/log
  |-vg0-Home (dm-5)   253:5    0    1G  0 lvm  /home
  `-vg0-Opt (dm-6)    253:6    0   13G  0 lvm  /opt
sdc                     8:32   0  200G  0 disk
`-sdc1                  8:33   0  200G  0 part
```

`# echo 1 > /sys/block/sdc/device/delete`

`# lsblk`

```
NAME                  MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sr0                    11:0    1 1024M  0 rom 
sda                     8:0    0   30G  0 disk
|-sda1                  8:1    0  512M  0 part /boot
`-sda2                  8:2    0 29.5G  0 part
  |-vg0-Root (dm-0)   253:0    0    5G  0 lvm  /
  |-vg0-Swap (dm-1)   253:1    0    2G  0 lvm  [SWAP]
  |-vg0-Local (dm-2)  253:2    0    2G  0 lvm  /local
  |-vg0-Var (dm-3)    253:3    0    2G  0 lvm  /var
  |-vg0-VarLog (dm-4) 253:4    0    2G  0 lvm  /var/log
  |-vg0-Home (dm-5)   253:5    0    1G  0 lvm  /home
  `-vg0-Opt (dm-6)    253:6    0   13G  0 lvm  /opt
```

### Comprobar si una maquina es virtual (en este caso vmware) o física

`dmidecode | grep -i vmware`

### Memoria assignada a una VM y doble chequeo 

`$ grep -i memtotal /proc/meminfo`

`MemTotal: 125466240 kB`
 
Usar el comando dmidecode que muestra la actual cantidad de memoria asignada a la instancia. 

`$ sudo dmidecode --type memory`

```
# dmidecode 3.0
Scanning /dev/mem for entry point.
SMBIOS 2.4 present.

Handle 0x1000, DMI type 16, 15 bytes
Physical Memory Array
Location: Other
Use: System Memory
Error Correction Type: Multi-bit ECC
Maximum Capacity: 125000 MB
Error Information Handle: Not Provided
Number Of Devices: 8
```
