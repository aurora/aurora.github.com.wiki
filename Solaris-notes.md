This are some notes for configuring a Solaris 10 box collected from various sources.

## How to determine the network interface

    dladm show-dev

or

    dladm show-link

## How to configure a static IP address

Disable auto configuration via DHCP (NWAM) and enable the static (default) type:

    svcadm disable physical:nwam
    svcadm enable physical:default 
    
Add the static IP Address to the follwing files:

    /etc/hostname.<interface-name>   (eg.: hostname.hme0)
    /etc/hosts

Set the primary name of the machine to use in:

    /etc/nodename

Set the IP address of the gateway in the file:

    /etc/defaultrouter

Set the netmask of the network in the file:

    /etc/netmasks

Add the nameservers to use in the following file:

    /etc/resolv.conf

    # example
    nameserver 192.168.178.1

Copy the file `/etc/nsswitch.dns` to `/etc/nsswitch.conf` and after all things done restart the network:

    svcadm restart milestone/network
    
## How to change the Solaris shell to bash

Edit `~/.profile` and add the following lines:

    SHELL=/bin/bash
    export SHELL
    exec $SHELL

## How to determine the package a particular file belongs to

    /usr/sbin/pkgchk -l -p /usr/bin/env

## How to display processor information

    /usr/sbin/psrinfo [-v]

## How to speed-up ssh login

Edit the file /etc/ssh/sshd_config and add the following lines:

    LookupClientHostnames no
    GSSAPIAuthentication no

Than restart ssh daemon:

    svcadm restart network/ssh

## How to enable Port Forwarding

Edit the file /etc/ssh/sshd_config and enable port forwarding:

    AllowTcpForwarding yes

Than restart ssh daemon:

    svcadm restart network/ssh
