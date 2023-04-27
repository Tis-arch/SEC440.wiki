# Instance Creation

Hopping off of AWS last lab, we need to create an instance. Selecting Amazon Linux (Ubuntu didn't work for me), t2 micro (the default), our previously established keypair and a security group we either made last time or a new one if changes need to be made.

## Wireguard creation on the AWS Machine

Wireguard creation on Amazon Linux is a bit strange, as first you need to add some extra repositories to actually access Wireguard.

```
amazon-linux-extras install -y epel
export rwfile="/etc/yum.repos.d/wireguard.repo"
export rwurl="https://copr.fedorainfracloud.org/coprs/jdoss/wireguard/repo/epel-7/jdoss-wireguard-epel-7.repo"
sudo wget --output-document="$rwfile" "$rwurl"
sudo yum clean all
sudo yum install wireguard-dkms wireguard-tools
```

After installing it, we have to create our wireguard connection.

```
sudo -i
cd /etc/wireguard/
umask 077
dest="/etc/wireguard"
vpnif="wg0"
_vpn_server_ip='10.106.28.1/32'
_vpn_server_udp_port='51194'
_vpn_server_ec2_ip4=$(curl -s http://checkip.amazonaws.com)
publkey="${dest}/$HOSTNAME.${vpnif}.publickey"
privatekey="${dest}/$HOSTNAME.${vpnif}.privatekey"
pskkey="${dest}/$HOSTNAME.${vpnif}.presharedkey"
wgconf="/etc/wireguard/${vpnif}.conf"
wg genkey | tee "${privatekey}" | wg pubkey > "${publkey}"
wg genpsk > "${pskkey}"
```


