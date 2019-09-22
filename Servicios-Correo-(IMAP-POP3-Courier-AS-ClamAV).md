## IMAP/POP3 (Courier)

### Configurar certificado de servidor (IMAP/POP3)

Generar el certificado CSR que hay que enviar al agente registrador:

Necesitas el fichero .key (se suele generar automaticamente al instalar el servidor)

`openssl req -new -key imap.easynet.es.key -out imap.<domain>.csr`

Te va a pedir una serie de campos. El mas importante es el Common Name (CN=<imap.domain>), que tiene que coincidir con el dominio que estas registrando.

Entonces el agente registrador te envía por correo un certificado que tienes que renombrar a .cer (windows) o crt (UNIX)

Vuelcas el certificado de servidor key (con el que generaste el csr) a un fichero (imap.<domain>_20091230-cert-and-key) y seguido debajo el csr del agente registrador.

### CYRUS (pop3 + imap)

Cyrus tiene una consola de gestion en linea de comando. Te permite hacer todas las operaciones propias como crear un buzón y gestionarlo. Puedes acceder a la consola en el servidor cyrus así:

```
cyradm -u cyrus localhost
Password: xxxxx (utilizas la contraseña IMAP del usuario cyrus) - si es pam pues la de pam
```

`localhost>help` - Te listara todos los comandos para manipular ese buzón.

### SIEVE

Sieve es un lenguage de aplicación usado para filtrar el correo cuando se recibe. Es compatible con **postfix** y otros servidores de correo.

Instalarlo:
`aptitude install libsieve2-1`

**cada usuario puede tener sus propias reglas. **
Crear una regla general:
Creas un fichero en /root con la regla:

```
less /root/sieve.script 
require "fileinto";
if header :contains "Subject" "***SPAM***" {
fileinto "Inbox.Spam";
}
else {
        fileinto "Inbox";
}
```

Después entras en la consola de sieve para importar y habilitar la regla

```
sieveshell -u root localhost 
connecting to localhost
Please enter your password: 
> help
Usage:
  sieveshell [-u username] [-a authname] [-r realm] <server>

help             - this screen
list             - list scripts on server
put <filename> [<target name>]
                 - upload script to server
get <name> [<filename>]
                 - get script. if no filename display to stdout
delete <name>    - delete script.
activate <name>  - set a script as the active script
deactivate       - deactivate all scripts
quit             - quit
```

```
> put /root/sieve.script
> list
sieve 
> activate sieve
> quit

```
## COMANDOS

#### COMO SACAR EL NUMERO DE CORREO SALIENTE POR HOST DE EXIM:

`grep "<=" /var/log/mail/smtp/outbound/exim-main.log.1 | grep -v "<>" | sed 's/.*H=//' | sed 's/I=.*//' | awk '{ print $NF ","  }' | sort -n | uniq -c | sort -rn | less`

