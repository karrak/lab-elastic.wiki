Create a Linux VM from any open source distributions. I am using Oracle Linux 6.

***

## Create User
Create a user called elastic with group elastic
`useradd --user-group elastic`

Check the user 
`id elastic`

Set password
`passwd elastic`

Add user to shudders list
`visudo`
Find the row `root    ALL=(ALL)       ALL` and add the following line `elastic ALL=(ALL)       ALL`

***

## Setup Network interface
`cd /etc/sysconfig/network-scripts/`

Assuming that you are configuring ethic

`vi ifcfg-eth0 `

Content will look similar to this. Ensure ONBOOT=yes. Make a note of HWADDR you will need this to setup static ip at DNS server

    DEVICE=eth0
    HWADDR=00:0C:29:9E:01:68
    TYPE=Ethernet
    UUID=d24fc7ce-9c56-4010-bdc2-76a61ced0b6b
    ONBOOT=yes
    NM_CONTROLLED=yes
    BOOTPROTO=dhcp

Assign a static IP in your DNS server. TODO: Describe how to do this in DDWRT router.

Bring down network interface `ifdown eth0` and then bring it up 'ifup eth0' check status 'ifconfig -a'