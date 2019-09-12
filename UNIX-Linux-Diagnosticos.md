### Procesos

Para ver los procesos que se están ejecutando y sus forks en arbol:

`ps axjf`

Para ver los procesos y lo que consumen en tiempo real 

`top`

* Una vez dentro hacer Mayus+f y te dice porque quieres ordenar los procesos.


### Memoria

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

### Logs
Para incrementar el nivel de log de cualquier aplicación corriendo:

`kill -USR1 \`cat /var/run/aplicacion.pid\``

Para bajar el nivel de log:

`kill -USR2 \`cat /var/run/aplicacion.pid\``