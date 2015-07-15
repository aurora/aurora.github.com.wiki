This are some OSX (and BSD) related notes collected from various sources.

## How to setup an ethernet alias

This can be done using the `ifconfig` tool. The IP and netmask has to be set according to the netmask of the network, for example:

    ifconfig en0 alias 10.0.0.21 netmask 0xffffff00

The alias can be removed with the following command:

    ifconfig en0 -alias 10.0.0.21

## How to flush DNS cache

Mac OS X <= 10.6:

    dscacheutil -flushcache

Mac OS X > 10.6, < 10.10, >= 10.10.4

    sudo killall -HUP mDNSResponder

Mac OS X >= 10.10, < 10.10.4

    sudo discoveryutil udnsflushcaches

