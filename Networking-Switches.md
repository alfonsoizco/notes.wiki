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
%telnet is1.mad.es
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
is1.mad#config t
Enter configuration commands, one per line.  End with CNTL/Z.
is1.mad(config)#int FastEthernet2/0/45
is1.mad(config-if)#switchport access vlan 701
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
ar11.ixmad#sh ip arp | inc 62.93.189.44
Internet  62.93.189.44          122   0006.5bef.7396  ARPA   Vlan990
ar11.ixmad#sh ip arp | inc 62.93.189.45
Internet  62.93.189.45            4   0006.5bef.614a  ARPA   Vlan990
ar11.ixmad#clear arp
```

**LIMPIAR LA TABLA ARP**

> arp es una tabla donde se cache la relación entre MACs e IPs. Si quieres cambias una ip de tarjeta de red con frecuencia puede que
> la tabla no se actualice correctamente y no se enrute correctamente. En ese caso limpias la tabla cacheada:

`cs0.ixmad#clear arp-cache`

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

