# Network Redundancy

We've been provided a bunch of equipment for this course. The main point is to introduce redundancy by having copies of the VyOS switches and CentOS Web servers. We are using a few different networks in this course, as well. Below is the current structure.

![image](https://user-images.githubusercontent.com/71024428/224238922-863852a2-1279-4ea4-b2e7-662631ef70f3.png)

## XUbuntu Configs

Xubuntu configuration is as standard as you can get due to the GUI nature. Follow any network assignments and make sure to set the adapters to the right networks.

## VyOS Configs

[Here](https://github.com/Tis-arch/SEC-480/wiki/VyOS-Configs) is a list of VyOS configs for creating a base snapshot around. 

We also added some extra rules to help the Web servers communicate on WAN despite being on the LAN network.

```
configure
show nat destination
set nat destination rule 10 description "HTTP 2 WEB01 on WAN"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 10.0.5.100
set nat destination rule 10 translation port 80
commit
save
set nat destination rule 20 description "SSH 2 WEB01 on WAN"
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 10.0.5.100
set nat destination rule 20 translation port 22
```

## VRRP Rules

Similarly, these rules on our VyOS machines will help establish a group between the two switches and ensure one stays up if the other goes down. The only difference between them on each machine is one should have both priorities higher than the other machine to designate a master.

```
configure
set high-availability vrrp group WAN vrid 10
set high-availability vrrp group WAN interface eth0
set high-availability vrrp group WAN priority '200'
set high-availability vrrp group WAN address 10.0.17.111/24
set high-availability vrrp group LAN vrid 20
set high-availability vrrp group LAN interface eth1
set high-availability vrrp group LAN priority '200'
set high-availability vrrp group LAN address 10.0.5.1/24
commit
save
```

## CentOS

Once you have any network assignments, it's best to use `nmtui` for this process.

To install Apache to run the web server, run the following

```
sudo yum update
yum install httpd
systemctl start httpd
systemctl enable httpd.service
firewall-cmd --add-service=http --permanent
firewall-cmd --reload
```

## Single User Hack

Don't know the password to your Debian based machine? The base configs can be fixed by following [this page here.](https://github.com/Tis-arch/SEC335/wiki/Quick-Single-User-Hack:-Debian)

## Google-Based 2FA

On the web servers, run the following.

```
sudo yum search epel
sudo yum install epel-release
sudo yum install google-authenticator qrencode-libs
yum install google-authenticator
google-authenticator
```

Take the secret key and information, such as root@localhost.localdomain, and put it into Authenticator on your phone.

## Reflection

This lab was decently easy, with a bunch of setup. My only problem was journaling, I wasn't too quick on that.