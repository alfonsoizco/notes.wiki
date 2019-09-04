**Servicios corriendo:**
* slapd es el demonio del servidor ldap.
* slurp es el demonio que hace la replicacion a los esclavos (replicacion push: el manda los cambios a los esclavos sin que ellos se lo pidan)

### comandos:

```
ldapsarch
ldapadd
ldapmodify
```

**Buscar todos los usuarios en ldap de hosting compartido unix activos y sacar los uids a un fichero:**

`ldapsearch -W "(&(uid=*@webftp.dominio.es)(webHost=server.dominio.net)(status=active))" | grep '^uid' | awk '{ print  }' > ~/tmp/unix_uids.txt`

**Hacer backup de la bbdd:**

`ldapsearch -W -b "domain=mydomain.com,vip=mydomain-virtuals,o=mydomain.net" "(objectclass=*)" > /var/backups/mydomain.com.ldif`

**Borrar un dominio y las cuentas:**

`ldapdelete -h ldap1.server.mydomain.net -r -W "domain=domainborrar.com,vip=mydomain-virtuals,o=mydomain.net"`


Directory server (slapd)
Schema
Backend

types - cache - slapcat/slapadd

Fichero para ajustar parametros (mejora rendimiento. `DB_CONFIG`. 
Contenidos:
```
set_cachesize 0 224288000 0
set_lg_regionmax 10485760
set_lg_max 104857600
set_lg_bsize 20971520
```

Indices
ACLs
Replication (slurpd)
Operational Procedures
Slapd logging
Checking replication


Slurpd mantiene un fuchero con los timestamp de la ultima actualizacion de la replicacion de datos entre la base datos del master y cada servidor esclavos. El fichero se encuentra en el servidor maestro LDAP en el path `/var/db/openldap-slurp/replica/slurpd.status`. Ejemplo de contenido:

ldap3:0:1169735864:0
ldap4:0:1169735864:0
malandro:0:1169735864:0
maluco:0:1169735864:0
marrento:0:1169735864:0
cambridge:0:1169735864:0
guadalquivir:389:1169735864:0

Todos los servidores esclavos tienen el mismo valor. Si alguno de los esclavos para de responder a la replicacion  (por cualquier razon como que el servidor esta caido, la base de datos esta corrupta o el proceso slurpd no esta corriendo) entonces el timestamp de ese servidor en el fichero estara por detras de los otros esclavos en el fichero de los timestamps en el master. Este fichero se puede monitorizar, como por ejemplo con Nagios y el plugin en Networks/Services de Nagios. La alarma se llama LDAP-REPLICA y genera un warning (yellow) si sucede.

To force an update and a change in the status file above, simply do any LDAP change; change a test account's password, realname or services for instance.

Adding a new slave
================================
To make a new LDAP slave server you must import into it the current DB from the LDAP master.

   1. Stop slapd and slurpd on the master server. Note that while slapd is down tools that create and modify accounts will not work, and while slurpd is down change do not replicate to the slave servers. (See also [Openldap (2.1.x) doesn't want to start].)
   2. Add a replica directive for your new slave in slapd.conf on the master, so when you restart the processes they will replicate changes to it.
   3. Run <code>ldbmcat ~[DB_DIR]/id2entry.dbb > very-large.ldif</code> (OpenLDAP1) or <code>slapcat -l very-large.ldif</code> (OpenLDAP2) on the master to get an LDIF of the DB.
   4. Restart slapd and slurpd on the master.
   5. Copy the very-large.ldif to the new slave. If you're copying from OpenLDAP1 to OpenLDAP2, you will need to convert encoded strings [1]. Also, you might need to create the root <code><b>o=mydomain.net</b></code> before you import the data [2]. The slave must also have a copy of the slave slapd.conf and the mydomain.schema file. *add bit about updatedn!*
   6. Run <code>ldif2ldbm -i very-large.ldif</code> (OpenLDAP1) or <code>slapadd -c -l very-large.ldif</code> on the slave server to import the DB. Before doing this check you have optimized BDB by using a [DB_CONFIG] file in ~[DB_DIR].
   7. Start slapd on the slave server on a different port than usual, like 5389, so you can test it using ldapsearch or GQ and see if it looks OK.
   8. If all is well, stop it and restart on the normal port.
   9. Replication should begin to the new server. One way to check is to look a the (UNIX time) timestamp for this server in the file slurpd.status (in */usr/tmp/replica* in OpenLDAP1, or */var/db/openldap-slurp* in OpenLDAP2). The number should rapidly increase until it catches up with the other slaves.

[1] Here's a perl snippet for converting the string encoding:


perl -MUnicode::String -MMIME::Base64 -nle 'if (/^realname:: (.*)$/) {
    $rn = encode_base64(Unicode::String::latin1(decode_base64($1)));
    chop $rn;
    print "realname:: $rn";
} else {
    print;
}' < /tmp/openldap1.ldif  > /var/tmp/openldap2.ldif

[2] Here's some LDIF to set up the root of an OpenLDAP2 LDAP DB:


dn: o=mydomain.net
objectClass: organization
o: mydomain.net

Restarting slapd when it doesn't want to
================================
"localise" for FreeBSD

Sometimes if you have to kill slapd with a kill -9, on restarting it may fail to start because the unclean death left some shared memory files lying around in the BDB database directory (/var/db/openldap-bdb in our installations).

Delete these files, called __db.001 and so on, and restart slapd.

But! be sure to, when killing slapd with -9, run "db41_recover -vc" in /var/db/openldap-bdb to fix any possible database corruption. If you don't do that, slapd might start again and answer a few queries, but it will quickly stop responding.

    * Docs for db41_recover: /usr/local/share/doc/db41/utility/db_recover.html on any server with openldap-2.1.x.

Una vez que ha terminado puedes testearlo lanzando el servidor (slapd) en otro puerto asi:
/usr/local/libexec/slapd -h ldap://0.0.0.0:5389/

Te vas a  otro servidor y lanzas un query contra este servidor.
izco@hive:~[600]% ldapsearch -h ldap4 -p 5389 -W "(uid=alfonso@mydomain.es)"

Si responde bien es que ha reconstruido bien la bbdd. Matas el proceso de este slapd y lo lanzas normal con:
% /usr/local/etc/rc.d/slapd.sh start
Starting slapd.
% /usr/local/etc/rc.d/slapd.sh status
slapd is running as pid 3247.

If the database corruption is unrecoverable (sometimes can happen :-() you might need to delete the contents of /var/db/openldap.bdb (except DB_CONFIG), copy over an id2entry.bdb file from another slapd of the same version, and run slapindex (no arguments are needed) to recreate the index files, it will use slapd.conf. Once that is finished, which may take a long time and create a lot of binary transaction logfiles (see OpenldapHousekeeping), you can start slapd again.

If you must do this on ldap1, the master LDAP server, try and do it out of office hours - this server is used for luser, easyalias, easyacdc, and Marca signups so it's pretty critical.
Deleting BDB binary logfiles

The slapd-bdb backend leaves a lot of binary transaction logfiles lying about. It only really needs the last one or two usually, since it's logging the transactions since the last DB checkpointing to that one. They are usually called names like log.0000000600

If there are disk space issues on the LDAP servers, you can solve this by using db41_archive, which tells you which of these logfiles you can delete.

    * Docs for db41_archive: /usr/local/share/doc/db41/utility/db_archive.html on any server with openldap-2.1.x

ldapserver# cd /var/db/openldap-bdb
ldapserver# db41_archive                               (lists the unneeded logs)
ldapserver# db41_archive | xargs rm                    (deletes them)

**Sacar de los los de ldap la lista de ips de servidores desde los que se conectan clientes ldap:**

`tail -f /var/log/ldap/ldap.log |grep ldap3 |grep 192.168.62 |awk '{ print 0 }' |  cut -b4-20 | cut -d":" -f1 > /tmp/list_ldap3_clients`
