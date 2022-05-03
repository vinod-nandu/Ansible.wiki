Ansible doesnot require any agent software to be installed on our machine.
Instead it uses passwordless ssh.
Note:Ansible uses agentless policy

1 Generate ssh keys on the controller machine
  ssh -keygen

2 Copy the public key into the all the managed hosts
  ssh-copy-id username@ip-adress-of-managed-host

3 Repeat Step No 2 for all the managed hosts

Ansible performs remote configuration by reading information
from a file called inventory file.The default inventory file is
present in /etc/ansible/hosts.
In this file we should define the ip adress of all the managed hosts that we want ansible to control

sudo vim /etc/ansible/hosts
Go into insert mode by pressing i
Enter the ip adresses of all the managed hosts
192.168.60.12
192.168.60.13
192.168.60.14
192.168.60.15
Save and quit(Esc :wq)

Ansible uses the following thre modes for remote configuration
1 Ansible adhoc commands
2 Ansible playbooks
3 Ansible roles

Impotant modules in ansible
1 command : This is used for executing basic linux commands on 	    the remote machines
2 shell: This is used for executing linux commands which involve
	 redirection and piping
3 ping: Used to check if a remote manged host is pingable or not
4 copy: Used to copy files from controller into managed hosts
5 fetch: Used to copy files from managed hosts into controller
6 user: Used for creating users on the managed hosts and for
        controlling their accounts
7 file: Used for creating files and directories on the managed
        hosts
8 git: Used to automate the checkin and checkout process in
       git version controlling
9 apt: Used for installing packages on the ubuntu based linux        machines
10 yum:Used for installing packages in rhel,oel,centos,fedora 
11 servcie: Used for starting or stopping services
12 uri : used to check if a remote url is reachable or not
13 debug :Used to capture the output of any specific ansible
 	  module and display it on the console
14 ec2: Used for configuring servers on the AWS cloud


Adhoc commands
===============
Syntax:
   ansible all/group/ipadress -m modulename -a 'arguments'

UseCase1
Execute ls -l command on all the manged hosts
ansible all -m command -a 'ls -l'

UseCase2
Excecute ls -l command on all the managed nodes and store the output in file1
ansible all -m shell -a 'ls -l > file1' -b

UseCase3
Go to all the manged hosts and capture info about all the users who are using /bin/bash from /etc/passwd file and store in file2
ansible all -m shell -a 'grep /bin/bash /etc/passwd > file2' -b


UseCase4
Copy a file present on the controller into all the managed hosts
ansible all  -m copy -a 'src=ansbilesample dest=/home/vagrant' 
We can also copy directories along with all its subdirectories
and files
 ansible all -m copy -a 'src=d1 dest=/home/vagrant' -b


# Day 3

Copy module can also be used for changing the ownership,group ownership and permissions on the file that is copied into the managed nodes

ansible all -m copy -a 'src=file1 dest=/home/vagrant owner=root
group=root mode=777' -b

We can also copy content into a file using copy module
ansible all -m copy -a 'content="Hello Intelliq \n"                                dest=/home/vagrant/myinventory'

FileModule
This is used for creating files or directories on the managed nodes.We can also change the ownership,group ownership and permission of the files created on the managed nodes

To create a file we can use state=touch

Ansible to create a file called intelliqfile on all the managed hosts
 ansible all -m file -a 'name=intelliqfile dest=/home/vagrant                                                 state=touch' -b

To create a directory we can use state=directory
Ansible command to create a directory on all the manage hosts
 ansible all -m file -a 'name=intelliqdir dest=/home/vagrant                                            state=directory' -b

We can also create complete folder structure on the managed hosts
ansible all -m file -a 'name=d1/d2/d3/d4/d5  dest=/home/vagrant                                             state=directory' -b


To control the ownership and group ownership and also the permissions on that file
ansible all -m file -a 'name=intelliqfile dest=/home/vagrant          state=touch owner=vagrant group=intelliq mode=000' -b


