#PART ONE - Lab Setup


## Changing the Hostname

Let's first start with opening our terminal and ssh-ing into our dedicated host server using: `ssh root@50.116.47.11`

  Then input the password given: `_Nology123`

Now lets cleanup the hostname so we can reference this computer as the host server for our project:
  
 Starting with using nano as our editor `nano ../etc/hostname`

 Change the value in the file to "host1"

`ctrl+X` for exit

`y` for save

`Enter` for complete

## Setting Ansible up on our "Host Machine"

Now let's make our first script to run some basic commands allowing for ansible to use this as a host machine:
  
  First we'll create directories:
    `mkdir scripts`

  Then let's change directories using the `cd` command into our new folder:
    `cd scripts`

  Now we're going to write our first bash script on our terminal setting up the environment to start using Ansible with our host machine:
    `nano host_server.sh` Here's the [Link](https://github.com/pagekhristofur/ansible_lab/blob/main/host_server.sh) for the file.

  The following lines will be located in our new bash script

    #!/bin/bash

    yum update -y

    yum install epel-release -y

    yum install ansible -y


`ctrl+X` for exit

`y` for save

`Enter` for complete


From terminal lets change permissions of the file
`chmod +x host_server.sh`


Now lets run that same script
`./host_server`

Lets reboot the server from the terminal

`reboot`

## Ansible as a tool

Lets log back in with the `ssh root@50.116.47.11` command and then use our password

To check to see if Ansible was installed on our host machine, use `ansible --version`

Now some admin tasks: we're going to change the default parameter for host key checking allowing us to ssh directly into the server without any ssh keys (for our lab environment this is ok, however in any other situation ssh keys are a must.) So lets fix our configuration file by first getting to that directory:

`cd /etc/asnible`

Configure ansible.cfg 

`nano ansible.cfg`

`ctrl+W` look for "host_key_checking" then simply remove the # sign

`ctrl+X` for exit

`y` for save

`Enter` for complete

### Host Files 

We're going to get into the host files and setup our teams servers to be configured using an agentless Ansible host control, but first we need to edit our inventory of servers. Lets edit that file `nano /etc/ansible/hosts`

  Here we're going to do some fancy variables naming and grouping of our teams servers

    [servers]

    170.187.154.209
    45.79.192.109

    [servers:vars]

    ansible_user=root
    ansible_password=_Nology123

 `ctrl+X` for exit

 `y` for save

 `Enter` for complete

## Ad Hoc Commands

Our setup is complete -> we configured our host controller and the servers being worked on, lets being by seeing if Ansible can talk to these machines.

The first command we're going to run is an "ad hoc" command by using some arguments in the CLI: 

"ansible (target group of servers)linux1 (module)-m (module name) -ping"

The command should look like: `ansible servers -m -ping`

After verifying our connection to our servers, lets use an "ad hoc" or basic linux command `ansible servers -a "hostnamectl"`

This shows our servers and vital information about each.

If you'd like to try your hand at more "ad hoc" commands you can review the documentation linked at the end of the notes.

[Part 2 - The Playbook](https://github.com/pagekhristofur/ansible_lab/wiki/Ansible-Lab-Part-II)