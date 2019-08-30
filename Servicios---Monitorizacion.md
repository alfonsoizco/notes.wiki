## SNMP

**Para probar el snmpd de una maquina haces esto desde otra:**

`snmpwalk -v 1 -c <passwd> <office> system`

* -v 1 es la version de snmpd
* -c Passwd es una passwd que hay que pasarle al demonio snmpd de esa maquina. Si no no te contesta.
* office la maquina a la que le haces la pregunta.
* system es la rama de infor del servidor que quieres que te devuelva.

Ejemplo:
`snmpwalk -v 1 -c Password servidor.nsa system`


**para ver la memoria de la maquina:**

`snmpmem <servername>`
