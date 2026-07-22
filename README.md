# Ansible-notes
RJP Ansible notes-
===== PAGE 1 =====
Ansible - 04Aug2025

Task:1
Configure Hostname:
[root@localhost ~]# hostnamectl set-hostname master.example.com
Verify:
[root@localhost ~]# hostname
master.example.com
Command to change your hostname immediatly:
[root@localhost ~]# bash
[root@master ~]#
Note: The same above procedure needs to be followed for node1
an node2
[root@master ~]# vim /etc/hosts
127.0.0.1 localhost localhost.localdomain localhost4
localhost4.localdomain4
::1 localhost localhost.localdomain localhost6
localhost6.localdomain6
10.0.18.2xx master.example.com master
10.0.18.2xx node1.example.com node1
10.0.18.2xx node2.example.com node2
[root@master ~]#
Accessing node1 from master
[root@master ~]# ssh root@node1.example.com
The authenticity of host 'node1.example.com (10.0.18.202)' can't be
established.
ED25519 key fingerprint is
SHA256:eLU+l4WE/KOm5rit76FusFrAQq94yGSxPElWfdlgGyA.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])?
yes
Warning: Permanently added 'node1.example.com' (ED25519) to the list
of known hosts.
root@node1.example.com's password:
Activate the web console with: systemctl enable --now cockpit.socket

===== PAGE 2 =====
Last login: Mon Aug 4 16:36:32 2025 from ::ffff:10.0.0.1
[root@node1 ~]#
[root@node1 ~]# vim /etc/hosts
127.0.0.1 localhost localhost.localdomain localhost4
localhost4.localdomain4
::1 localhost localhost.localdomain localhost6
localhost6.localdomain6
10.0.18.201 master.example.com master
10.0.18.202 node1.example.com node1
10.0.18.203 node2.example.com node2
[root@node1 ~]#
Accessing node2 from master
[root@master ~]# ssh root@node2.example.com
The authenticity of host 'node2.example.com (10.0.18.203)' can't be
established.
ED25519 key fingerprint is
SHA256:eLU+l4WE/KOm5rit76FusFrAQq94yGSxPElWfdlgGyA.
This host key is known by the following other names/addresses:
~/.ssh/known_hosts:1: node1.example.com
Are you sure you want to continue connecting (yes/no/[fingerprint])?
yes
Warning: Permanently added 'node2.example.com' (ED25519) to the list
of known hosts.
root@node2.example.com's password:
Activate the web console with: systemctl enable --now cockpit.socket
Last login: Mon Aug 4 16:37:58 2025 from ::ffff:10.0.0.1
[root@node2 ~]#
[root@node1 ~]# vim /etc/hosts
127.0.0.1 localhost localhost.localdomain localhost4
localhost4.localdomain4
::1 localhost localhost.localdomain localhost6
localhost6.localdomain6
10.0.18.201 master.example.com master
10.0.18.202 node1.example.com node1

===== PAGE 3 =====
10.0.18.203 node2.example.com node2
[root@node1 ~]#
Task:1:CompletionStatus: Sayantan Podder,Maheshwari, Andrew
Gorham, Vaikunda Raja,Ramkumar,Vrundavani,divya gora,Vamsi
Pattipati,AnilKumarRajana,Sivakumar Subramani, Parimal
Chobe,Gowri Naidu, Daniel Haber, Deepanjan Saha,Gopal,Elizabeth
Seematy,karanam Mounika,Jemima Williams,Rajaram V, Hemanth Thota
In Master:
[root@master ~]# su - student
[student@master ~]$
Task:2
UserAdd:
Node1:
[root@node1 ~]# su - devops
su: user devops does not exist or the user entry does not contain all
the required fields
User Creation Command
[root@node1 ~]# useradd devops
Verify:
[root@node1 ~]# cat /etc/passwd | tail -1
devops:x:1001:1001::/home/devops:/bin/bash
[root@node1 ~]#
[root@node1 ~]# su - devops
[devops@node1 ~]$ exit
logout
[root@node1 ~]#
Node2:
[root@node2 ~]# su - devops
su: user devops does not exist or the user entry does not contain all
the required fields

===== PAGE 4 =====
[root@node2 ~]# useradd devops
[root@node2 ~]# cat /etc/passwd | tail -5
dnsmasq:x:982:981:Dnsmasq DHCP and DNS
server:/var/lib/dnsmasq:/usr/sbin/nologin
tcpdump:x:72:72::/:/sbin/nologin
student:x:1000:1000:student:/home/student:/bin/bash
xrdp:x:981:980:Unprivileged xrdp user:/run/xrdp:/sbin/nologin
devops:x:1001:1001::/home/devops:/bin/bash
[root@node2 ~]# su - devops
[devops@node2 ~]$ exit
logout
[root@node2 ~]#
05Aug25
Logging with node1 and node2 using password:
How to Configure password:
[root@node1 ~]# passwd devops
Changing password for user devops.
New password: redhat
BAD PASSWORD: The password is shorter than 8 characters
Retype new password: redhat
passwd: all authentication tokens updated successfully.
[root@node1 ~]#
[root@node2 ~]# passwd devops
Changing password for user devops.
New password: redhat
BAD PASSWORD: The password is shorter than 8 characters
Retype new password: redhat
passwd: all authentication tokens updated successfully.
[root@node2 ~]#
[student@master ~]$ ssh devops@node1
devops@node1's password: redhat
Last failed login: Tue Aug 5 14:17:43 IST 2025 from 10.0.18.201 on
ssh:notty
There was 1 failed login attempt since the last successful login.
Last login: Tue Aug 5 14:12:00 2025
[devops@node1 ~]$ exit

