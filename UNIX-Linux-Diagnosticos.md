## Troubleshootingh de Applicación: STRACE

Te permite ver todos los detalles de ejecución de un proceso.

`strace -s1024 -ff -tt -o /tmp/phptrace -p 29431`

* -s es la longitud de cada linea.
* -t tiempo entre tareas.
* -T tiempo que tarda cada tarea.
* -p pid
* -f fork
* -o output file
* -e es para seguir unicamente lo que hace una de las tareas (system call) dentro del proceso. `strace -e trace=stat64 <command>`

`strace -o /tmp/varnish.start -f -t /etc/init.d/varnish start foo`

Puedes ver en una tabla un resumen de lo que hace y el status del proceso. Esto es útil comparando el mismo proceso en un servidor sano y otro enfermo.

`strace -c <command>`

Puedes averiguar que significa cada tarea (system call) con **apropos** o **man 2**:

* `apropos read `
* `man 2 read`
* `apropos write`
* `man 2 write`
* `apropos etc`
* `man 2 etc`

http://www.dedoimedo.com/computers/strace.html
`man strace`

Hacer un strace de todos los procesos de apache a la vez:

`strace -s1024 -ff -tt -o /tmp/httpdtrace $(pidof httpd |sed 's/\([0-9]*\)/\-p \1/g') `

En caso de que el proceso necesite la descripción completa:

`strace -s1024 -ff -tt -o /tmp/httpdtrace $(ps -elf | grep "pool vss-vsp" | grep -v grep | awk '{ print "-p " }' ORS=' ')`

Hacer un strace especificando las llamadas al sys que quieres ver:

`strace -s1024 -ff -tt -e open,poll,select,connect,recvfrom,sendto,read,write -o /tmp/phptrace -p 6959`


## IOPs. Acceso a disco

#### MONITORIZAR CARGA IOS SERVIDOR EN TIEMPO REAL: VMSTAT & HDPARM & IOSTAT & IPTOP

##### VMSTAT

Ver la carga de acceso a disco en tiempo real: vmstat

```
# vmstat
procs -----------memory---------- ---swap-- -----io---- --system-- -----cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 0  0  22100 684972 232268 2354016    0    0     0     4    2    2  1  1 97  0  0
```

Los campos mostrados en relación a los a **procesos** son:

* **r**: El número de procesos ejecutables esperando para acceder al CPU.
* **b**: El número de procesos en un estado dormido continuo.

Los campos relacionados a la **memoria** son:

* **swpd**: La cantidad de memoria utilizada.
* **free**: La cantidad de memoria libre.
* **buff**: La cantidad de memoria utilizada por las memorias intermedias.
* **cache**: La cantidad de memoria utilizada como caché de páginas.

Los campos relacionados a **swap** son:

* **si**: La cantidad de memoria intercambiada desde el disco.
* **so**: La cantidad de memoria intercambiada hacia el disco.

Los campos relacionados con **E/S** (IOPs) son:

* **bi**: Los bloques enviados a un dispositivo de bloques.
* **bo**: Los bloques recibidos desde un dispositivo de bloques.

Los campos relacionados al **sistema** son:

* **in**: El número de interrupciones por segundo.
* **cs**: El número de cambios de contexto por segundo.

Los campos relacionados al **CPU** son:

* **us**: El porcentaje de tiempo que el CPU ejecutó código de nivel del usuario.
* **sy**: El porcentaje de tiempo que el CPU ejecutó código de nivel del sistema.
* **id**: El porcentaje de tiempo que el CPU estaba desocupado.
* **wa**: Esperas de E/S (IOPs).

##### HDPARM

Otra opcion es testear el rendimiento de un disco:

`hdparm -tT /dev/hda`

##### IOSTATS

iostat te da estadísticas de acceso a disco (ios)

