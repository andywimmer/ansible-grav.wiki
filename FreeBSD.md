There are a few extra steps required for FreeBSD. Notably, using Ansible to run two commands via SSH prior to running the playbook:

*   First command installs Python3 so Ansible can function

*   Second command fetches and extracts ports via portsnap - this is for later installation of APCu cache. \[Note: the `portsnap fetch extract` command can take several minutes to complete\]

### Install Ansible on your host or 'control' machine per the [instructions](http://docs.ansible.com/ansible/intro_installation.html#installing-the-control-machine)

*   macOS: `$ sudo easy_install pip && sudo pip install ansible`

### Clone repo

1.  `$ cd /your/dev/folder`

2.  `$ git clone https://github.com/andywimmer/ansible-grav.git && cd ansible-grav`

### Modify hosts file

```
[prod]
server-ip domain= ansible_python_interpreter=/usr/local/bin/python3
```

1.  Change `server-ip` to target IP

2.  Add FQDN after `domain=` such as:

    *   `domain=yourdomain.com`

    *   or

    *   `domain=subdomain.example.xyz`

    *   **do not include the 'www'**

### Modify ansible.cfg file

```
[defaults]
inventory=hosts
stdout_callback=skippy
remote_user=root
private_key_file=/path/to/.ssh/key_rsa
```
1.  Change `remote_user` if necessary

2.  Change `private_key_file` accordingly

### Install Python 3 on target using ansible

*   `$ ansible -m raw -a 'pkg install -y python3' prod`

    *   If not root on target: `$ ansible -m raw -a 'sudo pkg install -y python3' prod`

### Fetch and extract ports using ansible

*   `$ ansible -m raw -a 'portsnap fetch extract' prod`

    *   If not root on target: `$ ansible -m raw -a 'sudo portsnap fetch extract' prod`

### Run playbook

*   `$ ansible-playbook provisions.yml`
