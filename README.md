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

