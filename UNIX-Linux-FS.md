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