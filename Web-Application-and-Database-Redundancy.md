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

## Database on Galera Servers

First, we need to install MariaDB on all nodes we wish to make redundant.
```
sudo apt-get update
sudo apt-get install mariadb-server -y
sudo systemctl start mariadb
sudo systemctl status mariadb
sudo mysql_secure_installation
```
Next, we have to create a config for our cluster. On each machine, put the following into `/etc/mysql/conf.d/galera.cnf`:
```
[mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider Configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Galera Cluster Configuration
wsrep_cluster_name="galera_cluster"
wsrep_cluster_address="gcomm://10.0.5.201,10.0.5.202,10.0.5.203"

# Galera Synchronization Configuration
wsrep_sst_method=rsync

# Galera Node Configuration
wsrep_node_address="[MACHINE IP]"
wsrep_node_name="[Whatever you want to call the current node]"
```
After making the database, test.

## HaProxy
```
mysql -u root -p; CREATE USER 'haproxy_check'@'10.0.6.10'; FLUSH PRIVILIGES;
GRANT ALL PRIVILEGES ON *.* TO 'haproxy_root'@'10.0.6.10' IDENTIFIED BY '<PASSWORD>' WITH GRANT OPTION;flush privileges;
mysql -u root -p -e "SELECT User, Host FROM mysql.user"
```