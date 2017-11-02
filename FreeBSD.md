# Usage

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

