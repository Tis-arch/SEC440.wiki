## Project List/Plan
* Configure VyOS for OPT, including adding VRRP.
* Configure Web01 and 2 boxes with both index and redundancy
* Configure Haproxy boxes and create redundancy between them.

## VyOs

Project 1 has the primary details on how to do VRRP, so we had to apply the commands to OPT on both firewalls to make sure these new proxies stay up.

## Web Servers

Also covered in earlier courses, we can change the index file of a site by creating a text file in `/var/www/html` called `index.html`.

## Haproxy
For the commands I used, we first had to install Haproxy on the boxes.

```
sudo apt update
sudo apt install haproxy
sudo nano /etc/haproxy/haproxy.cfg
```
The contents of the config file are:

```
frontend myweb
bind *:80
option tcplog
mode tcp
default_backend web-servers
backend web-servers
mode tcp
balance roundrobin
option tcp-check
server web01 10.0.5.100:80 check fall 3 rise 2
server web02 10.0.5.101:80 check fall 3 rise 2
```
This is applied to both so they can look for each other.

I also installed `keepalived` on both boxes for redundancy.
```
vrrp_script chk_haproxy {
    script "killall -0 haproxy"
    interval 2
    weight 2
}

vrrp_instance VI_1 {
    interface ens160
    state BACKUP # set this to BACKUP on the other machine
    priority 100       # set this to 100 on the other machine
    virtual_router_id 51
    smtp_alert          # Activate email notifications
    authentication {
        auth_type AH
        auth_pass myPassw0rd      # Set this to some secret phrase
    }
    # The virtual ip address shared between the two loadbalancers
    virtual_ipaddress {
10.0.6.10/24
    }
    # Use the script above to check if we should fail over
    track_script {
        chk_haproxy
    }
}
```
