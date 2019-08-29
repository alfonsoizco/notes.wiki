**CONFIGURAR SWITCHES CISCO EN STACK**

Configurar y acceder a los nuevos switches en stack (Todos lo switches cisco estan unidos por cables y conforman un único switch lógico):

La disposición de los switches es la siguiente:

```
              RACK 1
====================================================================================
              GigabitEthernet
   +--------------------------------------------+
 1 | 1  3  5  7  9 11 13 15 17 19 21 23 | 25 27 |
 1 | 2  4  6  8 10 12 14 16 18 20 22 24 | 26 28 |
   +--------------------------------------------+
              FastEthernet
   +------------------------------------------------------------------------------+
 2 | 1  3  5  7  9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39 41 43 45 47 | 1 3 |
 2 | 2  4  6  8 10 12 14 16 18 20 22 24 26 28 30 32 34 36 38 40 42 44 46 48 | 2 4 |
   +------------------------------------------------------------------------------+

====================================================================================

              RACK 3
====================================================================================
              GigabitEthernet
   +--------------------------------------------+
 3 | 1  3  5  7  9 11 13 15 17 19 21 23 | 25 27 |
 3 | 2  4  6  8 10 12 14 16 18 20 22 24 | 26 28 |
   +--------------------------------------------+
              FastEthernet
   +------------------------------------------------------------------------------+
 4 | 1  3  5  7  9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39 41 43 45 47 | 1 3 |
 4 | 2  4  6  8 10 12 14 16 18 20 22 24 26 28 30 32 34 36 38 40 42 44 46 48 | 2 4 |
   +------------------------------------------------------------------------------+
```

Por lo tanto el nombre de los puertos es:
GigabitEthernet1/0/1 : GigabitEthernet stack 1 / switch (todos) 0 / puerto en el stack 1 

### ACCEDER Y OPERAR EN EL SWITCH

**Entro en el switch desde jumphost:**

```
%telnet routername
username: (el de radius si procede)
passwd:
```

**Ver todos los interfaces y que tienen configurado:**

`%show ip int brief`

**Ver las descripciones de los interfaces:**

`%sh int desc`

**Para ver las VLANs configuradas y a que puertos están asignadas:**

`#show vlan`

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi4/0/1, Gi4/0/2, Gi4/0/3, Gi4/0/4
2    IBMANAG                          active    
400  SharedHosting                    active    
500  Services                         active    Fa2/0/25, Fa2/0/26, Fa2/0/27, Fa2/0/28, Fa2/0/29, Fa2/0/30, Fa2/0/31, Fa2/0/32, Fa2/0/33, Fa2/0/34
                                                Fa2/0/35, Fa2/0/36, Fa2/0/37, Fa2/0/38, Fa2/0/39, Fa2/0/40, Fa2/0/41, Fa2/0/42, Fa2/0/43, Fa2/0/44
                                                Fa2/0/45, Fa2/0/46, Fa2/0/47, Fa2/0/48, Fa4/0/25, Fa4/0/26, Fa4/0/27, Fa4/0/28, Fa4/0/29, Fa4/0/30
                                                Fa4/0/31, Fa4/0/32, Fa4/0/33, Fa4/0/34, Fa4/0/35, Fa4/0/36, Fa4/0/37, Fa4/0/38, Fa4/0/39, Fa4/0/40
                                                Fa4/0/41, Fa4/0/42, Fa4/0/43, Fa4/0/44, Fa4/0/45, Fa4/0/46, Fa4/0/47
