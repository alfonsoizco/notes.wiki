Build a simple container using a Debian public image:

`$ docker run --name my_container -it debian:latest bash`

Build image using a custom Dockerfile:

`$ docker build -f my.dockerfile  -t my_contanier .`

Launch container exposing a local port:

`$ docker run -p <container_Port>:<host_Port> image_name/latest --name container_name`

Launch a container that mounts a host dir:
```
docker run --name my-container \
           -v /Users/alfotere/MyProjects/AlterParadox/alter-paradox-web-plugin:/var/www/html/wp-content/plugins/myplugin \
           -d my-image 
```

Copy a file into a runnig container

`docker cp index.html nginx_base:/usr/share/nginx/html/index.html`

List your containers running:

`docker ps -a`

Export a running container to image:

```
docker commit <container_name>
docker images -a
docker tag <image_id> <tag_image>
```

Create your own docker network (mynet123)

`docker network create --subnet=172.18.0.0/16 mynet123`

then, simply run the image (I'll take ubuntu as example)

`docker run --net mynet123 --ip 172.18.0.22 -it ubuntu bash`

