## Procesos

Para ver los procesos que se están ejecutando y sus forks en arbol:

`ps axjf`

Para ver los procesos y lo que consumen en tiempo real 

`top`

* Una vez dentro hacer Mayus+f y te dice porque quieres ordenar los procesos.

#### PSTREE
Muestra los procesos en árbol por orden de arranque (siguiendo los runlevels) y en branches los procesos lanzados por procesos (dependientes)

pstree [pid or username]
* -l: long
* -p: muestra el PID de los procesos
* -u: muestra el dueño de los procesos.

ver los procesos del usuario alfonso

`pstree alfonso`

#### PS
Ver procesos de usuario alfonso con detalle:

`ps -U alfonso -lf`

Ver detalles de 1 proceso:

`ps -p 2991 -lw`

Ver todos los procesos con información extendida:

`ps -elf`

Listar los procesos con unas opciones (columnas) concretas:

`ps -eo pid,tt,user,fname,tmout,f,wchan`

Imprimir los IDs de los procesos del programa syslogd:

`ps -C syslogd -o pid=`

Ver todos los procesos y los threads:

`ps -eLf`

Ver los procesos y threads de la aplicación rhythmbox:

`ps -Lf -C rhythmbox`

#### FUSER
ver el PID de proceso que esta usando este fichero:

`fuser /tmp/.esd-1000/socket`

Matar el proceso que accede a un fichero:

`fuser -k /tmp/.esd-1000/socket`

Muestra todos los procesos que están accediendo a ese directorio:

`fuser -m /path/mount`

Matar todos los procesos que estan accediendo a la partición montada en /home:

`fuser -km /home`

#### LSOF

Listar ficheros abiertos. Por defecto lista todos los ficheros abiertos por todos los procesos activos. 

Lista solo los ficheros abiertos por un usuario:

`lsof -u username`

Ver unicamente sockets abiertos y los procesos que los han abierto:

`lsof -U`

Listar los sockets abiertos por procesos de alfonso:

`lsof -a -U -u alfonso`

Listar todos los ficheros de red IPv4 (sockets) usados por el proceso con el PID 1234:

`lsof -i 4 -a -p 1234`

#### PMAP
Detalles del proceso como librerias que esta usando, posición en memoria, variables de ejecucion, etc

`pmap -d <pid>`

### MATAR PROCESOS

`pkill <name proc>`

`killall <name proc>`

#### PGREP

Encontrar procesos por nombre de fichero

`pgrep  <name>`

Lista los pids:

`pgrep -l <name>` 

Información del proceso a través el fs:

`/proc/<pid>/`

## Memoria

**Como sacar el espacio real ocupado en RAM por cada proceso**

El espacio que realmente usa un proceso es la columna RES (en `top`).
Lo que ves en _MEM_ es la memoria compartida.

`pmap -d pid`

Te da un chorro y al final:

`mapped: 94936K    writeable/private: 66576K    shared: 748K`

* **mapped** es lo que ocupa con librerías compartidas
* **private:** es lo ocupado por ese proceso y las librerías que usa solo para el.

**Ver el estado de ficheros (quien lo esta abriendo, que proceso etc)**

`fstat -- file status`

**Estado de memoria RAM usado por los procesos**

El _inter-process communication status_ comando, ipcs, muestra la actual memoria compartida alocada asi como los PIDs de procesos que han accedido o alocado memoria.  

```
ipcs -m
---- Segmentos memoria compartida ----
key        shmid      propietario perms      bytes      nattch     estado      
0x00000000 196608     alfonso    600        393216     2          dest         
0x00000000 27754497   alfonso    600        393216     2          dest         
0x00000000 262146     alfonso    600        393216     2          dest         
0x00000000 294915     alfonso    600        393216     2          dest         
```

`ipcs -m –t` -> Muestra la ultima vez que ka memoria compartida fue accedida.
`ipcs -m –p` -> Muestra los permisos de acceso.

**Te lista los ficheros abiertos, los bloques de memoria ram usados**

`$ pmap -x [pid]`

