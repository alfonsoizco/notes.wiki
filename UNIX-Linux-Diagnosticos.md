**Ver el estado de ficheros (quien lo esta abriendo, que proceso etc)**

`fstat -- file status`

### Logs
Para incrementar el nivel de log de cualquier aplicación corriendo:

`kill -USR1 \`cat /var/run/aplicacion.pid\``

Para bajar el nivel de log:

`kill -USR2 \`cat /var/run/aplicacion.pid\``