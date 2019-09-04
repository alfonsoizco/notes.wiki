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

ssh -L 3306:localhost:3306 root@server -N

- En tu máquina:

ssh -p 23232 -L 3306:127.0.0.1:3306 username@jumphost

Una vez hecho esto, configuramos la conexión de mysql-query-browser
para que se conecte a 127.0.0.1 con el user/pass del servidor de  mysql de la nsa.
