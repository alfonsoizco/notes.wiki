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