700  NSA                              active    Gi1/0/1, Gi1/0/2, Gi1/0/3, Gi1/0/4, Gi1/0/5, Gi1/0/6, Gi1/0/7, Gi1/0/8, Gi1/0/9, Gi1/0/10, Gi1/0/11
                                                Gi1/0/12, Gi1/0/13, Gi1/0/14, Gi1/0/15, Gi1/0/16, Gi1/0/17, Gi1/0/18, Gi1/0/19, Gi1/0/20, Gi1/0/21
                                                Gi1/0/22, Gi1/0/23, Gi1/0/24, Gi1/0/25, Gi1/0/26, Gi1/0/27, Gi1/0/28, Fa2/0/1, Fa2/0/2, Fa2/0/3, Fa2/0/4
                                                Fa2/0/5, Fa2/0/6, Fa2/0/7, Fa2/0/8, Fa2/0/9, Fa2/0/10, Fa2/0/11, Fa2/0/12, Fa2/0/13, Fa2/0/14, Fa2/0/15
                                                Fa2/0/16, Fa2/0/17, Fa2/0/18, Fa2/0/19, Fa2/0/20, Fa2/0/21, Fa2/0/22, Fa2/0/23, Fa2/0/24, Gi3/0/1, Gi3/0/2
                                                Gi3/0/3, Gi3/0/4, Gi3/0/5, Gi3/0/6, Gi3/0/7, Gi3/0/8, Gi3/0/9, Gi3/0/10, Gi3/0/11, Gi3/0/12, Gi3/0/13
                                                Gi3/0/14, Gi3/0/15, Gi3/0/16, Gi3/0/17, Gi3/0/18, Gi3/0/19, Gi3/0/20, Gi3/0/21, Gi3/0/22, Gi3/0/23
                                                Gi3/0/24, Gi3/0/25, Gi3/0/26, Gi3/0/27, Gi3/0/28, Fa4/0/1, Fa4/0/2, Fa4/0/3, Fa4/0/4, Fa4/0/5, Fa4/0/6
                                                Fa4/0/7, Fa4/0/8, Fa4/0/9, Fa4/0/10, Fa4/0/11, Fa4/0/12, Fa4/0/13, Fa4/0/14, Fa4/0/15, Fa4/0/16, Fa4/0/17
                                                Fa4/0/18, Fa4/0/19, Fa4/0/20, Fa4/0/21, Fa4/0/22, Fa4/0/23, Fa4/0/24
701  NSA-MGMT                         active    
999  NATIVE_VLAN                      act/lshut Gi2/0/1, Gi2/0/2, Gi2/0/3, Gi2/0/4
1002 fddi-default                     act/unsup 
1003 token-ring-default               act/unsup 
1004 fddinet-default                  act/unsup 
1005 trnet-default                    act/unsup 

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
1    enet  100001     1500  -      -      -        -    -        0      0   
2    enet  100002     1500  -      -      -        -    -        0      0   
400  enet  100400     1500  -      -      -        -    -        0      0   
500  enet  100500     1500  -      -      -        -    -        0      0   
700  enet  100700     1500  -      -      -        -    -        0      0   
701  enet  100701     1500  -      -      -        -    -        0      0   
999  enet  100999     1500  -      -      -        -    -        0      0   
1002 fddi  101002     1500  -      -      -        -    -        0      0   
1003 tr    101003     1500  -      -      -        -    -        0      0   
1004 fdnet 101004     1500  -      -      -        ieee -        0      0   
1005 trnet 101005     1500  -      -      -        ibm  -        0      0   

Remote SPAN VLANs
------------------------------------------------------------------------------


Primary Secondary Type              Ports
------- --------- ----------------- ------------------------------------------
```

**Para entrar en modo configuración:**

`%config t`

**Eliges el interfaz que quieres configurar:**

`%int Fa2/0/25`

**Para ponerlo en up:**

`%no shut`

**Para añadirle una descripción:**

`%descr loquesea`

**Para salir del interfaz:**

`%exit`

**Para escribir los cambios en el sistema:**

`wr`

**Cambiar un puerto de VLAN:**

```
routername#config t
Enter configuration commands, one per line.  End with CNTL/Z.
routername(config)#int FastEthernet2/0/45
routername(config-if)#switchport access vlan 701
```

**Como ver una ruta estática:**

`%show run | inc 213.139.0.50 `

inc es el grep de cisco

**Para ver una descripción completa de una ruta o rutas:**

`show running-config | inc 213.139.0`

**Como quitar una ruta estática:**

```
%config t
%no ip route 213.139.0.50 255.255.255.255 62.93.189.50
```

**Como añadir una ruta estática:**

```
%ip route 213.139.0.50 255.255.255.255 62.93.189.50 
%exit
%wr
```

**Modificar un rango de interfaces a la vez**

Entras en el switch como siempre.

Entras en `config t` y se especifica el rango y el comando a ejecutar:

`int range Fa2/0/25-47 no shut`

**COMPROBAR RUTAS EN LA TABLA ARP**

```
routername#sh ip arp | inc 62.93.189.44
Internet  62.93.189.44          122   0006.5bef.7396  ARPA   Vlan990
routername#sh ip arp | inc 62.93.189.45
Internet  62.93.189.45            4   0006.5bef.614a  ARPA   Vlan990
routername#clear arp
```

**LIMPIAR LA TABLA ARP**

> arp es una tabla donde se cache la relación entre MACs e IPs. Si quieres cambias una ip de tarjeta de red con frecuencia puede que
> la tabla no se actualice correctamente y no se enrute correctamente. En ese caso limpias la tabla cacheada:

`routername#clear arp-cache`

