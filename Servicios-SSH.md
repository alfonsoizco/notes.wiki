Ejecutar las X de un servidor en un cliente.
http://tldp.org/HOWTO/Remote-X-Apps-6.html

Para poder hacer esto necesitas varias cosas instaladas en el servidor:

* x11-common - X Window System (X.Org) infrastructure
* xutils     - X Window System utility programs
* xauth      - a tool for controlling access to the X session
* xbase-clients

**Buenas practicas de seguridad en ssh:**
http://www.howtoforge.com/ssh-best-practices

**Acceder a traves de tuneles ssh:**

Acceder a servidores dentro de una NSA con herramientras gráficas
de tu propia máquina (p.ex. mysql-query-browser y mysql-administrator)

Configurar dos túneles, uno en mi propia máquina y otro en el jumphost.

En jumphost:

`ssh -L 3306:localhost:3306 root@server -N`

- En tu máquina:

`ssh -p 23232 -L 3306:127.0.0.1:3306 username@jumphost`

Una vez hecho esto, configuramos la conexión de mysql-query-browser
para que se conecte a 127.0.0.1 con el user/pass del servidor de  mysql de la nsa.

### Crear un tunel SSH para salir a internet por un servidor remoto:

`ssh -D 8888 -f -C -q -N user@server`

Abres el puerto local 8888 en tu maquina para que redirija todo el trafico comprimido al
servidor. Luego tienes que configurar tu navegador con proxy al puerto 8888. Pero tienes que
configurar el proxy como SOCK. no como proxy http

### Dar acceso sin contraseña a un usuario:

Creas la cuenta de usuario en la maquina Origen y en la de Destino.
En la maquina O, logado como el usuario, generas el par de claves publica/privada de ssh:

`ssh-keygen -t dsa`

Te pide un sitio donde poner las claves ~/.ssh/

No le pones passphrase (vacio para que no te lo pida cada vez que loges)

Una vez generadas las contraseñas necesitas copiar la publica a un fichero con este nombre:

`cp ~/.shh/id_dsa.pub ~/.shh/authorized_keys`

Tienes que copiar la cable publica en el mismo sitio en la maquina D.

`~/.shh/authorized_keys`

(Nota: ssh no funcionara si el dueño de ~/.shh/authorized_keys no es el usuario o alguien 
a parte de el tiene permiso de escritura.)

### SSH KEY EXCHANGE

Generar una llave rsa en el servidor desde el que te conectaras al otro (iniciar conexion ssh)

`$ ssh-keygen -t rsa`

(acepta los valores por defecto cuando te pregunta)


Deberias dejarlo vacio en el pass-phrase.

Copiar la parte publica de la llave desde el sercidor donde has generado las claves a el servidor de destino.

Crear el fichero authorized_keys en el servidor donde quieres logarte:

```
$ cd .ssh
$ cp id_rsa.pub authorized_keys

```

Permisos deben ser asi de restricitivos:

```
$ chmod 755 $HOME $HOME/.ssh

-rw-r--r--    1 abarclay wheel         224 Dec  8 23:35 authorized_keys
-rw-------    1 abarclay users         668 Feb 13 21:06 id_rsa
-rw-r--r--    1 abarclay users         606 Feb 13 21:06 id_rsa.pub
```

Puedes obligar a tu conexión ssh a usar una clave ssh:

`/usr/bin/ssh -i /.ssh/add-webmail_key server `

Y asociar a esa clave la ejecución de un comando en el servidor remoto:

`command="/usr/bin/sudo -u root /home/provisioner/test" ssh-dss AAAAB3NzaC1kc(...)= <usuario>@<server>`

### Como forzar a los usuarios a usar únicamente SFTP sobre ssh en vez de sh

El objetivo es que cuando un usuario con acceso a una maquina no pueda ejecutar comandos (sh en la terminal).

Para ellos.
1. Crea el usuario como siempre (incluyendo password). 
2. Ejecuta este comando reemplazando 'username' por el usuario real: 

`root@host # usermod -s /usr/lib/sftp-server username`

3. Cambia la terminal del usuario a sftp-server.
4. El último paso es anadir `/usr/lib/sftp-server` a `/etc/shells` para convertir ese programa en una shell valida:

`root@host # echo '/usr/lib/stfp-server' >> /etc/shells`

Ahora el usuario solo puede acceder a la maquina con SFTP.

### Acceder al dir de un grupo de servidores  y ejecutar un comando en cada servidor:

`for i in 01 02 03; do ssh root@host$i "( cd /etc/httpd/dominio.net\:443/ssl/ca/ ; ln -s Thawte-SSL-CA-Bundle.chain dominio )" ; done`

Los comandos van entre "( cd dir ; exec command )"

* _Nota: Necesitas tener la cable publica del usuario exportada a cada servidor._
* _Asumiendo que cada servidor se llama host01, host02 y host03._
