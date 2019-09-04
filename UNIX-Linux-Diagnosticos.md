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

***


**Ver el estado de ficheros (quien lo esta abriendo, que proceso etc)**

`fstat -- file status`

### Logs
Para incrementar el nivel de log de cualquier aplicación corriendo:

`kill -USR1 \`cat /var/run/aplicacion.pid\``

Para bajar el nivel de log:

`kill -USR2 \`cat /var/run/aplicacion.pid\``