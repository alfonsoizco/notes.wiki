##### Indice de contenidos
[Headers](#headers)  

### SYSTEMD

#### How to read live-tail logs of multiple services with journalctl - Tail logs of multiple services

`$ sudo journalctl --follow _SYSTEMD_UNIT=docker.service + _SYSTEMD_UNIT=apache2.service`

**Para espacio ocupado en disco:**

* `df -h ` Te da la informacion de espacio de las particiones montadas
* `du -sh /dir/*` Te da el espacio que ocupa lo que tienes dentro de un dir
* `du -sh /dir `  Para un dir
* `du -s * | sort -n` Te da el tamaño de los ficheros ordenados por su tamaño.

**Sacar el tamaño de cada fichero con una determinada extension y el total de tamaño que suman (-c):**

_du -shc /dir/*.<ext>_

**Ver si algun programa o usuario esta usando un fichero en un directorio:**

`lsof`

http://en.wikipedia.org/wiki/Lsof

**Ver detalles de un fichero**

```
$ stat migracion_arga
  File: «migracion_arga»
  Size: 1890            Blocks: 8          IO Block: 4096   fichero regular
Device: 301h/769d       Inode: 4235303     Links: 1
Access: (0644/-rw-r--r--)  Uid: ( 1000/    izco)   Gid: ( 1000/    izco)
Access: 2008-09-30 10:37:14.000000000 +0200
Modify: 2008-09-16 17:05:41.000000000 +0200
Change: 2008-09-16 17:05:41.000000000 +0200
```

**Crear un archivo con fecha en el nombre:** 

`touch archivo.\`date +%T\` `

**Evitar que en un reboot el sistema pase el fsck a una particion (dev):**
Editas el fichero **/etc/fstab**

```
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
proc            /proc           proc    defaults        0       0
/dev/hda        /media/cdrom0   udf,iso9660 user,noauto     0       0
```
El ultimo valor (pass) valores 1 y 2 dicen que haga un fsck (y el orden) y 
0 para que no lo haga 

**Montar una imagen de disco iso como un sistema de ficheros para poder ver su contenido.**

`mount -t iso9660 -o loop tina/file.iso /mnt/iso`

**Este comando te permite controlar las variables del Kernel. **
Una manera de actuar sobre la configuración del kernel sin modificarlo y re-compilarlo.

`sysctl`

Si haces `ls Ctrl+* ` te lista en una linea todos los ficheros posibles a los que aplicarle el comando ls. 
(puedes hacerlo con otros comando)

### BASH

#### Aliases

`# ~/.bashrc`: Esto se ejecuta cada vez que el usuario ejecuta bash (puede estar logado de antes)

Aliases son comandos inventados que en realidad ejecutan otro comando o sucesion de comandos y lo defines en los ficheros de configuración de la shell que uses.
Por ejemplo: 

```
alias arse='echo culo'
 $ arse
culo
```

Los alias puede estar en `.bashrc` o mejor en su sitio original:

`~/.bash_aliases`

Luego ponemos estos alias para ejecutar comandos mas complejos:

```
alfonso@maquina:~$ cat .bash_aliases
alias vpn='sudo vpnc-connect /etc/vpnc/nsa.conf'
alias vpnoff='sudo vpnc-disconnect'
```

#### Bash shortkeys

* `!!`   = Repetir el ultimo comando.
* `!!:p` = Mostrar el ultimo comando pero no ejecutarlo. 
* `!$`   = El ultimo argumento del ultimo comando. (e.g. rm \!$)
*  `!*`  = Todos los argumentos del ultimo comando.

* `Ctrl+u` vas al inicio de la linea.
* `Ctrl+k` al final.
* `Ctrl+z` Mandar el proceso proceso actual al background. Desconectas de la salida del comando.
* `fg` (foreground) Para volver al proceso pausado:

**CTRL Key Bound**
* Ctrl + a - Jump to the start of the line
* Ctrl + b - Move back a char
* Ctrl + c - Terminate the command
* Ctrl + d - Delete from under the cursor
* Ctrl + e - Jump to the end of the line
* Ctrl + f - Move forward a char
* Ctrl + k - Delete to EOL
* Ctrl + l - Clear the screen
* Ctrl + r - Search the history backwards
* Ctrl + R - Search the history backwards with multi occurrence
* Ctrl + u - Delete backward from cursor
* Ctrl + xx - Move between EOL and current cursor position
* Ctrl + x @ - Show possible hostname completions
* Ctrl + z - Suspend/ Stop the command

**ALT Key Bound**
* Alt + < - Move to the first line in the history
* Alt + > - Move to the last line in the history
* Alt + ? - Show current completion list
* Alt + * - Insert all possible completions
* Alt + / - Attempt to complete filename
* Alt + . - Yank last argument to previous command
* Alt + b - Move backward
* Alt + c - Capitalize the word
* Alt + d - Delete word
* Alt + f - Move forward
* Alt + l - Make word lowercase
* Alt + n - Search the history forwards non-incremental
* Alt + p - Search the history backwards non-incremental
* Alt + r - Recall command
* Alt + t - Move words around
* Alt + u - Make word uppercase
* Alt + back-space - Delete backward from cursor

#### EJECUTAR UN COMANDO Y SALIR DE LA TERMINAL SIN QUE SE MUERA EL PROCESO

`nohup <command> &`

nohup - Lanza un comando independiente de la terminal. Salida a non-tty.

***

**Converger dos ficheros:**

`msgmerge file1 file2 > filenew`

**Modificar un texto en todos los ficheros de un dir:**

`for i in *.html *php; do cat $i | sed 's/textoviejo/textonuevo/g' > tmp/$i; done`

**Volver al path anterior:**

```
pushd
popd

```


**Mover todo lo que hay en el dir actual a otro:**

`mv * /dirdestino/`

#### PERMISOS (CHMOD/CHOWN/CHGRP)

**Copiar los permisos y dueños (solo permisos y dueños) de un fichero a otro:**

`chmod --reference <reference-file> <target-file>`

**Cambiar dueño a un fichero o dir:**

`chown owner file/dir`

**Cambiar grupo a un fichero o dir:**

`chgrp group file/dir`

Cambiar dueño a todo lo que hay dentro de un dir:

`chown -fR owner dir`
`chown -fR owner *` A todo lo que hay en el dir actual

#### WHICH

**Busca un programa o comando en la maquina pero te devuelve el path a donde esta.**

`which programname`

#### FETCH
**Coger un fichero desde internet:**

`fetch http://www.url.com/file`

**Ver contenido de ficheros:**
* cat : muestra el contenido de un fichero, nada mas.
* head : muestra las primeras lineas de 1 fichero.
* tail : muestra las ultimas lineas de un fichero

Estos programas se pueden combinar con otros para trabajar sobre 
ficheros grandes.

Pasar el contenido del fichero con cat al programa wc (word count: cuenta palabras)

`cat file | wc -1`

`cat file | perl -nle \'$_ =~ s/\r//;; print \'`


***

**Contar numero de ficheros en un dir:**

`ls -1 | wc -l`

ls -1 es que ponga la salida en 1 columna. 
Lo pasas a world count -l para contar lineas.

**Pasar a perfil root pero mantener los datos de tu perfil:**

`su -m `

**Ejecutar un comando como otro usuario:**

`su -l user -c command`

**Ver el nombre de la maquina en la que estoy:**

`hostname`

**Sincronizar dos directorios o ficheros:**

`rsync -avC /path/del/directorio/1/. path/del/directorio/2/.`

-C: Que ignore el dir de CVS.

**Buscar viejos comandos en la shell:**

`Ctrol + r` y escribes el inicio y te lo busca

**Copiar todo lo que hay dentro de un dir a otro:**

`cp -rvp dirorigen /dir/destino/`

* v: es view, para mostrar cada fichero que mueve.
* p: es para mantener la fecha y otros datos.
* i: interactivo

**Copiar en modo backup**

Preservar dueños y atributos de los ficheros:

`cp -rp /var/www/ /path/to/flash/disk/`

* -p - same as --preserve=mode,ownership,timestamps
* --preserve[=ATTR_LIST] preserve the specified attributes (default: mode,ownership,timestamps), if possible additional attributes: context, links, xattr, all

### AWK

Hacer un sumatorio con los valores de la columna 5 y dividir el total entre 1024 y 1024:

`ls -lh php*; ls -l php* | awk '{ SUM += } END { print SUM/1024/1024 }'`

Hacer un promedio:
`cat /export/home/user/report_ps_clam | awk '{ cpu +=  } END { print cpu/NR }'`

`awk '{ total +=  } END { print total/NR }' <yourFile>`

* NR es el numero de filas.

Imprimir todas las columnas excepto la primera columna:

`awk '{for (i=2; i<NF; i++) printf $i " "; print $NF}'`

Imprimir los valores cuando en la primera columna el valor sea superior a 524288000:

`awk  '{ if ( > 524288000)  print " "; }'`

Imprimir la salida en una sola linea en vez de en una lista:

`awk '{print "-p "}' ORS=' '`

* ORS=' ' -> Separado por un espacio.

Dividir un fichero en varios ficheros en base a una cadena de texto:

`awk '/ENDMDL/{i++}{print > "file.pdb."i}' file`

### SCP

Copiar todo lo que hay dentro de una carpeta local a la carpeta otro servidor:

`scp -r folder user@server.name:/folderdestino/`

**Copiar desde tu maquina lo que hay en un servidor:**

`scp -r "server:/dir\ word1\ word2" .`

Limitar el ancho de banda:

`scp -l 100`

* El valor es en KB/s.

### DECLARE

Una funcion que declara el tipo de variable convirtiendo su contenido ese tipo.
```
declare -i num_quota
num_quota=$(echo $quota | cut -d":" -f2 | /usr/bin/tr -d '[[:space:]]' | awk '{print int($1+0.5)}')
```

* -i interger
* -a array

Mas info en: http://www.linuxconfig.org/Bash_scripting_Tutorial


### FIND

**Busca en /var/log/apache/ todos los ficheros con mas de 7 dias de antigüedad y los comprimes.**

`find /var/log/apache -mtime +7 -exec bzip2 {} \;`

**Reemplazar texto en todos los ficheros .php de un sitio:**

`for file in `find . -name "*.php"` ; do mv $file $file.orig ; sed 's/ STRING / REPLACEMENT /' $file.orig > $file ; done`

`find /mail/vhosts -maxdepth 7 -type d -name cur -mtime -180 | wc -l`

* -maxdepth 7 -> numero max de directorios de profundidad en el arbol de dirs de 7 
* -mtime -180 -> fechas que se hayan modificado en los ultimos 180 dias

`find doms -type f -maxdepth 2 -not -name *.bak* -not -name .tmp | wc -l`

**Now, how can I go about removing these *.old files? One way is to use the -exec switch and have it call the rm command like so:**

`find . -name "*.old" -exec rm {} \;`

**Puedes quitar las " en el nombre cuando uses * si lo escapeas \* **

`find . -name \*.old -delete`

find no sigue enlaces simbolicos salvo que incluyas -follow.

**Buscar por permisos. Busca aquellos ficheros .php que tengan el grupo con permisos escritura:**

`$find /var/www2/ -name "*.php" -type f -perm -g+r -exec ls -l {} \;`

**Buscar todos los directorios de primer nivel en los que el grupo y others no tienen permisos de escritura y ponerle permisos:**

`/bin/find /data/dir/ -maxdepth 1 ! -perm -go+w -type d -exec chmod -R 777 {} \;`

That will recursively search the current directory for symlinks to /particular/folder. Note that it will only find absolute symlinks. 

A similar command can be used to search for all symlinks pointing at objects called "folder":

find . -lname /particular/folder

**Buscar ficheros modificados en la ultima hora:**

`find /var/log/cricket/ -type f -cmin -60 -ls`

**Buscar pero excluyendo un directorio:**

`find  /www/vss_mtgtv/ -maxdepth 3 -name .snapshot -prune -o -name uploads -type d -print`

*  -name .snapshot -prune -o <- excluir .snapshot
*  -print para imprimir el resultado.

**Forzar find a parar tras el primer encuentro: (cuidado que no parece funcionar muy bien)**

`-quit`

**Buscar los enlaces simbolicos que apuntan a un path:**

`find . -lname /path/dir`

**Excluir en la búsqueda una lista de nombres contenidos en un array.**

```
EXCLUDEDDBB=("davidb" "db_test" "mysql")

exclude_db=$(printf " -not -name \"%s*\"" "${EXCLUDEDDBB[@]}")
exclude_db=${exclude_db:1}
echo "find /db/disk1/backup/$INSTANCE/ -name \"*.gz\" $exclude_db -type f -ctime -1 -exec cp {} $SHARED_VOL \\;" | sh 2>> $LOG
```

### SEQ (secuencia)

sumar de 1 + 2 + ... +30:

`seq -s "+" 1  30 | bc`

Para hacer loops en base a numeros:

`for i in $(seq 5)`

Puedes especificar el numero de inicio y fin:

`seq 5 10`

O que cuente en incremental:
`seq 5 2 10` -> de 5 a 10 de 2 en 2

### DATE

**Pata convertir de UNIX timestamp a un formato legible:**

`% date --date=@1102439250 +%D`


### TR

Te permite reemplazar texto en una linea o fichero.

Quitar espacios, en este ejemplo es entrada por pipe y salida a shell: 

`tr -d '[[:space:]]'`

Si quieres unir varias lineas en 1 separados por comas:

`tr "\\n" ","`


### CUT

**Te sacara del fichero los primeros 5 caracteres de cada linea.**

`cut -c1-5 file.txt`

**Te saca cada fila entera excepto los primeros 5 caracteres.**

`cut -c5- file.txt`

**Te saca del carácter 1 al 5 y del 15 al 20 de cada linea.**

`cut -c1-5,15-20 file.txt`

**Asi sacas el mes actual:**

`date | cut -c5-7`

**sacar te un string del carácter 4 al 22:**

`cut -b4-20 `

**Delimitar un string por ":" e imprimir el primer tramo:**

`cut -d":" -f1`


### SPLIT

Dividir el fichero slapcat.ldif en ficheros de 3 MB con nombre "piece_" ordenados alfabeticamente en 3 letras. ejemplo: piece_aaa, piece_aab, etc

`forsplit -b 3m -a 3 slapcat.ldif piece_`

Como dividir un fichero con muchas lineas en varios ficheros con 6 lineas en cada fichero:

`split -l6 /tmp/test.lst /tmp/test.lst_`

Generara estos ficheros:
/tmp/test.lst_aa  /tmp/test.lst_ab  /tmp/test.lst_ac

### GREP

**Busca en todo el directorio y subdiretorios desde donde estoy un texto y muestra una lista de los ficheros.**

`grep -laR texto *`

**Busca en todo el directorio y subdiretorios desde donde estoy un texto y muestra una lista de los ficheros, localización del fichero e imprime la linea de texto donde está.**

`grep -aR texto *`

**Buscar el numero de coincidencias de una reg-exp (util para sacar estadisticas de logs)**

`grep -c reg-exp`

**Contar el numero de ficheros totales dentro de una jerarquía de dir/files excluyendo lineas vacias y ficheros que empiezan por . :**

`$ ls -R | regrep -v "^./|^$" | wc -l`

* ls -R hace un ls recursivo. Lista dirs y ficheros que haya dentro.
* egrep -v "^./|^$" muestra todo lo que no sea linea vacía o que empiece con ./

**Para hacer grep que busque varios parámetros bajo condicion OR:**

`egrep '(pattern1|pattern2)'`

**Cojer la linea donde buscas un pattern y la posterior:**

`grep -A 1 pattern file`

**para quedarse con las ip's que hay en un archivo ASCII, una por linea quitando todo lo demás y sin repetir:**

`grep  '[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}' archivo_con_ips.txt | tr -s ' ' '\n' |sed  's/[^[:digit:]\|\.]//g' | grep -v ^$ | sort -u`

**Evaluar si encuentra algo(devuelve boolean) en un string:**

```
echo "texto" | grep -Eq "regexp " 
if [ $? -ne 0 ]
then
    echo "encontrado"
fi
```

**Leer fichero quitando los comentarios #:**

`grep -v "^#" config | uniq | sed '/^$/d'`

### SED

http://sed.sourceforge.net/sed1line.txt
http://main.rtfiber.com.tw/~changyj/sed/

**Para poder ejecutar expresiones regulares (expreg) en un sed utiliza -E:**

`sed -E 's/[^:]+://'`

Busca cualquier cosa que no sea : y termina en : por vacio.

**Remplazar una linea en blanco por "ars"e y una linea en blanco (bloque de texto):**
```
sed "s/^$/arse \\
/"
```

**Imprimir la ultima linea:**

`sed -n '$p'`

`Eliminar lineas vacias:`

`sed '/^$/d'`

Eliminar saltos de linea y tabulaciones:

`sed -e '/[\t\n\r]*/d`

Convertir saltos de linea en espacios (o comas o lo que sea). Actua como un filtro o puede tener c/l args
de todos los comandos.

`$ alias nl2space="perl -ne 'push @F, \$_; END { chomp @F; print join(qq{ }, @F) , qq{\n};}' "`

**nueva linea a espacio**

`alias nl2space="perl -ne 'push @F, \$_; END { chomp @F; print join(qq{ }, @F) , qq{\n};}' "`

`Reemplazar algo dentro de un fichero (inline/overwrite)`

`sed -i "s/loquesea//g" file.txt`

**Eliminar las 2 primeras lineas y la ultima de un fichero:**

`sed -i '1,2d;$d' file.txt`


### FICHEROS COMPRIMIDOS (TAR, GZ, BZ)

Ficheros tar: empaquetar y listar
**Empaquetar todo lo que hay en el dir a un nuevo fichero tar:**

`tar -cf file.tar dir/*`

**Comprimir un fichero:**

`tar -czvf file.tar.gz dir/`

* crea el file.tar.gz en el que empaqueta y comprime el directorio dir/

**Listar todos los ficheros de un fichero tar:**

`tar -tvf file.tar`

* La t es de test. Si lo sustituyes por **x** extrae.
* -tzvf o -xzvf para extraer- La z es por si esta comprimido. 
* Como ficheros file.tar.gz

**Extraer y descomprimir:**
Si es un fichero tar se puede extraer con:
`tar -x`

**Si es un fichero tgz es "empaquetado" y comprimido**

`tar -xzvf file.tgz`

**Si es un fichero empaquetado y comprimido con bz2:**

`tar -xjvf file.tar.bz2`

**Ver el contenido de un fichero tar.bz2:**

`tar -jtvf file-name.tar.bz2`

**Si es zip:**

`unzip file`

**Crear un fichero tar vacio:**

`tar --create --file=empty-file.tar --files-from=/dev/null`

**Añadir ficheros a un tar existente:**

`tar --append --file=file.tar file-from-add.txt`

**Extraer el contenido de un tar.gz en un directorio especifico:**

`tar -xzvf /path/to/file.tar.gz -C /path/dir`

`Extraer un fichero concreto de un tarball:`

`tar -xvf <tarball.tar> <path/to/file>`

example:

`tar -zxvf config.tar.gz etc/default/sysstat`

* Para preservar los permisos en los ficheros al comprimir y descomprimir tienes que añadir la opcion **"-p"** en compresion y descompresion.

Creas un fichero tar y por ssh lo colocas a otra maquina. Con lo que no dejas nada en la maquina local. Dejas el fichero tar creado en la otra maquina:
```
tar -cjv -O <directorio> | ssh <user>@<machine> "cat > <directorio>.tar.bz2"
tar -cjv -O <directorio> | ssh <user>@<machine> "tar -xjv -C tmp"
```

En vez de a otra maquina a otro sitio del equipo:

`tar -cjv -O <directorio> | tar -xjv -C /tmp`

**Comprimir y enviar el fichero comprimido a otra maquina directamente. Sin comprimirlo primero en tu maquina y luego pasarlo. Asi ahorras espacio en la maquina de origen. **

`time tar -cf - </path/dir> | gzip -c | ssh <user>@<server> "cat > </dst/path/dir>.tar.bz2"`

* `time` -> command para ver cuanto tarda.
* `cat > </dst/path/dir>.tar.bz2` -> se ejecuta en la maquina de destino y lo que hace es cojer el flujo de info (el fichero comprimido) y lo vuelca en un fichero.

**Exportar un fichero comprimido desde un servidor a otro con ssh**

`tar c /path/file | bzip2 | ssh -p 22 <username>@<host> "cat > file.tar.bz2"`

#### strings

**Leer dentro de un fichero compilado .so o binario**

`strings /usr/local/libexec/apache/libphp4.so`

Extrae los strings de ese fichero (en su mayoria paths de configuración) 

### AUTENTIFICACION UNIX(PAM) CON LDAP O RADIUS

http://www.linuxhomenetworking.com/wiki/index.php/Quick_HOWTO_:_Ch31_:_Centralized_Logins_Using_LDAP_and_RADIUS

Habilitar esta linea (el resto comentar) en `/etc/pam.d/sshd`

`auth            required        pam_radius.so           try_first_pass conf=/etc/radius.conf`

Y en ese fichero metes los servidores de autentificación:

`less /etc/radius.conf`

```
<radiusserver1>:1645 arsecret 1 1
<radiusserver2>:1645 arsecret 1 1
<radiusserver3>:1645 arsecret 1 1
```

### CMD PROCESOS

#### PSTREE
Muestra los procesos en árbol por orden de arranque (siguiendo los runlevels) y en branches los procesos lanzados por procesos (dependientes)

pstree [pid or username]
* -l: long
* -p: muestra el PID de los procesos
* -u: muestra el dueño de los procesos.

ver los procesos del usuario alfonso

`pstree alfonso`

#### PS
Ver procesos de usuario alfonso con detalle:

`ps -U alfonso -lf`

Ver detalles de 1 proceso:

`ps -p 2991 -lw`

Ver todos los procesos con información extendida:

`ps -elf`

Listar los procesos con unas opciones (columnas) concretas:

`ps -eo pid,tt,user,fname,tmout,f,wchan`

Imprimir los IDs de los procesos del programa syslogd:

`ps -C syslogd -o pid=`

Ver todos los procesos y los threads:

`ps -eLf`

Ver los procesos y threads de la aplicación rhythmbox:

`ps -Lf -C rhythmbox`

#### FUSER
ver el PID de proceso que esta usando este fichero:

`fuser /tmp/.esd-1000/socket`

Matar el proceso que accede a un fichero:

`fuser -k /tmp/.esd-1000/socket`

Muestra todos los procesos que están accediendo a ese directorio:

`fuser -m /path/mount`

Matar todos los procesos que estan accediendo a la partición montada en /home:

`fuser -km /home`

#### LSOF
List ficheros abiertos. Por defecto lista todos lod cicheros abiertos por todos los procesos activos. 

Lista solo los ficheros abiertos por un usuario:

`lsof -u username`

Ver unicamente sockets abiertos y los procesos que los han abierto:

`lsof -U`

Listar los sockets abiertos por procesos de alfonso:

`lsof -a -U -u alfonso`

Listar todos los ficheros de red IPv4 (sockets) usados por el proceso con el PID 1234:

`lsof -i 4 -a -p 1234`

Ver todos los procesos que estan escribiendo en disco:

`lsof | grep -e "[[:digit:]]\+w"`

#### PMAP
Detalles del proceso como librerias que esta usando, posición en memoria, variables de ejecucion, etc

`pmap -d <pid>`

### MATAR PROCESOS
pkill <name proc>
killall <name proc>

#### PGREP
Encontrar procesos por nombre de fichero

`pgrep  <name>`

Lista los pids:

`pgrep -l <name>` 

Informacion del proceso a través el fs:

`/proc/<pid>/`


***

**Matar un proceso que ha estado corriendo mas de una semana:**

`$ find /proc -user myuser -maxdepth 1 -type d -mtime +7 -exec basename {} \; | xargs kill -9`


**Convertir un fichero de texto formato windows a UNIX**

Esto es muy util con los saltos de carro de windows:

`dos2unix file.txt`

Tambien te permite convertir a otros formatos (MAC, ISO, etc)

**Hacer un loop en 3 servidores. Te conectas a cada servidor por ssh (no password porque tienes la cable publica exportada a las maquinas) y haces un exim -bpc (para ver la cantidad de correo enclado por exim)**

`$ while true ; do sleep 5; for i in host1 host2 host3; do ssh $i "hostname; exim -bpc"; done; done`

**Crear un fichero de 10 MB:**

`dd if=/dev/zero of=/home/izco/DOWNLOAD/bigone.txt bs=1M count=10 conv=ascii`

**CONVERTIR UN MENSAJE DE UNIX FORMAT A DOS Y VICEVERSA**

este paquete te permite convertir de un formato a otro.

`aptitude install tofrodos`

para pasar de unix2msdos

`todos -u fichero`

#### HTOP

Este comando es un top que te muestra la carga por CPU. Ademas lo hace de forma grafica con lo que resulta mas rapido.

#### Gestion de librerias. ldd

1. Si instalas un paquete y te dice que no encuentra una libreria localizacala con `locate`.

2. Despues puedes ver si el ejecutable que falla no encuentra la libreria con:

`ldd <pathEjecutable>` - Ahi te lista las librerias que necesita el ejecutable y si no encuentra alguna.

3. Ejecutas este comando para que el OS relinque las librerias que hay en el sistema:

`ldconfig`

#### LS

* `ls -d */` -> listar únicamente directorios.
* `ls -1` -> es que ponga la salida en 1 columna. 
* `ls -l` -> Long.
* `ls -la` -> te muestra los ficheros ocultos tambien.
* `ls -lt` -> Mostrar ficheros ordenados por fecha.
* `ls -R` -> Hace un ls recursivo. Lista dirs y ficheros que haya dentro.

#### COPIAR Y PEGAR UN FICHERO GRANDE

Lo que haces es comprimir el fichero con gzip y lo pasas a base64 para que sea copiable.

1. `cat ems.html | gzip | base64`
2. Lo copias.
3. Despues te vas a donde quieres compiarlo y haces le paso inverso, decodificarlo de base64 a gzip y descomprimirlo. En realidad abres un pipe para copiar el contenido de tu buffer y lo redireccionas al fichero que quieres:

`(base64 -d | gunzip) << EOF > /tmp/ems.html`

4. Pegas el contenido, un salto de liena y pegas EOF.


#### DIFF: COMO GENERAR UN FICHERO PATCH Y APLICARLO

Generar el diff:

`diff -cB file.current file.new > file`

#### LESS

Como ir a una linea especifica:

`less +100g bigfile.txt`

Como mostrar el numero de linea:

`less -N fichero`

Como hacer busquedas en case insensitive:

`less -i fichero`

Ir al inicio del documento:

`"Home"`

#### GRC

The General Colorizer tool añade color a la salida de cualquier comando para hacerlo mas facil de leer. 

`grc cat /var/log/syslog`

**VER EL NUMERO DE CPUS**

`# cat /proc/cpuinfo | grep -c "^processor"`

#### CHECKSUM

Para averiguar si dos ficheros son iguales.

```
cksum file1
cksum file2
```

Tienen que darte el mismo valor.

#### RDESKTOP

Opciones para conectar en una LAN por resktop exportando una carpeta local y habilitando el sonido.

`rdesktop -5 -K -g "1152x864" -r disk:home=/home/alfonso/windows -r sound:on -x l 192.168.100.153`

#### PV: PIPE VIEWER

Es un programa que se inserta entre 2 pipes y te muestra informacion sobre la cantidad de 
datos que pasan a traves de el. Nada mas:

`pv -options input.file | command1 | pv -options > output.file`

Copiar un fichero mostrando el progreso:

`pv file1 > file2`

Pasar un fichero a traves de una conecion con netcat y mostrar el progreso:

`cat backup.iso | pv -b | nc -l 3333`

Mostrar cuantas veces por segundo /testpage.html ha sido accedida, de acuerdo a los access log. 

`sudo tail -f /var/log/apache/access.log | grep "/testpage.html" | pv -lr >/dev/null`

#### TRUNCAR UN FICHERO GRANDE A TAMAÑO 0:

`cat /dev/null > largefile.txt`