```
# iostat -xN
Linux 2.6.32-504.8.1.el6.x86_64 (hostname)    04/29/15        _x86_64_        (4 CPU)

avg-cpu:  %user   %nice %system %iowait  %steal   %idle
          21.99    0.00    2.57    0.03    0.00   75.41

Device:         rrqm/s   wrqm/s     r/s     w/s   rsec/s   wsec/s avgrq-sz avgqu-sz   await  svctm  %util
sda               0.01    45.62    0.12    2.54     5.45   385.32   146.77     0.01    2.63   0.97   0.26
vg0-Root          0.00     0.00    0.03    0.08     1.11     0.63    15.82     0.00   12.34   0.84   0.01
vg0-Swap          0.00     0.00    0.01    0.01     0.05     0.09     8.00     0.00   21.14   0.81   0.00
vg0-Local         0.00     0.00    0.01    0.00     0.41     0.00    32.91     0.00    2.41   1.71   0.00
vg0-Var           0.00     0.00    0.01   38.16     0.94   305.27     8.02     0.14    3.62   0.03   0.11
vg0-VarLog        0.00     0.00    0.02    9.15     1.53    73.20     8.15     0.08    9.25   0.13   0.12
vg0-Home          0.00     0.00    0.02    0.57     1.13     4.54     9.62     0.08  132.06   0.14   0.01
vg0-Opt           0.00     0.00    0.01    0.20     0.11     1.58     8.29     0.00    1.87   0.57   0.01
```

* **%util**: Cuanto tiempo el dispositivo de almacenamiento ha estado ocupando realizando tareas.
* **svctm:** Cuando el dispositivo esta ocupado escribiendo (operaciones IO), como de rápido responde. Cuanto menos carga tenga el sistema, mayor sera el valor de svctm. (Debido a que hay menos peticiones pendientes, el tiempo promedio, estadisticamente hablando, en responder se incrementa).
* **await:** Como de rápido las peticiones son procesadas. Es un valor promedio, cuanto tiempo le lleva al dispositivo servir una petición, una vez que la petición esta en la cola del dispositivo, hasta el final "OK". 
** Bajo = Bueno
** Alto = Malo 
* **avgqu-sz:** MUY MUy Muy importante valor! – Cuantas peticiones hay en la cola de peticiones.
**         **Bajo** = O el sistema no tiene carga, o tiene serialized I/O (compartimentado) y no puede utilizar el sistema de almacenamiento adecuadamente.  
**         **Alto** = Tus aplicaciones han escalado hasta el punto de cargar el sistema de I/Os. 
**          Si el tamaño de la cola iguala el numero de discos significa que todos los discos estan ocupados. 
**          Si el tamaño de la cola es mayor que el numero de discos significa que el rendimiento de tu sistema se esta viendo afectado en tiempos de respuesta del disco.  
* **avgrq-sz:** Media de tamaño de petición.
* **wsec/s & rsec/s:** Sectors read and written per second. Divide by 2048, and you’ll get megabytes per second.
* **r/s & w/s:** Read and write requests per second. 
* **rrqm/s & wrqm/s:** How many requests were merged by block layer. In ideal world, there should be no merges at I/O level, because applications would have done it ages ago. 
                 Ideals differ though, for others it is good to have kernel doing this job, so they don’t have to do it inside application. 
                 Quite often there will be way less merges, because applications which tend to write adjacent blocks, also tend to wait after every write 

##### IOTOP

Es un top de los procesos que estan accediendo a disco. Lo mas rapido:

```
Total DISK READ :       0.00 B/s | Total DISK WRITE :       2.64 M/s
Actual DISK READ:       0.00 B/s | Actual DISK WRITE:      50.82 M/s
  TID  PRIO  USER     DISK READ  DISK WRITE  SWAPIN     IO>    COMMAND
 3121 be/4 hit-http    0.00 B/s  942.24 K/s  0.00 %  0.78 % java -Dorg.apache.activemq.UseDedicatedTaskRun…
 2809 be/4 mongod      0.00 B/s   75.77 K/s  0.00 %  0.03 % mongod -f /etc/mongod.conf
 3120 be/4 hit-http    0.00 B/s   72.48 K/s  0.00 %  0.01 % java -Dorg.apache.activemq.UseDedicatedTaskRun…
 3003 be/4 apache      0.00 B/s    0.00 B/s  0.00 %  0.00 % java -Dnop -Djava.util.logging.manager=org.apa…
24940 be/4 mongod      0.00 B/s    3.29 K/s  0.00 %  0.00 % mongod -f /etc/mongod.conf
```

###### Ver todos los procesos que estan escribiendo en disco:

`lsof | grep -e "[[:digit:]]\+w"`

#### PIDSTAT

Te da estadisticas de un proceso en concreto.

`pidstat -p <pid>`

## Procesos

Para ver los procesos que se están ejecutando y sus forks en arbol:

`ps axjf`