===== PAGE 5 =====
logout
Connection to node1 closed.
[student@master ~]$ ssh devops@node2
The authenticity of host 'node2 (10.0.18.203)' can't be established.
ED25519 key fingerprint is
SHA256:eLU+l4WE/KOm5rit76FusFrAQq94yGSxPElWfdlgGyA.
This host key is known by the following other names/addresses:
~/.ssh/known_hosts:1: node1
Are you sure you want to continue connecting
(yes/no/[fingerprint])? yes
Warning: Permanently added 'node2' (ED25519) to the list of known
hosts.
devops@node2's password: redhat
Last login: Tue Aug 5 14:12:10 2025
[devops@node2 ~]$ exit
Passwordless Authentication:
Source: master
Destination: node1.example.com
Node1:
[student@master ~]$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/student/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/student/.ssh/id_rsa
Your public key has been saved in /home/student/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:ySsTLXio/drt4pUsfXTelZDLgvZVCIV88JsAR2Zy4yI
student@master.example.com
The key's randomart image is:
+---[RSA 3072]----+
| ooX+. |
| Oo+.o |
| E . o.= . |
| o o..o o * .|
| o + So...* ..|
| o . =.+.oo. . |
| . . + * ... . |
| o.* . |
| .o+oo |

===== PAGE 6 =====
+----[SHA256]-----+
[student@master ~]$
[student@master ~]$ ssh-copy-id devops@node1
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed:
"/home/student/.ssh/id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s),
to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you
are prompted now it is to install the new keys
devops@node1's password: redhat
Number of key(s) added: 1
Now try logging into the machine, with: "ssh 'devops@node1'"
and check to make sure that only the key(s) you wanted were added.
Verify:
[student@master ~]$ ssh devops@node1 --------------------
---------------------------------->>>>>>>Note: It won't ask password
- PasswordLess Auth
Last login: Tue Aug 5 14:19:28 2025 from 10.0.18.201
[devops@node1 ~]$
[devops@node1 ~]$ exit
logout
Connection to node1 closed.
[student@master ~]$
Node2:
[student@master ~]$ cd .ssh
[student@master .ssh]$ ls
id_rsa id_rsa.pub known_hosts known_hosts.old
[student@master .ssh]$ ssh-copy-id devops@node2
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed:
"/home/student/.ssh/id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s),
to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you
are prompted now it is to install the new keys
devops@node2's password:
Number of key(s) added: 1
Now try logging into the machine, with: "ssh 'devops@node2'"
and check to make sure that only the key(s) you wanted were added.

===== PAGE 7 =====
[student@master .ssh]$
Verify:
[student@master .ssh]$ ssh devops@node2
Last login: Tue Aug 5 14:21:06 2025 from 10.0.18.201
[devops@node2 ~]$
[devops@node2 ~]$ exit
logout
Connection to node2 closed.
[student@master .ssh]$

Task:2:CompletionStatus: Deepanjan Saha, Daniel Haber, Andrew
Gorham,Elizabeth Seematy,Vrundavani,Gowri Naidu,Sayantan
Podder,Sivakumar Subramani, Vidhi Srivastava,Gopal,
Maheshwari, Karanam Mounika, Parimal Chobe,Vaikunda
Raja, divya gora,AnilKumarRajana,Jemima Williams, Hemanth
thota,Ramkumar,Rajaram V

Configuring devops as "Sudo" user:
Task:3
Node:1
[root@node1 ~]# cd /etc/sudoers.d/
[root@node1 sudoers.d]# ls
[root@node1 sudoers.d]# vim remoteuser
devops ALL=(ALL) NOPASSWD: ALL
[root@node1 sudoers.d]#
Verify:
[devops@node1 ~]$ sudo useradd u16
[devops@node1 ~]$ cat /etc/passwd | tail -1
u16:x:1003:1003::/home/u16:/bin/bash
[devops@node1 ~]$
Node:2
[root@node2 ~]# cd /etc/sudoers.d/
[root@node2 sudoers.d]# vim remoteuser
devops ALL=(ALL) NOPASSWD: ALL

===== PAGE 8 =====
Verify:
[root@node2 sudoers.d]# su - devops
[devops@node2 ~]$ sudo useradd u20
[devops@node2 ~]$
[devops@node2 ~]$ cat /etc/passwd | tail -1
u20:x:1002:1002::/home/u20:/bin/bash
[devops@node2 ~]$
Task:3: CompletionStatus: Daniel Haber, Deepanjan
Saha, Maheshwari,Elizabeth Seematy, Andrew Gorham,Vidhi
Srivastava,Vaikunda Raja, Vrundavani,Gopal,Vamsi Pattipati,Gowri
Naidur,Ramkumar,Sayantan Podder, Parimal
Chobe,hemathkumar,divyagora,Jemima Williams,Karanam Mounika,
Sivakumar Subramani, hemanth thota,Rajaram V
05Aug2025
Task:4
Install ansible-navigator
[root@master ~]# su - student
[student@master ~]$ sudo dnf install python3-pip
[sudo] password for student: student
Last metadata expiration check: 1:45:48 ago on Tuesday 05 August 2025
02:45:07 PM.
Dependencies resolved.
=====================================================================
=======================================
Package Architecture
Version Repository
Size
=====================================================================
=======================================
Installing:
python3-
pip noarch 21.
3.1-
1.el9 appstream
1.7 M
Transaction Summary
=====================================================================
=======================================

