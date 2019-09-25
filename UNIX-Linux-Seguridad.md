### OpenSSL

**Encriptar un fichero tar con openssl**

`$ openssl des3 -salt -in unencrypted-data.tar -out encrypted-data.tar.des3`

El comando encripta el fichero unencrypted-data.tar con la contraseña que elijas. El resultado es el fichero encrypted-data.tar.des3

***

**Paquete para chequear la integridad del sistema (hacking diagnostic)**

`chkrootkit -q`

http://www.chkrootkit.org/

### PGP (Pretty Good Privacy) 

PGP es un sw de encriptacion y dencripatacion que sirve para diferentes fines:
* Encriptar mails.
* Encriptar ficheros.
* Encriptar discos duros.
* Crear firmas digitales.

Funciona con asymmetric cryptography. (http://en.wikipedia.org/wiki/Asymmetric_key_encryption)
Es decir, con pares de contraseña publica y privada. El mensaje es encriptado con la clave publica 
(que esta compartida en algun servidor pgp o enviada por el interesado) y el mensaje solo puede ser desencriptado
con la clave privada.

Tambien se usa para firma digital. Firmas algo con la clave privada y pueden consultar la publica para 
que les de on ok de que el mensaje es tuyo.

Por lo tanto alguien quiere enviarte un email encriptado. Coje tu clave publica (de un servidor pgp
 o que se la has mandado tu antes) y encripta el mensaje:

Para buscar la clave publica en los servidores pgp:
```
gpg --search-keys anthony s
gpg: buscando "anthony st" de hkp servidor subkeys.pgp.net
(1)     Anthony S <anthony@sudominio.org>
        Anthony S (Systems) <anthony@dominio.net>
          1024 bit DSA key 1FB00930, creado: 2002-05-24
Keys 1-1 of 1 for "anthony s".  Introduzca número(s), O)tro, o F)in > f
Introduzca número(s), O)tro, o F)in > F
```

Para ver que claves publicas tienes:

`gpg --list-keys` 

```
/home/i/.gnupg/pubring.gpg
-----------------------------
pub   2048R/EA66B22D 2005-08-25
uid                  Marc (Systems Administrator) <marc@dominio.net>
sub   2048R/ACD69EA3 2006-12-11

pub   1024D/C482BFD3 2007-06-11
uid                  Alfonso (Systems Administrator) <alfonso@dominio.net>
sub   2048g/D85B7F97 2007-06-11
```

Para importar una clave publica desde un servidor PGP

`gpg --recv-keys key IDs (alfonso)`

Coger una clave publica de ripe:

`gpg --keyserver ripe.net --recv-keys 4A09E5AA`

Para importarla desde un fichero:

`gpg --import Pablo\ R\ public\ key.txt`

Para encriptar y dejar el fichero en modo ASCII
 
`gpg -ae /tmpssh/file`

Para desencriptar:

`gpg -d passwd_tina4.txt `

Para crear tu par de contraseñas (Pub/Pri)

`gpg --gen-key` 

Para editar tus contraseñas:

`gpg --edit-key alfonso`

Para exportar tu contraseña publica a un fichero:

`gpg -a --export alfonso`

Listar las claves privadas:

```
gpg -K
/home/izco/.gnupg/secring.gpg
-----------------------------
sec   1024D/C482BFD3 2007-06-11
uid                  Alfonso I (Systems Administrator) <alfonsoi@dominio.net>
ssb   2048g/D85B7F97 2007-06-11
```

Exportar las claves privadas a un fichero:
 
`gpg --export-secret-keys --output /home/i/alfonso_priv_key.gpg`

Para encriptar una carpeta entera:

`gpg-zip -c -o file.gpg dirname`

Para desencriptarla:

`gpg-zip -d file.gpg`

Reference: http://en.wikipedia.org/wiki/Pretty_Good_Privacy


### Permisos en UNIX/Linux

El sistema UNIX posee un medio sencillo para controlar quién puede acceder o no a sus ficheros.

Existen tres clases diferentes de usuarios de un fichero y tres modos diferentes de acceso al fichero. Estas tres clases de usuarios figuran en la siguiente tabla:

**CLASE DE USUARIO EXPLICACION**

PROPIETARIO 
Usuario que ha creado el fichero. El propietario tiene capacidad de controlar quien puede acceder al fichero.

GRUPO 
Grupo de usuarios, normalmente relacionados por un departamento o función. Un usuario de este tipo puede acceder al fichero, pero no puede cambiar quien puede acceder al fichero.

OTROS 
Cualquier otro usuario del sistema. Estos usuarios pueden únicamente acceder al fichero si tienen
permiso para ello.

Para cada una de las tres clases de usuarios existen 3 modos de acceso diferentes. 

**MODO FICHERO ORDINARIO FICHERO DIRECTORIO**
* LECTURA (r) Permite examinar el contenido del fichero. Permite listar los ficheros contenidos en el directorio.<7td>
* ESCRITURA (w) Permite cambiar el contenido del fichero. Permite crear y borrar ficheros.
* EJECUCION (x) Permite ejecutar el fichero como un comando. Permite buscar en el directorio.

**1. ESPECIFICACIÓN DE LOS PERMISOS**
Para especificar quién puede tener acceso a los ficheros y qué permisos tiene, es necesario designar leer (r),  escribir (w) y ejecutar (x) para cada uno de los tres grupos de usuarios: propietario, grupo y otros.

Estos permisos tienen que ponerse en el mismo orden que aparecen 
cuando se utiliza el comando ls -l ó ll ; es decir:

```
rwx rwx rwx
| | |
| | | permisos para otros usuarios
| |
| | permisos para el grupo de usuarios
|
| permisos para el usuario propietario

```

Siempre que esté presente una letra (r, w ó x), quiere decir que el usuario correspondiente tiene el permiso especificado; pero cuando en su lugar aparece un guión (_), el usuario no tiene el permiso correspondiente.

**2. CAMBIO DE PERMISOS : COMANDO chmod**
El comando chmod (change mode) se utiliza para cambiar los permisos de un fichero ordinario y de un directorio.

Existen dos formas de cambiar los permisos. Se pueden cambiar teniendo en cuenta los permisos existentes (modo simbólico), o se pueden asignar permisos independientemente de los ya existentes (modo absoluto).

**2. 1. MODO SIMBÓLICO**
Cuando se utiliza el modo simbólico se pueden añadir o quitar permisos a los ficheros y directorios. 
El formato del comando chmod simbólico es:

`chmod [who] código-operador permisos fichero`

**who **Tipo de usuario. Puede tener los siguientes valores:
* u : propietario del fichero
* g : grupo del que el propietario es miembro
* o : usuarios clasificados como otros
* a : todos los usuarios del sistema (propietario, grupo y otros)

código-operador Indica la operación que se va a realizar:
+ : añadir permisos
- : quitar permisos

permisos Tipo de permiso:
r : permiso de lectura

w : permiso de escritura

x : permiso de ejecución

fichero Nombre de fichero o directorio.

Por ejemplo, supongamos que el fichero mary tiene los siguientes permisos: rwx r_ _ r_ _ y supongamos que queremos dar al grupo de usuarios y al resto
de los usuarios del sistema, el permiso de ejecución; entonces pondríamos:

chmod go +x datos

2. 2. MODO ABSOLUTO

El modo absoluto se especifica con 3 dígitos numéricos; 
cada número representa los permisos de cada tipo de usuario. 
Estos dígitos se obtienen, para cada clase de usuario, 
a partir de los valores siguientes:

4 : permiso de lectura

2 : permiso de escritura
1 : permiso de ejecución.
Así tendremos:

0 : ningún permiso

1 : permiso de ejecución
2 : permiso de escritura
3 : permiso de ejecución y escritura (1+2)
4 : permiso de lectura
5 : permiso de lectura y ejecución (4+1)
6 : permiso de lectura y escritura (4+2)
7 : permiso de lectura, escritura y ejecución (4+2+1)
La sintaxis para el comando chmod absoluto es:

chmod modo fichero
modo Son 3 dígitos numéricos. Cada uno de ellos corresponde 
a los permisos de cada tipo de usuario.
fichero Nombre de fichero o directorio.

Por ejemplo:

chmod 777 datos

concede permisos de lectura, escritura y ejecución sobre 
el fichero datos, a todos los usuarios. 

### DETECTAR UN DoS

Los hackers establecen un alto numero de conexiones simultaneas contra el puerto hasta alcanzar el máximo numero de conexiones permitidas.

El numero de conexiones esta controlada por un modulo de kernel llamado `ip_conntrack iptables`.

Para diagnosticar estos ataques puedes mirar este fichero que es el contador de conexiones:

`cat /proc/sys/net/ipv4/netfilter/ip_conntrack_count`

Para ver la tabla entera de conexiones (con la info de donde vienen las conexiones)

`cat /proc/net/ip_conntrack`

Para ver la capacidad del máximo numero de conexiones:

`cat /proc/sys/net/ipv4/netfilter/ip_conntrack_max`

http://timanovsky.wordpress.com/2009/04/10/tuning-linux-firewall-connection-tracker-ip_conntrack/

### SUDO

Poner sudo en debug mode:

`/etc/sudo.conf`

`Debug sudo /var/log/sudo_debug all@warn,plugin@info`

`less /var/log/sudo_debug`