```
$ pmap -x 2152
2152:   /bin/dbus-daemon --fork --print-pid 5 --print-address 9 --session
Address   Kbytes     RSS    Anon  Locked Mode   Mapping
00283000      28       -       -       - r-x--  librt-2.11.1.so
0028a000       4       -       -       - r----  librt-2.11.1.so
0028b000       4       -       -       - rw---  librt-2.11.1.so
002dd000     108       -       -       - r-x--  ld-2.11.1.so
002f8000       4       -       -       - r----  ld-2.11.1.so
002f9000       4       -       -       - rw---  ld-2.11.1.so
```

**FREE: Ver la memoria usada realmente**

```
$ free -m
            total    used   free    shared buffers cached
Mem:        90      85       4      0       3       34
-/+ buffers/cache:  46      43
Swap:       9        0       9
```

El valor de la columna 'used' (85) casi siempre coinciderá con el valor mostrado en 'total' (90) en fila Mem, puesto que Linux intenta utilizar toda la memoria disponible para cachear el sistema de ficheros'cached'(34).

El valor clave a mirar es la fila 'buffers/cache' valor 'used' (46). Este valor reporesenta cuanto espacio estan usando realmente tus aplicaciones. En terminos de redimiento dis valor deberia ser menor que el total de memoria  Mem: total (90). 

Si quieres ver rapidamente cuanta memoria hay disponible, mira al valor de 'free' en la fila buffers/cache (43). Esta es la memoria total (90) - la memoria en uso (46). (90 - 46 = 44, no 43, esto es por el redondeo)

Es decir, mirar lo del -/+ buffers/cache:
* **Buffer:** Is something where data is there in memory but yet to be flushed to disk. The data will be flushed to disk by bdflush daemon periodically or we can do it manually by running sync command.
* **Cache:** On the other hand is program/data which is loaded into memory but is retained in memory so that if is needed again, it will be quickly available. 

* Para limpiar la cache mirar **drop_caches**.

**DROP_CACHES**

Estas instrucciones provocaran que el kernel borre y limpie las caches del sistema, dentries e inodes de la memoria. Liberara mucha memoria aunque puede causar lentitud si muchas applicaciones estan accediendo esa cache. 

**Liberar pagecache:** `echo 1 > /proc/sys/vm/drop_caches`
**Liberar memoria de dentries e inodes:** `echo 2 > /proc/sys/vm/drop_caches`
**Liberar pagecache, dentries and inodes:** `echo 3 > /proc/sys/vm/drop_caches`

Antes de recurrir a estas instrucciones es recomendable que los usuarios ejecuten "sync" para estar seguros que todos sus objetos son escritos a disco y eliminados de memoria. 

http://bjdean.id.au/wiki/LinuxMemoryManagement

**Listar Procesos que están usando SWAP:**

`for i in `ps axo pid`; do if [ -r /proc/$i/smaps ]; then /bin/awk ' ~ /Swap\:/ {SUM += } END {if(SUM>0) print FILENAME,SUM,"kb"}' /proc/$i/smaps; fi; done`

## Logs
Para incrementar el nivel de log de cualquier aplicación corriendo:

`kill -USR1 \`cat /var/run/aplicacion.pid\``

Para bajar el nivel de log:

`kill -USR2 \`cat /var/run/aplicacion.pid\``

#### AJUSTAR Y/O AMPLIAR SWAP

Puedes crear una memoria swap en un fichero o en una partición.

`mkswap /dev/sdx o /path/fichero`

Después tienes que activar la memoria nueva.

`swapon /dev/sdx o /path/fichero`

Puedes crear varios swaps con `swapon -a`

Para usar un fichero como swap no tiene que tener espacios. Lo tienes que crear asi:

`dd if=/dev/zero of=swapfile bs=1024 count=65536`

`/proc/sys/vm/swappiness` (lo puedes poner en **sysctl.conf**)
El valor es entre **0 (no usar swap)** y **100 (usar mucho la swap)**

http://linux.die.net/man/8/mkswap
https://www.linux.com/news/software/applications/8208-all-about-linux-swap-space
