Build a simple container using a Debian public image:

`$ docker run --name my_container -it debian:latest bash`

Build image using a custom Dockerfile:

`$ docker build -f my.dockerfile  -t my_contanier .`

Launch container exposing a local port:

`docker run -p <container_Port>:<host_Port> image_name/latest --name container_name`
