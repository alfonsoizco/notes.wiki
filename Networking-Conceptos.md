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