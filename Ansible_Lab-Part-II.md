# Ansible_Lab Part II

## Writing our first Playbook
Now that we have our environment setup with our host controller and the remaining servers assigned, lets start by making our first playbook to check for our ideal text editor. 

Lets make a directory called files inside our ansible folder. `pwd` shows that we are in fact inside the ansible folder, now lets use `mkdir files` and change to that directory.

Inside the `/files` directory lets start by making our first playbook.
    `nano hello_ansible.yml`

  Copy this output into your new .yml file:
  
    `---
       - name: nanoeditor
         hosts: servers
         become: true
         tasks:
       - name: ensure nano is on machine
         yum:
           name: nano
           state: latest
       - name: run echo command`
         command: /bin/echo Hello Ansible World!
