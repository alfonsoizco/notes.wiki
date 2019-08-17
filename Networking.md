**Capturar todo el trafico del puerto 25 en una ip de la maquina:**

`$ tcpdump -i bge0 tcp port 25 host servername`

* host servername-> el nombre del host del servidor que estamos sniffing
* -i bg0         -> especificar el interfaz que quieres sniffing
* port 25        -> el puerto que haces sniffing

**Ver conexiones ssh abiertas a el servidor:**

```
$ netstat -an | grep 22
tcp        0      0 213.139.5.245:22        0.0.0.0:*               LISTEN     
tcp        0     48 213.139.5.245:22        62.93.189.43:3161       ESTABLISHED
```

**Para sacar estadísticas de conexión:**

`$ netstat na -w 3 -I bge0 -f inet -p udp`

* -w 3    Durante 3 segundos. 
* -I bge0 Estadisticas del interfaz bge0
* -f inet Tipo de conexiones inet
* -p udp  Protocolo udp

**Examinar un rango de IPs de una sola vez:**

`nmap -sP 192.168.2.0/24`

**Escanear los puertos de un equipo:**

`nmap –sT www.yourorg.com`

**Para sacar el numero total de conexiones desde una ip:**

`netstat -n | grep 88.18.210.213 | awk '{print $7}' | sort | uniq -c | sort -n`

Para sacar todas las ips de conexion hacia tu servicio apache y contar el numero de conexiones por ip:

`netstat -puntal | grep apache | awk '{ print  $5}' | uniq -c`

**Para ver la tabla de rutas de red configuradas en la maquina:**

```
% route
% netstat -rn
```

**Testear por telnet la web:**

```
telnet www.dominio.es 80
>Trying...
>Connected to www.dominio.es.
>Escape character is '^]'.
GET /pagina.html
>HTTP/1.0 200 OKfile
>Connection closed by foreign host.
```

**Crear un tunel SSH para salir a internet por un servidor remoto:**

`ssh -D 8888 -f -C -q -N username@host`

Abres el puerto local 8888 en tu maquina para que redirija todo el trafico comprimido al
servidor. Luego tienes que configurar tu navegador con proxy al puerto 8888. Pero tienes que
configurar el proxy como SOCK. no como proxy http

**CONECION IPSEC CON VPNC**

Utilizas un sw para conectarte a un servidor ipsec que lo que monta es túneles para acceder a 
diferentes vlans.

> En linux instalas el paquete vpnc
> vpnc is a VPN client compatible with cisco3000 VPN Concentrator (also known as Cisco's EasyVPN equipment). vpnc runs entirely in userspace and does not require kernel modules except of the tun driver to communicate with the network layer. 
>  
> It supports most of the features needed to establish connection to the VPN concentrator: MD5 and SHA1 hashes, 3DES and AES ciphers, PFS and various IKE DH group settings.

Creas un fichero de configuracion (/etc/vpnc/nsa.conf).

```
sudo cat /etc/vpnc/nsa.conf
IPSec gateway ipsec.hostname
IPSec ID grupo-nsa
IPSec secret ****** (Contraseña IPSEC, diferente te la contraseña de usuario)
Xauth username <username>@<domain>
Xauth password *********
Target networks 192.168.0.0/16
```

Necesitas que en la cuenta <username>@<domain> tenga el atributo en LDAP:
services: ipsec

Te conectas asi:
`#sudo vpnc-connect /etc/vpnc/nsa.conf`

Esto crea una interfaz virtual en tu equipo que se esta conectando a esa vlan.
```
tun0      Link encap:UNSPEC  HWaddr 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  
          inet addr:62.93.173.176  P-t-P:62.93.173.176  Mask:255.255.255.255
          UP POINTOPOINT RUNNING NOARP MULTICAST  MTU:1390  Metric:1
          RX packets:7178 errors:0 dropped:0 overruns:0 frame:0
          TX packets:11261 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:500 
          RX bytes:777423 (759.2 KiB)  TX bytes:1108250 (1.0 MiB)
```
Para desconectarte:

`#sudo vpnc-disconnect`

**TCP CONECTIONS STATE**

Esta rutina devuelve el estado de una conexión, a partir de su identificador. Los valores posibles son:

  * CLOSED      La conexión no existe.
  * LISTEN      Esperamos una petición remota de conexión.
  * LISTEN_2    Hemos recibido un intento de conexión que todavía no hemos aceptado o denegado. Este estado ha sido añadido en nuestra implementación, no estando recogido en el documento original [RFC793]. Su objetivo es el evitar que dos conexiones diferentes pero casi simultaneas al mismo puerto "LISTEN" causen problemas. La segunda conexión será ignorada y cuando el segmento original sea reenviado ya habremos decidido si crear o no un nuevo puerto "LISTEN".
  * SYN_SENT    Intentamos una conexión.
  * SYN_RECEIVED Hemos recibido un intento de conexión, lo hemos aceptado y ahora estamos esperando a que el otro extremo complete su inicialización.
  * ESTABLISHED Conexión establecida.
  * FIN_WAIT_1  La conexión está abierta pero nosotros hemos decidido que no tenemos nada más que decir y estamos esperando a que el otro extremo tome nota de ese cambio de situación.
  * FIN_WAIT_2  La conexión sigue abierta, pero nosotros no vamos a transmitir nada más y el otro extremo TCP ha informado de ello a sus niveles superiores.
  * CLOSE_WAIT  La conexión sigue abierta, pero el otro extremo nos ha indicado que no piensa transmitir nada más.
  * CLOSING     Ambos extremos hemos decidido que no hay nada más que decir y estamos procediendo a cerrar la conexión
  * LAST_ACK    Estado equivalente a "CLOSING". Ver la sección de implementación para más detalles.
  * TIME_WAIT   La conexión ya ha sido cerrada y no puede utilizarse, pero todavía no eliminamos las tablas internas asociadas por si permanecen todavía segmentos en tránsito en la red. Tras un tiempo prudencial en este estado se elimina el contexto que quedaba y se pasa al estado "CLOSED". 

Para ver el estado de las conexiones:

`# netstat -n`

Para ver mas información sobre en que procesos se ejecuta esa conexión:

`# sockstat -4`

Sacar todas las conexiones al puerto 25 de la maquina y contar el numero de conexiones por ip de origen y ordenar la lista por numero de conexiones (de mas a menos)
 
`netstat -n | grep 213.139.0.71:25 | awk '{ print  }' | sed 's/....$//' | sort | uniq -c | sort -k 1 | less`

**LIMPIAR TABLA ARP**

Gestionar la tabla de rutas del servidor arp:
```
arp -a -> ver las rutas cacheadas
arp -d -> eliminar las rutas cacheadas
```
