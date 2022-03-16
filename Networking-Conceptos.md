**IPV4**

|addrs  | bits | pref | class | mask |
|---    |---   |---   |---    |---   |
| 1     | 0    | /32  |       | 255.255.255.255 |
| 2     | 1    | /31  |       | 255.255.255.254 |
| 4 | 2 | /30  | | 255.255.255.252 |
| 8 | 3 | /29  | | 255.255.255.248 |
| 16 | 4 | /28  | | 255.255.255.240 |
| 32 | 5 | /27  | | 255.255.255.224 |
| 64 | 6 | /26  | | 255.255.255.192 |
| 128 | 7 | /25  | | 255.255.255.128 |
| 256 | 8 | /24 |  1C | 255.255.255     |
| 512 | 9 | /23 |  2C | 255.255.254     |
| 1K | 10 | /22 |  4C | 255.255.252     |
| 2K | 11 | /21 |  8C | 255.255.248     |
| 4K | 12 | /20 | 16C | 255.255.240     |
| 8K | 13 | /19 | 32C | 255.255.224     |
| 16K | 14 | /18 | 64C | 255.255.192     |
| 32K | 15 | /17  | 128C | 255.255.128 |
| 64K | 16 | /16 |  1B | 255.255         |
| 128K | 17 | /15 |  2B | 255.254         |
| 256K | 18 | /14 |  4B | 255.252         |
| 512K | 19 | /13 |  8B | 255.248         |
| 1M | 20 | /12 | 16B | 255.240         |
| 2M | 21 | /11 | 32B | 255.224         |
| 4M | 22 | /10 | 64B | 255.192         |
| 8M | 23 | 9 | 128B | 255.128     |
| 16M | 24 | 8 |  1A | 255             |
| 32M | 25 | 7 |  2A | 254             |
| 64M | 26 | 6 |  4A | 252             |
| 128M | 27 | 5 |  8A | 248             |
| 256M | 28 | 4 | 16A | 240             |
| 512M | 29 | 3 | 32A | 224             |
|1024M | 30 | 2 | 64A | 192             |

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

**Para ver el estado de las conexiones:**

`# netstat -n`

**Para ver la tabla de rutas de red configuradas en la maquina:**

```
% route
% netstat -rn
```
**Sobre rutas**

Un servidor solo puede tener un único gateway (default gateway). Cuando defines gateway en un interfaz en /etc/network/interfaces éste será la ruta por defecto para todas las interfaces. El resto de interfaces no pueden tener un gateway. 

Una máquina llega a cualquier ip que este en la red donde tiene un interfaz configurada... luego no necesita un gateway para llegar a máquinas de esa red. La ruta por defecto es por donde sacará todo el trafico a ips que no están en sus interfaces. Cuando intentes llegar a una ip que pertenece a una red donde tiene un interfaz automáticamente mandará la petición por esa interfaz.

Si quieres que para una ip o rango concreto valla por una interfaz diferente o que no use la ruta por defecto usas las rutas.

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

**BGP y OSPF**

**BGP** -> es el protocolo que hablan los routers en internet. Existe eBGP para internet e iBGP para dentro de la organización.
**OSPF** -> es otro protocolo de comunicación entre routers que se suele usar dentro de las organizaciones.

Los routers principales  de cada organización anuncian a todos los demás (internet) las rutas de que son responsables. (company 213.139.0.0/16)

En el momento que un switch tiene configurado en un puerto la ip de un rango automáticamente esta a cargo de ese rango:

```
#sh run int fa1/0/41
Building configuration...

Current configuration : 401 bytes
!
interface FastEthernet1/0/41
 description COMPANY CORE IP Publica
 no switchport
 ip address 213.139.0.57 255.255.255.248
```

**Latencia**

Es el tiempo que tarda un paquete para viajar entre dos puntos en la red. Depende de muchos factores físicos y lógicos pero normalmente como es enrutado es lo que mas afecta. Si la ruta esta bien configurada habra pocos hops o saltos (que son switches entre los dos puntos) asi que la ruta es lo mas "recta" posible.

Puedes ver la latencia con PING. Ten en cuenta que algunos equipos de red como firewalls pueden penalizar los paquetes que viajan sobre protocolo ICMP (que usa ping) es bueno también usar MTR. 

< 100 ms -> Bueno 
> 100 ms -> Lento

Estos valores dependen mucho de si eltrafico es en una LAN o en internet.

## Conceptos de redes relacionados con entrevistas de trabajo.