To recursively change the ownership groupownership and permissions from d3 folder to all its subfolders and files
ansible all -m file -a 'name=d1/d2/d3  dest=/home/vagrant       state=directory owner=intelliq group=intelliq mode=777                                                recurse=yes' -b


APT Module
==============
This is used for installaing or unistalling packages on the managed hosts

Ansible command to install tree on all manged hosts after
 upgrading the apt repository
 ansible all -m apt -a 'name=tree state=present                                                            update_cache=yes' -b

Ansible commna dto install apache2 on one machine
ansible 192.168.60.12 -m apt -a 'name=apache2 state=present' -b


# Day 4

Configuring ansible on AWS
=============================
1 Create 2 or more aws instances(Ubuntu14)
2 Name the 1st instance as controller
  and other instances as server1,2,3,etc
3 Open the terminal of controller machine   through git
4 Install ansible
5 Create a user called ansible
  sudo useradd -m ansible
6 Assign password for that user
  sudo passwd ansible

7 Open another gitbash and go to server1
8 sudo vim  /etc/ssh/sshd_config
  Search for passwordauthentication and
  change it from no to yes
9 Restart ssh service
  sudo service ssh restart
10 Reset passwd for ubuntu user
   sudo passwd ubuntu

Repeat Step-7-10 on all the managed hosts

11 Go to controller machine
13 sudo vim /etc/ansible/hosts
   Enter tie private ips of all the managed    hosts

14 sudo su - ansible
15 ssh-keygen
16 ssh-copy-id ubuntu@private-ip-of-mangedhost
Repeat step 16 for all manged host ip adresses

Playbooks
===========
The adhoc commands that we have used till now can work only on one module and one set of arguments.

To perform complex configuration management activites we can use ansible playbooks
Playbooks are created in yml syntax and they are useful for running multiple ansible modules
with different set of arguments

Using playbooks it is possible to convert complex CM tasks into easily repetable routines

Create an ansible playbook for crearing directory on all the manged hosts and copying a file into that directoy

vim playbook1.yml
Go into insert mode by pressing i

---
- name: Creating dirs and coping files
  hosts: all
  tasks:
   - name: create directory
     file:
      name: /home/ubuntu/dir1
      state: directory
   - name: copy file
     copy:
      src: /home/ansible/file1
      dest: /home/ubuntu/dir1
...

Save and quit (Esc :wq)

To check the syntax of the above playbook
ansible-playbook playbook1.yml --syntax-check

To run the above playbook
ansible-playbook playbook1.yml

Create an ansible playbook for creating a user
called intelliq on all the manged hosts and capture the user info from /etc/passwd file

vim playbook2.yml
Go into insertmode by pressing 'i'

---
- name: Creating users and capturing their info
  hosts: all
  tasks:
   - name: User Creation
     user:
      name: intelliq
      password: mypassword
      home: /home/ansible
      shell: /bin/bash
   - name: Capture intelliq info from /etc/passwd
     shell: grep intelliq /etc/passwd > file1
   - name: Fetching file1 into controller
     fetch:
      src: /home/ubuntu/file1
      dest: /home/ansible


...

# Day 5

UseCase
1 Install apache2 on one managed host
2 Edit the content of index.html file
3 Restart apache2
4 Check whether url is responding or not

vim playbook3.yml
Go into insert mode by pressing 'i'

---
- name: Configuring apache2
  hosts: 192.168.60.14
  become: yes
  tasks:
   - name: Installing apache2
     apt:
      name: apache2
      state: present
   - name: Edit index.html file
     copy:
      content: "Hi This is the home page of IntelliQ"
      dest: /var/www/html/index.html
   - name: Restart apache2
     service:
      name: apache2
      state: restarted
   - name: Checking url response
     uri:
      url: http://192.168.60.14
      status: 200   
...

UseCase
Create a playbook for copying file from one managed host
to another managed host

---
- hosts: 192.168.60.22
  tasks:
   - name: Fetch file from 1st managed node
     fetch:
      src: /home/vagrant/file1
      dest: /home/vagrant
- hosts: 192.168.60.23
  tasks:
   - name: Sending file from controller to managenode2
     copy:
      src: /home/vagrant/192.168.60.22/home/vagrant/file1
      dest: /home/vagrant


