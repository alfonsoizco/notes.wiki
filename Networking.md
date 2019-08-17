**Capturar todo el trafico del puerto 25 en una ip de la maquina:**

`$ tcpdump -i bge0 tcp port 25 host servername`

* host servername-> el nombre del host del servidor que estamos sniffing
* -i bg0         -> especificar el interfaz que quieres sniffing
* port 25        -> el puerto que haces sniffing

**Ver conexiones ssh abiertas a el servidor:**

`$ netstat -an | grep 22`

`tcp        0      0 213.139.5.245:22        0.0.0.0:*               LISTEN     `

`tcp        0     48 213.139.5.245:22        62.93.189.43:3161       ESTABLISHED`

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

`% route`
`% netstat -rn`

**Testear por telnet la web:**

`telnet www.dominio.es 80`

`>Trying...`

`>Connected to www.dominio.es.`

`>Escape character is '^]'.`

`GET /pagina.html`

`>HTTP/1.0 200 OKfile`

`>Connection closed by foreign host.`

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

`sudo cat /etc/vpnc/nsa.conf`

`IPSec gateway ipsec.hostname`

`IPSec ID grupo-nsa`

`IPSec secret ****** (Contraseña IPSEC, diferente te la contraseña de usuario)`

`Xauth username <username>@<domain>`

`Xauth password *********`

`Target networks 192.168.0.0/16`


Necesitas que en la cuenta <username>@<domain> tenga el atributo en LDAP:
services: ipsec

Te conectas asi:
`#sudo vpnc-connect /etc/vpnc/nsa.conf`

Esto crea una interfaz virtual en tu equipo que se esta conectando a esa vlan.

`tun0      Link encap:UNSPEC  HWaddr 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  `
          `inet addr:62.93.173.176  P-t-P:62.93.173.176  Mask:255.255.255.255`
          `UP POINTOPOINT RUNNING NOARP MULTICAST  MTU:1390  Metric:1`
          `RX packets:7178 errors:0 dropped:0 overruns:0 frame:0`
          `TX packets:11261 errors:0 dropped:0 overruns:0 carrier:0`
          `collisions:0 txqueuelen:500 `
          `RX bytes:777423 (759.2 KiB)  TX bytes:1108250 (1.0 MiB)`

Para desconectarte:

`#sudo vpnc-disconnect`