#### Modelo OSI
**Modelo abstracto:**
1. **Physical layer:** media, type signal (light, electrical) and binary transmission
2. **Data link layer:** functions and procedures to transfer datas and fix errors on physical layer (en la misma red)
3. **Network layer:** Envio de tramas de datos entre equipos de diferentes redes (routing)
4. **Transport layer:** provides transparent transfer of data between end users, providing reliable data transfer services to the upper layers. (TCP, UDP)
5. **Session layer: **controls the dialogues (connections) between computers. It establishes, manages and terminates the connections between the local and remote application. RPC
6. **Presentation layer:** This layer provides independence from data representation (e.g., encryption) by translating between application and network formats. The presentation layer transforms data into the form that the application accepts.
7. **Application layer:** The application layer is the OSI layer closest to the end user, which means that both the OSI application layer and the user interact directly with the software application. This layer interacts with software applications that implement a communicating component. (HTML. SMTP, etc)

**Modelo IP:**
1. **Link layer** (commonly Ethernet) contains communication technologies for a local network. (MAC)
2. **Internet layer** (IP) connects local networks, thus establishing internetworking. (vlan)
3. **Transport layer **(TCP) handles host-to-host communication. (routing) tcpdump
4. **Application layer** (for example HTTP) contains all protocols for specific data communications services on a process-to-process level (for example how a web browser communicates with a web server).
commands: netstat, host, ifconfig, ehtool, mii-diag, traceroute, ping, telnet

### traceroute: utilice ICMP protocol en windows y UDP en linux.
Envía paquetes con TTL de 1 (hoplimit) Ese falla en primer router, reenvia con ttl 2 y pasa al segundo y este falla. Asi progresivamente va llegando cada vez mas lejos en los saltos de la ruta. Asi hace la lista de routers.

### TCP PROTOCOL: HTTP, FTP, SMTP
**TCP protocol operations may be divided into three phases:**
**1. connection establishment: (handshake)**
To establish a connection, TCP uses a three-way handshake. Before a client attempts to connect with a server, the server must first bind to a port to open it up for connections: this is called a passive open. Once the passive open is established, a client may initiate an active open. To establish a connection, the three-way (or 3-step) handshake occurs:
**SYN: **The active open is performed by the client sending a SYN to the server. The client sets the segment's sequence number to a random value A.
**SYN-ACK:** In response, the server replies with a SYN-ACK. The acknowledgment number is set to one more than the received sequence number (A + 1), and the sequence number that the server chooses for the packet is another random number, B.
**ACK: **Finally, the client sends an ACK back to the server. The sequence number is set to the received acknowledgement value i.e. A + 1, and the acknowledgement number is set to one more than the received sequence number i.e. B + 1.

At this point, both the client and server have received an acknowledgment of the connection.
**2. data transfer:**
**3. connection termination:**
The connection termination phase uses, at most, a four-way handshake, with each side of the connection terminating independently. When an endpoint wishes to stop its half of the connection, it transmits a FIN packet, which the other end acknowledges with an ACK. Therefore, a typical tear-down requires a pair of FIN and ACK segments from each TCP endpoint. After both FIN/ACK exchanges are concluded, the terminating side waits for a timeout before finally closing the connection, during which time the local port is unavailable for new connections; this prevents confusion due to delayed packets being delivered during subsequent connections.

### UDP - NO HANDSHAKE: NTP, NFS, SNMP

**NTP: Network Time Protocol**
port: 123 (UDP)
NTP provides Coordinated Universal Time (UTC) including scheduled leap second adjustments. No information about time zones or daylight saving time is transmitted; this information is outside its scope and must be obtained separately.

**SNTP: **
A less complex implementation of NTP, using the same protocol but without requiring the storage of state over extended periods of time, is known as the Simple Network Time Protocol (SNTP). It is used in some embedded devices and in applications where high accuracy timing is not required

**ntpd: **
The Network Time Protocol daemon (ntpd) is an operating system daemon program that maintains the system time in synchronization with time servers using the Network Time Protocol (NTP).
ntpd -q -> manually force the time to synchronize.
ntpdate -> client ntp

**DNS**
port: 53 (TCP) Zone transfers
port: 53 (UDP) Queries

**PXE**
The Preboot eXecution Environment (PXE, also known as Pre-Execution Environment; sometimes pronounced "pixie") is an environment to boot computers using a network interface independently of data storage devices (like hard disks) or installed operating systems.

The firmware on the client tries to locate a PXE redirection service on the network (Proxy DHCP) in order to receive information about available PXE boot servers. After parsing the answer, the firmware will ask an appropriate boot server for the file path of a network bootstrap program (NBP), download it into the computer's random-access memory (RAM) using TFTP, possibly verify it, and finally execute it. If only one NBP is used among all PXE clients it could be specified using BOOTP without any need of a proxy DHCP, but a TFTP boot server is still required.

The PXE protocol is approximately a combination of DHCP and TFTP.

### VLAN
**VID = Vlan identifier **
The VID limits the number of VLANs on a given Ethernet network to 4,096.

**ARP Protocol:** 
Address Resolution Protocol (ARP) is a telecommunications protocol used for resolution of network layer addresses into link layer addresses. It is also the name of the program for manipulating these addresses in most operating systems.