...


UseCase
1 Install git on all managed hosts
2 Create a new directory on all the managed hosts
3 Clone a git rpository into that directory

vim playbook5.yml
Go into isnert mode by pressing 'i'
---
- name: Working on Git
  hosts: all
  tasks:
   - name: Installing git
     apt:
      name: git
      state: present
      update_cache: yes
   - name: Creating a directory
     file:
      name: /home/vagrant/git_folder
      state: directory
   - name: Cloning Git repo
     git:
      dest: /home/vagrant/git_folder
      repo: https://github.com/selenium-                                 saikrishna/testing.git
      clone: yes
...


# Day 6

Variables in Ansible
======================
These are classified into 3 types
1 Global Scope
2 Play Scope
3 HostScope

Global Scope are declared at the command prompt and they 
can effect all the plays in the complete playbook

PlayScope variables are declared at the level of individual
plays and they will work on only a single play

Host Scope variables defined to work on a group of hosts
or on a single host as given in the inventory file

Global Scope variables
---------------------------
UseCase
Create a playbook which can be used for installing or
unistalling paakcges
vim playbooks6.yml
Go into insert mode by pressing 'i'

---
- name: Installing or uninstalling packages
  hosts: all
  tasks:
   - name: Installing/uninstalling
     apt:
      name: "{{a}}"
      state: "{{b}}"
      update_cache: "{{c}}"
...
Save and quit(Esc :wq)

To run the above playbook for installing tree
ansible-playbook playbook6.yml --extra-vars "a=tree b=present c=no" -b

We can also use it for uninstalling git
ansible-playbook playbook6.yml --extra-vars "a=git b=absent c=yes" -b
UseCase
Create a playbook for creating directories or file and also controlling the ownership permissions etc

vim playbook7.yml
Go into insert mode by pressing  'i'
---
- name: Creating files/directories changing perm etc
  hosts: all
  tasks:
   - name: create file/dir
     file:
      name: "{{a}}"
      state: "{{b}}"
      owner: "{{c}}"
      group: "{{d}}"
      mode: "{{e}}"
...
Save and quit (Esc :wq)
To create a directory with the above play book
ansible-playbook playbook7.yml --extra-vars "a=/home/vagrant/d1 b=directory c=intelliq d=root e=777"                                                         -b

to create a file using the same playbook
 ansible-playbook playbook7.yml --extra-vars "a=/home/vagrant/d1/file1 b=touch c=vagrant d=intelliq                                                  e=000" -b

Playscope variable
UseCase
Create a playbook for installing apache2 using playscope
varaible.The same playbook should be capable of working
on installation or uinstallation of other packages

vim playbokk8.yml
Go into insert mode by pressing 'i'
---
- name: Installing apahce2
  hosts: all
  vars:
   a: apache2
   b: present
   c: no
  tasks:
   - name: Apache installation
     apt:
      name: "{{a}}"
      state: "{{b}}"
      update_cache: "{{c}}"
...
Save and quit(Esc :wq)

To run tha above playbook
ansible-playbook playbook8.yml -b
It will install apache2

The above playbook works as a template whose default behaviour is installing apache but we can make the same playbook to install any oher package instead of apache2
by passing the values as global scope

ansible-playbook playbook8.yml --extra-vars "a=git b=absent c=no" -b

Order of presendence
----------------------
Global scope variables are given the higgest priority
Host Scope variables have next level of priority
Play scope variables are given the least priority


# Day 7

Working on group of hosts
------------------------------
Create directory call group_vars in the same folder where all the playbooks are present.In this folder create file whose name is same as that of the group name in /etc/ansible/hosts file.In this file define the varaible

mkdir group_vars
cd group_vars
cat > webserver
a: apache2
b: present
c: no
ctrl+d to come out of cat command

cd ..   Come back to the folder where all the playbooks are present
vim playbook9.yml
Go into insert mode by pressing 'i'
---
- name: Using host scope varaibles
  hosts: webserver
  tasks:
   - name: Installing apache2
     apt:
      name: "{{a}}"
      state: "{{b}}"
      update_cache: "{{c}}"

