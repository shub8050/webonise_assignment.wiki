# SERVER 1 (IP: 54.199.237.168)

## Step 1: Install ansible
```
apt-get update
apt-get install software-properties-common
apt-add-repository --yes --update ppa:ansible/ansible
apt-get install ansible
```

### Step 2: Create SSH Key
`ssh-keygen` <br/>
Push the keys to both the remote servers.

### Step 3: Add the server details in /etc/ansible/hosts
```
[weboservers]
54.199.237.168
52.197.141.20
```
### Step 4: Test the connection
`ansible -m ping weboservers`
### Step 5: Create an ansible role 
`ansible-galaxy init postgresql --offline` and add the files.
### Step 6: Create ansible playbook
and run the playbook: `ansible-playbook ansible-playbook.yml` <br/>
* ansible-playbook.yml
```
---
- name: Create a PostgreSQL DB server, install htop, curl, sysstat and a user with sudo privileges
  hosts: weboservers
  become: yes
  become_user: root

  roles:
  - postgresql
  tasks:
   - name: Installing htop
     command: apt-get install htop -y

   - name: Installing curl
     command: apt-get install curl -y

   - name: Installing sysystat
     command: apt-get install sysstat  -y

   - name: Create admins group
     group: name=admins system=yes state=present

   - name: Make sure we can sudo as admin group
     lineinfile: dest=/etc/sudoers state=present regexp='^%admins' line='%admins ALL=(ALL) NOPASSWD:ALL'

   - name: Create a user with sudo privileges
     user:
      name: deploy
      groups: admins
      append: yes
```