**Ver la configuración de un interfaz:**

```
sh run int Gi3/0/9
Building configuration...

Current configuration : 93 bytes
!
interface GigabitEthernet3/0/9
 description backup server
 switchport access vlan 991
end
```

**Mostrar la configuración a partir de la IP:**

`sh ip route 62.93.176.10`

**Crear rutas para pasar un rango o una ip a otro switch:**

```
ip route 213.139.0.201 255.255.255.255 Vlan990 62.93.189.51
ip route 213.139.6.0 255.255.255.192 Vlan994 213.139.5.244
ip route 213.139.6.96 255.255.255.240 Vlan994 213.139.5.244
```

puedes pasar vlans entre los trunks entre los switches (defines un puerto como trunk al otro switch).
switchport trunk allowed vlan 902,907,910,990-994

Las VPNs se pasan a nivel de switch. Se hace por VRF(mpls)

```
routername#sh ip vrf mgmt
  Name                             Default RD          Interfaces
  mgmt                             4589:34000001       Vl69 
```

**Crear una VLAN:**

Logas en el router:

`telnet routername (una contraseña)`

Dentro te haces root

`enable (contraseña de root)`

Crear la vlan: 
Chequeas las vlans que hay creadas:

```
routername#show vlan brief  

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/7, Gi0/13, Gi0/17, Gi0/19, Gi0/24
2    Backup                           active    Gi0/1, Gi0/2, Gi0/3, Gi0/4, Gi0/5, Gi0/6, Gi0/8, Gi0/9, Gi0/10, Gi0/18
3    Management                       active    Gi0/11, Gi0/15
4    Public                           active    Gi0/12, Gi0/14
69   netmng                           active    
100  NAS-INTERNAL                     active    
999  NATIVE-VLAN                      act/lshut 
1002 fddi-default                     act/unsup 
1003 token-ring-default               act/unsup 
1004 fddinet-default                  act/unsup 
1005 trnet-default                    act/unsup 
```

Eliges un numero que este libre y creas la vlan con ese numero:
```
config t
vlan 69
```

Le pones una descripción:
```
name <nombrevlan>
exit
```

Después tienes que pasarla por los trunks a otros switches (donde creas la misma vlan con el mismo numero)
Para eso tienes que ver que puertos son trunks:

```
routername#sh int status

Port      Name               Status       Vlan       Duplex  Speed Type
Gi0/1     NAS_spare.3 BKP    connected    2          a-full a-1000 10/100/1000BaseTX
Gi0/2     Backup             connected    2            full a-1000 10/100/1000BaseTX
Gi0/3     BLA_BKP_SW         connected    2          a-full a-1000 10/100/1000BaseTX
Gi0/4     BLA2_BKP_SW     connected    2            full    100 10/100/1000BaseTX
Gi0/5     SIM.2 BKP net      connected    2          a-full a-1000 10/100/1000BaseTX
Gi0/6     MON.2 BKP net   connected    2          a-full a-1000 10/100/1000BaseTX
Gi0/7     WSH_BKP            notconnect   1            auto   auto 10/100/1000BaseTX
Gi0/8     USH_BKP            connected    2          a-full a-1000 10/100/1000BaseTX
Gi0/9     NAS.3 BKP          connected    2          a-full a-1000 10/100/1000BaseTX
Gi0/10    NAS.4 BKP          connected    2          a-full a-1000 10/100/1000BaseTX
Gi0/11    HFW0.1 MGMT        connected    3          a-full  a-100 10/100/1000BaseTX
Gi0/12    HFW Public to cr11 connected    4          a-full  a-100 10/100/1000BaseTX
Gi0/13    NAS.1              connected    1          a-full a-1000 10/100/1000BaseTX
Gi0/14    HFW0.0 Pub         connected    4          a-full  a-100 10/100/1000BaseTX
Gi0/15    MGMT backup1.3     connected    3          a-full a-1000 10/100/1000BaseTX
Gi0/16    trunk Esvirtual2   connected    trunk      a-full a-1000 10/100/1000BaseTX
Gi0/17    HV0.8 SRV          connected    1          a-full  a-100 10/100/1000BaseTX
Gi0/18    core BKP Net       connected    2          a-full  a-100 10/100/1000BaseTX
Gi0/19    HFW0.2 SRV NET     connected    1          a-full  a-100 10/100/1000BaseTX
Gi0/20    trunk Esvirtual3   connected    trunk      a-full a-1000 10/100/1000BaseTX
Gi0/21    Trunk to hm4.ixmad connected    trunk      a-full a-1000 1000BaseSX SFP
Gi0/22    Trunk to hm3.ixmad connected    trunk      a-full a-1000 1000BaseSX SFP
```

