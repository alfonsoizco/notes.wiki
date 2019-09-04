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