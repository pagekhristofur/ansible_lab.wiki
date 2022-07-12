## Writing Your First Playbook
Now that we have our environment setup with our host controller and the remaining servers assigned, let's start by making our first playbook to check for our ideal text editor. 

Make a directory called files inside our ansible folder. `pwd` shows that we are in fact inside the ansible directory, then use `mkdir files` and change to the `/files` folder.

Inside the `/files` directory let's make our first playbook.
    `nano hello_ansible.yml` Linked [Here](https://github.com/pagekhristofur/ansible_lab/blob/main/helloAnsible.yml)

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
         - name: run echo command
           command: /bin/echo Hello Ansible World!

### Anatomy of a playbook file

Breaking this down theres a few must have fields for a playbook for best practices:

`name` what the console output will log for the playbook name

`hosts` the target machine(s), applied in our group `/hosts.ini` file in the `/ansible` directory

`become` which states the permissions of this playbook, in this case we are "becoming" the root user

`tasks` which should be the name of the task, and then sub-grouped into the `<module>` and then the `<state>`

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

## A DevOps Solution

Lets do some actual DevOps tasks by creating ANOTHER file inside of our `/files` directory

Here we are going to use create a live server that hosts an index.html file to serve up statically online. 

  Start by creating a file inside of the `ansible/files` directory called `server_start.yml` you can either copy it from this [LINK](https://github.com/pagekhristofur/ansible_lab/blob/main/server_start.yml) or from below:

    ---
      - name: httpd apache webserver setup
        hosts: servers
        become: yes
        tasks:
        - name: Install apache packages
          yum:
            name: httpd
            state: present
        - name: ensure httpd is running
          service:
            name: httpd
            state: started
        - name: Open port 80 for http access
          firewalld:
            service: http
            permanent: true
            state: enabled
        - name: Restart the firewalld service to load in the firewall changes
          service:
            name: firewalld
            state: restarted

Breaking this down we're using a few modules here, `<httpd>`, and `<firewalld>` but notice something specific, up until now we haven't played with the "state" field. This is an additional argument that takes in the modules current state or "action."

Lets run this playbook in the terminal across our two servers and see what happens... `ansible-playbook server_start.yml`

At this point our servers are LIVE!!! Go ahead and copy the ip address from the terminal, and plug that into your browser of choice and you should notice the default apache2 / httpd homepage. That's cute and all, but it's too barebones let's throw a little spin on it. 

### The Final Stretch

We're gonna wrap up this module with one more essence of cool by creating our own index.html page inside of our `anisble/files` directory and loading it to the default address...

  Here's a [LINK](https://github.com/pagekhristofur/ansible_lab/blob/main/index.html) to a default `index.html` with a little bit of "flair".

Let's create that html file by opening up nano again: `nano index.html` Copy and paste that into your nano editor, so we can get cooking with this site. Save, close, and let's get back to the terminal.

This one is pretty simple, we're going to write ANOTHER playbook to target our servers and push the file needed in it's own path so we can broadcast our love for little kittens to the world.

  Our FINAL playbook is going to use the `<httpd>` again AND the `<copy>` modules. Name this playbook `server_update.yml` Here's the [LINK](https://github.com/pagekhristofur/ansible_lab/blob/main/server_update.yml) and you can see the structure below:
   
 
    ---
      - name: Update the webserver
        hosts: servers
        become: yes
        tasks:
        - name: Copy index page
          copy:
            src: /etc/ansible/files/index.html
            dest: /var/www/html/
        - name: ensure httpd is running
          service:
            name: httpd
            state: started

Run this playbook, and lets see where this gets us! `ansible-playbook update_server.yml`

Now plug in either of the two server ip-addresses to view our page. There's two links embedded, one to the adoption agency where I found my best friend & kitty, and the other pointing to Ansible. Congrats! Job well done!! You did it. 

Now in order to take responsibility for our project, we also have to foot the bill. I'm not to crazy about having a couple of servers for overhead cost running on the internet unless it serves a business use case. So lets conclude by doing this final task, server shutdown. 

  We're going to change the `update_server.yml` file to shutdown the server. Let's go back into it with our editor `nano update_server.yml` and change the last line or the `<state>` of our server to "stopped". 

    ---
      - name: Update the webserver
        hosts: servers
        become: yes
        tasks:
        - name: Copy index page
          copy:
            src: /etc/ansible/files/index.html
            dest: /var/www/html/
        - name: ensure httpd is running
          service:
            name: httpd
            state: stopped

Finally, let's run this playbook using our command `ansible-playbook update_server.yml` and then refresh that page on the browser, and the link should be closed. 

One more thing in closing, you may be wondering? Why two servers?! Well for one using Ansible it is an automation tool -> so we would naturally want to duplicate our efforts; but in the world of DevOps, we are creating something called "redundancy." So ideally both servers would be serving the same information, except our "Alpha" node would be live, and our "Bravo" node would be on standby...just in case "Alpha" decides to not play nice for the day. If I were to get into next steps, I would try and figure out how we could incorporate that into this project. 

That's it. Sweet deal, but this is only a FRACTION of the power of Ansible...the possibilities are endless. Please reference the links for further information and guides below. Thanks again. 
   