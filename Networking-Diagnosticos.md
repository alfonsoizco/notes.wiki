Networking Diagnosticos

**TCP Audit - RESET CONNECTION**

Mensaje de error en el cliente:
```
Couldn't recv from host 10.70.253.23, socket error: 104 (115) 
“Connection reset by peer.” 
```

Este mensaje es muy común y significa que el servidor ha enviado al cliente una senal TCP RESET flag para que el cliente mate la conexión con el en vez de hacer un final de conexión TCP normal (FIN, ACK-FIN)

> "It's fatal. The remote server has sent you a RST packet, which indicates an immediate dropping of the connection, rather than the usual handshake. This bypasses the normal half-closed state transition. I like this description:

> "Connection reset by peer" is the TCP/IP equivalent of slamming the phone back on the hook. It's more polite than merely not replying, leaving one hanging. But it's not the FIN-ACK expected of the truly polite TCP/IP converseur."

Puedes verificarlo haciendo un tcp desde el cliente al servidor filtrando por la flag RST.

```
tcpdump from <maquina_cliente> filtering by RST flag.
tcpdump -n -v 'tcp[tcpflags] & (tcp-rst) != 0'

Test the connecton to hit-bool05.
08:24:53.350350 IP (tos 0x0, ttl 127, id 13786, offset 0, flags [DF], proto TCP (6), length 40)
	10.70.250.15.7008 > 10.70.248.21.56757: Flags [R.], cksum 0x6510 (correct), seq 567897355, ack 887260978, win 0, length 0
```

Desde servidor