Los tipo Vlan trunk son trunks a otros switches.

Añades la nueva vlan a los trunk:

```
hm0.ixmad#sh run int Gi0/21
Building configuration...

Current configuration : 214 bytes
!
interface GigabitEthernet0/21
 description Trunk to hm4.ixmad
 switchport trunk native vlan 999
 switchport trunk allowed vlan 1-4,69,100
 switchport mode trunk
 switchport nonegotiate
 switchport protected
end
```

```
config t
switchport trunk allowed vlan 1-4,69,100,<numvlan>
exit
exit
```

O puedes añadir la nueva con esta sentencia:

```
routername#config t                          
Enter configuration commands, one per line.  End with CNTL/Z.
routername(config)#int Gi2/0/4
routername(config-if)#switchport trunk allowed vlan add 990,991
```

**Configuracion de un puerto de red con ancho de banda limitado a 2MB de subida y bajada**

```
interface FastEthernet1/0/26
description CUSTOMER-HOUSING
no switchport
ip address 213.139.1.201 255.255.255.252
rate-limit output 2000000 375000 750000 conform-action transmit
exceed-action drop
speed 100
duplex full
storm-control broadcast level 5.00
storm-control multicast level 5.00
storm-control action shutdown
no cdp enable
spanning-tree portfast disable
spanning-tree guard root
service-policy input 2Mbps-in
end
```

**Ver los logs del switch**

`show log`

**Ver el estado del stack**

`show switch`


**Ver y eliminar un vlan**

```
Gi3/0/22
 is1.ixmad#sh run vlan 1099
Building configuration...

Current configuration:
!
vlan 1099
 name NSA-SLB
end

config t
no vlan 1099
```

**Configurar una ACL en el router con access-list**

```
no ip access-list extended acl-system-public-services
ip access-list extended acl-system-public-services
 permit icmp any any echo
 permit icmp any any traceroute
 permit tcp any any established
 permit tcp host 213.139.0.60 host 62.93.189.25 eq 23232  -> del host 0.60 al host .25 en el puerto 23232
 deny   ip any host 62.93.189.25
 deny   ip any host 62.93.189.26
 deny   ip host 195.55.28.17 any
 permit ip any any
```

**Ver resumen interfaces de un switch**

`show interfaces description`

**Poner un puerto en modo trunk para pasar varias VLANS por ese puerto**

```
switchport trunk encapsulation dot1q
switchport mode trunk               

defines las vlans que quieres que pase ese trunk
switchport trunk allowed vlan 993,990
```

**Ver los errores de perdida de paquetes en los puertos de un switch**

`show interfaces | inc CRC `

**STORM CONTROL Y OTROS PARAMETROS**

Parametros para controlar el storm en conexiones a servidores:
- switchport port-security maximum 5 -> maximo 5 macs admitidas en un puerto.
- spanning-tree -> desactivar el spanning tree puede ser arriesgado si existe la posibilidad de que haya un bucle al conectar a un sw.

Estos parametros tienen sentido con puertos a los que esta conectado un servidor que sale a internet, pero no para puertos trunk por los que pasan el trafico de muchos equipos.

```
storm-control broadcast level 5.00
storm-control multicast level 5.00
storm-control action shutdown
```

