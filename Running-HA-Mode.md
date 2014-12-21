## **Requirements**

* 2 servers with yurconf software installed
* 3 Free IPs - 1 per server and 1 more free ( will be shared ) 

## **How-to**

   Manual describe general procedure to prepare HA system on CentOS 6 servers.

## **Install software:**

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