Para ver los procesos y lo que consumen en tiempo real 

`top`

* Una vez dentro hacer Mayus+f y te dice porque quieres ordenar los procesos.

#### ATOP

Puedes ver datos historicos de top.

`atop -r /var/log/atop/atop_20160516.1`

* t - move on in time (1 min)
* T - move back in time (1 min) 
* M - Ordenar por memoria:
* ? - help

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

Listar los threads de un proceso. 

`ps -Leo pid,tid,class,rtprio,stat,comm,wchan,etime,time,pcpu,user -p <pid>`

* El **tid** es el id del thread. Lo puedes usar para hacer un strace de ese thread.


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

`ipcs -m –t` -> Muestra la ultima vez que la memoria compartida fue accedida.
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

**OBTENER LA MEMORIA REAL (RES) OCUPADA POR UNA APPLICACION**

En este caso httpd:

`for i in `pgrep httpd` ; do pmap -x $i | grep "^total kB" | awk '{ print  }'; done | awk '{s+=} END {print s}'`

* pmap -x para extraer la memoria. Extraes RES y haces un sumatorio con awk.

#### OOM KILLER

Cuando el kernel no puede alocar mas memoria inicia un proceso llamado oom killer que matara procesos para liberar memoria.

Puedes ajustar el kernel para que reinicie la maquina si esta sin memoria:
```
sysctl vm.panic_on_oom=1
sysctl kernel.panic=X (numero de segundos que tiene que esperar antes de rebotar)
echo "vm.panic_on_oom=1" >> /etc/sysctl.conf
echo "kernel.panic=X" >> /etc/sysctl.conf
```
Puedes deshabilitarlo (no recomendado) con estos parametros:
```
sysctl vm.overcommit_memory=2
echo "vm.overcommit_memory=2" >> /etc/sysctl.conf
```

http://linux-mm.org/OOM_Killer
http://www.oracle.com/technetwork/articles/servers-storage-dev/oom-killer-1911807.html

#### Como encontrar que porcesos estan usando SWAP

Usar este script:

```
#!/bin/bash
# Get current swap usage for all running processes
# Erik Ljungstrom 27/05/2011
SUM=0
OVERALL=0
for DIR in `find /proc/ -maxdepth 1 -type d | egrep "^/proc/[0-9]"` ; do
        PID=`echo $DIR | cut -d / -f 3`
        PROGNAME=`ps -p $PID -o comm --no-headers`
        for SWAP in `grep Swap $DIR/smaps 2>/dev/null| awk '{ print $2 }'`
        do
                let SUM=$SUM+$SWAP
        done
        echo "PID=$PID - Swap used: $SUM - ($PROGNAME )"
        let OVERALL=$OVERALL+$SUM
        SUM=0

done
echo "Overall swap used: $OVERALL"
```

Lista de objetos que consumen mas memoria:
`$ ./getswap.sh | sort -n -k 5`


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

## SISTEMA DE SEÑALES DE LINUX

* **SIGSEGV: ** segmentation fault -> A segmentation fault (often shortened to segfault), bus error, or access violation is generally an attempt to access memory that the CPU cannot physically address. It occurs when the hardware notifies an operating system about a memory access violation. The OS kernel will in response usually perform some corrective action, such as sending the offending process a signal, terminating it, or causing it to dump core. In some circumstances it is possible for processes to request they be allowed to recover on their own, by installing a custom signal handler.

## PERFORMANCE 

### PROFILING

Puedes ver como se comporta el sistema o una aplicacion en el sistema:
* `linux-tools-common` en ubuntu 
* `linux-base` en debian 
* `perf-utils` en archlinux 
* `perf` en redhat/fedora

Para sacar estadisticas de un proceso:

`sudo perf stat -p 11902 -r 10`

Para sacar las estadisticas de algo que ejecutas:

`perf stat -B dd if=/dev/zero of=/dev/null count=1000000`

Para ver solo uno de los elementos medidos:

`perf stat -e cycles dd if=/dev/zero of=/dev/null count=100000`

Para sacar eventos que suceden en hardware.

`perf list `

Para grabar datos de procesos y threads:

`perf record <proc>`

Graba los datos en un fichero llamado .data. Con -o puedes definir el fichero.

Ves las estadisiticas del fichero asi:

`perf report -D -i perf.data`

https://perf.wiki.kernel.org/index.php/Tutorial#Live_analysis_with_perf_top

