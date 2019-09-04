### Procesos

Para ver los procesos que se están ejecutando y sus forks en arbol:

`ps axjf`

Para ver los procesos y lo que consumen en tiempo real 

`top`

* Una vez dentro hacer Mayus+f y te dice porque quieres ordenar los procesos.


***


**Ver el estado de ficheros (quien lo esta abriendo, que proceso etc)**

`fstat -- file status`

### Logs
Para incrementar el nivel de log de cualquier aplicación corriendo:

`kill -USR1 \`cat /var/run/aplicacion.pid\``

Para bajar el nivel de log:

`kill -USR2 \`cat /var/run/aplicacion.pid\``