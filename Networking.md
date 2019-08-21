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
**Sobre rutas**

Un servidor solo puede tener un único gateway (default gateway). Cuando defines gateway en un interfaz en /etc/network/interfaces éste será la ruta por defecto para todas las interfaces. El resto de interfaces no pueden tener un gateway. 

Una máquina llega a cualquier ip que este en la red donde tiene un interfaz configurada... luego no necesita un gateway para llegar a máquinas de esa red. La ruta por defecto es por donde sacará todo el trafico a ips que no están en sus interfaces. Cuando intentes llegar a una ip que pertenece a una red donde tiene un interfaz automáticamente mandará la petición por esa interfaz.

Si quieres que para una ip o rango concreto valla por una interfaz diferente o que no use la ruta por defecto usas las rutas.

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

**Para ver el estado de las conexiones:**

`# netstat -n`

Para ver mas información sobre en que procesos se ejecuta esa conexión:

`# sockstat -4`

Sacar todas las conexiones al puerto 25 de la maquina y contar el numero de conexiones por ip de origen y ordenar la lista por numero de conexiones (de mas a menos)
 
`netstat -puntal | grep 213.139.0.71:25 | awk '{ print $5 }' | cut -d":" -f1 | sort | uniq -c | sort -n -k 1`

**LIMPIAR TABLA ARP**

Gestionar la tabla de rutas del servidor arp:
```
arp -a -> ver las rutas cacheadas
arp -d -> eliminar las rutas cacheadas
```

Ver que ips de un rango responde a ping (están vivos)

`nmap -sP 80.20.0.0/24`

Listar puertos TCP/UDP abiertos:

`$ lsof -i tcp -i udp`

**HACER CONEXION HTTP VIA TELNET CON AUTENTIFICACION HTTP**

Haces un telnet contra el puerto 80 de la web:
`telnet localhost 8080`

Después pides la url que quieres ver pero pasas los parámetros de autentificación:
```
GET /MyApp/myservice HTTP/1.0
Authorization: BASIC Zm9vOmJhcg==
```
Dale a enter 2 veces!

Zm9vOmJhcg== es el usuario y contraseña en base 64
username:password

For example:
foo:bar

