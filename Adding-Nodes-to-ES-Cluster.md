Clone the Virtual machine created in single node setup.

## Setup Network Interface

If you are cloning the virtual machine using vmware fusion, then you will note that network interface name has been changed (say from eth0 to eth1). However corresponding interface config files are not generated.

* Create new MAC address usning vmware utilities. Keep this handy.

     cd /etc/sysconfig/network-scripts/
     mv ifcfg-eth0 ifcfg-eth1
     vi ifcfg-eth1 

* Change device name to eth1 (from eth0)
* Replace HWADDR value with new mach address

Change the host name
    vi /etc/sysconfig/network
Change the value of HOSTNAME to new hostname

Finally, assign a static IP in DNS.
