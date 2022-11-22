## Notes
* Uses ZeroMQ for communication between master and minions.
* Salt allows executing commands in groups of servers in parallel. 
* Mater-Minion architecture. 
* Salt uses keys to auth communication between master and minions. It can also use Salt SSH which allows exec commands in minions without agent.
* It is also a CMDB. Uses push for sending config to minions and supports YAML and Jinja config templates. 
* Support multiple masters, 10k minions, 

## Grains and Pillars
Key-value stores of data about the minions. 

### Grains: 
* Static data describing a minion. 

### Pillars: 
* Same as grains but are more dynamic and secure. Encrypted. 
* Pillars are stored in the master only and requested by the minions.
* Then master compiles the pillars from the cache or files and generate a large dictionary that sends to the minions. This dict is in minions cache. 
* Pillars are in sls files. They need a top.sls file in the dir that specifies to which minions it applies the pillars sls file. 
* Refresh pillars in the minions (uses the top.sls file to know which minions refresh):

`salt '*' saltutil.refresh_pillar`

* You can overwrite pillars on commandline to test pillars on states on a minion. Ex:

`salt '*' state.sls apache.welcome pillar='{name: test}'`

^ It supports YAML format if it is contained in '{}'

* There is functions in test module to check that a pillar is already defined, and interrupt state execution if it is not there. 
* You can use jinja dictionaries to populate data into pillars in your state files. 

### Salt Bootstrap

`curl -L https://bootstrap.saltstack.com/ -o install_salt.sh`
`sudo sh install_salt.sh -h`

It will only install minion. If you want to install master also:

`sudo sh install_salt.sh -M -P`

### Firewall
Master listen TCP on ports 4505 and 4506.

### DNS
salt must resolv to master ip. 

### Config
Minion: /etc/salt/minion
```
master: salt
id: myminion
```
```
sudo service salt-minion restart
sudo service salt-master restart
```
### Logs

In minion: `/var/logs/salt/minion`
In master: `/var/logs/salt/master`

### Minions Keys management

In minion: `/etc/salt/pki/minion`
In master: `/etc/salt/pki/master`

### View all keys status in master:

`sudo salt-key`

### Verify the key finger print matches the minion key. 

`sudo salt-key -f myminion`

### Use salt-call to execute a command to get the key fingerprint in the minion directly (in the minion console):

`sudo salt-call --local key.finger`

### Accept minion key:

`sudo salt-key -a myminion`

### Run a ping test in all minions:

`sudo salt '*' test.ping`

### Get a functions list of module test:

`sudo salt 'myminion' sys.list_functions test`

### View documentation/description of a function:

`sudo salt '*' sys.doc test.fib`

### Use sys module to get useful info:

`sudo salt '*' sys.list_functions sys`

### Help:

`sudo salt --help`

### Get details of command execution:

`sudo salt --verbose '*' test.sleep 2`

### Run shell echo command in all minions:

`sudo salt '*' cmd.run_all 'echo HELLO'`

### Run salt command and set output format

`sudo salt --out=raw '*' cmd.run_all 'echo HELLO'`

--out=[raw|json|yaml|quiet]

### Other options of salt commmand:

--versions-report -  show salt's versions.

-t TIMEOUT - try to run the command until timeout. 

--async - run commands through minions without wait for responses. Only return the job id. 

-v - verbose

--show-timeout - shows which minions timeout on a given command. 

### Targeting strings
Uses regexps.

```
sudo salt '*' test.ping
sudo salt 'my*' test.ping
sudo salt 'my*min*' test.ping
sudo salt '[a-m]yminion' test.ping
sudo salt '??minion' test.ping
```
Perl compatible:
```
sudo salt -E '(my)?minion' test.ping
sudo salt -E '^myminion$' test.ping
sudo salt -E '((my)|(your))minion' test.ping
```
### Mach a list of minions:

`sudo salt -L 'myminion, yourminion,theirminion' test.ping`

## Grain and pillar matching

## Using grains

### Find OS family (Debian, redhat, etc) of all minions:

`sudo salt '*' grains.item os_family`

### Find OS/distro:

`sudo salt '*' grains.item os`

### Target some minions based on grains (--grain o -G) to exec a command:

```
sudo salt -G 'os_family:RedHat' test.ping
sudo salt -G 'os:ubun*' test.ping
```

