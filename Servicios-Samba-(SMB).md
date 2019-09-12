Script para automatizar conectarse a una red windows y montar el servidor remoto en mi maquina local:

```
<user>@<maquinalocal>:~$ cat mount_smb.sh
#!/bin/bash
# mount windows server for linux

CMD=/usr/bin/smbmount
HOSTNAME=<WINDOWS_FILE_SERVER>
IP=<ip>
WORKGROUP=<DOMINIO>
SHARES="<dir_montar>"
# pon tu usuario y grupo UNIX
MYUID=<user>
MYGID=<user>
# pon tu usuario windows
USERNAME=<windows_user>
# pon tu pw windows
PASSWORD=<windows passwd>
# pon tu mount point
MOUNTPOINT=/mnt/<windows_server>

for share in $SHARES;
    do
 mkdir -p $MOUNTPOINT/$share;
 $CMD "//$WORKGROUP;$USERNAME@$HOSTNAME/$share" "$MOUNTPOINT/$share" -o "username=$USERNAME,password=$PASSWORD,workgroup=$WORKGROUP,ip=$IP,uid=$MYUID,gid=$MYGID,rw";
done
```

**Montar un Dir oculto de windows con SMB:**

Monta el volumen de windows en local, copia y sincroniza los ficheros a local y desmonta el volumen.

```
$ cat bin/backup2electra
#!/bin/bash

sudo mount -t cifs //electra/backup$/<win.username> -o credentials=/home/<username>/cifs,uid=1000,gid=1000 /mnt
rsync -av --modify-window=2 /media/2A0827C208278BBF/Users/<win.username>/Documents/Work/. /mnt/Work/.
sudo umount /mnt
```

Atencion. Valores a modificar entre '<>'.