## DEBUG NFS SERVICE

Posiblemente el problema sea de red.

1. Mirar los parametros de exportacion en el cliente nfs:

`showmount -e nfs.server.com`

2. Activar debugging:

**RPC debug:**
* `echo 2048 > /proc/sys/sunrpc/rpc_debug`
* `grep . /proc/net/rpc/*/content`
* `ls -l /proc/fs/nfsd`
* `cat /proc/fs/nfs/exports `

**NFS debugging:**
```
# turn on linux nfs debug
echo 1 > /proc/sys/sunrpc/nfs_debug
# turn off linux nfs debug
echo 0 > /proc/sys/sunrpc/nfs_debug 
```

Check logs in:
`/var/log/messages`

Chequea estos ficheros cuando NFS funciona y cuando no:
`cat /etc/exports`
`cat /proc/fs/nfsd/exports`
`grep . /proc/net/rpc/*/content `

http://stromberg.dnsalias.org/~strombrg/NFS-troubleshooting-2.html

## ESTADÍSTICAS IOS DE NFS

`nfsiostat`

