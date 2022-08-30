# SMTP 

* **MUA** - Mail User Agent. (outlook, mutt, etc). Send mail a MTA using protocol SMTP.
* **MTA** - Mail Transport Agent. (Postfix, Exim, etc). Receives Mails and route them to correct MTA that owns the address using SMTP.
* **MDA** - Message Delivery Agent. Is the sw that gets the mail from MTA in the dst server and place the mail in the ´local´ store. 

### Email Message Format (RFC 2822)
Headers and body, ends with '.'. 

### The SMTP Protocol
```
telnet mail.example.com 25
...
HELO mail.myserver.com
...
MAIL FROM:<me@myserver.com>
...
RCPT TO:<him@example.com>
...
DATA

Date: Mon, 8 Apr 2003 15:30:55 -0200
From: <me@myserver.com>
To: <him@example.com>
Reply-To: <me@myserver.com>
Subject: Test

message text.
.

...
quit
...
```

EHLO command instead or HELO for [Extended SMTP](https://www.techtarget.com/whatis/definition/ESMTP-Extended-Simple-Mail-Transfer-Protocol).

### SMTP response codes

* 2xx - Success
* 3xx - Command accepted but server waits additional info.
* 4xx - Error. Temporary error. 
* 5xx - Error. Permanent error. 

Examples: 

[SMTP Telnet test.](https://mailtrap.io/blog/how-to-test-smtp-server/)

## SMTP Diagnostics Tools

* [MX Tool Box.](https://mxtoolbox.com/diagnostic.aspx)
* [SMTP Test Tool Online.](https://www.wormly.com/test-smtp-server/host/correo.cdmon.com/sendmail/0/id/47RQUziF)
* [SMTP Relay and Others Test Online.](http://www.test-smtp.com/)

## SMTP: Postfix

### Postfix Features

* **Modular design** - Each postfix process is less privileged design, isolated from each other and can be turn off and on if usage requires. 
* **Shells and Processes** - Most Postfix processes are run by trusted master daemon. There are not child processes. 
* **Security by Design** - Avoid buffer overflow attaches using dynamic buffer size based on data size. It uses chroot dirs for each process. Postfix procs are allowed to use a limited amount of memory. (resilient to DDOS).

### Prerequistes

* Reject vs Bounce
* Envelope Addresses (SMTP protocol) and Message Headers (message Body)

### Postfix Architecture

Each task performed by different programs (Most of them are Daemons). Master is the main program that start and terminate other programs that perform specific tasks. These programs stop or restart after a limit of executions or a timeout limit.  

1. Messages come into Postfix in one of 4 ways. (IN)

1.1. Message comes into Postfix locally.

> Local messages are deposited into the **maildrop directory** of the Postfix queue by **postdrop command**. The **pickup daemon** reads the message from the queue and feeds it to the **cleanup daemon**. The **cleanup daemon** works with the trivial-rewrite daemon. This daemon fix missing headers, convers address to canonical format or replace them with values from virtual tables lookup. The cleanup daemon notifies the queue manager after it has placed the message into the incoming queue. The queue manager invokes the appropriate delivery agent to send the message. 

> postdrop program -> maildrop dir/queue -> pickup daemon -> cleanup daemon -> trivial-rewrite daemon -> queue manager -> next hop or ultimate dst. 

1.2. Comes over the network.

> smtp daemon -> The daemon performs sanity checks -> cleanup daemon -> incoming queue -> queue manager -> Delivery agent to send message to next hop or ultimate dst. 

1.3. A message already into Postfix (accepted before) is resubmitted for forwarding to another address.

1.3.1. Postfix generates messages itself (notifications)

> When a message is deferred or it can't be delivered. defer or bounce daemon -> create a new error message -> cleanup daemon handles the error message.  

1.3.2. Email Forwarding:

> When dst address points to another address. Postfix resubmitted the msg as a new msg. 

2. The Postfix Queue (Queue Manager)(QUEUE):

cleanup daemon -> notifies queue manager when it has placed a new msg into the **incoming mail queue** -> queue manager uses trivial-rewrite to determine: 
* the routing information
* the transport method to use
* the next host for delivery 
* the recipient address.

**4 queues: incoming, active, deferred, corrupt.** 

1. New mails come to incoming queue. 
2. Queue Manager moves mails from incoming to active queue and call one of the delivery agents to send the msg. 
3. Queue Manager works with bounce and defer daemons to send notifications or return mails

3. Mail Delivery (OUT)

Mails are classified into 4 types: 

4.1. **Local Delivery** - Users of local system (shell account) in which Postfix is running. Domain names for local delivery are listed in _**mydestination** parameter_. User can have a file in home dir called _.forward_.

4.2. **virtual alias** - Are all forwarded to other addresses. Domains are listed in _**virtual_alias_domains**_ parameter. Users and their real addresses are listed in lookup tables defined in _**virtual_alias_maps**_ parameters. 

4.3. **virtual mailbox** - Virtual delivery agent. This mailboxes are not associated with a local user. Domains are listed in _**virtual_mailbox_domains**_ parameter. Users and their mailbox files are listed in lookup tables defined in _**virtual_mailbox_maps**_ parameters.

4.4. **relay** - Handled by **smtp delivery agent**. Sends the mails to the server that manages that domain. Relay domains are listed in _**relay_domains parameter**_. 

4.5. **Other messages** - Smtp agent accepts only mails from authorized clients. It attempts to deliver them few times. If it is not possible bounce it back. 

4.6. **Other Delivery Agents** - Postfix allows to configure other delivery agents for specific types of messages (in master.cf). Invoked through **_class_transport_** parameter or through an entry in transport table, listed in **_transport_maps_** parameter. 2 common alternative delivery agents: pipe agents and lmtp agents. 

4.6.1. **Delivery via LMTP** - Similar to SMTP protocol used to deliver between systems in same network. For example a postfix smtp delivers the mails to a pop3/imap server in the same network. 

4.6.2. **Delivery via PIPE** - Uses the **pipe daemon** and send the messages to another program. For example an external content filter daemon.

### General Config and Administration

**/etc/postfix** -> Config files and lookup tables
* **master.cf** - Owned by root user. Used by master postfix daemon. `$ postfix reload` 
* **main.cf** - Most of your config occurs in this file. Sample files are located in `sample_directory`. It can be edited with the postconf command. Space or tab at the beginning of line means it is a break of previous line. Accepts variables, start with $. Parameters accepts multiple values, separated by comma, spaces, tabs or new lines. `$ postfix reload`
* **Lookup Tables** 
key value tables in Unix database files. They are indexed files. They have a unique key. 

When you create your file you create the index by executing: 

`$ postmap /etc/postfix/canonical` (example)

Postfix supports 3 database formats; btree, dbm and hash.

`$ postconf default_database_type` 

When a parameter value is a lookup table you must specify the type and the path.

`parameter = type:name`

Ex: `canonical_maps = hash:/etc/postfix/canonical`
 
You can assign **multiple lookup tables to one parameter**. Search in order. Stops when finds the value. More details about domains and subdomains search (p.35)

You can also store a **simple list** (no key value) in a lookup table. You need to define LHS keys (Left) and RHS values (Right) for each key, but the value is ignored.

**Regular Expression tables** - By default lookup tables support POSIX regexp. You could use PCRE (perl regexp) but you need to compile the library in postfix. You need to specify you want to use it in your table. Ex>

`body_checks = regexp:/etc/postfix/re_body_checks`

Content:

`/pattern/    value`

Other formats: A tool to test any kind of lookup table. Ex:

`postmap -q hash:/etc/postfix/transport`

**/usr/lib/postfix** -> Postfix Daemons

**/var/spool/postfix** -> Queue files

**/usr/sbin/** -> Postfix commands

Config param **_myhostname_** -> Must be set to Fully Qualified Hostname. Ex: mail.example.com 

Also `$ hostname` command should resolv the same full name. 

You can use this command to set the config parameter:

`$ postconf -e myhostname=mail.example.com`

**aliases database** must be in the correct format. Use this command to rebuild the index:

`$ newaliases`

**Alias Files** 

* Located in /etc
* Normally you have multiple aliases files for separating mailing lists. 
* **_alias_maps_** parameter points to your alias files. Ex.: `alias_maps = hash:/etc/aliases` You need also to tell newaliases command where to find the alias database with parameter **_alias_database = hash:/etc/postfix/aliases_**.
* Build alias database: `postalias /etc/aliases` 
* `newaliases` command rebuild the database. It uses **_alias_database_** parameter to know where to find the file. 

### Alias file format

Alias files can have blank lines and comments. An alias definition can be broken onto multiple lines if continuation lines start with whitespace.

Both key and value should be quoted if they contain special characters (#, :, @)

`alias: target1, target2, ...`

**LHS (Key)** is alias a local address (No domain or subdomain)
**RHS (Value)** can be: 

* Email address. Ex.: `kyle.dent:    kdent, kdent@orelly.com`
* Filename. Ex.: `info:    /usr/local/mail/info_box`
* Command. Ex.: `info:    "|/usr/local/bin/autoreply"`
* :include:. A file that contains a list of additional alias targets. Ex.: `info:    :include:/usr/local/mail/info_list

By default Postfix allow send mails to files and commands contained in alias and .forward files. If you can to disable this option (more secure) set this parameters:
```
    allow_mail_to_commands =
    allow_mail_to_files =
```

### Config your MTA Identity

4 parameters

**myhostname & mydomain** - _myhostname_ is a fully qualified hostname or a _mydomain_. If mydomain is set, Postfix automatically sets my hostname to the domain name. If you set myhostname to the fully qualified hostname  but not mydomain, postfix will use myhostname without the first part. Ex: myhostname = mail.example.com, then postfix will set mydomain to example.com

**myorigin** - When a user send or receive mail without domain name specified in the envelop or header addresses myorigin will be used to set the value. If myorigin is not set it will use myhostname. Common configuration is to set myorigin to mydomain.

`    myorigin = $mydomain`

**mydestination** - all the domains your system should accept mail for. 

`    mydestination = $myhostname, localhost.$mydomain, $mydomain` 

### Relay Control

**Restricting relay access** - By default postfix only allow incoming mails from IPs in the same subnet. 
_**mynetworks**_ parameter control from which ips/range accepts mail. Ex. 192.168.100.0/28

**SMTP authentication** - If your users are in random IPs (Internet) you must use SMTP auth: **SASL**. 

**Dynamic IP solutions** - Alternatives to SASL.
pop-before-smtp: Users login on POP and/or IMAP. Then Postfix dynamically update the allowed IPs (relay) with the logged in user IP. Postfix and pop&imap servers must be in same network. 
DRAC: Dame as pop-before-smtp but supports POP and IMAP being in another network.
WHOSON: Is a server that offer a protocol that provides an interface between SMTP and POP/IMAP.

**Certificate Authentication** - Client-side certificate authentication.  

### Administration

Postfix command to validate your installation:

`postfix check`

Logging. Postfix uses syslog. Syslog config:
`mail.*    -/var/log/maillog`

Search for errors:
`egrep '(reject|warning|error|fatal|panic):' /var/log/maillog`

Starting, stopping and reloading postfix:
```
postfix start
postfix stop
postfix reload
```

**master.cf**

Arranged in Columns. A dash (-) in a column means it applies the default value.
* service name - 
* transport type - inet (network socket (ip:port)), unix (unix domain socket) or fifo (special file). method of communication for this service. 
* private - if yes (default) only Postfix can access to it. If no other programs in the system or out (inet) can access to the service.
* unpriv - The service runs with the less privileges needed to perform the task. If they need root the value is **n**. 
* chroot - service runs chrooted. The location is defined in parameter **_queue_directory_**.
* wakeup - _pickup_, _amer_ and _flush_ daemons need to be initiated every certain time interval. 0 means not need to wake-up.
* maxproc - max number of procs. If not specify it comes from parameter **_default_process_limit_** in main.cf
* command - the command to exec the service. It is expected to be place in the postfix daemon dir. This path is spec in the parameter **_daemon_directory_**. Default is /usr/libexec/postfix. You can add **-v** to increase verbose of command and -D to enable Debug. You can add **-o** option to override a general parameter from main.cf 

**Receiving limits**

* _**smtpd_recipient_limit**_ parameter (main.cf) - limits the number of recipients for a single message.
* _**message_size_limit**_ parameter (main.cf) - limits the size of message that system receives. 10MB is the default.
* _**smtpd_error_sleep_time**_ - Postfix keeps a counter of errors from same client. This parameter sets delays for the user to send messages. The increase on delays is convined with parameters **_smtpd_soft_error_limit_** and **_smtpd_hard_error_limit_**.

**Rewriting Addresses**

**Canonical Addresses** - canonical_maps parameter points to a lookup table that maps weird addresses to canonical ones. Usually used for change from internal format to public one. It affects to envelope and message headers addresses. You can tune it for only recipients or sender using parameters _**sender_canonical_maps**_ and _**recipient_canonical_maps**_.

` canonical_maps = hash:/etc/postfix/canonical`

```
# postmap /etc/postfix/canonical
# postfix reload
```

### Turn Off Address Completion

To prevent Postfix to append the domain in myorigin or mydomain to partial addresses you can set these parameters:
```
  append_at_myorigin = no
  append_dot_mydomain = no
``` 
A better solution is to reject messages that do not include a complete email address.

### Masquerading Hostnames

You hide the names of internal hosts and make all addresses appear as if they originated from the gateway system itself. 
`  masquerade_domains = hr.example.com example.com`
It will make this:
```  
user1@server1.example.com -> user1@example.com
user2@server2.example.com -> user2@example.com
user3@sys3.hr.example.com -> user3@hr.example.com
``` 
If you want to keep a subdomain that would be masqueraded, this way it will not be changed:

`  masquerade_domains = !it.example.com example.com`

You can exclude specific accounts.

`  masquerade_exceptions = admin, root`

Masquerade is applied to all envelope and headers addresses except the envelop recipient addresses. This allow a mail with dst an specify system (host) to get mail from the gw.

### Relocated Users

relocated_maps points to a lookup table that has a list of addresses or domains that have been moved to another location.  Ex.
```
kdent@ora.com    kdent@orelly.com
@example.com     orelly.com
```

### Unknown Users

When Postfix received mails from unknown users it rejects the msg. You can configure a parameter to forward all those mail to a local account.  
luser_relay = catchall
local_recipient_maps =

### chroot

Normally is not needed excepts for postfix very exposed. All processes that are chrooted change their root dir to the dir specified in the **_queue_directory_** param. Chrooted services need some basic OS configuration from the system like /etc/services, /pid, etc.

## Queue Management

**qmgr** is daemon queue manager. All messages (in out bound) must pass through the queue. 
5 queues. Location defined in param **_queue_directory_**:
```
  /var/spool/postfix/active
  /var/spool/postfix/bounce
  /var/spool/postfix/corrupt
  /var/spool/postfix/deferred
  /var/spool/postfix/hold
```  
Commands used to administrate the queues:
* **postsuper**
* **postqueue**

How qmgr works

1. qmgr moves mails from incoming queue to active queue. (incoming -> active) 
1. qmgr invokes the the appropriate delivery agent (smtp, local, virtual or relay)
1. If it cannot deliver the message in 30s goes to deferred queue. 
1. Other msgs are rejected are bounced back to sender. 
1. If there is a permanent error mail is bounce back to sender.

**Deferred mail** - stay in the queue until they are sent successfully or until they are bounced back. When a message fails to be delivered postfix marks it with a timestamp to indicate when the next attempt should happen.  

**Queue Scheduling** - Postfix scan the queue frequently and check the timestamp to make another attempt. More fails double delay of the next attempt. 
* **_maximal_queue_lifetime_** -> maximum delay. Default is 5d.
* **_queue_run_delay_** -> Queue scan intervals. Default 1000s.
* **_minimal_backoff_time_** (1k sec) and **_maximal_backoff_time_** -> Set minimum and maximum time limits on how often Postfix attempts to redeliver deferred messages. Every failed attempt increases the next attempt time but it should not exceed **_exceed_maximal_backoff_time_** (4000 sec). 

**Message Delivery** - Qmgr arranges the deliveries using the delivery agents from the transports available in master.cf. 
default_process_limit set the maximum delivery processes can run for each delivery agent. 
**_initial_destination_concurrency limits_** the number of messages initially sent (default is 5). Postfix increases the number of concurrent messages if there are messages waiting for a destination until maximum set in parameter **_default_destination_concurrency_limit_**. (20 by default).

**Queue Tools**

List all messages in your queue:

`$ postqueue -p`


Delete a message

`$ postsuper -d XXXXXXX`


Delete all messages

`$ postsuper -d ALL`


Move a message into the hold queue. These msgs will not be delivered until you put them back for normal queue processing or delete them. Message is listed with a '!' symbol.

`$ postsuper -h XXXXXXX`


Move the msg back into the normal queue for regular processing. 

`$ postsuper -H XXXXXXX`


Requeuing Messages

`$ postsuper -r XXXXXXX` or ALL for all messages in queue.


Displaying Messages

`$ postcat -q XXXXXXX`


Flushing Messages

`$ postqueue -f <command>`

If a site is in parameter **_fast_flush_domains = $relay_domains example.com_** you can use this command to flush all messages for that site:

`# postqueue -s example.com`



***

# IMAP/POP3


## IMAP/POP3: DOVECOT


## IMAP/POP3 COURIER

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

