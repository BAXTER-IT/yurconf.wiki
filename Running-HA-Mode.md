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

> vrrp_script chk_haproxy {           # Requires keepalived-1.1.13
> script "killall -0 haproxy"     # cheaper than pidof
> interval 2                      # check every 2 seconds
> weight 2                        # add 2 points of prio if OK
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
> chk_haproxy
> }
> }