Puedes codificar cualquier texto a base64 y viceversa en esta url:
[http://www.motobit.com/util/base64-decoder-encoder.asp](http://www.motobit.com/util/base64-decoder-encoder.asp)

Mas info en:
[http://pragmaticintegration.blogspot.com/2009/09/sending-http-authentication-headers.html](http://pragmaticintegration.blogspot.com/2009/09/sending-http-authentication-headers.html)

**WGET**

Se usa para bajar documentos via HTTP. 

`wget -e robots=off -E -H -k -K -p http://<page>`

Testear una web esta arriba cada 10 segundos:
/usr/bin/wget -t 10 -w 3 -S -O -T 15 - http://url/ &>/dev/null

Bajar recursivamente todo el contenido de un sitio web:
wget -r -H -l1 -np http://url/

**Obtener el tamago de una pagina comprimida:**

`curl www.something.it -L -w '%{size_download}' --compressed`

**Ver conexiones en tiempo real:**

`watch netstat -A inet`

**Contar los ficheros abiertos por el usuario mysql**

`lsof -u mysql | wc -l`

`List all opened internet sockets and sockets related to port 80:`

`lsof -i :80` 

**FICHEROS Y SOCKETS ABIERTOS POR UN PROCESO**

`lsof -p <pid>`

Ejemplo de un proceso apache conectando por tcp a un sitio web ajeno:

`apache2 10125 www-data  425u  IPv4 98492377               TCP mercantis1.priv:36845->president.gov.ua:www (ESTABLISHED)`

**TCPDUMP**

Monitorizar todo el trafico entrante web contra el interfaz eth1 en una expecifica ip:

`tcpdump -v -i eth1 dst host 192.168.212.11 and dst port 80`

Para volvar toda la informacion posible del trafico que viene a una expecifica ip:

`tcpdump -vv -i eth1 dst host 192.168.212.11 and dst port 80`

Para monitorizar todo el trafico que va a memcached y salcarlo a un fichero:

`tcpdump -s 2048 -A -w /tmp/tcpdump_memcache port 11211`

Despues less el contenido del fichero asi:

`tcpdump -s 2048 -A -r /tmp/tcpdump_memcache | less`

Tambien puedes leer la salida con:

`tcpick -C -yP -r tcp_dump.pcap`

Para leer la salida de un Wireshark:

`tcpdump -qns 0 -X -r serverfault_request.pcap`

Ver todo el trafico HTTP al puerto 80:

`tcpdump 'tcp port 80 and (((ip[2:2] - ((ip[0]&0xf)<<2)) - ((tcp[12]&0xf0)>>2)) != 0)'`

`tcpdump -n -S -s 0 -A 'tcp dst port 8080' | grep -B3 -A10 "GET /"`

La mejor manera de depurar un servicio es hacer un dump de todo el trafico a un fichero y abrir el dump en wireshark y filtrar por el tipo de paquete y servicio que quieras:

Volcar todo el trafico a un puerto a un fichero:

`tcpdump -i <interface> -s 65535 -w <file>`

[http://www.enrise.com/2012/12/debugging-your-webapplication-with-tcpdump-and-wireshark/](http://www.enrise.com/2012/12/debugging-your-webapplication-with-tcpdump-and-wireshark/)


**TCPTRACE**

```
tcpdump -i ethN -s 100 -w /tmp/tcpdump.out host hostname
tcptrace -Sl /tmp/tcpdump.out
xplot /tmp/a2b_tsg.xpl
```

Tcptrace analizará la salida total del fichero (e.g. saca el contenido del tcpdump a un fichero con la opcion '-F'), y agrupara la salida  y agrupara la salida en diferentes grupos en el caso de que haya multiples intercambios. 

Salida de analisis mas largo con informacion de periodos de congestion a partir del fichero dump.

`tcptrace –lW ~/dump.dmp`

Generar graficas a partir del fichero dump.

`tcptrace –G ~/dump.dmp`

[ https://fasterdata.es.net/performance-testing/network-troubleshooting-tools/tcpdump-tcptrace/]( https://fasterdata.es.net/performance-testing/network-troubleshooting-tools/tcpdump-tcptrace/)

**Hacer rsync sobre ssh a traves de un puerto diferente a una maquina remota (mismo directorio de destino):**

`rsync -avz -e 'ssh -p 23232' /var/www/magento/* 10.34.0.193:/var/www/magento/.`

Para ficheros grandes usa la opcion: 

`--partial`

Si se corta en mitad de un fichero no lo borrara. Volvera a enviarlo donde se quedo.

Cambiar permisos al sincronizar. Esta opcion no es compatible con -a o -p

`rsync -r -og --chown=apache:apache --chmod=D755,F744 /source /dest`

**Ver todo lo que llega al puerto 80.**

`$ ngrep port 80`

**NETCAT - NC**

Netcat is a general toolbox for TCP and UDP connections. You can send data as well as listen to and serve up data with it. 
This is a utility with tremendous potential, which we’ve yet to fully explore.

Examples:

HTTP request:

`echo "GET /" | nc www.example.com 80`

**Servir una pagina web en el puerto 8080:**

`echo 'Hello, World!' | nc -l 8080`

**Escanear puertos con netcat:**

`nc -z 192.168.0.1 80-90`

**Crear un servidor que escucha en el puerto 3333 y manda un fichero:**

`cat backup.iso | nc -l 3333`

**Recibir ese fichero en otra maquina de la red conectado al servidor:**

`nc 192.168.0.1 3333 | pv -b > backup.iso`

**Verificar que ssh en un servidor responde (timeout de 1 segundo):**

`nc -z -w 1s <servidor> 22`

Si tienes una version the netcat que no soporta -z puedes hacer:

`nc -w 1s <servidor> 22 < /dev/null &>/dev/null`

**Enviar un texto a un servidor puerto sobre TCP**
```
# echo "LBST" | nc hit-bool04.prodse.sth.basefarm.net 7008
YESNcat: Connection reset by peer.
```

YES es la respuesta

**CURL**

**Peticion http mas simple**

`curl http://127.0.0.1:5984/`

**Peticion definiendo el metodo (GET|POST)**

`curl -X PUT http://127.0.0.1:5984/baseball`

**Para ver todo el dialogo http:**

`curl -vX GET`

**Ver solo las cabeceras:**

`curl -I http://url`

**Peticion ssl url**

`Curl -k -I -h https://url`

** TEST DHCP. Haces una solicitud de ip desde la mac 9C:8E:99:2B:89:1C al servidor dhcp: **

`dhcping -h 9C:8E:99:2B:89:1C -s dhcp-server -v -V`

# Diagnostigar /(troubleshooting) problemas de red

**MTR: Diagnosticar la red desde una maquina.**

`sudo mtr -P 80 -rw example.com`

[https://www.linode.com/docs/networking/diagnostics/diagnosing-network-issues-with-mtr](https://www.linode.com/docs/networking/diagnostics/diagnosing-network-issues-with-mtr)


**TCP identificar perdida de paquetes y problemas de latencia**

Ejecuta estos tests bidirecionalmente entre las IPs de las maquinas que envian el trafico y las IPs de las maquinas que reciben el trafico. 

1. Usa MTR para identificar pedida de paquetes TCP y problemas de latencia.
	Run the command 'mtr -n -T -c 200  --report'
Este comando correra un trace con protocolo TCP en vez de ICMP porque la mayoria de los dispositvos de red de internet decrementan el trafico ICMP. 

2. Hping3 to determine end-to-end TCP packet loss and latency problems. 
	run 'hping3 -S -c 50 -V  -p '
Hping3 is a command-line oriented TCP/IP packet assembler and analyzer that measures end-to-end packet loss and latency over a TCP connection.

3. Tcpdump to analyze packet capture samples. (tcpdump -nnvvXSr > tcpdump.txt)

# Conceptos de Red útiles

**MTU - Maximun Transmition Unit**

Es el tamaño del paquete se transmite por la red en bytes. Opera a nivel 2 de red y lo negocian los
extremos. Cuanto mayor tamaño tenga mas bytes se trasnmiten en cada señal por lo que tiene un impacto
importante en aplicaciones que envian mucha info. Es importante para bbdd o sistemas de ficheros que
funcionan en red (iSCSI / NFS)

Hay que configurarlo en el switch y en el servidor. A nivel vmware se puede puede configurar el parametro
en vswitch

**Anycast o ruta estática**

Hay tres tipos de rutas establecidas en un router.
B - BGP (Protocolo)
S - Statica
C - Connected  -> conectado fisicamente o con vlan a una red (rango de ips).

Una ruta estatica o anycast es que una ip de una red (213.139.0.50) este 
redireccionada a otra ip de otra red (62.93.189.50)

La red 213.139.0.0/24 no esta disponible en ningun switch de la red como tal. 
Simplemente es anunciada como que el switch principal la gestiona y luego hay
un switch que es el que hace la ruta estatica.

Como ver una ruta estatica: (**Switch CISCO**)
`%show run | inc 213.139.0.50 `

`inc es el grep de cisco`

Para ver una descripcion completa de una ruta o rutas:
`show running-config | inc 213.139.0`

Como Quitar una ruta estatica:
```
%config t
%no ip route 213.139.0.50 255.255.255.255 62.93.189.50
```
Como añadir una ruta estatica:
`%ip route 213.139.0.50 255.255.255.255 62.93.189.50 `

```
%exit
%wr
```

**IPV4**
´´´
                  +----------------------------------------------+
                  |addrs   bits   pref   class   mask            |
                  +----------------------------------------------+
                  |    1      0    /32           255.255.255.255 |
                  |    2      1    /31           255.255.255.254 |
                  |    4      2    /30           255.255.255.252 |
                  |    8      3    /29           255.255.255.248 |
                  |   16      4    /28           255.255.255.240 |
                  |   32      5    /27           255.255.255.224 |
                  |   64      6    /26           255.255.255.192 |
                  |  128      7    /25           255.255.255.128 |
                  |  256      8    /24      1C   255.255.255     |
                  |  512      9    /23      2C   255.255.254     |
                  |   1K     10    /22      4C   255.255.252     |
                  |   2K     11    /21      8C   255.255.248     |
                  |   4K     12    /20     16C   255.255.240     |
                  |   8K     13    /19     32C   255.255.224     |
                  |  16K     14    /18     64C   255.255.192     |
                  |  32K     15    /17    128C   255.255.128     |
                  |  64K     16    /16      1B   255.255         |
                  | 128K     17    /15      2B   255.254         |
                  | 256K     18    /14      4B   255.252         |
                  | 512K     19    /13      8B   255.248         |
                  |   1M     20    /12     16B   255.240         |
                  |   2M     21    /11     32B   255.224         |
                  |   4M     22    /10     64B   255.192         |
                  |   8M     23     /9    128B   255.128         |
                  |  16M     24     /8      1A   255             |
                  |  32M     25     /7      2A   254             |
                  |  64M     26     /6      4A   252             |
                  | 128M     27     /5      8A   248             |
                  | 256M     28     /4     16A   240             |
                  | 512M     29     /3     32A   224             |
                  |1024M     30     /2     64A   192             |
                  +----------------------------------------------+
´´´

192.168.*.* siempre es privada... RFC1918

hay tres prefijos que no se enrutan públicamente en IPv4:
* 192.168.*.*
* 172.16.0.0/16
* 10.0.0.0/8

```
#show ip route 192.168.0.0
% Network not in table
```

Esos rangos están reservados para redes privadas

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