It is communicated within the boundaries of a single network, never routed across internetwork nodes. This property places ARP into the Link Layer of the Internet Protocol Suite, while in the Open Systems Interconnect (OSI) model, it is often described as residing between Layers 2 and 3, being encapsulated by Layer 2 protocols. However, ARP was not developed in the OSI framework.

**LAN (rangos de ips asignables)**
10.0.0.0 – 10.255.255.255        10.0.0.0/8
172.16.0.0 – 172.31.255.255      172.16.0.0/12
192.168.0.0 – 192.168.255.255 192.168.0.0/16

### SOCKET
An Internet socket is characterized by a unique combination of the following:
 1. Local socket address: Local IP address and port number
 2. Remote socket address: Only for established TCP sockets. As discussed in the client-server section below, this is necessary since a TCP server may serve several clients concurrently. The server creates one socket for each client, and these sockets share the same local socket address.
 3. Protocol: A transport protocol (e.g., TCP, UDP, raw IP, or others). TCP port 53 and UDP port 53 are consequently different, distinct sockets.

A server may create several concurrently established TCP sockets with the same local port number and local IP address, each mapped to its own server-child process, serving its own client process. They are treated as different sockets by the operating system, since the remote socket address (the client IP address and/or port number) are different; i.e. since they have different socket pair tuples (see below).

Communicating local and remote sockets are called socket pairs. Each socket pair is described by a unique 4-tuple consisting of source and destination IP addresses and port numbers, i.e. of local and remote socket addresses.[3][4] As seen in the discussion above, in the TCP case, each unique socket pair 4-tuple is assigned a socket number, while in the UDP case, each unique local socket address is assigned a socket number.

### NAT
network address translation (NAT) is the process of modifying IP address information in IP packet headers while in transit across a traffic routing device.

### SNAT 

### BGP
Protocolo que opera a nivel 4 (transport layer). anuncia rangos de ips para las que conoce a donde enviar el tráfico. A su vez cache rutas para otros rangos que le anuncian otros routers BGP

transito: tu anuncias todas las rutas bgp que conoces a otro operador. Su tráfico puede pasar a través de tu red.
peering: tu anuncias a otro operador solo las rutas que eres dueño. Su Tráfico puede pasar a través de tu red.

### IPSec
Internet Protocol Security (IPsec) is a protocol suite for securing Internet Protocol (IP) communications by authenticating and encrypting each IP packet of a communication session. IPsec also includes protocols for establishing mutual authentication between agents at the beginning of the session and negotiation of cryptographic keys to be used during the session.
IPsec is an end-to-end security scheme operating in the Internet Layer of the Internet Protocol Suite. It can be used in protecting data flows between a pair of hosts (host-to-host), between a pair of security gateways (network-to-network), or between a security gateway and a host (network-to-host).

### Spanning Tree
(Spanning Tree Protocol) (SmmTPr o STP) es un protocolo de red de nivel 2 (nivel de enlace de datos). Hay 2 versiones del STP: la original (DEC STP) y la estandarizada por el IEEE (IEEE 802.1D), que no son compatibles entre sí. En la actualidad, se recomienda utilizar la versión estandarizada por el IEEE.

Su función es la de gestionar la presencia de bucles en topologías de red debido a la existencia de enlaces redundantes (necesarios en muchos casos para garantizar la disponibilidad de las conexiones). El protocolo permite a los dispositivos de interconexión activar o desactivar automáticamente los enlaces de conexión, de forma que se garantice que la topología está libre de bucles. STP es transparente a las estaciones de usuario.

Cuando existen bucles en la topología de red, los dispositivos de interconexión de nivel de enlace de datos reenvían indefinidamente las tramas Broadcast y multicast creando un bucle infinito que consume tanto ancho de banda en la red como CPU de los dispositivos de enrutamiento. Esto provoca que la red degrade en muy poco tiempo pudiéndose quedar inutilizable. Al no existir un campo TTL (Time To Live, Tiempo de Vida) en las tramas de capa 2 se quedan atrapadas indefinidamente hasta que un administrador de sistemas rompe el bucle.

### Jitter

In electronics and telecommunications, jitter is the deviation from true periodicity of a presumably periodic signal, often in relation to a reference clock signal. In clock recovery applications it is called timing jitter. Jitter is a significant, and usually undesired, factor in the design of almost all communications links.
Jitter can be quantified in the same terms as all time-varying signals, e.g., root mean square (RMS), or peak-to-peak displacement. Jitter period is the interval between two times of maximum effect (or minimum effect) of a signal characteristic that varies regularly with time. 
Jitter may be caused by electromagnetic interference and crosstalk with carriers of other signals. Jitter can cause a display monitor to flicker, affect the performance of processors in personal computers, introduce clicks or other undesired effects in audio signals, and cause loss of transmitted data between network devices. The amount of tolerable jitter depends on the affected application.

Ref: https://en.wikipedia.org/wiki/Jitter


