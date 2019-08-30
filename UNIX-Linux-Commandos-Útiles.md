**Para espacio ocupado en disco:**

* `df -h ` Te da la informacion de espacio de las particiones montadas
* `du -sh /dir/*` Te da el espacio que ocupa lo que tienes dentro de un dir
* `du -sh /dir `  Para un dir
* `du -s * | sort -n` Te da el tamaño de los ficheros ordenados por su tamaño.

**Ver si algun programa o usuario esta usando un fichero en un directorio:**

`lsof`

http://en.wikipedia.org/wiki/Lsof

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

**Bash shortkeys**

* `Ctrl+u` vas al inicio de la linea.
* `Ctrl+k` al final.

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

**Cambiar dueño a un fichero o dir:**

`chown owner file/dir`


**Cambiar grupo a un fichero o dir:**

`chgrp group file/dir`


Cambiar dueño a todo lo que hay dentro de un dir:

`chown -fR owner dir`
`chown -fR owner *` A todo lo que hay en el dir actual

**Busca un programa o comando en la maquina pero te devuelve el path a donde esta.**

`which programname`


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


### SCP

Copiar todo lo que hay dentro de una carpeta local a la carpeta otro servidor:

`scp -r folder user@server.name:/folderdestino/`

**Copiar desde tu maquina lo que hay en un servidor:**

`scp -r "server:/dir\ word1\ word2" .`

### FIND

**Busca en /var/log/apache/ todos los ficheros con mas de 7 dias de antigüedad y los comprimes.**

`find /var/log/apache -mtime +7 -exec bzip2 {} \;`
