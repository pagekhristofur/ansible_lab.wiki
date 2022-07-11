## Writing our first Playbook
Now that we have our environment setup with our host controller and the remaining servers assigned, lets start by making our first playbook to check for our ideal text editor. 

Lets make a directory called files inside our ansible folder. `pwd` shows that we are in fact inside the ansible folder, now lets use `mkdir files` and change to that directory.

Inside the `/files` directory lets start by making our first playbook.
    `nano hello_ansible.yml`

  Copy this output into your new .yml file:
  
     ---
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

### Anatomy of a playbook file

Breaking this down theres a few must have fields for a playbook for best practices:

`name` what the console output will log for the playbook name

`hosts` the target machine(s), applied in our group `/hosts.ini` file in the `/ansible` directory

`become` which states the permissions of this playbook, in this case we are "becoming" the root user

`tasks` which should be the name of the task, and then subgrouped into the `<module>` and then the `<state>`

In addition to this we're also adding an echo message so that we can see an output checking the status of our servers "listening"

Let's close this up: `ctrl+X` for exit, `y` for save, and `Enter` for complete.

### The Magic!!

Inside of our terminal go ahead and type out the following command: `anisble-playbook hello_ansible.yml`

BOOM! Now we've got some crosstalk!

Ok, but we're not done yet. Lets do some actual devops stuff, so we feel a bit cooler now. 

### A Short Summary

To this point, we've done quite a bit of work.

* Installed Ansible on a Host Controller

* Renamed our Host Controller

* Created a few directories

* Added servers to our inventory to manipulate

* Talked to the servers using a "module" argument `ping` 

* Created a "helloAnsible" playbook file that printed out some text, and made sure our handy text editor was installed.

So good job, pat yourself on the back...but we're not done yet.

Lets do some actual DevOps tasks by creating ANOTHER file inside of our `/files` directory