### See a minion's whole list of grain data:

`sudo salt '*' grains.items`

Set your own custom grains:

`sudo salt '*' grains.setval foo bar`

Or use JSON

`sudo salt '*' grains.setval bar '["larry", "mos", "curly"]'`

Delete a grain
Delete the value:

`sudo salt '*' grains.delval bar` 

Delete key and value:

`sudo salt '*' grains.delval bar destructive=True`

### Using Pillars (-I or --pillar)

### Compound matching (-C)

`sudo salt -C '*minion and G@os:Ubuntu and not L@yourminion,theirminion' test.ping`

Options for filtering:

* G@os:Ubuntu - grain

* L@yourminion,theirminion - list

* E@web\d+\.(dev|qa|prod)\.loc - PCRE minion ID

* P@os:(RedHat|Fedora|CentOS) - Grains PCRE

* I@pdata:foobar - Pillar Glob

* S@192.168.1.0/24 or S@192.168.1.100 - Subnet/Ip address

* R@%foo.bar - Range cluster

Logic:

* and

* or

* not

### Remote execution modules and functions

See all [available execution modules](https://docs.saltproject.io/en/latest/py-modindex.html):

`sudo salt '*' sys.list_modules`

### Adding users

Help page:

`sudo salt '*' sys.doc user.add`

Create a user and check:
```
sudo salt '*' user.add name <uid> <gid> <groups> <home> <shell>
sudo salt '*' user.add larry
sudo salt '*' user.info larry
```

### Install packages:

Help page:

`sudo salt '*' sys.doc pkg.install`

Install a pkg:

`sudo salt '*' pkg.install apache2`

View all installed pkgs:

`sudo salt '*' pkg.list_pkgs`

Check a pkg version:

`sudo salt '*' pkg.version nano`

Remove a pkg:

`sudo salt '*' pkg.remove nano`

### Managing Services

```
sudo salt '*' service.status apache2
sudo salt '*' service.stop apache2
sudo salt '*' service.start apache2
```

### Monitoring minion states

```
sudo salt '*' status.diskusage
sudo salt '*' status.loadavg
sudo salt '*' status.meminfo
sudo salt '*' status.uptime
```

### Running arbitrary commands:

```
sudo salt '*' cmd.run 'echo Hello'
sudo salt '*' cmd.run_stdout 'echo Hello'
sudo salt '*' cmd.run_stderr 'echo Hello'
sudo salt '*' cmd.run_retcode 'echo Hello' -> 0 or 1
sudo salt '*' cmd.run_all 'echo Hello' -> full output
```

### Create your own modules

First a remote execution function in Salt:
```
def sleep (length):
    time.sleep(int(length)) 
    return True
```

Format: \<module\>.\<function>\ (p.56)

Custom modules live in: `/srv/salt/_modules/`

When you write a custom module in python in this folder you push it to all the minions executing:

`sudo salt '*' saltutil.sync_all`


### Cross-calling execution modules:

You can call from your own code (in your module) any Salt function using the dictionary **__salt__**. For example, in a module you could call another salt function like this:

`out = __salt__['cmd.run_stdout'](cmd, output_loglevel='trace')`

### Grains and the __virtual__ function:

The __virtual__ function is a function Salt looks for when it is loading execution modules. It serves a couple of purposes:
* It helps Salt decide whether to load the module.
* It can rename the module if needed.

If __virtual__ functions returns False, Salt will not load any function from the module in question.
```
__virtualname__ = 'pkg'

def __virtual__ ():
    if __grains__.get('os_family', False) != 'Debian':
        return False
    return __virtualname__
```

### The __opts__ and __pillar__ functions

* __opts__ gives access in our modules to monion config options. Are values stored in the _config_ file. You can add any arbitrary key = value in the config file. 
* __pillar__ gives access to pillars key value data. 

## States

* Are declarative infra states. Idempotent: only applies one time if the state is not the desired state. 
* Uses .sls files extension in YAML format. 
* Placed in `/srv/salt`
* States is a Salt 0module with a huge collection of functions.
* States are sent to the minions, and they are compiled and executed in the minion. state files are stored in the minion:
`/var/cache/salt/minion/files/base/*.sls`

Full list of states functions:
https://docs.saltproject.io/en/latest/ref/states/all/index.html

Ex.:
vim /srv/salt/apache.sls
```
install_apache:      -> Unique ID for the state.
  pkg.installed:     -> Function name
    - name: apache2  -> Function parameters (name)
```

### The states retuns always these structure:

* Result
* Changes
* Comment

### Apply to minions:

`sudo salt '*' state.sls apache`

### List state functions installed for a module (pkg)

`sudo salt '*' sys.list_state_functions pkg`

### Make sure that a service is always running: (Add to sls file)

vim /srv/salt/apache.sls
```
make sure apache is running:      -> Unique ID for the state. It accepts spaces.
  service.running:   
    - name: apache2  -> Function parameters (name, enable, etc)
    - enable: True
```

### Apply to minions:

`sudo salt '*' state.sls apache`

### Manage files

Salt allow you to populate files from master to minions.

### Documentation:

`sudo salt '*' sys.state_doc file.managed`

Ex.
File 1: /srv/salt/mod_status.conf
```
<Location /server-status>
    SetHandler server-status
    Order allow, deny
    Allow from all
</Location>
```

File 2: /srv/salt/mod_status.load
```
  LoadModule status_module /usr/lib/apache2/modules/mod_status.so
```

Add the 2 files to the apache.sls state declaration file. 

```
sync mod_apache.conf:
  file.managed:
    - name: /etc/apache2/mods-enabled/mod_status.conf 
    - source: salt://mod_status.conf
    - user: root
    - group: root
    - mode: 600

sync mod_apache.load:
  file.managed:
    - name: /etc/apache2/mods-enabled/mod_status.load 
    - source: salt://mod_status.load
    - user: root
    - group: root
    - mode: 600
```

### States Dry-run

Add to the state call 'test=true'

`sudo salt '*' state.sls apache test=true`

### Execution flow of the State Run:

1. The **execution module state** that has the last execution module is invoked that gets broadcast to the minions that minion's Trent requested in files from the master.

2. So any files are transferred to the minions and cached as necessary.
`/var/cache/salt/minion/files/base/*.sls`

3. The **render system** kicks off that is handed to the **state compiler** the state module invocation happens. One by one and then the running dictionary is returned. You can see the full list of task will do (**Running Dictionary:** a dictionary data structure) the state with:

`sudo salt '*' state.show_sls apache`

_It adds a key order that is used to determine the order in which will execute each task. Thr default is from the top to the bottom. _

4. **State compiler** is executing the dictionary rendered and store the results in a dictionary and send back to the master when it ends. And that is what is displayed.

Ref: [https://docs.saltproject.io/en/latest/ref/renderers/all/index.html](https://docs.saltproject.io/en/latest/ref/renderers/all/index.html)
 
### Dependencies using requisites

States in sls files are executed in order. You can change the order using requisites.

* **require** - the state can only be executed if the required state (other state) is successed executed.
```
make sure apache is running:
  service.running:
    - name: apache2  -> Function parameters (name)
    - enable: True
    - require:
      - pkg: install_apache -> The state that must be executed successfully before this one. 
```
* **watch** - The watching state only executes if the watched state executes successfully firt. If the watched state changes the watching state can add additional behavior. 

Ex. Restart apache if the files mod_status.* change. 

```
make sure apache is running:
  service.running:
    - name: apache2
    - enable: True
    - require:
      - pkg: install_apache 
    - watch: -> When this states changes apply the state enable true (restart it).
      - file: sync mod_status.conf
      - file: sync mod_status.load 
```
* **onfail** - Run an state only if another state fails. Self-healing infra.  
* **onchanges** - Execute when another state changes. It is different of watch because it does not execute when the other state is created, only when it changes. 
* **prereq** - Make a test run  (dry-run) of another state referenced in this parameter. If it would make changes (changes+TRUE) it will apply this state and later run the other state that depends on. For example, drain apache only if the website code (git defined in another state) would change. If that the case it will drain the apache before make a git pull of the website. 
* **use** - Allows an state to inherit the arguments of another state. ??

### The _in requisites
watch_in, require_in, etc. Requisites of this form force other states to depend on the state that contains the requisite. 

Ex.:

vim /srv/salt/apache.sls
```
install_apache:
  pkg.installed:
    - name: apache2

make sure apache is running:
  service.running:
    - name: apache2  -> Function parameters (name)
    - enable: True
    - require:
      - pkg: install_apache
```

Is equivalent to:
```
install_apache:
  pkg.installed:
    - name: apache2
    - require_in:
      - service: make sure apache is running

make sure apache is running:
  service.running:
    - name: apache2  -> Function parameters (name)
    - enable: True
```

### Hacer un dry-run de una receta de salt:

```
salt '...' state.apply test=True
ejemplo: salt '...' state.sls <dir>.<file> test=True
```

### Ver las recetas/states aplicadas a una maquina:

```
salt '...' state.show_states
salt '...' state.show_highstate
```

https://docs.saltproject.io/en/latest/ref/modules/all/salt.modules.state.html

See minions linked to a master:

`salt-key -L`

### Enable/Disable highstate. Stop applying minions. 

`salt 'minions*' state.[enable|disable] highstate`

### Check salt grains in a minion

`sudo salt-call --local grains.items`

### Aplly recipe in a minion:

`salt-call state.sls web.apache`

Howto deploy salt recipe prograsivelly:

### Set this around the section you want to change.

```
{% if salt['grains.get']('feature_XXXX',False) -%}
New config
{% else %}
Old config
{% endif %}
```

### Add the grain to a set of servers:

`salt-call grains.set feature_XXXX True`

### Apply the recipe again:
```
salt-call state.sls web.apache
                    [dir].[file]
```

Grains are store in minions in /etc/salt/grains 

Grains are defined by the minion which they are specific to, while pillars are defined on the master. 

Grains are generally used to provide data that is unlikely to change, at least without restarting the minion, while pillars tend to be more dynamic.

Grains are loaded when the minion process starts up, and then cached in memory. 

### Limpiar la cache de los pillars en el master.
```
rm /var/cache/salt/master/pillar_cache/*
salt-run cache.clear_all '*'
```

### Limpiar la cache de los pillars en el minion.

`salt '<node>' saltutil.refresh_pillar`

### See all grains set in a minion:

`salt myminion grains.items`

### Hacer un dry-run de una receta de salt:

`salt '...' state.apply test=True`

ejemplo: salt '...' state.sls base.<state> test=True

### Ver las recetas/states aplicadas a una maquina:
```
salt '...' state.show_states
salt '...' state.show_highstate
```
https://docs.saltproject.io/en/latest/ref/modules/all/salt.modules.state.html

### Salt Troubleshooting

`salt-call -l trace --local state.highstat`e

https://docs.saltproject.io/en/latest/topics/troubleshooting/master.html#running-states-locally

### Salt with Debug level

`salt-call test.ping -l debug`

### Get network conections information

`salt-call network.netstat`

### State with reusable variables in a Loop
```
{% for conf in ['status', 'info'] %}

mod_{{ conf }}: <- Variable from the loop
    file_manager: 
      - name: /etc/apache2/conf-available/mod_{{ conf }}.conf
      - contents: | 
          <Location "/{{ conf }}">
              SetHandler server-{{ conf }}
          </Location>
    cmd.run:
      - name: a2enmod {{ conf }} && a2enconf mod_{{ conf }}
      - creates: /etc/apache2/conf-available/mod_{{ conf }}.conf <- Only executes if the file does not exist.

{% endfor %}
```

### Use jinja variables in states to simplify code
```
# Manage Apache <- Comments in states, in jinja they are ignored, you need to use are {# 
{% if salt.gets.grains('os_family') == 'Debian' %}
{% set apache_pkg = 'apache2' %} <- set a variable
{% elif salt.gets.grains('os_family') == 'RedHat' %}
{% set apache_pkg = 'httpd' %}
{% endif %}

install_apache:
  pkg.installed:
    - name: {{ apache_pkg }} 
```

### See what states applied to a minion:
`salt 'minion' cp.list_states`

### See all state files available to the minion from its master:
`salt 'minion' cp.list_master`

### Tips about YAML (YAML idiosyncrasies)
It interpretes yes/no, on/off as true/false. You need to put them in 'on' or 'yes', etc 

### Salt Formulas

* Collection of related state files that configures a topic (example apache).
* Uses pillars for configuring.
* Some are public available.

https://github.com/saltstack-formulas

### Debug Jinja

`salt-call state.show_sls <state_name> -l debug`

It shows the rendered state file before execute it in the minion. That means you can see all the pillars and jinjas logic already applied and the generated sls file. 

## State files structure
You can include an state file inside another state file. It will be executed in order. That means it will execute the included state if it is at the beginning of the file. 

In file welcome.sls: 
```
include:
    - apache
```

**top.sls** files are used to glue multiple sls files.
Example:
```
base:
  '*':        -> target
    - apache  -> states to apply
```

With top.sls files you run all the states with highstate:

`salt 'minion' state.highstate`

Top and states files are processed in the minions. You can use jinja or python in the top files.

### Events
There are 2 buses of events. One for master another for minions.

You can see the events:

On the master:

`salt-run state.event pretty=true`

On the minion:

`salt-call state.event`

They are prepared to combine with shell scripts. That allows to make many things. 

### Send custom events from minion:

`salt-call event.send mycompany/mytag foo=Foo bar=true`

It will send the event an dnclude the values in the data section (you see the event coming to the master). The company and tag is used as namespace to classify the event. 

You can pass grains in the event:

`salt-call event.send mycompany/mytag with_grains=true`

Or choose specific grains

`salt-call event.send mycompany/mytag with_grains='[os_family]'`

It works with pillars to. 

Usefull to integrate with other tools. 

### Listen to events and trigger actions with Reactor

It is a daemon that listens to events from custom or salt events and apply state files, run modules or commands in minions. 
It is good idea to place the sls files triggered by reactor in a separate dir (/srv/reactor/reactor). It is safer and syntax is slightly different from common salt recipes. 

In master config:
```
reactor:
- 'mycompany/myevent/*':
  - /srv/reactor/highstate.sls
```

When the event arrives reactor will render the sls file. If it is slow it will delay the other actions that reactor needs to trigger.

### Beacon Models

Other way to send events. It is a salt module that executes light functions every second. They can: 

* tail a file 
* watch changes in FS
* Watch system logs
* etc

And then send a salt event to the master. 
You can configure this with reactor to make corrective actions when something happpens in the minions.

## Debug

### Start salt master with debug level enabled.

`salt-master -l debug`

Reactor logs 'gathering reactions for... '

## Salt REST API

salt.netaopi is a module that starts the api in a port. There are 3 apis available:
* **rest_cherrypy:** Recommended. Most mature. 
* **rest_tornado:** Supports concurrency.
* **rest_wsgi:** very verbose

## Others

**salt.eventsd** project allows to send salt events to brokers like slack.

**Thorium** is an extension. 

* Complex decision engine. 
* It is time-aware and tracks contexts.

## Tips

### Set a jinja variable with a default value if varible is not set. 

Extract the default value from pillar. 

`{%- set num_filtres =  salt['grains.get']('num_filtres',pillar['filter_in']['default_num_filtres']) -%}`

> **Logic:** If grain num_filtres exists, assign it to jinja variable num_filtres. If it grain does not exist (Attention! NOT EXISTS, 'None' means it exists but it is empty) set default value, in this case pillar filtres_in.default_num_filtres. 

`set var = salt['grains.get']('grain_name',default_value)`

### Call a grain from jinja:

`salt['grains.get']('grain_name',default_value)`

### Call a pillar from jinja:

`pillar['pillar_name']['sub_pillar_variable']`

### Remove empty line generated by jinja statement:

Jinja writes an empty line if a variable or value in an if statement is empty. If you want to avoid to change the resulting file (avoid salt  restarts an app because the config file changes) you use the following hyphens in the statement:

`{%- -%}`

Salt will never touch a config file if it does not change the final file result after apply sls recipe and jinja. 

### Best practices to make a default config value in an state and overwrite it based on a grain:
```
   file.managed:
     - source: salt://postfix/files/master.cf.jinja
     - defaults:  <- Default values (Dict).
         num_filtres: 5
       {% set num_filtres = salt['grains.get']('num_filtres') %}
       {% if num_filtres %}
     - context:   <- value that overwrite default value.
         num_filtres: {{ num_filtres }}
       {% endif %}
```
Ref: https://docs.saltproject.io/en/latest/ref/states/all/salt.states.file.html

### Recipe to create dir and make symlink if dir exists:
```
/usr/home/sys/mailman:
  file.directory:
    - makedirs: True

{% if not salt['file.directory_exists']('/var/lib/mailman') %}
/var/lib/mailman_symlink:
  file.symlink:
    - name: /var/lib/mailman
    - target: /usr/home/sys/mailman
{% endif %}
```