### VER ESTADISTICAS DE PERFORMANCE DEL SISTEMA EN LOGS (SA):

**sa** es un script ejecutado desde crontab. Extrae informacion de performance del sistema:

Los datos que son recolectados se alamacenan en `/var/log/sa` usando la nomenclatura sa1 y sa2 scripts. 
El programa es marte de `sadc`: System activity data collector tools.

Para leer un fichero:

`sar -f /var/log/sa/sa22`

Ejemplo:
```
00:00:02        CPU     %user     %nice   %system   %iowait    %steal     %idle
00:10:01        all      1.82      0.00      1.50      0.11      0.00     96.56
00:20:01        all      0.66      0.00      1.16      0.01      0.00     98.18
00:30:01        all      0.59      0.00      1.07      0.01      0.00     98.33
00:40:01        all      1.89      0.00      1.57      0.03      0.00     96.51
00:50:01        all      0.73      0.00      1.09      0.02      0.00     98.16
01:00:01        all      0.58      0.00      1.00      0.01      0.00     98.41
01:10:01        all     11.29      0.00      2.41      7.77      0.00     78.53
```

http://www.cyberciti.biz/tips/howto-write-system-utilization-data-to-file.html

### UTILIZAR SAR PARA ANALIZAR RENDIMIENTO DEL SISTEMA (SAR)

Sar es parte de las herramientas incluidas en **sysstat**.

Se puede usar para analizar los datos extraidos por sa en los logs.

Ver las estadisticas generales en log sa28 entre las horas 09:30 a 09:59

`sar -p -f /var/log/sa/sa28 -s 09:30:00 -e 09:59:00`

Puedes decirle que te de datos 3 veces cada segundo:

`sar 1 3`

Ver estadisticas de **CPU**:

`sar -u`

Ver estadisticas de **memoria**:

`sar -r -f /var/log/sa/sa10`

Ver estadisticas de **SWAP**:

`sar -S 1 3`

Ver estadisticas de **IO**:

`sar -b`

Estos son los campos mostrados en IO:
* **tps** – Transactions per second (this includes both read and write)
* **rtps** – Read transactions per second
* **wtps** – Write transactions per second
* **bread/s** – Bytes read per second
* **bwrtn/s** – Bytes written per second

Ver estadisticas de **red**:

`sar -n KEYWORD` 

* **DEV** – Displays network devices vital statistics for eth0, eth1, etc.,
* **EDEV** – Display network device failure statistics
* **NFS** – Displays NFS client activities
* **NFSD** – Displays NFS server activities
* **SOCK** – Displays sockets in use for IPv4
* **IP** – Displays IPv4 network traffic
* **EIP** – Displays IPv4 network errors
* **ICMP** – Displays ICMPv4 network traffic
* **EICMP** – Displays ICMPv4 network errors
* **TCP** – Displays TCPv4 network traffic
* **ETCP** – Displays TCPv4 network errors
* **UDP** – Displays UDPv4 network traffic
* SOCK6, IP6, EIP6, ICMP6, UDP6 are for IPv6
* **ALL** – This displays all of the above information. The output will be very long.

Puedes hacer el reporte para excel con:
**sadf** can generate sar report in CSV, XML, and various other formats. 
Use this to integrate sar data with other tools.

http://www.thegeekstuff.com/2011/03/sar-examples/


## Hardware y Kernel

#### VER QUE DRIVER ESTA USANDO UN DEVICE

```
# dmesg |grep eth0
vmxnet3 0000:0b:00.0: eth0: NIC Link is Up 10000 Mbps
vmxnet3 0000:0b:00.0: eth0: intr type 3, mode 0, 3 vectors allocated
vmxnet3 0000:0b:00.0: eth0: NIC Link is Up 10000 Mbps
eth0: no IPv6 routers present
```

O usar este comando para listar todos los **modulos cargados**:

`lspci -v`

## Rendimiento Linux

#### USE METHOD: Lista de chequeos para Linux

[El metodo USE](http://www.brendangregg.com/USEmethod/use-linux.html) provee una estrategia para hacer un chequeo completo de rendimiendo y de estado de salud del sistema. Permite idenficar tipicos cuellos de botella y errores. Para cada recurso del sistema, metricas de utilizacion, saturacion y errores son identificados y testeados. 

http://www.brendangregg.com/USEmethod/use-linux.html 
