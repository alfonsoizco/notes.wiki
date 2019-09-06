## IMAP/POP3 (Courier)

### Configurar certificado de servidor (IMAP/POP3)

Generar el certificado CSR que hay que enviar al agente registrador:

Necesitas el fichero .key (se suele generar automaticamente al instalar el servidor)

`openssl req -new -key imap.easynet.es.key -out imap.<domain>.csr`

Te va a pedir una serie de campos. El mas importante es el Common Name (CN=<imap.domain>), que tiene que coincidir con el dominio que estas registrando.

Entonces el agente registrador te envía por correo un certificado que tienes que renombrar a .cer (windows) o crt (UNIX)

Vuelcas el certificado de servidor key (con el que generaste el csr) a un fichero (imap.<domain>_20091230-cert-and-key) y seguido debajo el csr del agente registrador.