Ejemplo de la configuración aplicada a uno de los puertos que está conectado como trunk a otro switch:

```
storm-control broadcast level 5.00
storm-control multicast level 5.00
no cdp enable
channel-group 10 mode on
spanning-tree portfast disable
spanning-tree bpdufilter enable
spanning-tree bpduguard enable
```

Importante tener en cuenta que si el interfaz pertenece a un PortGroup hay que aplicar dichos cambios sobre ambos puertos.

**PLANTILLAS PUERTOS CATALYST**

```
interface GigabitEthernet1/0/x
 description Template for Trunking
 switchport
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 999
 switchport trunk allowed vlan <range>
 switchport mode trunk
 switchport nonegotiate
!* No necesario pero mejor no en port-fast
 no spanning-tree portfast
 spanning-tree portfast disable
 storm-control broadcast level 5.00
 storm-control multicast level 5.00
 no cdp enable
 mls qos trust dscp
 udld port
 no shutdown
```

```
interface GigabitEthernet1/0/x
 description Template for Customer Switch
 switchport
 switchport access vlan 999
 switchport mode access
 switchport nonegotiate
!* Proteguer root de bucles, cliente configurar a valor alto de stp
 no spanning-tree portfast
 spanning-tree portfast disable
 spanning-tree guard root
 storm-control broadcast level 5.00
 storm-control multicast level 5.00
 storm-control action shutdown
 no cdp enable
 no mls qos trust dscp
 no shutdown
```

```
interface GigabitEthernet1/0/x
 description Template for Host/Server/Router
 switchport
 switchport access vlan 999
 switchport mode access
 switchport nonegotiate
 switchport port-security maximum 5
 switchport port-security violation restrict
 switchport port-security aging time 2
 switchport port-security aging type inactivity
!*Transicion rapida
 spanning-tree portfast
!No necesario pero mejor
 spanning-tree guard root
!*Si recibe bpdu lo bloquea
! spanning-tree bpduguard enable (global)
!*No envia ni recibe bpdus
! spanning-tree bpdufilter enable (global)
 storm-control broadcast level 5.00
 storm-control multicast level 5.00
 storm-control action shutdown
 no cdp enable
 no mls qos trust dscp
 no shutdown
```

**Ver los detalles de una VLAN:**

```
#show vlan id 100

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
100  NAS-INTERNAL                     active    Gi0/1, Gi0/8, Gi0/15, Gi0/16, Gi0/23, Po1

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
100  enet  100100     1500  -      -      -        -    -        0      0   

Remote SPAN VLAN
----------------
Disabled

Primary Secondary Type              Ports
------- --------- ----------------- ------------------------------------------
```

**GUARDAR LA CONFIGURACION DE UN SWITCH**

Necesitas un servidor tftp al que subir la configuracion del switch.

Una vez lo tengas te logas en el switch:
1. haces una copia de la configuracion que esta en memoria al  al disco de switch: 

`copy running-config startup-config`

2. descargas el fichero que has generado al servidor tftp.

## Balanceador de carga CISCO-ACE

**Configurar sesiones web usando cookies:**

```
sticky http-cookie PHPSESSID <servername>-sticky
  cookie offset 0 length 14
  serverfarm <servername>
```

**Configurar SNAT**

```
interface vlan 567
  nat-pool 5 10.7.162.205 10.7.162.205 netmask 255.255.255.255 pat
service-policy input <nombre-servicio>-internal

policy-map multi-match <nombre-servicio>-internal
  class <servicio>-vip
    loadbalance vip inservice
    loadbalance policy <nombre-servicio>-vip
    loadbalance vip icmp-reply
    nat dynamic 5 vlan 567
```

## Balanceador de carga F5

**Activar bash en linea de comando:**

```
run /util bash
```

Logs:

```
/var/log/ltm
```

**PING simulando un origen distinto:**

```
# ping tcp 80.76.151.212 22 source 10.12.121.54 453
Type escape sequence to abort.
Sending 5 TCP SYN requests to 80.76.151.212 port 22
from 10.12.121.54 starting port 453, timeout is 2 seconds:
!!!!!
```

### NOTES
* Cuando hay algun valor entre simbolos '<>' significa que es un nombre aleatorio que deberias reemplazar con el que te venga mejor. 