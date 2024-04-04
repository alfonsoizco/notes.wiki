### REFERENCES
Starting 	- https://docs.ansible.com/ansible/latest/getting_started/index.html

Setup		- https://docs.ansible.com/ansible/latest/reference_appendices/config.html

Create Users	- https://adamtheautomator.com/ansible-create-user/

Plabooks 	- https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html

         	- https://www.digitalocean.com/community/tutorials/configuration-management-101-writing-ansible-playbooks


Install posix module:

`ansible-galaxy collection install ansible.posix`

https://galaxy.ansible.com/ansible/posix

List all host in inventory:
`ansible-inventory --list -y`

Send commands to all hosts in the inventory:
`ansible all -m ping -u root`
`ansible all -a "df -h" -u root`

Flush cache in ansible server:

Clear the inventory cache by running the following command:
`ansible-cache --clear all`

Clear the fact cache by running the following command:
`ansible all -m setup -t /tmp/facts`

Clear the module cache by running the following command:
`rm -rf ~/.ansible/collections/*/plugins/modules`

https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-debian-11

About recipes

https://www.digitalocean.com/community/tutorials/configuration-management-101-writing-ansible-playbooks


### Viewing encrypted variables[](https://docs.ansible.com/ansible/latest/vault_guide/vault_encrypting_content.html#viewing-encrypted-variables "Permalink to this heading")

You can view the original value of an encrypted variable using the debug module. You must pass the password that was used to encrypt the variable. For example, if you stored the variable created by the last example above in a file called ‘vars.yml’, you could view the unencrypted value of that variable like this:

`ansible localhost -m ansible.builtin.debug -a var="new_user_password" -e "@vars.yml" --vault-id dev@a_password_file`

https://docs.ansible.com/ansible/latest/vault_guide/vault_encrypting_content.html

```
ansible-vault encrypt photos_cifs_creds
ansible-vault decrypt photos_cifs_creds
```

Execute ansible for moodle production that will ask for passwd to decrypt file:
```
ansible-playbook moodle_ansible.yml --vault-password-file ~/.randomfilename
```

Execute commands in all hosts directly from Ansible server
As ansible user:
```
$ ansible all -m shell -a 'uptime -p'
```
Execute playbook for 1 host only:
`ansible-playbook -e "HOSTS=demo.example.com" PLAYBOOK`

Execute the playbook on an specific host (also supports groups)
```bash
ansible-playbook /etc/ansible/playbooks/linux_initial_playbook.yml --limit MYHOST
```

Limit the exevution to few tasks with tags
```
- name: Start Apache
  service:
    name: httpd
    state: started
  tags:
    - apache
```

```
ansible-playbook playbook.yml --tags apache --limit host
```

Show all facts
```
 ansible <HOST> -m ansible.builtin.setup
```

Print an interger fact in playbook.
```
- name: check major release fact
  ansible.builtin.debug:
    var: ansible_facts["lsb"]["major_release"] | int
```

Select by version

when \[ansible_facts\]\[ansible_lsb\]\[release\] 
            "codename": "bookworm",
            "description": "Debian GNU/Linux 12 (bookworm)",
            "id": "Debian",
            "major_release": "12",
            "": "12"

#### DEBUG: Check variables loaded for a host

```bash
ansible MYHOST -m debug -a "var=hostvars[inventory_hostname]"
```

#### DEBUG: Check variables loaded for a host

```bash
ansible MYHOST -m debug -a "var=hostvars[inventory_hostname]"
```

#### Execute commands remotelly in hosts

By default, Ansible uses only five simultaneous processes. If you have more hosts than the value set for the fork count, it can increase the time it takes for Ansible to communicate with the hosts. To reboot the [atlanta] servers with 10 parallel forks:

```bash
$ ansible atlanta -a "/sbin/reboot" -f 10
```