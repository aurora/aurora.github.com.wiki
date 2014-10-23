This are some OSX (and BSD) related notes collected from various sources.

## How to setup an ethernet alias

This can be done using the `ifconfig` tool. The IP and netmask has to be set according to the netmask of the network, for example:

    ifconfig en0 alias 10.0.0.21 netmask 0xffffff00

The alias can be removed with the following command:

    ifconfig en0 -alias 10.0.0.21

## How to flush DNS cache

Before Mac OS X 10.10:

    dscacheutil -flushcache

Apparently this was changed in OSX 10.10, because the above method does not work anylonger for me. Use the following instead:

    sudo discoveryutil udnsflushcaches

