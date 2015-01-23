
### This page is intended to describe the general procedure to prepare HA system on CentOS 6 servers.

### **Pre-requisites**

* 2 servers with yurconf software installed
* 3 Free IPs - 1 per server and 1 more free ( will be shared ) 

### **Install software:**

1. Add epel repo into system 
`rpm -Uvh http://fedora.ip-connect.vn.ua/fedora-epel/6/i386/epel-release-6-8.noarch.rpm`

2. Install required software
`yum -y install haproxy keepalived`

3. Configure Keepalived on lb1/lb2

Move the existing config because we will basically be starting from scratch.

`#mv /etc/keepalived/keepalived.conf /etc/keepalived/keepalived.conf.bak`

Edit the Keepalived config file and make it look something like below:

`#vim /etc/keepalived/keepalived.conf`

> vrrp_script chk_haproxy {

> script "killall -0 haproxy"

> interval 2

> weight 2  

> }

> vrrp_instance VI_1 {

> interface eth0

> state MASTER

> virtual_router_id 51

> priority 101                    # 101 on master, 100 on backup

> virtual_ipaddress {

> 192.168.20.20

> }

> track_script {

>    chk_haproxy

> }

> }


Make sure and change the priority under the vrrp_instance to 100 on the backup HAProxy server “lb2″. Other than that parameter the rest of the keepalived.conf file should be identical on both lb1 and lb2. Also if you want to add additional virtual IP addresses for additional services/servers in your network simply add an IP address under the virtual_ipaddress directive.

Now we need to configure the system to allow HAProxy to access shared virtual IP addresses. First make a backup of the _sysctl.conf_ file:

`#cp /etc/sysctl.conf /etc/sysctl.conf.bak`

Now add this line to the end of the _/etc/sysctl.conf_ file:

`net.ipv4.ip_nonlocal_bind = 1`

Now execute sysctl to apply the new parameter:

`#sysctl -p`

Start keepalived service
`#service keepalived start`

4. Check keepalived work.

**Check lb1**

Now let’s check to see if Keepalived is listening on the virtual IP address that we specified:

`#ip addr sh eth0`

2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UNKNOWN qlen 1000
link/ether 00:50:56:87:00:0f brd ff:ff:ff:ff:ff:ff
inet 192.168.20.11/24 brd 192.168.20.255 scope global eth0
inet 192.168.20.20/32 scope global eth0
inet6 fe80::250:56ff:fe87:f/64 scope link
valid_lft forever preferred_lft forever

Note that the virtual IP address is bound to network interface eth0.

**Check lb2**

`#ip addr sh eth0`

2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UNKNOWN qlen 1000
link/ether 00:50:56:87:00:22 brd ff:ff:ff:ff:ff:ff
inet 192.168.20.12/24 brd 192.168.20.255 scope global eth0
inet6 fe80::250:56ff:fe87:22/64 scope link
valid_lft forever preferred_lft forever

Note that the virtual IP address is not bound on the backup HAProxy server lb2. You can test failover by disconnecting lb1 from the network or shutting down the keepalived service on lb1.


## HA Proxy configuration.

To provide proper HA work we need install haproxy and set it to listen all ips on both servers. 
In this case we can balance load between servers and always deliver request from client to server

>vi /etc/haproxy/haproxy.conf
>
>global
>
>        log 127.0.0.1 local0
>
>        maxconn 4096
>
>        daemon
> 
>defaults
>
>        log global
>
>        mode http
>
>        option httplog
>
>        option dontlognull
>
>        retries 3
>
>        option redispatch
>
>        maxconn 2000
>
>        contimeout 5000
>
>        clitimeout 50000
>
>        srvtimeout 50000
>
> 
>frontend http-in
>
>        bind *:80
>
>        default_backend servers
> 
>backend servers
>
>        option httpchk OPTIONS /
>
>        option forwardfor
>
>        option http-server-close
>
>        server node1 192.168.20.11:4040 check inter 5000
>
>        server node2 192.168.20.12:4040 check inter 5000 


##Check system

To check system try to access software via shared IP.

`curl http://192.168.20.20/config-server/rest/com.baxter.pe/price-engine-dbserver/jvm?osfamily=unix`