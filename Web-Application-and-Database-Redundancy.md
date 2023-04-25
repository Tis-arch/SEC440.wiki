For the start of this lab, I aimed for making our web servers redundant.

## PCS Pacemaker

I used a solution I found to help keep up redundancy with something other than keepalived. PCS Pacemaker's documentation is pretty easygoing. Starting on both WEB01 and 2:

```
yum install pcs pacemaker fence-agents-all -y
firewall-cmd --add-service=high-availability --permanent && firewall-cmd --reload
firewall-cmd --list-all
passwd hacluster
systemctl enable pcsd
systemctl start pcsd
pcs cluster auth 10.0.5.100 10.0.5.101
```
Then, exclusively on 01.
```
pcs cluster setup --start --force --name webserver 10.0.5.100 10.0.5.101
pcs cluster enable --all
pcs resource create VirtualIP IPaddr2 ip=10.0.5.110 cidr_netmask=24 --group webserverCA
```
Then, back to both.
```
pcs property set stonith-enabled=false
systemctl restart pcsd
```
These ensure the servers keep each other up, but still nothing of the databases themselves.
