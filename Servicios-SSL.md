### OPENSSL

**Leer el contenido de un fichero CSR:**

`openssl req -text -noout -in host.csr`

**Crear una clave privada RSA para tu servidor apache, PEM-formatted:**

`openssl genrsa -out domain.com.key 1024`

Crear una Solicitud de Firma de Certificado (Certificate Signing Request) usando la clave privada RSA creada en el comando anterior:

`openssl req -new -key domain.com.key -out domain.com.csr`

Para crear una csr de 2048bits de longitud tienes que crear un key de esa longitud y también el correspondiente csr:

`openssl req -nodes -newkey rsa:2048 -keyout new-digitss.key -out new-digitss.csr`
