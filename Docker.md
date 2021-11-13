Build a simple container using a Debian public image:

`$ docker run --name my_container -it debian:latest bash`

Build image using a custom Dockerfile:

`$ docker build -f my.dockerfile  -t my_contanier .`
