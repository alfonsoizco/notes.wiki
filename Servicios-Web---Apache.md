#### OBTENER LA MEMORIA REAL (RES) OCUPADA POR HTTPD

`for i in `pgrep httpd` ; do pmap -x $i | grep "^total kB" | awk '{ print  }'; done | awk '{s+=} END {print s}'`

* pmap -x para extraer la memoria. Extraes RES y haces un sumatorio con awk.

#### MONITOR IN REAL TIME NUMBER APACHE CONNECTIONS

`netstat -puntal | grep apache2 | awk '{ print  }' | cut -d: -f1 |sort | uniq -c`

#### CURL

Peticion http standard

`curl http://127.0.0.1:5984/`

Peticion definiendo el metodo (GET|POST)

`curl -X PUT http://127.0.0.1:5984/baseball`

Para ver todo el dialogo http:

`curl -vX GET`

See only headers:

`curl -I http://url`

Request ssl url:

`Curl -k -I -h https://url`

Force cURL to use "127.0.0.1" as the IP address when requesting "[www.example.com](http://www.example.com/)" over port 80 (HTTP).

`curl http://www.example.com/ --resolve www.example.com:80:127.0.0.1`
