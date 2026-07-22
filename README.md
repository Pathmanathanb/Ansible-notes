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

