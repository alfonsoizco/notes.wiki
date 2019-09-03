**Para liberar espacio en algunos dir críticos:**

* /usr/obj/ -> make clean en /usr/src/ Es donde se guardan los ficheros compilados despues de Make buildworld. Con este comando los limpia.
* /usr/ports/ -> portsclean -CD
* /usr/src/
* /usr/local/

### Networking
**Quitar el alias de un interfaz:**

`ifconfig fxp0 inet 62.93.189.48  -alias`

**Añadir el alias de red de la ip 62.93.189.48 con el comando:**

`ifconfig bge0 inet 62.93.189.48 netmask 255.255.255.255 alias`
ó
`ifconfig eth1:1 213.139.0.86 netmask 255.255.255.0`
