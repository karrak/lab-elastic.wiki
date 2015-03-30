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

Bring down network interface `ifdown eth0` and then bring it up `ifup eth0` check status `ifconfig -a`

***

## Install JDK

    wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F;oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jdk/8u40-b25/jdk-8u40-linux-x64.tar.gz"
    mv jdk-8u40-linux-x64.tar.gz\?AuthParam\=1427520029_7eccd72007b5a5b769051c4fa3ff25dd jdk-8u40-linux-x64.tar.gz
    cd /opt
    mv /root/jdk-8u40-linux-x64.tar.gz .
    tar xvf jdk-8u40-linux-x64.tar.gz 
    cd jdk1.8.0_40/
    alternatives --install /usr/bin/java java /opt/jdk1.8.0_40/bin/java 2
    alternatives --config java
    alternatives --install /usr/bin/jar jar /opt/jdk1.8.0_40/bin/jar 2
    alternatives --install /usr/bin/javac javac /opt/jdk1.8.0_40/bin/javac 2
    alternatives --set jar /opt/jdk1.8.0_40/bin/jar
    alternatives --set javac /opt/jdk1.8.0_40/bin/javac 
    java -version

***

## Install Elastic search

    rpm --import https://packages.elasticsearch.org/GPG-KEY-elasticsearch
    vi /etc/yum.repos.d/elasticsearch.repo
    yum install elasticsearch
    chkconfig --add elasticsearch
    reboot

## Open Firewall ports

    iptables -L -n
    vi /etc/sysconfig/iptables

Add following lines to open ports. Ensure to add them before default REJECT lines 

    -A INPUT -m state --state NEW -m tcp -p tcp --dport 9200 -j ACCEPT
    -A INPUT -m state --state NEW -m tcp -p tcp --dport 9300 -j ACCEPT
    -A INPUT -m pkttype --pkt-type multicast -j ACCEPT

Restart iptables    

    service iptables restart
    netstat -tulpn | less

## Setup User Profile

`vi .bash_profile` and add the following at the end of the file

    JAVA_HOME=/opt/jdk1.8.0_40
    JRE_HOME=/opt/jdk1.8.0_40/jre
    export JAVA_HOME JRE_HOME
    # Source elastic search environment variables
    . /etc/sysconfig/elasticsearch
    PATH=$PATH:$JAVA_HOME/bin:$ES_HOME/bin
    export PATH

## Check elastic cluster installation

Create following utilities to interact with elastic search cluster

* `pinges` with content `curl 'http://localhost:9200/?pretty'`
* `health` with content `curl 'localhost:9200/_cat/health?v'`
* `shownodes` with content `curl 'localhost:9200/_cat/nodes?v'`
* `listidx` with content `curl 'localhost:9200/_cat/indices?v'`

`     [elastic@matrix-es11 bin]$ pinges`
     `{`
       `"status" : 200,`
       `"name" : "Blitzkrieger",`
       `"cluster_name" : "elasticsearch",`
       `"version" : {`
         `"number" : "1.5.0",`
         `"build_hash" : "544816042d40151d3ce4ba4f95399d7860dc2e92",`
         `"build_timestamp" : "2015-03-23T14:30:58Z",`
         `"build_snapshot" : false,`
         `"lucene_version" : "4.10.4"`
       `},`
       `"tagline" : "You Know, for Search"`
     `}`
    
    `[elastic@matrix-es11 bin]$ health`
    `epoch      timestamp cluster       status node.total node.data shards pri relo init unassign pending_tasks `
`1427569345 00:32:25  elasticsearch yellow          1         1     10  10    0    0       10             0 `
    
    `[elastic@matrix-es11 bin]$ shownodes`
    `host        ip           heap.percent ram.percent load node.role master name         `
    `matrix-es11 192.168.1.81           11          24 0.59 d         *      Blitzkrieger `
    
    `[elastic@matrix-es11 bin]$ listidx`
    `health status index          pri rep docs.count docs.deleted store.size pri.store.size `
    `yellow open   megacorp         5   1          3            0     10.5kb         10.5kb `
    `yellow open   .marvel-kibana   5   1          1            0      3.3kb          3.3kb `