...



cd group_vars
cat > lb
a: sai
b: intelliq
c: /home/vagrant/sai
d: /bin/bash
ctrl+d to come out of cat command
vim playbook10.yml
---
- name: UserCreation
  hosts: lb
  tasks:
   - name: Creating users
     user:
      name: "{{a}}"
      password: "{{b}}"
      home: "{{c}}"
      shell: "{{d}}"
...

Working on individual hosts
-------------------------------
Create a folder called host_vars in the same folder where all the playbooks are present.In this folder create file whose name should be the same as the ip adress of a machine from inventory file

mkdir host_vars
cd host_vars
cat > 192.168.60.22
a: tree
b: present
c: no
Come out of the file by pressing ctrl+d(EOF)

cd .. Come back to the folder where the playbooks are present
vim playbook1.yml
---
- name: Using host scope variables
  hosts: 192.168.60.22
  tasks:
   - name: installing tree
     apt:
      name: "{{a}}"
      state: "{{b}}"
      update_cache: "{{c}}"

...

Loops in ansible
--------------------
Loops can be implemented in ansible using with_items.
Using this concept we can send multiple arguments to a single module

UseCase
Create playbook for installing multiple packages like maven,firewalld,apache2,tree etc
vim playbook12.yml

---
- name: Insatlling packages
  hosts: all
  tasks:
   - name: installing softwares
     apt:
      name: "{{item}}"
      state: present
      update_cache: no
     with_items:
      - tree
      - apache2
      - firewalld
...

with_items can also be used to pass multiple values to any ansible module
UseCase
Create playbook for installaing or unistalling different packages and for updating or not updating the apt repository
vim playbook13.yml
---
- name: Installing/uninstalling packages
  hosts: all
  tasks:
   - name: installing and uninstalling softwares
     apt:
      name: "{{item.a}}"
      state: "{{item.b}}"
      update_cache: "{{item.c}}"
     with_items:
      - {a: tree,b: present,c: no}
      - {a: apache2,b: absent,c: yes}
      - {a: firewalld,b: absent,c: no}
...

UseCase
Create a playbook for creating multiple users and also files or directories in those user home directories
vim playbook14.yml
---
- name: Creating users and creating files
  hosts: all
  tasks:
   - name: Creating users
     user:
      name: "{{item.a}}"
      password: "{{item.b}}"
      home: "{{item.c}}"
     with_items:
      - {a: hari,b: intelliq,c: /home/hari}
      - {a: ravi,b: newpassword,c: /home/ravi}
   - name: creating files or directories in user home directories
     file:
      name: "{{item.a}}"
      state: "{{item.b}}"
      mode: "{{item.c}}"
     with_items:
      - {a: /home/hari/file1,b: touch,c: 777}
      - {a: /home/ravi/d1,b: directory,c: 000}
...

Multiple playbooks can be calle dform one single playbook using "include"
This helps us in creating playbooks which are more modular

UseCase
Create an ansible play for installing maven.Call this play from another playbook

vim playbook15.yml
---
- name: Installing maven
  apt:
   name: maven
   state: present
...

vim playbook16.yml
---
- name: Calling other playbooks
  hosts: all
  tasks:
   - include:
      playbooks15.yml


Create 4 plays 
1 for isntalling apache using apt
2 editing the content of index.html using copy
3 restaring apache2 using service
4 checking url is rechable using uri module

vim apache2_installation
---
- name: Installing apache2
  apt:
   name: apache2
   state: present
   update_cache: yes
...

vim edit_index.html
---
- name: editing index.html file
  copy:
   content: "Welcome to apache2 home page"
   dest: /var/www/html/index.html
...

vim apache2_restart
---
- name: Restarting apache2
  service:
   name: apache2
   state: restarted
...

vim apache2_url_response
---
- name: Checking apache2 url response
  uri:
   url: "http://192.168.60.22"
   status: 200
...

