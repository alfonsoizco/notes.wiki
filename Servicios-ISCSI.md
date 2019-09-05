Adjuntar (attach) todos los nodos iscsi descubiertos al sistema operation (UNIX/Linux)

`$ iscsiadm -m node -l`

Puedes listar los discos adjuntados:

`fdisk -l`


Open-iscsi target discovery - encontrar volumenes disponibles en un servidor iscsi:

`$ iscsiadm -m discovery -t sendtargets -p 192.168.20.51`
