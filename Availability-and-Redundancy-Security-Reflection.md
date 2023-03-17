## Overview

The current structure of the network is this:

![image](https://user-images.githubusercontent.com/71024428/225945805-209ea6d0-c777-4518-b41d-7720802c109d.png)

This reflection is made to look over this network and find a few problem areas, as well as offering options on how to fix them. No network is perfect.

## Problem 1

ICMP traffic is currently not restricted in our switches. Completely unsecured, ICMP tunneling becomes a possible attack that can be executed on our network. As well, this can be utilized by an attacker with Nmap to scan what ports are open on our systems, among other things. Refer to [this](https://github.com/Tis-arch/SEC335/wiki/Activity-2.1:-Host-Discovery) for some basic host discovery methods that may utilize ICMP.

The solution is to limit the use of ICMP traffic via the switch configurations. [VyOS has a plethora of documentation on how to limit this type of traffic.](https://docs.vyos.io/en/latest/configuration/firewall/general.html)

## Problem 2

SSH is somewhat limited on our network, but is still open. While SSH is secure as can be, we should try to limit it where it's not needed. `hosts.deny` would be a good place to make sure we can lock down unnecessary hosts, as well as further restricting them on VyOS. Implementing google auth on every possible open host would be good as well, but time is limited enough to where it may not be an option.

## Problem 3

We have a database placed on these machines, but it may not be enough to have them on just those. If every host is found and attacked at the same time, we could lose everything. A solution to this would be to also have an off-network backup, such as one on AWS. In the case of an entire network becoming compromised to the point where redundancy doesn't matter, especially on one so small, we should take measures to have backups where they can't be harmed by a fast hacker.