vim apache2_config
---
- name: Configuring apache2
  hosts: 192.168.60.22
  tasks:
   - include: "{{item}}"
     with_items:
      - apache_installation
      - edit_index.html
      - apache2_restart
      - apache2_url_response
...

To execute
ansible-playbook apache2_config -b


When conditions
-----------------
If we want ot execute a specific task only when
a particular condition is true then we can use
"when" conditions

UseCase
Install tree when a=10
vim playbook17.yml
---
- name: Implementing when
  hosts: all
  vars:
   a: 10
  tasks:
   - apt:
      name: tree
      state: present
     when: a==10
...


Debug Module
--------------
This module is used displaying the output of any executed module.The results can be captured in a register variable and using debug module display on the screen



Create an ansible playbook for installing apache2 and capture the results using register
and display them on the screen using debug module

---
- name: Using debug and register
  hosts: 192.168.60.22
  tasks:
   - name: Installing apache2
     apt:
      name: apache2
      state: present
     register: results
   - name: Displaying the output
     debug:
      var: results
...


# Day 9

StatsModule
--------------
This is used to find the statistics of a direcotry or file
We can use it to find if a file or dir is present on a manged host.Similary we can check its permissions,ownership etc

USeCase
Crea an ansible playbook to chekc if a directory is presnet on a managed host or not.If the directory is present create a file in it

vim palybook19.yml
---
- name: Using stats module
  hosts: 192.168.60.22
  tasks:
   - name: Checking if /home/vagrant is present
     stat:
      path: /home/vagrant1
     register: results
   - name : Displaying output of stat module
     debug:
      var: results
   - name: Creating file
     file:
      name: /home/vagrant/file575
      state: touch
     when:
      results.stat.isdir == true
...

Create a user Ravi on all the managed nodes and assign passwod,home dir etc.If the user is laready present on any managed node donot make any changes to that user account

---
- name: Use Creation
  hosts: all
  tasks:
   - name: checking home dir of user /home/ravi
     stat:
      path: /home/ravi
     register: results
   - name: Display output of stat module
     debug:
      var: results
   - name: User Creation
     user:
      name: ravi
      password: abc
      home: /home/vagrant/ravi
      shell: /bin/bash
     when:
      results.stat.exists == false

Tagging Modules
-----------------
The modules in a playbook can be given specific tags(names)
Using these tags it becomes possible to execute only that particular module rather than executing the entire playbook

UseCase
Install tree apahce2 and git.tag tree and paach2 but donot tag git installation
vim playbook21.yml
---
- name: Tagging modules
  hosts: 192.168.60.22
  tasks:
   - name: installing tree
     apt:
      name: tree
      state: present
     tags:
      tree_installation
   - name: installing apache
     apt:
      name: apache2
      state: present
     tags:
      apache2_installation
   - name: installing git
      apt:
      name: git
      state: present
...

To execute all the tagged modules
ansible-playbook playbokk21.yml --tags=tagged -b

To execute all the untagged modules
ansible-playbook playbokk21.yml --tags=untagged -b

To execute modules with a specific tag name
ansible-playbook playbook21.yml --tags=apache2_installation                                                        -b



Handlers
------------
If we want to execute any module only if a previous modules is executed successfully and also it has done some changes we can use handlers

Handlers are used in combination with "notify" keyword
A successfull module sends its result to notify and based on that the handler gets execute

Handlers are given in allignment with the tasks

Handlers are executed only after all the tasks are execute

If multiple modules call the same handlers multiple time
the handler will be executed only once

The handlers are executed only in the order that they are given in the handlers section and not in the order that they are called in the tasks section

UseCase
Install apache2
Edit index.html file
If edit is successfull ie (done some changes) restart apache2

vim playbook23.yml

---
- name: Using handlers
  hosts: 192.168.60.23
  tasks:
   - name: Installing apache2
     apt:
      name: apache2
      state: present
   - name: Edit index.html
     copy:
      content: "Welcome to intelliq"
      dest: /var/www/html/index.html
     notify: restart_apache2
  handlers:
   - name: restart_apache2
     service:
      name: apache2
      state: restarted
...
