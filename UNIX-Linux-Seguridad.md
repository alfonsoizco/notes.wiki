**Paquete para chequear la integridad del sistema (hacking diagnostic)**

`chkrootkit -q`

http://www.chkrootkit.org/

### PGP (Pretty Good Privacy) 

PGP es un sw de encriptacion y dencripatacion que sirve para diferentes fines:
* Encriptar mails.
* Encriptar ficheros.
* Encriptar discos duros.
* Crear firmas digitales.

Funciona con asymmetric cryptography. (http://en.wikipedia.org/wiki/Asymmetric_key_encryption)
Es decir, con pares de contraseña publica y privada. El mensaje es encriptado con la clave publica 
(que esta compartida en algun servidor pgp o enviada por el interesado) y el mensaje solo puede ser desencriptado
con la clave privada.

Tambien se usa para firma digital. Firmas algo con la clave privada y pueden consultar la publica para 
que les de on ok de que el mensaje es tuyo.

Por lo tanto alguien quiere enviarte un email encriptado. Coje tu clave publica (de un servidor pgp
 o que se la has mandado tu antes) y encripta el mensaje:

Para buscar la clave publica en los servidores pgp:
```
gpg --search-keys anthony s
gpg: buscando "anthony st" de hkp servidor subkeys.pgp.net
(1)     Anthony S <anthony@sudominio.org>
        Anthony S (Systems) <anthony@dominio.net>
          1024 bit DSA key 1FB00930, creado: 2002-05-24
Keys 1-1 of 1 for "anthony s".  Introduzca número(s), O)tro, o F)in > f
Introduzca número(s), O)tro, o F)in > F
```

Para ver que claves publicas tienes:

`gpg --list-keys` 

```
/home/i/.gnupg/pubring.gpg
-----------------------------
pub   2048R/EA66B22D 2005-08-25
uid                  Marc (Systems Administrator) <marc@dominio.net>
sub   2048R/ACD69EA3 2006-12-11

pub   1024D/C482BFD3 2007-06-11
uid                  Alfonso (Systems Administrator) <alfonso@dominio.net>
sub   2048g/D85B7F97 2007-06-11
```

Para importar una clave publica desde un servidor PGP

`gpg --recv-keys key IDs (alfonso)`

Coger una clave publica de ripe:

`gpg --keyserver ripe.net --recv-keys 4A09E5AA`

Para importarla desde un fichero:

`gpg --import Pablo\ R\ public\ key.txt`

Para encriptar y dejar el fichero en modo ASCII
 
`gpg -ae /tmpssh/file`

Para desencriptar:

`gpg -d passwd_tina4.txt `

Para crear tu par de contraseñas (Pub/Pri)

`gpg --gen-key` 

Para editar tus contraseñas:

`gpg --edit-key alfonso`

Para exportar tu contraseña publica a un fichero:

`gpg -a --export alfonso`

Listar las claves privadas:

```
gpg -K
/home/izco/.gnupg/secring.gpg
-----------------------------
sec   1024D/C482BFD3 2007-06-11
uid                  Alfonso I (Systems Administrator) <alfonsoi@dominio.net>
ssb   2048g/D85B7F97 2007-06-11
```

Exportar las claves privadas a un fichero:
 
`gpg --export-secret-keys --output /home/i/alfonso_priv_key.gpg`

Para encriptar una carpeta entera:

`gpg-zip -c -o file.gpg dirname`

Para desencriptarla:

`gpg-zip -d file.gpg`

Reference: http://en.wikipedia.org/wiki/Pretty_Good_Privacy